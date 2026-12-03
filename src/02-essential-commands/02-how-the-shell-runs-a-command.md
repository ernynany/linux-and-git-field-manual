# How the shell runs a command

When you type a command, the shell does not hand your text to the program. It **rewrites** your text first, in a fixed order, and only then runs something. Almost every confusing shell behaviour — why `rm *.txt` deleted the wrong thing, why a filename with a space broke a script, why `$VAR` was empty — is explained by knowing that order.

## The eight steps, in order

Bash performs these transformations on every command line, left to right, each one feeding the next:

| # | Expansion | Example in | Example out |
| --- | --- | --- | --- |
| 1 | Brace | `file{1,2,3}.txt` | `file1.txt file2.txt file3.txt` |
| 2 | Tilde | `~/notes`, `~alice` | `/home/you/notes`, `/home/alice` |
| 3 | Parameter / variable | `$HOME`, `${name}` | the value |
| 4 | Command substitution | `$(date +%F)` | `2026-12-01` |
| 5 | Arithmetic | `$((3 * 7))` | `21` |
| 6 | Word splitting | `a b  c` from a variable | three separate arguments |
| 7 | Filename expansion (globbing) | `*.conf` | every matching filename |
| 8 | Quote removal | `"hello world"` | `hello world` as one argument |

See it for yourself — `echo` shows exactly what the command would have received:

```bash
echo file{1..3}.txt            # file1.txt file2.txt file3.txt
echo ~                         # /home/you
echo "$USER logged in at $(date +%H:%M)"
echo $(( 7 * 6 ))              # 42
echo /etc/*.conf               # every .conf file in /etc
```

Prefixing any dangerous command with `echo` to preview what it will actually do is the cheapest safety habit in Linux:

```bash
echo rm -rf /var/log/old/*     # look at the list FIRST
rm -rf /var/log/old/*          # then run it
```

## Brace expansion is not globbing

Brace expansion happens **first**, and it does not care whether the files exist. Globbing happens **seventh**, and matches only files that do exist. This distinction is exam material:

```bash
mkdir -p /srv/{app,db,cache}/{logs,data}   # creates 6 directories, none needed to exist
cp config.yaml{,.bak}                      # expands to: cp config.yaml config.yaml.bak
mv report.txt{,.old}                       # a very common idiom
echo {01..10}                              # 01 02 03 ... 10  (zero padded)
echo {a..e}                                # a b c d e
```

That `{,.bak}` trick works because an empty element is allowed: it expands to the original name and the name plus a suffix, in that order.

## Globbing: the shell's pattern language

Globs are **not** regular expressions. They are a much smaller language used only for matching filenames:

| Glob | Matches |
| --- | --- |
| `*` | any string, including empty — but never a leading `.` |
| `?` | exactly one character |
| `[abc]` | one character from the set |
| `[a-z]`, `[0-9]` | one character from the range |
| `[!abc]` or `[^abc]` | one character **not** in the set |
| `[[:digit:]]`, `[[:alpha:]]`, `[[:space:]]` | POSIX character classes |
| `{a,b}` | brace expansion, not a glob — runs earlier |

```bash
ls *.conf              # anything ending .conf
ls ???.log             # three-character names ending .log
ls [a-f]*              # starting with a to f
ls *[[:digit:]]*       # containing any digit
ls .*                  # hidden files - * alone will not match them
```

Two optional behaviours worth knowing:

```bash
shopt -s nullglob      # a pattern that matches nothing expands to nothing
shopt -s globstar      # ** recurses into subdirectories
ls **/*.log            # with globstar: every .log at any depth
shopt -s dotglob       # * now also matches hidden files
```

Without `nullglob`, a pattern that matches nothing is passed through **literally**, which is why a loop over `*.txt` in an empty directory runs once with the string `*.txt`. The Automation chapter shows the guard for this.

## Quoting: the three levels

Quoting controls which of the eight steps happen. There are exactly three levels, and knowing them is the difference between scripts that work and scripts that work until a filename contains a space.

