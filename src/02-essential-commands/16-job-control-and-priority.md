# Job control and priority

## Foreground, background and jobs

A **job** is a command the current shell is managing. Jobs belong to that shell, which is why they disappear when it closes.

```bash
sleep 300 &            # start in the background
jobs                   # list this shell's jobs
jobs -l                # with PIDs

# [1]+  Running    sleep 300 &

fg %1                  # bring job 1 to the foreground
bg %1                  # resume a stopped job in the background
kill %1                # signal a job by job number
wait %1                # wait for it to finish
wait                   # wait for ALL background jobs
```

| Key | Effect |
| --- | --- |
| `Ctrl-C` | SIGINT — terminate the foreground job |
| `Ctrl-Z` | SIGTSTP — **suspend** it (still there, not running) |
| `Ctrl-D` | end of input, not a signal — usually exits the shell |
| `Ctrl-S` / `Ctrl-Q` | freeze / unfreeze terminal output |

`Ctrl-S` deserves a mention because it looks like a crash: the terminal appears frozen and nothing responds. Press `Ctrl-Q`.

The standard rescue when you started a long job in the foreground:

```bash
# 1. Ctrl-Z to suspend it
# 2. Resume it in the background
bg
# 3. Detach it from this shell so it survives logout
disown -h %1
```

Job references: `%1` by number, `%+` or `%%` the current job, `%-` the previous one, `%sleep` by name prefix, `%?string` by substring.

## Surviving logout

When the shell exits it sends SIGHUP to its jobs. Three ways to prevent that, in increasing order of usefulness:

```bash
# 1. nohup - ignore SIGHUP, output to nohup.out
nohup ./long-job.sh &
nohup ./long-job.sh > /var/log/job.log 2>&1 &

# 2. disown - remove it from the shell's job table
./long-job.sh &
disown -h %1

# 3. setsid - run in a new session, fully detached
setsid ./long-job.sh > /var/log/job.log 2>&1 < /dev/null &
```

**For anything that matters, use a terminal multiplexer instead.** `nohup` keeps a job alive but gives you no way back to it; `tmux` and `screen` let you reattach, which is what you actually want when a migration is running and your SSH session drops.

```bash
# tmux - the modern choice
tmux new -s migration          # create a named session
# ... work ...
# Ctrl-b then d                 detach
tmux ls                        # list sessions
tmux attach -t migration       # reattach, from anywhere
tmux kill-session -t migration
```

| tmux key (after `Ctrl-b`) | Action |
| --- | --- |
| `d` | detach |
| `c` | new window |
| `n` / `p` | next / previous window |
| `%` | split vertically |
| `"` | split horizontally |
| arrow keys | move between panes |
| `[` | scroll mode (`q` to exit) |
| `?` | list every binding |

```bash
# screen - older, still everywhere
screen -S migration
# Ctrl-a then d                 detach
screen -ls
screen -r migration
screen -dr migration           # detach it elsewhere and reattach here
```

The single most valuable habit for remote administration: **start a tmux session before beginning any long operation.** A dropped connection then costs nothing.

## For real services, use systemd

`nohup` and `tmux` are for interactive work. A process that must survive reboots, restart on failure and write to the journal belongs in a unit file — see the Boot & systemd chapter. For a quick one-off:

```bash
systemd-run --unit=myjob --description='one-off import' /usr/local/bin/import.sh
systemctl status myjob
journalctl -u myjob -f

systemd-run --on-active=30min /usr/local/bin/cleanup.sh   # a transient timer
systemd-run --scope -p MemoryMax=1G ./hungry-job.sh       # with a memory cap
```

`systemd-run` is underused and extremely handy: it gives an ad-hoc command a unit name, journal logging, and resource limits without writing any files.

## CPU priority: `nice` and `renice`

Every process has a **niceness** from `-20` (most favourable) to `+19` (least favourable). Higher niceness means lower priority — the process is being "nicer" to others. The default is `0`.

**Only root can lower niceness** (make a process more aggressive). Any user can raise it.

```bash
nice -n 10 ./backup.sh            # start with lower priority
nice -n -5 ./critical.sh          # higher priority - needs root
sudo nice -n -10 ./realtime-ish

renice -n 10 -p 1234              # change a running process
renice -n 5 -u alice              # every process of a user
renice -n 5 -g devs               # every process of a group
sudo renice -n -5 -p 1234         # raise priority - root only

ps -eo pid,ni,comm --sort=-ni | head   # the nicest processes
top                               # the NI column
```

Niceness only matters when the CPU is contended. On an idle machine a `+19` process runs at full speed.

## I/O priority: `ionice`

Far more useful than `nice` on a busy server, because disk contention hurts more than CPU contention.

```bash
ionice -c 3 ./backup.sh              # idle class: only when nothing else wants I/O
ionice -c 2 -n 7 ./backup.sh         # best-effort, lowest priority within it
ionice -c 1 -n 0 ./critical.sh       # real time - root only
ionice -p 1234                       # query a running process
sudo ionice -c 3 -p 1234             # change it

# The combination for a nightly backup that must not disturb anything
nice -n 19 ionice -c 3 tar -czf /backup/data.tgz /srv/data
```

| Class | Name | Behaviour |
| --- | --- | --- |
| 1 | real time | gets the disk first; root only; can starve everything |
| 2 | best effort | the default; priority 0–7 within the class |
| 3 | idle | only when the disk is otherwise idle |

That `nice -n 19 ionice -c 3` pairing is the standard recipe for background maintenance and belongs in every backup cron job.

## Limiting with cgroups

systemd exposes kernel cgroups directly, which is a harder limit than niceness:

```bash
systemd-run --scope -p CPUQuota=20% -p MemoryMax=512M ./job.sh
systemctl set-property nginx.service CPUQuota=50%
systemctl show nginx.service -p CPUQuota -p MemoryMax
systemd-cgtop                        # like top, but per cgroup
```

This is covered properly in the Performance chapter, but `systemd-run --scope -p MemoryMax=...` is worth knowing now: it is how you run a memory-hungry job without risking the OOM killer choosing something else.

## Timing and limiting a command

```bash
time ./script.sh              # real, user, sys
/usr/bin/time -v ./script.sh  # much more detail, including peak RSS

timeout 30 ./maybe-hangs.sh           # kill after 30 seconds
timeout -s KILL 30 ./stubborn.sh      # SIGKILL instead of SIGTERM
timeout -k 10 30 ./job.sh             # TERM at 30s, KILL 10s later
```

`timeout` belongs around anything that could hang in a script or a cron job — especially `strace`, network probes and anything touching NFS.

## Exam traps

1. **Background jobs die at logout.** Use `nohup`, `disown`, `setsid` or `tmux` — or, if it is a service, a unit file.
2. **`nice -n -5` without root** silently fails to raise priority and runs at the default.
3. **Higher nice number means lower priority.** The sign confuses everyone; `+19` is the *least* important.
4. **`jobs` only shows the current shell's jobs.** A job started in another terminal is invisible; use `ps`.
5. **`Ctrl-Z` suspends, it does not background.** The job stops consuming CPU entirely until you run `bg` or `fg`.
6. **`kill %1` versus `kill 1`.** With `%` it is a job number; without it, PID 1 — which is `systemd`.