| Form | Blocks | Still expands |
| --- | --- | --- |
| `no quotes` | nothing | everything, including word splitting and globbing |
| `"double quotes"` | word splitting, globbing, brace, tilde | `$VAR`, `$(cmd)`, `$((math))`, `` ` ` `` |
| `'single quotes'` | **everything** | nothing at all — a literal string |
| `\x` | the next character only | — |

```bash
name="Ada Lovelace"

echo $name              # two arguments:  Ada  Lovelace
echo "$name"            # one argument:   Ada Lovelace
echo '$name'            # the literal text: $name

touch "my report.txt"
rm my report.txt        # WRONG - tries to remove two files
rm "my report.txt"      # right
```

**The rule that prevents most bugs: quote every variable expansion unless you have a specific reason not to.** Write `"$file"`, `"$@"`, `"${array[@]}"`. The cost of an unnecessary quote is zero; the cost of a missing one is a broken script the first time a path contains a space.

Single quotes are the right choice whenever you want the text to reach the program untouched — which is why every `awk` program, `sed` script and `find` pattern in this manual is in single quotes:

```bash
find /var/log -name '*.log'      # single quotes: find does the matching
find /var/log -name *.log        # WRONG: the shell expands it first
awk '{print $1}' access.log      # $1 means awk's field 1, not the shell's
awk "{print $1}" access.log      # WRONG: the shell substitutes $1 (empty)
```

## What the shell actually runs

After expansion, the shell resolves the first word, in this precedence order:

1. **Alias** — a text substitution, interactive shells only
2. **Function** — defined in the shell or a startup file
3. **Builtin** — `cd`, `export`, `echo`, `test`, `read`, `source`
4. **External program** — found by searching `$PATH`, left to right

```bash
type -a echo            # shows: builtin, and /usr/bin/echo
type -a ll              # likely: aliased to `ls -alF'
command ls              # bypass alias and function, use the real command
\ls                     # a backslash also bypasses an alias
builtin cd /tmp         # force the builtin
enable -n echo          # disable a builtin so the external one is used

echo "$PATH"
PATH="$PATH:/opt/tools/bin"   # append for this shell only
```

`cd` **must** be a builtin: an external program could only change its own directory, then exit. The same is true of `export`, `ulimit` and `umask`.

## Exit status and chaining

Every command returns an integer: **0 means success**, anything else is failure. This is backwards from most programming languages and catches everyone once.

```bash
ls /etc >/dev/null; echo $?     # 0
ls /nope 2>/dev/null; echo $?   # 2

cmd1 && cmd2        # run cmd2 only if cmd1 succeeded
cmd1 || cmd2        # run cmd2 only if cmd1 failed
cmd1 ; cmd2         # run cmd2 regardless
cmd1 &              # run cmd1 in the background

# The common safety pattern
mkdir -p /srv/app && cd /srv/app && tar xf /tmp/app.tar.gz

# The common fallback pattern
systemctl is-active nginx || systemctl start nginx
```

In a pipeline, `$?` is the exit status of the **last** command only. `grep x file | wc -l` succeeds even when `grep` finds nothing. To catch failures anywhere in a pipeline:

```bash
set -o pipefail
false | true; echo $?           # now 1, not 0
echo "${PIPESTATUS[@]}"         # the status of every stage
```

## Where it goes wrong

1. **Unquoted variables with spaces.** The single most common shell bug. Quote everything.
2. **Unquoted globs passed to `find`.** The shell expands them before `find` ever runs.
3. **`$?` checked too late.** It is overwritten by the *next* command, including an `echo`. Capture it immediately: `rc=$?`.
4. **Expecting regex in a glob.** `ls *.txt` is a glob; `grep '.*\.txt'` is a regex. They share symbols with different meanings — `*` in a glob means "any string", in a regex it means "zero or more of the previous thing".
5. **Aliases not applying in scripts.** Aliases are an interactive convenience and are off by default in non-interactive shells. Never rely on one in a script; use a function.
