# Linux command cheat_sheet

Commands for LFCS, RHCSA and day-to-day Linux administration, on Debian/Ubuntu and Red Hat (RHEL, Rocky, Alma).

Where the two families differ, the command cell shows one line for each: **Ubuntu:** for Debian/Ubuntu and **RHEL:** for Red Hat. A command with no label works the same on both. Run administrative commands with `sudo`.

## Contents

1. [Essential Commands](#essential-commands)
2. [Text Processing](#text-processing)
3. [AWK](#awk)
4. [SED](#sed)
5. [Bash Scripting](#bash-scripting)
6. [Boot Process](#boot-process)
7. [Kernel](#kernel)
8. [Operations Deployment](#operations-deployment)
9. [Security: SELinux, AppArmor and Access Control](#security-selinux-apparmor-and-access-control)
10. [Containers and Virtual Machines](#containers-and-virtual-machines)
11. [Users and Groups](#users-and-groups)
12. [Networking](#networking)
13. [Storage](#storage)
14. [Performance and Troubleshooting](#performance-and-troubleshooting)

## Essential Commands

### Help and documentation

| Command | Description | Note / background |
| --- | --- | --- |
| `man ls` | Open the manual page for a command | q quits, / searches, n jumps to the next match, G goes to the end. |
| `man 5 fstab` | Open the manual for a file format (section 5) | Sections: 1 user commands, 2 system calls, 3 library calls, 4 devices, 5 file formats, 7 overviews, 8 admin commands. |
| `man -k "NFS mounts" / apropos "NFS mounts"` | Search the manual page names and descriptions for keywords. | If it finds nothing, rebuild the index with sudo mandb. |
| `man -f passwd / whatis passwd` | Show the one-line description of every man page with that name | Tells you which sections exist (passwd(1) the command, passwd(5) the file). |
| `command --help` | Quick usage summary for most commands | Faster than man when you only need option names. |
| `help cd` | Help for a bash built-in command | Built-ins (cd, read, export, type) have no man page of their own. |
| `info coreutils` | Read GNU info documentation | Often more detailed than the man page for GNU tools. |
| `ls /usr/share/doc/<package>/` | Read the documentation a package installed | Example configs often live here. Available in the exam, unlike the internet. |
| `type ls / which ls / command -v ls` | Find out what a command name runs | type also reveals aliases, functions and built-ins; which only searches $PATH. |
| `whereis ls` | Locate the binary, source and man page of a command |  |
| `tldr tar` | Show short practical examples for a command | Third-party tool (package tldr); not available in exams. |

### Navigation and working with files

| Command | Description | Note / background |
| --- | --- | --- |
| `pwd` | Print the current working directory | pwd -P resolves symlinks to the physical path. |
| `cd /etc / cd .. / cd - / cd ~` | Change directory: absolute, parent, previous, home | cd with no argument also goes home. |
| `ls -la /home/bob/data/` | Find hidden files in a given directory | Hidden files start with a dot; -l shows permissions, owner, size and date. |
| `ls -lh / ls -lt / ls -lS / ls -lR / ls -ld dir / ls -i` | List with human sizes / by time / by size / recursively / the directory itself / inode numbers | Add -r to any sort to reverse it. |
| `tree -L 2 /etc` | Show a directory tree to a given depth | Package: tree. |
| `touch /home/bob/myfile` | Create a file name myfile in the /home/bob/ directory | If the file exists, touch only updates its timestamps; touch -d "2 days ago" f sets a time. |
| `mkdir -p a/b/c` | Create nested directories in one go | -p creates missing parents and does not fail if the directory exists; -m 750 sets the mode. |
| `cp file1 file2 / cp -r dir1 dir2` | Copy a file / a directory tree | -i asks before overwriting; -v shows each file. |
| `cp -a src/ dst/` | Copy keeping permissions, owners, timestamps and links | -a (archive) = -dR --preserve=all; plain -r loses ownership and times. |
| `mv old new` | Move or rename a file or directory | Within one filesystem it is instant; across filesystems mv copies then deletes. -n never overwrites. |
| `rm file / rm -r dir/ / rm -i file` | Delete files or directories | There is no recycle bin. rm -rf never asks, so check the path with ls first. |
| `rmdir dir` | Remove an empty directory | Fails if the directory has contents, which makes it a safe choice. |
| `rename 's/\.txt$/.bak/' *.txt` | Rename many files with a pattern | Perl rename on Ubuntu; RHEL's rename (util-linux) uses rename .txt .bak *.txt. |
| `install -m 0755 -o root -g root script.sh /usr/local/bin/` | Copy a file and set its mode and owner in one step | Common in build scripts and Makefiles. |
| `file /bin/ls` | Identify a file's type from its content | Does not rely on the extension. |
| `stat file` | Show size, inode, permissions and all timestamps | atime = last read, mtime = content changed, ctime = metadata changed. |
| `basename /a/b/file.txt / dirname /a/b/file.txt` | Strip the directory / the file name from a path | Handy in scripts: basename file.txt .txt also removes the suffix. |
| `realpath file / readlink -f link` | Print the absolute, symlink-free path |  |
| `truncate -s 0 file` | Empty a file without deleting it | Useful for a log a process still has open; > file does the same. |
| `dd if=/dev/zero of=file bs=1M count=100` | Create a 100 MiB file or copy raw blocks | Double-check of= before running: dd overwrites without asking. |
| `shred -u secret.txt` | Overwrite then delete a file | Not reliable on SSDs or copy-on-write filesystems. |

### Links

| Command | Description | Note / background |
| --- | --- | --- |
| `ln -s /etc/hosts hosts.link` | Create a symbolic (soft) link | Stores a path: works across filesystems and for directories, but breaks if the target moves. |
| `ln /etc/hosts hosts.hard` | Create a hard link | A second name for the same inode. Same filesystem only, never for directories. |
| `ls -li` | Show inode numbers and link counts | Hard links share an inode number; the second column is the link count. |
| `ln -sf new-target link` | Repoint an existing symbolic link | -f replaces the old link. |
| `find / -xdev -samefile file` | Find every hard link to a file |  |

### Permissions and ownership

| Command | Description | Note / background |
| --- | --- | --- |
| `chmod 640 file` | Set permissions in octal | r=4 w=2 x=1 for user, group, other: 640 = rw-r-----. |
| `chmod u+x,g-w,o= file` | Change permissions symbolically | u/g/o/a with +, - or =. |
| `chmod -R u=rwX,go=rX dir/` | Set permissions recursively, execute only on directories | Capital X adds execute only to directories and files already executable. |
| `chown bob:devs file / chown -R bob dir/` | Change owner and group | Only root can give a file to another user. |
| `chgrp devs file` | Change only the group | The owner may change it to any group they belong to. |
| `chmod 4755 / 2775 / 1777` | Set setuid / setgid / sticky bit | setuid runs as the owner; setgid on a directory makes new files inherit its group; sticky lets only owners delete (e.g. /tmp). |
| `umask / umask 027` | Show or set the default permission mask | Removes bits from new files: 666-027 = 640, directories 777-027 = 750. Persist in ~/.bashrc or /etc/profile. |
| `getfacl file / setfacl -m u:john:rw file` | Read / set access control lists | See Users and Groups for the full set of ACL commands. |
| `lsattr file / chattr +i file` | Show / set extended attributes | +i makes a file immutable (even root cannot change it until chattr -i); +a allows append only. |

### Finding files

| Command | Description | Note / background |
| --- | --- | --- |
| `find / -name "*.conf" -type f` | Find files by name and type | Quote the pattern so the shell does not expand it; -iname ignores case; -type d for directories, l for links. |
| `find /var -size +50M -mtime -7` | Find files over 50 MiB changed in the last 7 days | +N more than, -N less than. -mtime counts days, -mmin minutes. |
| `find /home -user bob -group devs` | Find files by owner and group | -nouser finds files whose owner was deleted. |
| `find / -perm -4000 -type f` | Find setuid programs | -perm -mode means all these bits set; /mode means any of them. |
| `find . -name "*.tmp" -delete` | Delete what was found | Always run with -print first. -delete must come after the tests. |
| `find /home -user bob -exec cp {} /tmp/bob/ \;` | Run a command on every file found | {} is the file; end with \; (once per file) or + (batched, faster). |
| `find / -xdev -type f -newer /tmp/ref` | Find files newer than a reference file | -xdev stays on one filesystem. |
| `find . -empty` | Find empty files and directories |  |
| `find / -maxdepth 2 -name passwd` | Limit how deep find searches | -mindepth skips the top levels. |
| `locate sshd_config` | Find files instantly from a database | Refresh with sudo updatedb. Package plocate (Ubuntu) / mlocate or plocate (RHEL). |

### Viewing files

| Command | Description | Note / background |
| --- | --- | --- |
| `cat file / tac file` | Print a file / print it in reverse line order | cat -n numbers lines; cat -A shows tabs and line ends. |
| `less file` | Page through a file | / searches, n next match, G end, g start, F follows like tail -f. |
| `head -n 20 file / tail -n 20 file` | Show the first / last lines | tail -n +5 shows from line 5 onwards. |
| `tail -f /var/log/syslog` | Follow a growing log file | tail -F keeps following across log rotation. RHEL: /var/log/messages. |
| `nl file` | Print with line numbers |  |
| `od -c file / xxd file / hexdump -C file` | Show a file byte by byte | Reveals hidden characters such as \r. |
| `strings /usr/bin/ls` | Print readable text inside a binary |  |
| `wc -l file` | Count lines (-w words, -c bytes, -m characters) |  |
| `diff -u old new / cmp a b` | Compare two files | diff shows changed lines; cmp reports the first differing byte (works on binaries). |
| `md5sum file / sha256sum file` | Print a checksum | sha256sum -c sums.txt verifies files against a list. |

### Archives and compression

| Command | Description | Note / background |
| --- | --- | --- |
| `tar -czvf backup.tar.gz /etc` | Create a gzip-compressed archive | c create, z gzip, v verbose, f file. -j bzip2, -J xz, --zstd zstd. |
| `tar -xzvf backup.tar.gz -C /restore` | Extract an archive into a directory | -C sets the destination. Modern tar detects compression on extract, so -xf is enough. |
| `tar -tvf backup.tar.gz` | List an archive without extracting |  |
| `tar -rvf archive.tar newfile` | Append to an uncompressed archive | Not possible on compressed archives. |
| `tar --selinux --acls --xattrs -czpf etc.tgz /etc` | Archive keeping SELinux labels, ACLs and attributes | Needed for a faithful backup on RHEL. |
| `tar -xzf a.tgz etc/hosts` | Extract one file from an archive | Give the path exactly as tar -t lists it. |
| `gzip file / gunzip file.gz / zcat file.gz` | Compress, decompress, read compressed text | gzip replaces the original; -k keeps it. |
| `bzip2 / bunzip2 / bzcat` | bzip2 compression | Slower, smaller than gzip. |
| `xz / unxz / xzcat` | xz compression | Smallest output, slowest; used for kernel and package archives. |
| `zstd file / unzstd file.zst` | Zstandard compression | Fast with good ratios. |
| `zip -r a.zip dir / unzip a.zip -d out/ / unzip -l a.zip` | Create, extract, list zip archives | For exchanging files with Windows users. |
| `cpio -idv < archive.cpio` | Extract a cpio archive | initramfs images and RPM payloads are cpio archives. |

### Remote access and file transfer

| Command | Description | Note / background |
| --- | --- | --- |
| `ssh -V` | Show the installed OpenSSH version |  |
| `ssh alex@server2 / ssh -p 2222 alex@server2` | Log in to a remote host / on another port | The first connection asks you to accept the host key, stored in ~/.ssh/known_hosts. |
| `ssh -v alex@localhost` | That will show a lot more status messages and help you debug why this connection is failing. | -vvv for more detail: shows which keys and auth methods are tried. |
| `ssh alex@server2 "df -h"` | Run one command remotely | Quote the command so it is not expanded locally. |
| `ssh -J jump@bastion alex@internal` | Connect through a jump host |  |
| `ssh -L 8080:localhost:80 alex@server2` | Local port forward: reach server2's port 80 on your port 8080 | -R does the reverse; -D 1080 opens a SOCKS proxy. |
| `ssh-keygen -t ed25519` | Create an SSH key pair | The .pub file is the part you share; keep the private key mode 600. |
| `ssh-copy-id alex@server2` | Install your public key on a remote host | Appends to ~/.ssh/authorized_keys (mode 600; ~/.ssh mode 700). |
| `ssh-agent bash; ssh-add` | Load a key into the agent so you type the passphrase once |  |
| `ssh-keygen -R server2` | Remove an outdated host key | Fixes "REMOTE HOST IDENTIFICATION HAS CHANGED" after a server rebuild. |
| `~/.ssh/config` | Per-host client settings (Host, HostName, User, Port, IdentityFile) | Lets "ssh web" replace a long command line. |
| `scp file.txt alex@server2:/tmp/ / scp -r dir alex@server2:` | Copy files over SSH | scp -P (capital) sets the port. |
| `sftp alex@server2` | Interactive file transfer over SSH | get, put, ls, cd, lcd. |
| `rsync -avz src/ alex@server2:/dst/` | Synchronise directories, sending only changes | Trailing / on the source copies its contents. --delete removes extra files at the destination; -n is a dry run. |
| `wget URL / curl -O URL` | Download a file | curl -L follows redirects. |

### SSL/TLS certificates

| Command | Description | Note / background |
| --- | --- | --- |
| `openssl req -newkey rsa:4096 -nodes -keyout priv.key -out cert.csr` | Generate a key and certificate signing request | -nodes leaves the key unencrypted. Send the .csr to a CA; keep the key private. |
| `openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout key.pem -out cert.pem -subj "/CN=web1"` | Create a self-signed certificate | For labs and internal services; browsers will not trust it. |
| `openssl genpkey -algorithm RSA -out key.pem` | Generate a private key only |  |
| `openssl req -in cert.csr -noout -text` | Read a certificate signing request |  |
| `openssl x509 -in my.crt -noout -subject` | Identify the CN of certificate | Subject = who the certificate belongs to. -text shows the issuer's CN first, a common exam trap. |
| `openssl x509 -in my.crt -noout -issuer -dates` | Show the signer and the validity period | notAfter is the expiry date. |
| `openssl x509 -in my.crt -noout -text` | Show every field of a certificate | Includes Subject Alternative Names, which browsers actually check. |
| `openssl x509 -in cert.der -inform der -out cert.pem` | Convert DER (binary) to PEM (base64) | PEM files start with -----BEGIN CERTIFICATE-----. |
| `openssl verify -CAfile ca.pem cert.pem` | Check a certificate against a CA |  |
| `openssl s_client -connect host:443 -servername host` | Inspect a live server's certificate chain | Pipe into openssl x509 -noout -subject -dates. |
| `openssl pkcs12 -export -in cert.pem -inkey key.pem -out bundle.p12` | Bundle a certificate and key into PKCS#12 | Format used by Windows and Java. |
| **Ubuntu:** `cp ca.crt /usr/local/share/ca-certificates/ && update-ca-certificates`<br>**RHEL:** `cp ca.crt /etc/pki/ca-trust/source/anchors/ && update-ca-trust` | Add a CA to the system trust store | Makes curl and other tools trust certificates that CA signed. |
| **Ubuntu:** `/etc/ssl/certs/, /etc/ssl/private/`<br>**RHEL:** `/etc/pki/tls/certs/, /etc/pki/tls/private/` | Conventional certificate and key locations |  |

### Git

| Command | Description | Note / background |
| --- | --- | --- |
| `git config --global user.name "Ann"; git config --global user.email ann@x.com` | Set your identity for commits | Without --global it applies to the current repository only. |
| `git init` | Create a new repository in the current directory |  |
| `git clone "repository"` | Clone the repo | Copies the full history and sets the remote "origin". |
| `git status` | Show changed, staged and untracked files | Run before every add and commit. |
| `git diff / git diff --staged` | Show unstaged / staged changes |  |
| `git add *.cpp` | Stage all the files with the .cpp extension to prepare them for a future commit | git add -A stages everything, including deletions. |
| `git commit -m "Message"` | Commit the files with the commit message | git commit --amend changes the last commit (before pushing). |
| `git log --oneline --graph --all` | Show history as a compact graph |  |
| `git log --raw` | Check for the file modified in the latest commit | git show HEAD shows the last commit with its diff. |
| `git branch / git branch testing` | List branches / create a branch with the name testing |  |
| `git checkout master`<br>`git switch master / git switch -c newbranch` | Check out to master branch | switch is the newer branch-only command; -c creates and switches. |
| `git branch --delete testing` | Delete the testing branch | -D forces deletion of an unmerged branch. |
| `git merge "branch name"` | Merge the branch to the master branch | Run on the branch that receives the changes. |
| `git rebase master` | Replay your branch's commits on top of master | Rewrites history: do not rebase commits others already pulled. |
| `git remote -v / git remote add origin URL` | List / add remotes |  |
| `git fetch / git pull origin master` | Download commits / download and merge them | pull = fetch + merge. |
| `git push origin master / git push -u origin main` | Push changes to the remote | -u remembers the upstream so later a bare git push works. |
| `git restore file / git restore --staged file` | Discard changes / unstage a file | Discarded edits cannot be recovered. |
| `git reset --hard HEAD~1` | Delete the last commit and its changes | Destructive; git revert <commit> undoes a commit safely with a new commit. |
| `git stash / git stash pop` | Set changes aside and bring them back |  |
| `git tag v1.0 / git push --tags` | Mark a release |  |
| `git blame file` | Show who last changed each line |  |
| `.gitignore` | Patterns of files Git should not track |  |

### System information

| Command | Description | Note / background |
| --- | --- | --- |
| `hostnamectl` | Show the hostname, OS and kernel |  |
| `hostnamectl set-hostname web1.example.com` | Change the static hostname of your Linux system | Writes /etc/hostname, so it persists. |
| `cat /etc/os-release` | Show the distribution name and version | Works on every modern distribution. |
| `uname -a / uname -r` | Kernel name and version / release only |  |
| `whoami / id / who / w / last` | Who you are / your IDs / who is logged in / what they run / login history |  |
| `date / cal` | Show the date / a calendar | date +%F prints 2026-12-06; date -d "next friday" parses dates. |
| `uptime` | Show how long this system is up | Also the 1, 5 and 15-minute load averages. |
| `lscpu / lsmem / lspci / lsusb / lshw` | Describe CPU, memory, PCI, USB, all hardware | lshw is a separate package on most systems. |
| `dmidecode -t system` | Read hardware details from firmware (vendor, serial) | Needs root. |
| `history / !! / !n / !$ / Ctrl+R` | Command history: list, repeat last, repeat n, last argument, search |  |
| `alias ll="ls -l" / unalias ll` | Create or remove a command shortcut | Persist aliases in ~/.bashrc. |
| `clear / reset` | Clear the screen / repair a garbled terminal |  |
| `script session.log` | Record a terminal session to a file | exit stops recording. |
| `tmux / screen` | Keep sessions running after disconnect, split the terminal | tmux: Ctrl+B d detaches, tmux attach reconnects. |

## Text Processing

### Redirection and pipes

| Command | Description | Note / background |
| --- | --- | --- |
| `cmd > file / cmd >> file` | Send standard output to a file: overwrite / append | set -o noclobber makes > refuse to overwrite; >\| forces it. |
| `cmd 2> err.txt / cmd 2>> err.txt` | Send standard error to a file | File descriptors: 0 stdin, 1 stdout, 2 stderr. |
| `cmd > all.txt 2>&1 / cmd &> all.txt` | Send output and errors to the same file | Order matters: 2>&1 must come after > file. |
| `cmd > /dev/null 2>&1` | Discard all output | /dev/null swallows anything written to it. |
| `cmd < input.txt` | Read standard input from a file |  |
| `cmd1 \| cmd2` | Pipe output of one command into the next | cmd1 \|& cmd2 pipes stderr too. |
| `cmd \| tee file / cmd \| tee -a file` | Show output and save it / append it | echo text \| sudo tee /etc/file writes a root-owned file. |
| `diff <(sort a) <(sort b)` | Process substitution: use command output as a file |  |
| `cat <<EOF > file ... EOF` | Here-document: feed several lines as input | Quote 'EOF' to stop $variables being expanded. |
| `grep x <<< "$var"` | Here-string: feed one string as input |  |

### grep: search text

| Command | Description | Note / background |
| --- | --- | --- |
| `grep "error" file` | Print lines that contain a pattern | grep uses basic regular expressions by default. |
| `grep -i / -v / -w / -x` | Ignore case / invert match / whole words / whole lines |  |
| `grep -n / -c / -l / -L` | Line numbers / count / files with matches / files without |  |
| `grep -r "reboot" /var/log/ / grep -r --text 'reboot' /var/log/` | Search recursively; --text treats binary files as text | -R also follows symlinks; --include="*.conf" limits file types. |
| `grep -A 3 / -B 3 / -C 3 "pattern" file` | Show lines after / before / around each match |  |
| `grep -o "[0-9]\+" file` | Print only the matching part |  |
| `grep -E "fail(ed\|ure)" file / egrep` | Extended regular expressions: \| ( ) + ? { } without backslashes | egrep is deprecated; use grep -E. |
| `grep -F "a.b*c" file` | Fixed string, no regex | Faster, and safe for patterns with special characters. |
| `grep -P "\d{3}" file` | Perl-compatible regex (\d, \w, lookarounds) |  |
| `grep -e pat1 -e pat2 / grep -f patterns.txt` | Several patterns / patterns from a file |  |
| `grep -v "^#" file \| grep -v "^$"` | Show a config file without comments and blank lines | grep -Ev "^(#\|$)" does both at once. |
| `grep -q pattern file && echo found` | Silent match, for scripts | The exit status (0 = found) is what scripts test. |

### Regular expression reference

| Pattern | Matches | Note |
| --- | --- | --- |
| `.` | Any single character |  |
| `^ / $` | Start / end of the line | ^$ matches an empty line. |
| `*` | Zero or more of the previous item | a* matches "", a, aa... |
| `+ / ?` | One or more / zero or one | ERE; in basic regex write \+ and \?. |
| `{n} / {n,} / {n,m}` | Exactly n / at least n / n to m repeats | ERE; basic regex needs \{n\}. |
| `[abc] / [^abc] / [a-z]` | One listed character / not listed / a range |  |
| `[[:digit:]] [[:alpha:]] [[:space:]] [[:upper:]]` | POSIX character classes | Portable across locales. |
| `( ) and \|` | Group and alternation | ERE; basic regex needs \( \) and \\|. |
| `\< \> / \b` | Word boundaries |  |
| `\1` | Back-reference to the first group | Used in sed replacements. |

### Cutting, sorting and transforming

| Command | Description | Note / background |
| --- | --- | --- |
| `cut -d: -f1,3 /etc/passwd` | Extract fields by delimiter | -c1-10 cuts by character position. |
| `sort file / sort -r / sort -n / sort -h` | Sort: alphabetical / reverse / numeric / human sizes (1K, 2M) |  |
| `sort -t: -k3 -n /etc/passwd` | Sort by a numeric field | -t separator, -k key field. |
| `sort -u file` | Sort and remove duplicates |  |
| `uniq / uniq -c / uniq -d / uniq -u` | Collapse duplicates / count / show only duplicated / only unique | uniq only compares adjacent lines, so sort first. |
| `sort \| uniq -c \| sort -rn \| head` | Rank the most frequent lines | The classic log-analysis pipeline. |
| `tr 'a-z' 'A-Z'` | Translate characters |  |
| `tr -d '\r' / tr -s ' '` | Delete characters / squeeze repeats | tr -d '\r' removes Windows line endings. |
| `paste a b / paste -sd, file` | Join files side by side / join lines with commas |  |
| `join a b` | Join two sorted files on a common field |  |
| `column -t -s:` | Align text into columns |  |
| `fold -w 80 / fmt -w 80` | Wrap long lines |  |
| `expand / unexpand` | Convert tabs to spaces / spaces to tabs |  |
| `split -l 1000 big.txt part_` | Split a file into pieces | -b 100M splits by size; cat part_* rejoins. |
| `csplit file /pattern/ {*}` | Split a file at each pattern match |  |
| `rev` | Reverse each line |  |
| `seq 1 10 / seq -w 01 10` | Print a number sequence |  |
| `shuf file / shuf -i 1-100 -n 1` | Shuffle lines / pick a random number |  |
| `iconv -f latin1 -t utf-8 in > out` | Convert character encoding |  |
| `dos2unix file` | Convert Windows line endings | Package: dos2unix. |
| `jq '.name' data.json` | Query and reshape JSON | Package: jq. |
| `envsubst < template > out` | Replace $VARIABLES in a template with their values |  |

## AWK

awk reads input line by line, splits each line into fields, and runs pattern { action } rules against it. A rule with no pattern runs on every line; a pattern with no action prints the matching line.

### Running awk

| Command | Description | Note / background |
| --- | --- | --- |
| `awk '{print}' file` | Print every line | Same as cat. |
| `awk '{print $1, $3}' file` | Print fields 1 and 3 | Fields split on runs of spaces and tabs by default. $0 is the whole line. |
| `awk -F: '{print $1}' /etc/passwd` | Set the field separator | -F, for CSV, -F'\t' for tabs, -F'[:,]' for either character. |
| `awk -f script.awk file` | Run awk code from a file | Add #!/usr/bin/awk -f as the first line to make the script executable. |
| `awk -v limit=100 '$3 > limit' file` | Pass a shell value into awk | Safer than embedding $var in the quoted program. |
| `cmd \| awk '...'` | Process another command's output | e.g. df -h \| awk 'NR>1 {print $5, $6}'. |

### Patterns

| Command | Description | Note / background |
| --- | --- | --- |
| `awk '/error/' file` | Print lines matching a regex | Like grep error. |
| `awk '!/^#/' file` | Print lines not matching |  |
| `awk '$3 >= 1000' /etc/passwd` | Print lines where a field meets a condition | With -F: this lists regular users. |
| `awk '$1 == "root"' / awk '$7 ~ /bash$/' / awk '$7 !~ /nologin/'` | Exact match / field regex match / field regex non-match |  |
| `awk 'NR==5' / awk 'NR>=5 && NR<=10'` | Print line 5 / lines 5 to 10 | && and, \|\| or, ! not. |
| `awk '/start/,/end/'` | Print a range of lines between two patterns | Inclusive of both ends. |
| `awk 'NF'` | Print non-empty lines | NF is 0 on an empty line, which counts as false. |
| `awk 'length($0) > 80'` | Print lines longer than 80 characters |  |
| `awk 'BEGIN {print "start"} {n++} END {print n}'` | BEGIN runs before input, END after it | Here END prints the line count. |

### Built-in variables

| Variable | Meaning | Example |
| --- | --- | --- |
| `$0, $1..$NF` | Whole line, individual fields, last field | awk '{print $NF}' prints the last field |
| `NR` | Line number across all input | awk '{print NR": "$0}' numbers lines |
| `FNR` | Line number within the current file | NR==FNR is true only while reading the first file |
| `NF` | Number of fields on this line | awk '{print $(NF-1)}' prints the second-to-last field |
| `FS / OFS` | Input / output field separator | awk 'BEGIN{FS=":"; OFS=","} {$1=$1; print}' converts : to , |
| `RS / ORS` | Input / output record (line) separator | RS="" reads blank-line-separated paragraphs |
| `FILENAME` | Name of the file being read | awk '{print FILENAME": "$0}' a b |
| `ENVIRON["HOME"]` | Environment variables |  |

### Actions, calculations and reports

| Command | Description | Note / background |
| --- | --- | --- |
| `awk '{sum += $5} END {print sum}'` | Sum a column | Variables start at 0 or "" automatically. |
| `awk '{sum += $2} END {print sum/NR}'` | Average a column |  |
| `awk '$3 > max {max=$3} END {print max}'` | Find the maximum |  |
| `awk '{count[$1]++} END {for (k in count) print k, count[k]}'` | Count occurrences with an associative array | Like sort \| uniq -c, in one pass. Arrays are keyed by any string. |
| `awk '{size[$3] += $5} END {for (u in size) print u, size[u]}'` | Total one column grouped by another | e.g. bytes per user from ls -l output. |
| `awk '!seen[$0]++'` | Remove duplicate lines, keeping order | Unlike sort -u, the original order is kept. |
| `awk '{printf "%-10s %5d\n", $1, $3}'` | Formatted output | printf does not add a newline; %s string, %d integer, %.2f decimal, %-10s left-aligned. |
| `awk '{$2=""; print}'` | Blank out a field | Changing a field rebuilds $0 using OFS. |
| `awk '{if ($3 > 50) print "high"; else print "low"}'` | If/else | Also: condition ? a : b. |
| `awk '{for (i=1; i<=NF; i++) print $i}'` | Loop over the fields of each line | while and do-while loops also exist. |
| `awk 'NR==FNR {a[$1]; next} $1 in a' list.txt data.txt` | Print lines of data.txt whose first field appears in list.txt | next skips to the next line; "in" tests array membership. |
| `awk '{gsub(/old/, "new"); print}'` | Replace all matches on a line | sub() replaces only the first. |
| `awk '{print toupper($1), length($2), substr($3, 1, 4)}'` | String functions | Also tolower, index, split, match, sprintf. |
| `awk '{n = split($0, parts, ","); print parts[n]}'` | Split a string into an array | split returns the number of pieces. |
| `awk '{print > ($1 ".txt")}'` | Write lines to different files by field |  |
| `awk '{cmd = "date"; cmd \| getline d; close(cmd); print d, $0}'` | Read output of a command into a variable |  |
| `awk 'BEGIN {print int(7/2), sqrt(16), 2^10}'` | Arithmetic functions | Also sin, cos, log, exp, rand, srand. |

### Practical one-liners

| Command | Description | Note / background |
| --- | --- | --- |
| `awk -F: '$3 >= 1000 {print $1}' /etc/passwd` | List regular user accounts |  |
| `awk -F: '$7 ~ /bash/ {print $1}' /etc/passwd` | List users whose shell is bash |  |
| `df -h \| awk 'NR>1 && $5+0 > 80 {print $6, $5}'` | Filesystems over 80% full | $5+0 turns "87%" into the number 87. |
| `ps aux \| awk '{mem[$1] += $6} END {for (u in mem) print u, mem[u]/1024 " MB"}'` | Memory use per user |  |
| `awk '{print $1}' access.log \| sort \| uniq -c \| sort -rn \| head` | Top client IPs in a web access log |  |
| `awk '$9 == 404 {print $7}' access.log` | URLs that returned 404 | Field 9 is the status in the common log format. |
| `ss -tn \| awk 'NR>1 {split($5, a, ":"); print a[1]}' \| sort \| uniq -c` | Count connections per remote IP |  |
| `awk 'END {print NR}' file` | Count lines | Like wc -l. |
| `awk '{print NF}' file \| sort -n \| uniq -c` | Check every line has the same number of fields |  |

## SED

sed (stream editor) reads input line by line into its pattern space, applies commands, and prints the result. It does not change the file unless you add -i.

### Running sed

| Command | Description | Note / background |
| --- | --- | --- |
| `sed 's/old/new/' file` | Replace the first match on each line | Output goes to the screen; the file is unchanged. |
| `sed -i 's/old/new/g' file` | Edit the file in place | GNU sed. -i.bak keeps a backup copy. macOS sed needs -i ''. |
| `sed -n '...'` | Print nothing unless told to with p |  |
| `sed -e 's/a/b/' -e 's/c/d/' / sed 's/a/b/; s/c/d/'` | Run several commands |  |
| `sed -E 's/(a\|b)+/x/'` | Use extended regular expressions | -r is the older spelling. |
| `sed -f script.sed file` | Run commands from a file |  |
| `sed -s / sed -z` | Treat files separately / use NUL instead of newline as separator |  |

### Substitution (s command)

| Command | Description | Note / background |
| --- | --- | --- |
| `s/old/new/g` | Replace every match on each line | Without g only the first match per line. |
| `s/old/new/2` | Replace only the second match |  |
| `s/old/new/I` | Case-insensitive match | GNU extension. |
| `s\|/usr/local\|/opt\|g` | Use a different delimiter | Any character works; avoids escaping / in paths. |
| `s/[0-9]\+/<&>/g` | & inserts the whole match | Here every number gets wrapped in <>. |
| `s/\(.*\)=\(.*\)/\2=\1/ / sed -E 's/(.*)=(.*)/\2=\1/'` | Capture groups and back-references | Swaps key and value. |
| `s/.*/\U&/ / s/\b\(.\)/\u\1/g` | Change case: \U upper, \L lower, \u next character upper | GNU extension. |
| `s/^/# /` | Add text at the start of each line | Comments out lines. |
| `s/$/;/` | Add text at the end of each line |  |
| `s/^[ \t]*//; s/[ \t]*$//` | Trim leading and trailing whitespace |  |
| `s/old/new/w changed.txt` | Write changed lines to a file |  |
| `sed -n 's/old/new/p'` | Print only lines that were changed |  |

### Addresses: choosing which lines

| Command | Description | Note / background |
| --- | --- | --- |
| `sed '5s/a/b/'` | Act only on line 5 |  |
| `sed '5,10s/a/b/'` | Act on lines 5 to 10 |  |
| `sed '$d'` | $ is the last line (delete it) |  |
| `sed '/^#/d'` | Act on lines matching a regex |  |
| `sed '/start/,/end/d'` | Act on a range between two patterns |  |
| `sed '10,$d' / sed '/pat/,+2d'` | From line 10 to the end / a match plus the next 2 lines |  |
| `sed '1~2d'` | Every second line, starting at line 1 | GNU first~step syntax. |
| `sed '/pat/!d'` | ! inverts an address: keep only matching lines | Same as grep pat. |
| `sed '/\[webservers\]/,/^\[/ s/^#//'` | Uncomment lines inside one INI section | Escape [ and ] to match them literally. |

### Other commands

| Command | Description | Note / background |
| --- | --- | --- |
| `sed -n '5,10p' file` | p prints: show lines 5 to 10 |  |
| `sed -n '/pattern/p'` | Print matching lines | Like grep. |
| `sed '/pattern/d' / sed '/^$/d' / sed '/^#/d;/^$/d'` | d deletes: matching / empty / comment and empty lines |  |
| `sed '3i\new line' / sed '/pat/i\text'` | i inserts a line before |  |
| `sed '3a\new line' / sed '$a\last line'` | a appends a line after | Appending at $ adds a line to the end of the file. |
| `sed '/pat/c\replacement line'` | c replaces the whole line |  |
| `sed 'y/abc/xyz/'` | y transliterates characters, like tr |  |
| `sed '=' file` | = prints the line number |  |
| `sed '/pat/r other.txt'` | r reads a file in after matching lines |  |
| `sed '5q' / sed '/pat/q'` | q quits: print up to line 5 / up to the first match | Like head, and stops reading early. |
| `sed 'n;d'` | n moves to the next line: here delete every second line |  |
| `sed 'N;s/\n/ /'` | N appends the next line: join pairs of lines |  |
| `sed ':a;N;$!ba;s/\n/,/g'` | Join all lines with commas | Labels (:a) and branches (ba) form loops. |
| `sed '1!G;h;$!d'` | Reverse a file using hold space | h/H copy to hold space, g/G copy back, x swaps them. tac is simpler. |

### Practical one-liners

| Command | Description | Note / background |
| --- | --- | --- |
| `sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config` | Set a config option, whether or not it is commented out | Run sshd -t before reloading. |
| `sed -i '/^SELINUX=/s/=.*/=enforcing/' /etc/selinux/config` | Change a value on one matching line |  |
| `sed -i 's/\r$//' file` | Remove Windows line endings |  |
| `sed -n '$=' file` | Count lines |  |
| `sed -n '/ERROR/,+3p' log` | Show each error plus the 3 lines after it |  |
| `sed 's/[[:space:]]\+/ /g'` | Collapse runs of whitespace into one space |  |
| `find /etc/myapp -name "*.conf" -exec sed -i.bak 's/oldhost/newhost/g' {} +` | Replace text across many files with backups | Check first with grep -rn oldhost /etc/myapp. |

## Bash Scripting

A script is a text file of shell commands. The first line (the shebang) names the interpreter; the file needs execute permission, or you run it as bash script.sh.

### Creating and running scripts

| Command | Description | Note / background |
| --- | --- | --- |
| `#!/bin/bash` | Shebang: run this file with bash | #!/usr/bin/env bash finds bash through $PATH instead. |
| `chmod u+x script.sh; ./script.sh` | Make a script executable and run it | ./ is needed because the current directory is not in $PATH. |
| `bash script.sh / source script.sh / . script.sh` | Run in a new shell / run in the current shell | source keeps variables and cd changes in your shell. |
| `set -euo pipefail` | Safer scripts: stop on errors, unset variables and failed pipes | -e exit on error, -u error on unset variable, -o pipefail fails a pipe if any part fails. |
| `bash -n script.sh` | Check syntax without running |  |
| `bash -x script.sh / set -x ... set +x` | Trace each command as it runs | Shows commands after expansion, prefixed with +. |
| `shellcheck script.sh` | Lint a script for common bugs | Package: shellcheck. |
| `# comment` | Comments run to the end of the line |  |
| `exit 0 / exit 1` | End the script with a status | 0 = success, 1-255 = failure. |

### Variables and quoting

| Command | Description | Note / background |
| --- | --- | --- |
| `name="Ann"` | Assign a variable | No spaces around =. |
| `echo "$name" / echo "${name}s"` | Use a variable | Braces separate the name from following text. |
| `export PATH="$PATH:/opt/bin"` | Make a variable visible to child processes |  |
| `readonly PI=3.14 / declare -r PI=3.14` | Make a variable constant |  |
| `local count=0` | Variable visible only inside a function |  |
| `unset name` | Delete a variable |  |
| `"double quotes"` | Expand $variables and $(commands), keep spaces | Quote every variable expansion: "$file" survives spaces in names. |
| `'single quotes'` | Everything literal, no expansion |  |
| `\$` | Escape a single character |  |
| `today=$(date +%F)` | Command substitution: store a command's output | Older form `date` with backticks; $( ) nests cleanly. |
| `declare -i n=5 / declare -l lower / declare -u UPPER` | Integer / auto-lowercase / auto-uppercase variables |  |

### Special variables and script arguments

| Variable | Meaning | Example |
| --- | --- | --- |
| `$0` | Name of the script | echo "Usage: $0 file" |
| `$1 ... $9, ${10}` | Positional arguments | ./s.sh a b  ->  $1=a $2=b |
| `$#` | Number of arguments | [ $# -eq 0 ] && { echo "need an argument"; exit 1; } |
| `"$@"` | All arguments, each kept as a separate word | for f in "$@"; do ...; done |
| `"$*"` | All arguments joined into one string | Rarely what you want; prefer "$@" |
| `$?` | Exit status of the last command | grep -q x f; echo $? |
| `$$ / $!` | PID of this shell / of the last background job | tmp=/tmp/run.$$ |
| `$_` | Last argument of the previous command | mkdir dir && cd $_ |
| `shift / shift 2` | Drop the first argument(s); $2 becomes $1 | Used in while loops over options |
| `$RANDOM / $LINENO / $SECONDS` | Random number / current line / seconds since start |  |
| `$HOME $USER $PWD $PATH $HOSTNAME $IFS` | Common environment variables | IFS is the word separator, used by read and word splitting |

### Reading options and input

| Command | Description | Note / background |
| --- | --- | --- |
| `while getopts "vf:" opt; do case $opt in v) verbose=1;; f) file=$OPTARG;; *) exit 1;; esac; done; shift $((OPTIND-1))` | Parse short options such as -v -f name | A letter followed by : takes a value, available in $OPTARG. |
| `read -p "Name: " name` | Ask the user for input | -s hides typing (passwords), -t 10 times out, -n 1 reads one character. |
| `read -r line` | Read a line without treating backslashes as escapes | Always use -r unless you want escapes. |
| `while IFS= read -r line; do echo "$line"; done < file` | Process a file line by line | IFS= keeps leading spaces; -r keeps backslashes. |
| `IFS=: read -r user _ uid _ <<< "$entry"` | Split a line into variables | _ is a throwaway variable. |
| `mapfile -t lines < file` | Read a whole file into an array | Also called readarray. |
| `xargs` | Turn input lines into command arguments | find . -name "*.log" \| xargs rm |
| `find . -name "*.log" -print0 \| xargs -0 rm` | Handle file names with spaces safely | -print0 and -0 separate names with NUL bytes. |
| `xargs -n 1 / xargs -I{} cp {} /backup/ / xargs -P 4` | One argument per command / place the argument / run 4 in parallel |  |

### Tests and conditions

| Command | Description | Note / background |
| --- | --- | --- |
| `if [ -f "$file" ]; then ...; elif ...; else ...; fi` | If / elif / else | Spaces inside the brackets are required. |
| `[[ $name == a* ]] / [[ $s =~ ^[0-9]+$ ]]` | Bash test with glob or regex matching | [[ ]] does not split words, so quoting is less critical. Regex captures go into BASH_REMATCH. |
| `(( n > 5 ))` | Arithmetic test | No $ needed on variable names inside (( )). |
| `cmd && echo ok \|\| echo failed` | Run on success / on failure | && runs if the previous command succeeded, \|\| if it failed. |
| `case "$1" in start) ...;; stop\|halt) ...;; *) echo "unknown";; esac` | Choose by pattern | * is the default branch. |

| Test | True when | Note |
| --- | --- | --- |
| `-e / -f / -d / -L` | Path exists / is a regular file / a directory / a symlink |  |
| `-r / -w / -x` | Readable / writable / executable by you |  |
| `-s` | File exists and is not empty |  |
| `f1 -nt f2 / f1 -ot f2` | f1 is newer / older than f2 |  |
| `-z "$s" / -n "$s"` | String is empty / not empty |  |
| `"$a" = "$b" / "$a" != "$b"` | Strings equal / different | Use == inside [[ ]] |
| `-eq -ne -lt -le -gt -ge` | Integer comparisons | [ "$n" -gt 5 ] |
| `! / -a / -o` | Not / and / or inside [ ] | Prefer [ ] && [ ] or [[ a && b ]] |

### Loops

| Command | Description | Note / background |
| --- | --- | --- |
| `for f in *.log; do gzip "$f"; done` | Loop over files | If nothing matches, the loop runs once with the literal pattern; shopt -s nullglob prevents that. |
| `for u in alice bob carol; do id "$u"; done` | Loop over a list |  |
| `for i in {1..10}; do ...; done / for i in $(seq 1 2 9)` | Loop over a number range | Brace ranges cannot use variables; use seq or a C-style loop. |
| `for ((i=0; i<5; i++)); do ...; done` | C-style loop |  |
| `while [ "$n" -lt 5 ]; do n=$((n+1)); done` | While loop |  |
| `until ping -c1 host &>/dev/null; do sleep 5; done` | Loop until a command succeeds |  |
| `while true; do ...; sleep 60; done` | Infinite loop | Stop with Ctrl+C or break. |
| `break / continue` | Leave the loop / skip to the next iteration |  |
| `select opt in start stop quit; do ...; done` | Simple numbered menu |  |

### Functions

| Command | Description | Note / background |
| --- | --- | --- |
| `greet() { echo "Hello $1"; }` | Define a function | Arguments inside a function are $1, $2... of the function, not the script. |
| `greet Ann` | Call a function | Define it before calling it. |
| `return 1` | Return an exit status from a function | Only 0-255. To return data, echo it and capture with $( ). |
| `result=$(myfunc)` | Capture what a function prints |  |
| `declare -f / declare -F` | List functions with / without their bodies |  |

### Arithmetic

| Command | Description | Note / background |
| --- | --- | --- |
| `echo $((5 + 3 * 2))` | Integer arithmetic | + - * / % ** are supported. Division truncates. |
| `((count++)) / ((total += n))` | Increment and update in place |  |
| `let "x = 5 * 4"` | Older arithmetic syntax |  |
| `echo "scale=2; 10/3" \| bc` | Decimal arithmetic | Bash itself only does integers. |
| `echo $((16#ff)) / echo $((2#1010))` | Convert from hex / binary |  |

### Parameter expansion (string handling)

| Expansion | Result | Example (file=/var/log/app.log) |
| --- | --- | --- |
| `${#var}` | Length | ${#file} -> 16 |
| `${var:-default}` | Value, or default if unset or empty | ${1:-/tmp} |
| `${var:=default}` | Same, and also assign the default |  |
| `${var:?message}` | Exit with message if unset or empty | ${1:?usage: $0 file} |
| `${var:+alt}` | alt if var is set, otherwise empty |  |
| `${var:2:5}` | Substring: 5 characters from offset 2 |  |
| `${var#pattern} / ${var##pattern}` | Remove shortest / longest match from the start | ${file##*/} -> app.log (basename) |
| `${var%pattern} / ${var%%pattern}` | Remove shortest / longest match from the end | &#36;{file%/\*} -> /var/log (dirname); &#36;{file%.log} -> /var/log/app |
| `${var/old/new} / ${var//old/new}` | Replace first / all matches | ${file//\//_} -> _var_log_app.log |
| `${var^^} / ${var,,} / ${var^}` | Upper case / lower case / capitalise first letter |  |
| `${!prefix*}` | Names of variables starting with prefix |  |


### Arrays

| Command | Description | Note / background |
| --- | --- | --- |
| `arr=(one two three)` | Create an indexed array |  |
| `echo "${arr[0]}" / echo "${arr[@]}" / echo "${#arr[@]}"` | One element / all elements / number of elements | Indexes start at 0. |
| `arr+=(four)` | Append an element |  |
| `for x in "${arr[@]}"; do ...; done` | Loop over an array | Quote it so elements with spaces stay whole. |
| `echo "${!arr[@]}"` | List the indexes |  |
| `unset 'arr[1]'` | Remove an element |  |
| `declare -A ip; ip[web]=10.0.0.5; echo "${ip[web]}"` | Associative array (string keys) | Must be declared with -A first. |

### Signals, cleanup and robustness

| Command | Description | Note / background |
| --- | --- | --- |
| `trap 'rm -f "$tmp"' EXIT` | Run cleanup however the script ends | Also trap ... INT TERM for Ctrl+C and kill. |
| `tmp=$(mktemp) / tmpd=$(mktemp -d)` | Create a safe temporary file / directory | Never use a fixed name like /tmp/out. |
| `exec > >(tee -a /var/log/myscript.log) 2>&1` | Log everything the script prints |  |
| `logger -t myscript "backup done"` | Write a message to the system log | Read it with journalctl -t myscript. |
| `command -v rsync >/dev/null \|\| { echo "rsync missing"; exit 1; }` | Check a dependency exists |  |
| `[ "$(id -u)" -eq 0 ] \|\| { echo "run as root"; exit 1; }` | Require root |  |
| `flock -n /tmp/job.lock -c ./job.sh` | Prevent two copies running at once |  |
| `timeout 30 cmd` | Kill a command if it runs too long |  |
| `wait / wait $pid` | Wait for background jobs to finish |  |
| `printf "%-10s %5d\n" "$name" "$n"` | Formatted output | More predictable than echo with special characters. |
| `echo -e "a\tb" / echo -n "no newline"` | Interpret escapes / suppress the newline |  |

### A complete example

```bash
#!/bin/bash
# backup.sh - archive a directory with a date stamp
# usage: backup.sh <source-dir> [dest-dir]
set -euo pipefail

src="${1:?usage: $0 <source-dir> [dest-dir]}"
dest="${2:-/var/backups}"
stamp=$(date +%F_%H%M)
name="$(basename "$src")-$stamp.tar.gz"

[ -d "$src" ] || { echo "Not a directory: $src" >&2; exit 1; }
mkdir -p "$dest"

tar -czf "$dest/$name" -C "$(dirname "$src")" "$(basename "$src")"
echo "Created $dest/$name ($(du -h "$dest/$name" | cut -f1))"

# keep only the 7 newest backups of this directory
ls -1t "$dest/$(basename "$src")"-*.tar.gz | tail -n +8 | xargs -r rm -f
```

## Boot Process

A Linux system boots in six stages, each handing control to the next. When a boot fails, first work out which stage it reached: the error message tells you, and it narrows the problem to one place.

![Diagram of the six stages of the Linux boot process and how each one fails](boot-process.png)

### The stages explained

| Stage | What happens | Key files and tools |
| --- | --- | --- |
| 1. Firmware (BIOS or UEFI) | Power-on self test checks the hardware, then the firmware finds a boot device. BIOS reads the first 512 bytes of the disk (MBR); UEFI reads a .efi program from the EFI System Partition (FAT32, mounted at /boot/efi). | efibootmgr -v, firmware setup screen |
| 2. Bootloader (GRUB2) | GRUB shows the menu, reads its config, and loads the chosen kernel (vmlinuz) and initial RAM disk (initramfs) into memory, passing them the kernel command line. | Ubuntu: /boot/grub/grub.cfg; RHEL: /boot/grub2/grub.cfg (BIOS) or /boot/efi/EFI/redhat/grub.cfg (UEFI); settings in /etc/default/grub |
| 3. Kernel | The kernel decompresses itself, initialises CPU, memory and devices, mounts the initramfs as a temporary root, and starts its /init. | /boot/vmlinuz-*, dmesg, /proc/cmdline |
| 4. initramfs | A small root filesystem with the drivers needed to reach the real root (storage, LVM, RAID, LUKS). It finds and mounts the real root filesystem, then switches to it (switch_root). | Ubuntu: update-initramfs; RHEL: dracut, lsinitrd. rd.break stops here. |
| 5. systemd (PID 1) | The first process. It reads /etc/fstab and mounts filesystems, then starts units in parallel until the default target is reached. | systemctl get-default, systemd-analyze, journalctl -b |
| 6. Login | A getty on the console, sshd, or a graphical display manager asks for credentials, which PAM checks. | /etc/pam.d/, journalctl -u sshd |

### systemd targets (the old runlevels)

| Target | Old runlevel | Purpose |
| --- | --- | --- |
| `poweroff.target` | 0 | Shut down |
| `rescue.target` | 1 (single user) | Root shell, filesystems mounted, no network; asks for the root password |
| `multi-user.target` | 3 | Full system, text mode (servers) |
| `graphical.target` | 5 | multi-user plus a graphical desktop |
| `reboot.target` | 6 | Reboot |
| `emergency.target` | - | Minimal shell, root mounted read-only, nothing else started |

### Boot commands

| Command | Description | Note / background |
| --- | --- | --- |
| `systemctl get-default` | Find out what is the system's current default boot target |  |
| `systemctl set-default multi-user.target` | Change the default boot target | Persistent; takes effect at the next boot. |
| `systemctl isolate rescue.target` | Switch to another target now | Stops everything the new target does not need. |
| `systemctl rescue / systemctl emergency` | Enter rescue or emergency mode now |  |
| `shutdown -h now / shutdown -r now` | Power off / reboot now |  |
| `shutdown +120 / shutdown 22:00 "message"` | Schedule this system to power off two hours later from now / at a time | Logged-in users are warned. |
| `shutdown -c` | Cancel the scheduled shutdown you configured in the beginning |  |
| `systemctl reboot / poweroff / halt / suspend / hibernate` | Power actions through systemd |  |
| `systemd-analyze` | Show how long the last boot took | Split into firmware, loader, kernel, initrd and userspace. |
| `systemd-analyze blame / critical-chain` | Show which units slowed the boot / the slowest dependency chain |  |
| `systemd-analyze plot > boot.svg` | Draw the boot as a timeline image |  |
| `journalctl -b / journalctl -b -1 / journalctl --list-boots` | Logs from this boot / the previous boot / list recorded boots | Previous boots need a persistent journal: mkdir -p /var/log/journal. |
| `dmesg -T` | Kernel messages from the boot, with readable times |  |
| `cat /proc/cmdline` | Show the options the running kernel was booted with |  |
| `last reboot / who -b` | When the system last booted |  |

### GRUB2 bootloader

| Command | Description | Note / background |
| --- | --- | --- |
| `vi /etc/default/grub` | Edit GRUB settings: GRUB_TIMEOUT, GRUB_CMDLINE_LINUX, GRUB_DEFAULT | Nothing changes until you regenerate grub.cfg (next row). |
| **Ubuntu:** `update-grub`<br>**RHEL:** `grub2-mkconfig -o /boot/grub2/grub.cfg` | Regenerate the GRUB menu | Never edit grub.cfg by hand: it is overwritten. |
| **Ubuntu:** `grub-install /dev/vda`<br>**RHEL:** `grub2-install /dev/vda` | Install grub to /dev/vda (BIOS) | On UEFI, reinstall the shim and grub efi packages instead. |
| **Ubuntu:** `grub-set-default 1`<br>**RHEL:** `grub2-set-default 1 / grubby --set-default /boot/vmlinuz-<version>` | Choose the default menu entry | Entries count from 0. |
| `grubby --default-kernel / grubby --info=ALL` | Show the default kernel / every boot entry (RHEL) |  |
| `grubby --update-kernel=ALL --args="console=ttyS0" / --remove-args="quiet"` | Add or remove kernel parameters on every entry (RHEL) | Ubuntu: edit GRUB_CMDLINE_LINUX and run update-grub. |
| `grub2-setpassword` | Password-protect the GRUB menu (RHEL) | Stops anyone at the console editing boot options. |
| `efibootmgr -v` | List UEFI boot entries and the boot order | efibootmgr -o 0001,0002 changes the order. |
| `ls /sys/firmware/efi` | Check whether the system booted in UEFI mode | The directory exists only on UEFI boots. |

### Editing the kernel line at the GRUB menu

| Add to the linux line (press e, then Ctrl+X to boot) | Effect | Use |
| --- | --- | --- |
| `systemd.unit=rescue.target` | Boot to rescue mode | Fix a service or configuration that breaks the normal boot |
| `systemd.unit=emergency.target` | Boot to emergency mode | Broken /etc/fstab; remount / with mount -o remount,rw / |
| `rd.break` | Stop inside the initramfs before switching root | RHEL root password reset (real root is at /sysroot) |
| `init=/bin/bash` | Start a shell instead of systemd | Ubuntu root password reset |
| `single / 1 / 3` | Old runlevel shorthand | Still accepted |
| `nomodeset` | Do not load graphics drivers | Black screen during boot |
| `enforcing=0 / selinux=0` | SELinux permissive / disabled for this boot | Diagnose SELinux boot problems |

### Recovery procedures

| Command | Description | Note / background |
| --- | --- | --- |
| `e at GRUB, add rd.break, Ctrl+X; mount -o remount,rw /sysroot; chroot /sysroot; passwd root; touch /.autorelabel; exit; exit` | Reset a forgotten root password (RHEL) | /.autorelabel makes SELinux relabel the system on the next boot, otherwise the new /etc/shadow is mislabelled and login fails. |
| `e at GRUB, add init=/bin/bash, Ctrl+X; mount -o remount,rw /; passwd root; exec /sbin/init` | Reset a forgotten root password (Ubuntu) | Or choose "Advanced options > recovery mode > root" from the GRUB menu. |
| `mount -o remount,rw /; vi /etc/fstab; systemctl daemon-reload; mount -a` | Recover from a broken /etc/fstab in emergency mode | mount -a must finish without errors before you reboot. |
| **Ubuntu:** `update-initramfs -u -k all`<br>**RHEL:** `dracut -f --regenerate-all` | Rebuild the initramfs | After driver, RAID, LVM or LUKS changes needed at boot, or a "cannot find root device" error. |
| `lsinitrd / lsinitramfs /boot/initrd.img-$(uname -r)` | List what is inside the initramfs (RHEL / Ubuntu) |  |
| `chroot /mnt/sysimage` | From rescue media, work inside the installed system | Mount /dev, /proc and /sys into it first (mount --bind) to run grub or dracut. |

## Kernel

The kernel manages hardware, memory, processes and filesystems. You interact with it through modules (loadable drivers), tunable parameters under /proc/sys, the /proc and /sys virtual filesystems, and the boot command line.

### Version and information

| Command | Description | Note / background |
| --- | --- | --- |
| `uname -r / uname -a` | Running kernel version / all details |  |
| `cat /proc/version` | Kernel version and the compiler that built it |  |
| `ls /boot` | Installed kernels (vmlinuz-*), initramfs images and System.map |  |
| **Ubuntu:** `dpkg -l \| grep linux-image`<br>**RHEL:** `rpm -q kernel` | List installed kernel packages |  |
| **Ubuntu:** `apt install linux-image-generic`<br>**RHEL:** `dnf install kernel / dnf upgrade kernel` | Install or update the kernel | The new kernel runs only after a reboot. Package managers keep older kernels as a fallback. |
| `grep installonly_limit /etc/dnf/dnf.conf` | How many kernels RHEL keeps | Default 3. |
| **Ubuntu:** `apt autoremove --purge`<br>**RHEL:** `dnf remove --oldinstallonly` | Remove old kernels | Never remove the running one. |

### Kernel modules (drivers)

| Command | Description | Note / background |
| --- | --- | --- |
| `lsmod` | List loaded modules | Reads /proc/modules. |
| `modinfo e1000` | Show a module's description, file, parameters and dependencies |  |
| `modprobe e1000 / modprobe -r e1000` | Load / unload a module and its dependencies | Preferred over insmod/rmmod, which ignore dependencies. |
| `modprobe e1000 debug=1` | Load a module with a parameter | Current values: /sys/module/<name>/parameters/. |
| `insmod /path/mod.ko / rmmod mod` | Low-level load / unload |  |
| `echo "e1000" > /etc/modules-load.d/e1000.conf` | Load a module at every boot |  |
| `echo "options e1000 debug=1" > /etc/modprobe.d/e1000.conf` | Set module options persistently |  |
| `echo "blacklist nouveau" > /etc/modprobe.d/blacklist.conf` | Stop a module from loading automatically | If it loads at boot, also rebuild the initramfs. |
| `depmod -a` | Rebuild the module dependency list | Run after installing a module by hand. |
| `ls /lib/modules/$(uname -r)/` | Where the running kernel's modules live |  |

### Kernel parameters (sysctl)

| Command | Description | Note / background |
| --- | --- | --- |
| `sysctl -a` | List every tunable parameter and its value | Each maps to a file: net.ipv4.ip_forward = /proc/sys/net/ipv4/ip_forward. |
| `sysctl net.ipv4.ip_forward` | Read one parameter | Or cat /proc/sys/net/ipv4/ip_forward. |
| `sysctl -w kernel.modules_disabled=1` | Turn on kernel.modules_disabled kernel runtime parameter | sysctl -w is non-persistent: lost at reboot. This setting cannot be reversed until reboot. |
| `echo 1 > /proc/sys/net/ipv4/ip_forward` | Change a parameter by writing to /proc | Also non-persistent. |
| `echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-local.conf` | Set a parameter persistently | Files in /etc/sysctl.d/ are applied at boot, in name order. |
| `sysctl --system` | Apply all sysctl configuration files now | sysctl -p /etc/sysctl.d/99-local.conf applies one file. |

| Common parameter | Effect | Typical value |
| --- | --- | --- |
| `net.ipv4.ip_forward` | Route packets between interfaces | 1 on routers, NAT gateways, container hosts |
| `net.ipv6.conf.all.forwarding` | IPv6 forwarding | 1 |
| `net.ipv6.conf.all.disable_ipv6` | Turn IPv6 off | 1 |
| `net.ipv4.icmp_echo_ignore_all` | Ignore ping | 1 |
| `net.ipv4.tcp_syncookies` | SYN-flood protection | 1 |
| `net.core.somaxconn` | Maximum queued connections per socket | 4096 |
| `vm.swappiness` | How readily the kernel swaps (0-100) | 10 on servers with plenty of RAM |
| `vm.dirty_ratio` | % of memory that may hold unwritten data | Lower for steadier disk writes |
| `vm.overcommit_memory` | Memory overcommit policy | 0 heuristic, 1 always, 2 strict |
| `kernel.hostname` | The hostname | Use hostnamectl instead |
| `kernel.pid_max / kernel.threads-max` | Maximum PID / threads system-wide |  |
| `kernel.panic` | Reboot this many seconds after a kernel panic | 10 |
| `kernel.sysrq` | Enable the magic SysRq key | 1 for emergency keyboard commands |
| `fs.file-max` | Maximum open files system-wide |  |
| `fs.inotify.max_user_watches` | Files one user can watch for changes | Raise for IDEs and sync tools |

### /proc and /sys

| Command | Description | Note / background |
| --- | --- | --- |
| `cat /proc/cpuinfo / cat /proc/meminfo` | CPU details / memory details |  |
| `cat /proc/loadavg / cat /proc/uptime` | Load averages / seconds since boot |  |
| `cat /proc/mounts / cat /proc/partitions / cat /proc/swaps` | Mounted filesystems / partitions / swap areas |  |
| `cat /proc/interrupts / cat /proc/diskstats` | Interrupt counts / disk I/O counters |  |
| `ls /proc/<PID>/ (cmdline, status, fd/, environ, limits)` | Per-process information | cat /proc/self/status shows your own shell. |
| `cat /proc/filesystems` | Filesystem types the kernel supports |  |
| `ls /sys/class/net/ / ls /sys/block/` | Network interfaces / block devices as the kernel sees them |  |
| `cat /sys/block/sda/queue/scheduler` | Show the disk I/O scheduler |  |

### Kernel messages and crashes

| Command | Description | Note / background |
| --- | --- | --- |
| `dmesg / dmesg -T / dmesg -w` | Show the kernel ring buffer / with times / follow it | Hardware errors, driver messages, OOM kills. |
| `dmesg --level=err,warn` | Only errors and warnings |  |
| `journalctl -k` | Kernel messages from the journal | Persists across reboots when the journal is persistent. |
| `echo 1 > /proc/sys/kernel/sysrq; echo s > /proc/sysrq-trigger` | Emergency sync (s), remount read-only (u), reboot (b) | Last resort on a hung system. |
| **Ubuntu:** `apt install kdump-tools`<br>**RHEL:** `dnf install kexec-tools; systemctl enable --now kdump` | Capture a dump when the kernel crashes | Needs crashkernel= on the kernel line; dumps go to /var/crash. |
| `grep -i "out of memory" /var/log/syslog / journalctl -k \| grep -i oom` | Find processes killed by the OOM killer | RHEL: /var/log/messages. |

## Operations Deployment

### Services with systemd

| Command | Description | Note / background |
| --- | --- | --- |
| `systemctl status nginx` | Show a service's state and last log lines | First stop when anything fails. |
| `systemctl start \| stop \| restart nginx` | Control a service now |  |
| `systemctl reload nginx / systemctl reload-or-restart nginx` | Re-read configuration without dropping connections | Only if the service supports reload. |
| `systemctl enable nginx / systemctl enable --now nginx` | Start at boot / start now and at boot | enable creates a symlink under /etc/systemd/system/<target>.wants/. |
| `systemctl disable --now nginx` | Stop now and do not start at boot |  |
| `systemctl mask nginx / systemctl unmask nginx` | Prevent a unit from being started at all / allow it again | Masking links the unit to /dev/null. |
| `systemctl is-active / is-enabled / is-failed nginx` | One-word answers, useful in scripts |  |
| `systemctl list-units --type=service / --state=running` | List loaded services |  |
| `systemctl list-unit-files --type=service` | List installed services and whether they are enabled |  |
| `systemctl --failed / systemctl reset-failed` | List failed units / clear their failed state |  |
| `systemctl cat nginx / systemctl show nginx -p MainPID` | Show a unit's files / one property |  |
| `systemctl list-dependencies nginx` | Show what a unit needs | --reverse shows what needs it. |
| `systemctl edit nginx` | Create a drop-in override | Writes /etc/systemd/system/nginx.service.d/override.conf; survives package updates. |
| `systemctl edit --full nginx` | Edit a full copy of the unit file |  |
| `systemctl daemon-reload` | Reload systemd manager configuration | Required after creating or editing unit files and after editing /etc/fstab. |
| `systemctl kill -s HUP nginx` | Send a signal to all of a service's processes |  |
| `systemctl --user enable --now myapp` | Manage a user's own services | loginctl enable-linger user keeps them running after logout. |
| `systemd-run --on-active=30m /usr/local/bin/job.sh` | Run a one-off command later as a transient unit |  |
| `/etc/systemd/system/ vs /usr/lib/systemd/system/ (RHEL) or /lib/systemd/system/ (Ubuntu)` | Where unit files live | Your files go in /etc/systemd/system/, which overrides the packaged copies. |

### A minimal service unit

```bash
# /etc/systemd/system/myapp.service
[Unit]
Description=My application
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/myapp
User=myapp
Restart=on-failure

[Install]
WantedBy=multi-user.target

# then: systemctl daemon-reload && systemctl enable --now myapp
```

### Logs

| Command | Description | Note / background |
| --- | --- | --- |
| `journalctl` | Show the whole journal | G jumps to the end in the pager. |
| `journalctl -u nginx -f` | Follow one unit's log |  |
| `journalctl -b / -b -1` | This boot / the previous boot |  |
| `journalctl -p err / -p warning` | Filter by priority | emerg, alert, crit, err, warning, notice, info, debug. |
| `journalctl --since "2026-12-01 10:00" --until "1 hour ago"` | Filter by time |  |
| `journalctl -t sshd / _PID=1234 / _UID=1000` | Filter by tag, PID or user |  |
| `journalctl -xe` | Recent entries with explanations |  |
| `journalctl -o json-pretty / -o verbose` | Show every field of each entry |  |
| `journalctl --disk-usage / --vacuum-size=500M / --vacuum-time=2weeks` | Check and shrink the journal |  |
| `mkdir -p /var/log/journal; systemctl restart systemd-journald` | Make the journal persistent across reboots | Or set Storage=persistent in /etc/systemd/journald.conf. |
| **Ubuntu:** `/var/log/syslog, /var/log/auth.log`<br>**RHEL:** `/var/log/messages, /var/log/secure` | General and authentication log files | Written by rsyslog alongside the journal. |
| `/var/log/dmesg, /var/log/boot.log, /var/log/cron (RHEL), /var/log/audit/audit.log` | Other common log files |  |
| `logger -p user.warning "message"` | Write a test message to the log |  |
| `logrotate -d /etc/logrotate.conf / logrotate -f ...` | Test / force log rotation | Per-application rules live in /etc/logrotate.d/. |
| `grep -r --text 'reboot' /var/log/` | Under `/var/log` directory, search for all files containing the `reboot` string |  |

### Processes and signals

| Command | Description | Note / background |
| --- | --- | --- |
| `ps aux / ps -ef` | List all processes (BSD / System V style) |  |
| `ps lax` | See all processes running on the system, along with their nice values | NI column. |
| `ps u 1` | Identify the CPU and Memory usage by only the process having PID 1 |  |
| `ps -eo pid,ppid,user,%cpu,%mem,cmd --sort=-%cpu \| head` | Custom columns sorted by CPU |  |
| `ps -ejH / pstree -p` | Show the process tree |  |
| `top / htop / atop` | Live process view | In top: P sort by CPU, M by memory, k kill, r renice, 1 per-CPU. |
| `pgrep -a rpcbind / pidof sshd` | Identify the PID of the process named rpcbind | -a shows the full command line; -u user filters by owner. |
| `kill <PID>` | Send SIGTERM (15): ask the process to exit | Lets it clean up. |
| `kill -9 <PID>` | Send SIGKILL: end it immediately | Last resort; it cannot be caught. |
| `kill -SIGHUP <pid>` | Send the SIGHUP signal to PID | Many daemons re-read their configuration on HUP. |
| `kill -l` | List signal names and numbers | 1 HUP, 2 INT, 9 KILL, 15 TERM, 18 CONT, 19 STOP. |
| `pkill -u bob / pkill -f "python app" / killall nginx` | Signal processes by user, command line or name | Check with pgrep first. |
| `nice -n 10 cmd` | Start a command with lower priority | -20 highest to 19 lowest; default 0. |
| `renice 9 <PID> / renice -n 5 -u bob` | Change the priority of a running process or a user's processes | Only root can raise priority. |
| `ionice -c3 -p <PID>` | Give a process idle disk priority |  |
| `chrt -f 50 cmd` | Run with a real-time scheduling policy |  |
| `taskset -c 0,1 cmd` | Pin a process to particular CPUs |  |
| `lsof -p 1 / lsof -u bob / lsof -i :80` | List all files that are opened by process with PID 1 / by a user / using a port |  |
| `fuser -v /mnt / fuser -k 80/tcp` | Show / kill processes using a file, mount or port |  |
| `prlimit --pid <PID>` | Show a running process's resource limits |  |
| `cat /proc/<PID>/status` | Detailed state of one process | State: R running, S sleeping, D waiting on I/O, Z zombie, T stopped. |

### Job control

| Command | Description | Note / background |
| --- | --- | --- |
| `[command] &` | Running command in the background |  |
| `jobs / fg %1 / bg %1` | List jobs / bring to foreground / continue in background |  |
| `Ctrl+Z / Ctrl+C / Ctrl+D` | Suspend / interrupt / end of input (log out) |  |
| `nohup cmd &` | Keep running after logout | Output goes to nohup.out. |
| `disown %1` | Detach a job from the shell |  |
| `sleep 10` | Sleep for 10 seconds | Accepts 5m, 1h. |
| `watch -n 2 df -h` | Rerun a command every 2 seconds | -d highlights changes. |
| `time cmd` | Measure how long a command takes |  |

### Scheduling

| Command | Description | Note / background |
| --- | --- | --- |
| `crontab -e / crontab -l / crontab -r` | Edit / list / remove your crontab | crontab -r deletes it without asking. |
| `crontab -u james -e` | Edit another user's crontab as root | Ubuntu stores it in /var/spool/cron/crontabs/, RHEL in /var/spool/cron/. |
| `30 2 * * 1-5 /path/script.sh > /tmp/out.log 2>&1` | Crontab line format: minute hour day-of-month month day-of-week command | Example runs at 02:30 Monday to Friday. */5 = every 5, 1,4 = 1 and 4, 1-5 = range. |
| `@reboot / @daily / @hourly` | Shortcut schedules |  |
| `/etc/crontab, /etc/cron.d/` | System crontabs: these have a user field before the command |  |
| `/etc/cron.hourly\|daily\|weekly\|monthly/` | Drop an executable script here to run it on that schedule |  |
| `/etc/cron.allow, /etc/cron.deny` | Control who may use crontab |  |
| **Ubuntu:** `systemctl status cron`<br>**RHEL:** `systemctl status crond` | Check the cron daemon | Package cron (Ubuntu) / cronie (RHEL). |
| `anacron -n -f` | Force anacron to rerun all jobs, regardless of when they were last executed | anacron catches up jobs missed while the machine was off; config /etc/anacrontab. |
| `at 17:00 tomorrow / at now + 1 hour` | Schedule a one-time job | Type the commands, then Ctrl+D. Needs atd running. |
| `atq / atrm <jobid> / at -c <jobid>` | List / remove / show a one-time job |  |
| `batch` | Run a job when the system load is low |  |
| `systemctl list-timers --all` | List systemd timers |  |
| `OnCalendar=*-*-* 02:30:00 / Persistent=true (in a .timer unit)` | systemd timer schedule | Persistent=true runs a missed job at the next boot. Check syntax with systemd-analyze calendar. |

### Software packages: Debian/Ubuntu and Red Hat

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt update`<br>**RHEL:** `dnf makecache / dnf check-update` | Refresh the package index |  |
| **Ubuntu:** `apt search "apache http server"`<br>**RHEL:** `dnf search "apache http server"` | Search for package |  |
| **Ubuntu:** `apt show nginx`<br>**RHEL:** `dnf info nginx` | Show package details |  |
| **Ubuntu:** `apt install apache2`<br>**RHEL:** `dnf install httpd` | Install the Apache web server | Package and service names differ: apache2 vs httpd. |
| **Ubuntu:** `apt install ./pkg.deb`<br>**RHEL:** `dnf install ./pkg.rpm` | Install a local package file with its dependencies |  |
| **Ubuntu:** `dpkg -i pkg.deb`<br>**RHEL:** `rpm -ivh pkg.rpm` | Install a package file without resolving dependencies | rpm -Uvh upgrades. |
| **Ubuntu:** `apt reinstall nginx`<br>**RHEL:** `dnf reinstall nginx` | Reinstall a package | Restores deleted package files. |
| **Ubuntu:** `apt remove nginx / apt purge nginx`<br>**RHEL:** `dnf remove nginx` | Remove a package / also delete its configuration |  |
| **Ubuntu:** `apt-get remove --auto-remove -y ziptool`<br>**RHEL:** `dnf remove -y ziptool` | Uninstall the package ziptool and its dependency package(s) from the system. |  |
| **Ubuntu:** `apt autoremove`<br>**RHEL:** `dnf autoremove` | Remove dependencies nothing needs any more |  |
| **Ubuntu:** `apt upgrade / apt full-upgrade`<br>**RHEL:** `dnf upgrade` | Upgrade all packages | full-upgrade may remove packages to resolve conflicts. |
| **Ubuntu:** `apt list --upgradable`<br>**RHEL:** `dnf check-update` | List available updates |  |
| **Ubuntu:** `unattended-upgrades`<br>**RHEL:** `dnf-automatic` | Automatic security updates |  |
| **Ubuntu:** `apt list --installed / dpkg -l`<br>**RHEL:** `dnf list installed / rpm -qa` | List installed packages |  |
| **Ubuntu:** `dpkg -s nginx`<br>**RHEL:** `rpm -q nginx` | Check whether a package is installed |  |
| **Ubuntu:** `dpkg --search /bin/ls`<br>**RHEL:** `rpm -qf /bin/ls` | Find out the name of the package that "/bin/ls" belongs to. |  |
| **Ubuntu:** `dpkg --listfiles coreutils`<br>**RHEL:** `rpm -ql coreutils` | List the files that belong to a package | rpm -qc lists only configuration files, rpm -qd documentation. |
| **Ubuntu:** `apt-file search bin/dig`<br>**RHEL:** `dnf provides */bin/dig` | Find which package provides a file not yet installed | apt-file needs installing and apt-file update first. |
| **Ubuntu:** `apt-cache depends nginx / apt-cache rdepends nginx`<br>**RHEL:** `dnf deplist nginx / dnf repoquery --whatrequires nginx` | Show dependencies / what depends on a package |  |
| **Ubuntu:** `debsums nginx`<br>**RHEL:** `rpm -V nginx` | Verify installed files against the package | Reports changed, missing or modified files. |
| **Ubuntu:** `apt download nginx`<br>**RHEL:** `dnf download nginx` | Download a package without installing it |  |
| **Ubuntu:** `apt clean`<br>**RHEL:** `dnf clean all` | Clear the package cache |  |
| **Ubuntu:** `apt-mark hold nginx / apt-mark unhold nginx`<br>**RHEL:** `dnf versionlock add nginx / dnf versionlock delete nginx` | Stop a package being upgraded | versionlock needs python3-dnf-plugin-versionlock. |
| **Ubuntu:** `/var/log/apt/history.log`<br>**RHEL:** `dnf history / dnf history undo <id>` | Review package changes / roll one back | apt has no undo. |
| **Ubuntu:** `apt install build-essential`<br>**RHEL:** `dnf group install "Development Tools"` | Install compilers and build tools | dnf group list shows all package groups. |
| `dnf module list / dnf module enable nodejs:20` | List / choose application streams (RHEL 8-9) | Lets several versions of one software coexist in the repositories. |
| `rpm --import key.asc / rpm -K pkg.rpm` | Import a signing key / check a package signature (RHEL) |  |

### Repositories

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `/etc/apt/sources.list.d/*.list or *.sources`<br>**RHEL:** `/etc/yum.repos.d/*.repo` | Where repository definitions live |  |
| **Ubuntu:** `add-apt-repository ppa:user/name`<br>**RHEL:** `dnf config-manager --add-repo URL` | Add a repository |  |
| **Ubuntu:** `curl -fsSL URL/key.gpg \| gpg --dearmor -o /etc/apt/keyrings/x.gpg`<br>**RHEL:** `rpm --import URL/key.gpg` | Trust a repository's signing key | On Ubuntu, reference the key with signed-by= in the source entry. |
| **Ubuntu:** `apt policy nginx`<br>**RHEL:** `dnf repolist / dnf repolist all` | Show repositories and which one supplies a package |  |
| `dnf config-manager --set-enabled crb / --set-disabled name` | Enable or disable a repository (RHEL) | dnf --enablerepo=name install pkg enables one for a single command. |
| `[myrepo] name=My repo baseurl=http://server/repo enabled=1 gpgcheck=1 gpgkey=...` | Contents of a minimal .repo file (RHEL) |  |
| `subscription-manager register / repos --list` | Register a RHEL system and list its repositories | Rocky and Alma need no registration. |
| `flatpak install flathub org.gimp.GIMP / flatpak list / flatpak update` | Install sandboxed desktop applications | Works on both families. |
| `snap install code --classic / snap list` | Install a snap package (mainly Ubuntu) |  |

### Software from source and scripts

| Command | Description | Note / background |
| --- | --- | --- |
| `./script.sh` | How do we run script.sh that is located in our current directory? |  |
| `chmod u+x ./script.sh` | Make script executable |  |
| `./configure && make && sudo make install` | Build and install software from source | Installs under /usr/local by default; ./configure --prefix=/opt/app changes that. |
| `make -j"$(nproc)"` | Compile using all CPU cores |  |
| `make uninstall` | Remove software installed with make install, if the project supports it |  |
| `ldd /usr/local/bin/app` | List the shared libraries a program needs | "not found" means a missing library. |
| `ldconfig` | Refresh the shared library cache | Add custom paths in /etc/ld.so.conf.d/. |
| `update-alternatives --config editor / alternatives --config java` | Choose between installed versions of a command (Ubuntu / RHEL) |  |

## Security: SELinux, AppArmor and Access Control

### SELinux (default on RHEL)

| Command | Description | Note / background |
| --- | --- | --- |
| `getenforce / sestatus` | Show the SELinux mode | Enforcing blocks and logs; Permissive only logs; Disabled is off. |
| `setenforce 0 / setenforce 1` | Temporarily switch to Permissive / Enforcing | Lost at reboot; use only to diagnose. |
| `vi /etc/selinux/config (SELINUX=enforcing)` | Set the mode persistently | Going from disabled to enforcing needs a reboot and relabel. |
| `ls -Z /bin/sudo` | Check out the SELinux label for the file stored at /bin/sudo | user:role:type:level; the type is what policy checks. |
| `ps -eZ / id -Z / ss -Z` | Labels of processes / your shell / sockets |  |
| `chcon -t httpd_sys_content_t /var/index.html` | Change the SELinux context of /var/index.html file to httpd_sys_content_t | Temporary: restorecon or a relabel reverts it. |
| `chcon --reference=/var/www/html file` | Copy the label of another file |  |
| `semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"` | Set the default label for a path persistently | Follow it with restorecon -Rv /web. |
| `semanage fcontext -l \| grep /var/www` | List the default label rules |  |
| `semanage fcontext -d "/web(/.*)?"` | Delete a custom label rule |  |
| `restorecon -R /var/log/` | Restore the correct (default) labels for every file and subdirectory in the /var/log directory | -v shows changes. Files moved with mv keep their old label. |
| `touch /.autorelabel; reboot` | Relabel the whole filesystem at the next boot |  |
| `semanage port -l \| grep http` | List ports a service type may use |  |
| `semanage port -a -t http_port_t -p tcp 8081` | Allow a service to use a non-standard port | -m modifies a port already assigned to another type. |
| `getsebool -a \| grep httpd` | List SELinux booleans | Booleans switch optional policy behaviour on or off. |
| `setsebool -P httpd_can_network_connect on` | Set a boolean persistently | Without -P it is lost at reboot. |
| `semanage boolean -l \| grep httpd` | List booleans with descriptions |  |
| `ausearch -m AVC -ts recent` | Find recent SELinux denials | Denials are logged in /var/log/audit/audit.log. |
| `sealert -a /var/log/audit/audit.log` | Explain denials and suggest fixes | Package setroubleshoot-server. |
| `audit2why < /var/log/audit/audit.log` | Explain why access was denied |  |
| `audit2allow -a -M mypolicy; semodule -i mypolicy.pp` | Build and load a custom policy module | Last resort, after checking labels, ports and booleans. |
| `semodule -l` | List loaded policy modules |  |
| `semanage permissive -a httpd_t` | Make one domain permissive, keep the rest enforcing |  |
| `semanage user -l / semanage login -l` | Identify the SELinux Roles for staff_u SELinux user / map Linux users to SELinux users |  |
| `semanage login -a -s staff_u bob` | Confine a Linux user as an SELinux user |  |

### AppArmor (default on Ubuntu)

| Command | Description | Note / background |
| --- | --- | --- |
| `aa-status` | Show loaded profiles and their modes | AppArmor confines programs by path. Package apparmor-utils. |
| `aa-enforce /etc/apparmor.d/usr.sbin.nginx` | Put a profile into enforce mode |  |
| `aa-complain /etc/apparmor.d/usr.sbin.nginx` | Put a profile into complain mode (log only) | Like SELinux permissive, for one program. |
| `aa-disable /etc/apparmor.d/usr.sbin.nginx` | Disable a profile |  |
| `apparmor_parser -r /etc/apparmor.d/profile` | Reload a profile after editing it |  |
| `aa-genprof /usr/bin/app / aa-logprof` | Build a profile interactively / update it from logged events |  |
| `journalctl -k \| grep apparmor` | Find AppArmor denials |  |

### sudo and privilege

| Command | Description | Note / background |
| --- | --- | --- |
| `sudo command / sudo -i / sudo -u bob command` | Run as root / open a root login shell / run as another user |  |
| `su - / su - bob` | Switch to root / another user with their login environment | Needs that user's password; sudo uses your own. |
| `visudo` | Safely edit /etc/sudoers | Checks syntax before saving; a broken sudoers can lock you out of root. |
| `visudo -f /etc/sudoers.d/devs` | Edit a drop-in rules file | Drop-in file names must not contain a dot. |
| `%devs ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx` | Sudoers rule: group devs may run one command without a password | Format: who where=(as whom) what. |
| **Ubuntu:** `usermod -aG sudo trinity`<br>**RHEL:** `usermod -aG wheel trinity` | Allow the user called trinity to execute any sudo command | gpasswd -a trinity <group> does the same. |
| `sudo -l / sudo -l -U trinity` | List what you / another user may run |  |
| `visudo -c` | Check sudoers syntax |  |

### Auditing, integrity and hardening

| Command | Description | Note / background |
| --- | --- | --- |
| `auditctl -w /etc/passwd -p wa -k passwd-changes` | Watch a file for writes and attribute changes | Persist in /etc/audit/rules.d/*.rules. |
| `auditctl -l` | List active audit rules |  |
| `ausearch -k passwd-changes / aureport --summary` | Search audit events / summary report |  |
| `aide --init / aide --check` | Build / check a file integrity database | Detects changed system files. |
| `faillock --user bob / faillock --user bob --reset` | Show / clear failed login lockouts | pam_faillock (pam_tally2 was removed in RHEL 9). |
| **Ubuntu:** `pam-auth-update`<br>**RHEL:** `authselect select sssd with-faillock` | Change PAM authentication profiles safely | PAM files live in /etc/pam.d/. |
| `fail2ban-client status sshd` | Show banned IPs for SSH | fail2ban blocks addresses after repeated failures. |
| `gpg --gen-key / gpg -c file / gpg -d file.gpg` | Create a key / encrypt with a passphrase / decrypt |  |
| `find / -perm -4000 -type f 2>/dev/null` | Audit setuid programs |  |
| `ss -tulpn` | Check which services listen on the network | Disable anything unneeded. |

## Containers and Virtual Machines

### Container engines

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install docker.io / apt install podman`<br>**RHEL:** `dnf install podman / dnf install container-tools` | Install a container engine | RHEL ships Podman, which needs no daemon and runs rootless; its commands mirror docker's. |
| `systemctl enable --now docker` | Start Docker and make it start at boot | Podman has no daemon to start. |
| `usermod -aG docker bob` | Let a user run docker without sudo | Membership of the docker group is equivalent to root. |
| `docker version / docker info` | Engine version / configuration and storage | Replace docker with podman for every command below. |

### Images

| Command | Description | Note / background |
| --- | --- | --- |
| `docker search nginx` | Search a registry for images |  |
| `docker pull nginx:1.27` | Download an image | Without a tag, :latest is used. Podman may ask which registry to use; give the full name docker.io/library/nginx. |
| `docker images / docker image ls` | List local images |  |
| `docker build -t myapp:latest .` | Build an image from the Dockerfile in the current directory | The final . is the build context. -f names another file. |
| `docker tag myapp:latest registry.example.com/myapp:1.0` | Add another name to an image |  |
| `docker login registry.example.com / docker push registry.example.com/myapp:1.0` | Log in to / upload to a registry |  |
| `docker image inspect nginx / docker history nginx` | Show an image's configuration / its layers |  |
| `docker rmi nginx / docker image prune -a` | Remove an image / remove all unused images |  |
| `docker save -o img.tar nginx / docker load -i img.tar` | Export / import an image as a file |  |
| `skopeo inspect docker://nginx` | Inspect a remote image without pulling it | Part of RHEL container-tools. |

### Dockerfile instructions

| Instruction | Purpose | Example |
| --- | --- | --- |
| `FROM` | Base image | FROM nginx:1.27 |
| `RUN` | Run a command while building | RUN apt-get update && apt-get install -y curl |
| `COPY / ADD` | Copy files into the image (ADD also unpacks archives and fetches URLs) | COPY index.html /usr/share/nginx/html/ |
| `WORKDIR` | Set the working directory | WORKDIR /app |
| `ENV / ARG` | Runtime environment variable / build-time variable | ENV PORT=8080 |
| `EXPOSE` | Document the port the container listens on | EXPOSE 80 (does not publish it) |
| `USER` | Run as a non-root user | USER 1001 |
| `VOLUME` | Declare a data directory | VOLUME /var/lib/data |
| `CMD / ENTRYPOINT` | Default command / fixed executable | CMD ["nginx", "-g", "daemon off;"] |
| `HEALTHCHECK` | Command that reports whether the container is healthy | HEALTHCHECK CMD curl -f http://localhost/ \|\| exit 1 |

### Running and managing containers

| Command | Description | Note / background |
| --- | --- | --- |
| `docker run -it ubuntu bash` | Run interactively with a terminal | --rm deletes the container when it exits. |
| `docker run -d --name web -p 8080:80 nginx` | Run detached with a published port | -p is host:container; -P publishes all exposed ports to random host ports. |
| `docker run -d --memory 256m --cpus 0.5 myapp` | Run with resource limits | Enforced by cgroups. |
| `docker run -d --restart always myapp` | Restart automatically after a crash or reboot | Policies: no, on-failure, unless-stopped, always. The docker service must be enabled. |
| `docker run -e DB_HOST=db --env-file app.env myapp` | Pass environment variables |  |
| `docker run -v /data:/usr/share/nginx/html:ro nginx` | Bind-mount a host directory | On RHEL with SELinux append :Z (private) or :z (shared) so the label is fixed. |
| `docker run -v webdata:/data nginx` | Mount a named volume | docker volume ls / create / rm / prune manage volumes. |
| `docker run --network mynet --name db postgres` | Attach to a user-defined network | Containers on the same network resolve each other by name. |
| `docker ps / docker ps -a` | List running / all containers |  |
| `docker logs -f web / docker logs --tail 50 web` | Follow / show recent output |  |
| `docker exec -it web bash` | Open a shell in a running container | Use sh if the image has no bash. |
| `docker stop web / docker start web / docker restart web` | Stop, start, restart |  |
| `docker rm web / docker rm -f web / docker container prune` | Remove a stopped / running container / all stopped |  |
| `docker inspect web / docker inspect -f '{{.State.Status}}' web` | Full configuration as JSON / one field |  |
| `docker stats / docker top web` | Live resource usage / processes inside a container |  |
| `docker cp web:/etc/nginx/nginx.conf . / docker cp file web:/tmp/` | Copy files out of / into a container |  |
| `docker update --restart always web` | Change settings of an existing container |  |
| `docker network ls / docker network create mynet` | List / create networks |  |
| `docker system df / docker system prune` | Disk use / remove all unused data |  |
| `docker compose up -d / docker compose down / docker compose ps` | Run a multi-container application from compose.yaml | podman-compose or podman compose on RHEL. |

### Podman specifics (RHEL)

| Command | Description | Note / background |
| --- | --- | --- |
| `podman run -d --name web -p 8080:80 nginx` | Same syntax as docker run | Rootless containers cannot bind ports below 1024 by default. |
| `podman pod create --name app -p 8080:80; podman run -d --pod app nginx` | Group containers in a pod sharing one network |  |
| `podman generate systemd --new --name web > ~/.config/systemd/user/web.service` | Create a systemd unit for a container | Deprecated in newer Podman; use Quadlet instead. |
| `~/.config/containers/systemd/web.container ([Container] Image=nginx PublishPort=8080:80)` | Quadlet: declare a container as a systemd service | systemctl --user daemon-reload; systemctl --user start web. Root uses /etc/containers/systemd/. |
| `systemctl enable podman-restart.service` | Restart containers that have --restart always at boot |  |
| `loginctl enable-linger bob` | Keep a user's rootless containers running after logout |  |
| `podman unshare ls -ln ~/data` | See files as the rootless container's user namespace sees them |  |
| `/etc/containers/registries.conf` | Configure which registries short image names search |  |

### KVM and libvirt virtual machines

| Command | Description | Note / background |
| --- | --- | --- |
| `grep -cE "vmx\|svm" /proc/cpuinfo / kvm-ok` | Check that the CPU supports hardware virtualisation | Must be above 0. kvm-ok is in Ubuntu's cpu-checker. |
| **Ubuntu:** `apt install qemu-kvm libvirt-daemon-system virtinst virt-manager`<br>**RHEL:** `dnf install qemu-kvm libvirt virt-install virt-manager` | Install KVM and libvirt |  |
| **Ubuntu:** `systemctl enable --now libvirtd`<br>**RHEL:** `systemctl enable --now virtqemud.socket (RHEL 9+) or libvirtd` | Start the libvirt service |  |
| `usermod -aG libvirt bob` | Let a user manage system VMs |  |
| `virt-install --name vm1 --memory 2048 --vcpus 2 --disk size=20 --cdrom /iso/ubuntu.iso --os-variant ubuntu24.04` | Create a VM and install from an ISO | osinfo-query os lists valid --os-variant names. |
| `virt-install --name vm1 --memory 1024 --vcpus 1 --disk path=/vms/vm1.img --import --os-variant ubuntu22.04 --noautoconsole` | Create a VM from an existing disk image | --import skips the installer; --noautoconsole returns immediately. |
| `virsh list --all` | List all VMs | Use sudo virsh for system VMs; plain virsh as a user shows a separate session. |
| `virsh start vm1 / virsh shutdown vm1 / virsh reboot vm1` | Start / graceful shutdown / reboot |  |
| `virsh destroy vm1` | Force a VM off | Like pulling the plug; it does not delete anything. |
| `virsh suspend vm1 / virsh resume vm1` | Pause / continue a VM |  |
| `virsh autostart vm1 / virsh autostart --disable vm1` | Start / stop starting a VM with the host |  |
| `virsh console vm1` | Connect to the VM's serial console | Ctrl+] exits. |
| `virsh dominfo vm1 / virsh domifaddr vm1` | Show a VM's details / its IP address |  |
| `virsh edit vm1 / virsh dumpxml vm1` | Edit / print the VM's XML definition |  |
| `virsh setmem vm1 2G --config / virsh setvcpus vm1 4 --config` | Change memory / CPUs for the next start |  |
| `virsh attach-disk vm1 /vms/data.qcow2 vdb --persistent` | Add a disk to a VM |  |
| `virsh snapshot-create-as vm1 clean / snapshot-list vm1 / snapshot-revert vm1 clean` | Create / list / revert snapshots |  |
| `virsh undefine vm1 --remove-all-storage` | Delete a VM and its disks |  |
| `virsh net-list --all / net-start default / net-autostart default` | Manage virtual networks | The default NAT network is 192.168.122.0/24. |
| `virsh pool-list / vol-list default` | Manage storage pools and volumes | Default pool: /var/lib/libvirt/images. |
| `qemu-img create -f qcow2 disk.qcow2 20G` | Create a virtual disk | qcow2 grows on demand and supports snapshots. |
| `qemu-img info disk.img / qemu-img resize disk.qcow2 +10G / qemu-img convert -O qcow2 in.raw out.qcow2` | Inspect / grow / convert a disk image |  |
| `virt-clone --original vm1 --name vm2 --auto-clone` | Clone a VM |  |
| `semanage fcontext -a -t virt_image_t "/vms(/.*)?"; restorecon -Rv /vms` | Allow VM images outside /var/lib/libvirt/images (RHEL) | Otherwise SELinux blocks the VM from opening its disk. |

## Users and Groups

### Account files

| File | Holds | Note |
| --- | --- | --- |
| `/etc/passwd` | name:x:UID:GID:comment:home:shell | Readable by all; x means the password is in /etc/shadow |
| `/etc/shadow` | name:hash:last-change:min:max:warn:inactive:expire | Root only. ! or * in the hash field locks the password |
| `/etc/group` | group:x:GID:member,member | Lists supplementary members only |
| `/etc/gshadow` | Group passwords and administrators |  |
| `/etc/login.defs` | Defaults: UID ranges, password ageing, home creation |  |
| `/etc/default/useradd` | Defaults for useradd: shell, home base, skeleton | useradd -D shows them |
| `/etc/skel/` | Files copied into every new home directory |  |

### Users

| Command | Description | Note / background |
| --- | --- | --- |
| `useradd -m -s /bin/bash bob` | Create a user with a home directory and bash | Ubuntu useradd makes no home and uses /bin/sh unless told; RHEL creates the home and uses bash. |
| `useradd -G soccer sam --uid 5322` | Create a user sam with UID 5322, also make it a member of soccer group. |  |
| `useradd -s /bin/csh -m jack` | Create a user account called jack with home directory and set its default login shell to be /bin/csh | The shell must be listed in /etc/shells. |
| `useradd -c "Bob Smith" -d /srv/bob -e 2027-12-31 -g devs bob` | Comment, custom home, expiry date, primary group |  |
| `useradd -r -s /usr/sbin/nologin svc` | Create a system account that cannot log in | RHEL also accepts /sbin/nologin. |
| `adduser bob` | Interactive user creation (Ubuntu) | On RHEL adduser is just a link to useradd. |
| **Ubuntu:** `echo "bob:Pass123" \| chpasswd`<br>**RHEL:** `echo "Pass123" \| passwd --stdin bob` | Set a password non-interactively | chpasswd works on both. |
| `passwd bob / passwd -S bob` | Set a password / show account status | Status: P usable, L locked, NP no password. |
| `passwd -l bob / passwd -u bob / passwd -d bob` | Lock / unlock / remove a password |  |
| `usermod -a -G developers jane` | Add the user jane to the group called developers | Always -a with -G: without it, jane leaves every other group. |
| `usermod -g rugby sam` | Update primary group of user sam and set it to rugby |  |
| `usermod -l newname oldname / usermod -d /new/home -m bob` | Rename a user / move the home directory |  |
| `usermod -s /usr/sbin/nologin bob / usermod -u 2001 bob` | Change shell / UID |  |
| `usermod -L sam / usermod -U sam` | Lock / unlock the user account called sam | SSH key logins may still work: also set the shell to nologin or expire the account. |
| `usermod -e 2030-03-01 jane` | Set the jane user account to expire on March 1, 2030 |  |
| `usermod -e "" jane` | Unexpire Jane's account and make sure it never expires again |  |
| `userdel bob / userdel -r jack` | Delete a user / delete the user account called jack and ensure his home directory is removed | Files elsewhere stay, owned by the bare UID; find / -nouser finds them. |
| `id bob / groups bob` | Show UID, primary and supplementary groups |  |
| `getent passwd bob / getent group devs` | Look up from all sources, including LDAP |  |
| `pwck / grpck` | Check the account files for errors |  |
| `vipw / vigr` | Safely edit /etc/passwd / /etc/group |  |
| `newusers users.txt` | Create many users from a file | Same format as /etc/passwd. |

### Groups

| Command | Description | Note / background |
| --- | --- | --- |
| `groupadd -g 9875 cricket` | Create a group named cricket and set its GID to 9875 |  |
| `groupadd -r sysgroup` | Create a system group |  |
| `groupmod -n soccer cricket` | Rename cricket group to soccer while preserving the same GID | groupmod -g changes the GID. |
| `groupdel appdevs` | Delete the group called appdevs | Refuses if it is any user's primary group. |
| `gpasswd -a bob devs / gpasswd -d bob devs` | Add / remove a group member |  |
| `gpasswd -A bob devs` | Make a user the group's administrator |  |
| `newgrp devs` | Start a shell with a different primary group | Group changes apply only to new logins; newgrp avoids logging out. |

### Password ageing

| Command | Description | Note / background |
| --- | --- | --- |
| `chage -l jane` | Show password ageing settings |  |
| `chage -M 90 -m 1 -W 7 -I 14 jane` | Max 90 days, min 1 day, warn 7 days, inactive 14 days after expiry |  |
| `chage -W 2 jane` | Make sure the user jane gets a warning at least 2 days before the password expires |  |
| `chage -E 2027-06-30 jane / chage -E -1 jane` | Set / remove the account expiry date |  |
| `chage --lastday 0 jane` | Mark the password for jane as expired to force her to immediately change it the next time she logs in. | Same as chage -d 0 jane or passwd -e jane. |
| `vi /etc/login.defs (PASS_MAX_DAYS 90)` | Default ageing for new accounts | Does not change existing users. |
| **Ubuntu:** `/etc/security/pwquality.conf (libpam-pwquality)`<br>**RHEL:** `/etc/security/pwquality.conf` | Password complexity rules: minlen, dcredit, ucredit |  |

### Environment profiles

| Command | Description | Note / background |
| --- | --- | --- |
| `echo $MYVAR / printenv MYVAR` | Print the value of an environment variable |  |
| `env / printenv` | Print our current user environment | env -i cmd runs with an empty environment. |
| `export MYVAR=value` | Set a variable for child processes |  |
| `source ~/.bashrc` | To refresh the current shell environment by re-reading |  |
| **Ubuntu:** `/etc/profile, /etc/profile.d/*.sh, /etc/bash.bashrc, /etc/environment`<br>**RHEL:** `/etc/profile, /etc/profile.d/*.sh, /etc/bashrc, /etc/environment` | System-wide start-up files | Login shells read profile files; interactive shells read bashrc. /etc/environment holds plain KEY=value pairs. |
| **Ubuntu:** `~/.profile, ~/.bashrc`<br>**RHEL:** `~/.bash_profile, ~/.bashrc` | Per-user start-up files | Both normally source ~/.bashrc from the profile file. |
| `~/.bash_logout` | Commands run when a login shell exits |  |
| `chsh -s /bin/zsh bob` | Change a user's login shell |  |
| `cat /etc/shells` | List valid login shells |  |

### Resource limits

| Command | Description | Note / background |
| --- | --- | --- |
| `ulimit -a` | Show the current shell's limits |  |
| `ulimit -u / ulimit -n / ulimit -Hu` | Max processes / open files / hard limit for processes | Users may lower limits, or raise the soft limit up to the hard limit. |
| `bob hard nproc 32768 (in /etc/security/limits.conf)` | Limit the number of processes a user can run | Format: domain type item value. Applied at login by pam_limits. Use @group for a group, * for everyone. |
| `/etc/security/limits.d/*.conf` | Drop-in limit files | RHEL ships 20-nproc.conf; user-specific lines take precedence over *. |
| `bob soft nofile 4096 / bob - maxlogins 2` | Other items: open files, logins, memory, cpu |  |
| `LimitNOFILE=65536 (in a systemd unit)` | Limits for services | Services do not read limits.conf; set them in the unit. |
| `nproc` | Print the number of available CPUs | Despite the name, nproc does not limit processes. |

### Access control lists (ACLs)

| Command | Description | Note / background |
| --- | --- | --- |
| `getfacl archive` | List the ACL permissions associated with archive file | ls -l shows a + after the permissions when an ACL exists. |
| `setfacl --modify user:john:rw specialfile` | Add an ACL permission to specialfile file so that the user called john can read and write to it | Short form: setfacl -m u:john:rw. |
| `setfacl --modify group:mail:rx specialfile` | Add an ACL permission for the group called mail. The mail group should get permissions to read and execute specialfile file. |  |
| `setfacl --remove user:john specialfile` | Remove the ACL permissions for the user called john for specialfile file | setfacl -b removes all ACL entries. |
| `setfacl --recursive --modify user:john:rwx collection/` | Update ACL permissions for collection folder and all its contents, allowing the user john to read, write, and execute everything inside | Use rwX to give execute only on directories. |
| `setfacl -m d:g:devs:rwx dir/` | Set a default ACL inherited by new files | Only affects files created afterwards. |
| `setfacl -m m::r file` | Set the ACL mask: the maximum rights for named users and groups |  |
| `getfacl dir1 \| setfacl --set-file=- dir2` | Copy ACLs from one file to another |  |

### Centralised accounts (LDAP and SSSD)

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install sssd-ldap libnss-sss libpam-sss`<br>**RHEL:** `dnf install sssd sssd-ldap oddjob-mkhomedir` | Install the SSSD client for LDAP accounts |  |
| `/etc/sssd/sssd.conf (id_provider = ldap, ldap_uri, ldap_search_base)` | Configure the LDAP domain | The file must be owned by root with mode 600, or sssd refuses to start. |
| **Ubuntu:** `pam-auth-update --enable mkhomedir`<br>**RHEL:** `authselect select sssd with-mkhomedir --force` | Use SSSD for logins and create homes on first login |  |
| `systemctl enable --now sssd` | Start SSSD |  |
| `getent passwd ldapuser / id ldapuser` | Check an LDAP user resolves | If not, check /etc/nsswitch.conf has sss for passwd and group. |
| `sss_cache -E` | Clear SSSD's cache |  |
| `ldapsearch -x -H ldap://ldap.example.com -b "dc=example,dc=com" uid=bob` | Query an LDAP directory directly | Package ldap-utils (Ubuntu) / openldap-clients (RHEL). |
| `realm join ad.example.com` | Join an Active Directory domain | Package realmd; configures SSSD for you. |

## Networking

### Interfaces and addresses (ip)

| Command | Description | Note / background |
| --- | --- | --- |
| `ip a / ip addr show` | Displays information about interfaces, devices, routing, and tunnels | ip -br a is a compact one-line view; ip -4 a or ip -6 a filter by family. |
| `ip -br link / ip link show eth0` | Show interfaces with their link state and MAC address |  |
| `ip link set eth1 up / down` | Bring an interface up or down | Runtime only, like every ip change; persist with NetworkManager or netplan. |
| `ip a add 192.168.9.3/24 dev eth1` | Add a temporary extra IP to the eth1 interface |  |
| `ip a del 192.168.9.3/24 dev eth1 / ip a flush dev eth1` | Remove one / every address from an interface |  |
| `ip -6 a add 2001:db8::10/64 dev eth1` | Add an IPv6 address |  |
| `ip link set eth1 mtu 9000` | Change the MTU |  |
| `ip link set eth1 address 02:11:22:33:44:55` | Change the MAC address |  |
| `ip -s link show eth0` | Interface statistics: packets, errors, drops |  |
| `ip neigh / ip neigh flush dev eth0` | Show / clear the ARP and IPv6 neighbour table | Older command: arp -n. |
| `ethtool eth0 / ethtool -S eth0 / ethtool -i eth0` | Link speed and duplex / driver counters / driver name |  |
| `ip monitor` | Watch address, link and route changes live |  |
| `ls /sys/class/net/` | List interfaces known to the kernel |  |
| `ipcalc 192.168.1.10/26` | Show network, broadcast and host range of a subnet | Package ipcalc. |

### Old net-tools commands and their replacements

| Old (net-tools) | Modern (iproute2) | Note |
| --- | --- | --- |
| `ifconfig` | ip a | net-tools is no longer installed by default |
| `ifconfig eth0 up` | ip link set eth0 up |  |
| `route -n` | ip route |  |
| `arp -n` | ip neigh |  |
| `netstat -tulpn` | ss -tulpn | Get the list of all incoming open ports on this system |
| `netstat -i` | ip -s link |  |
| `netstat -r` | ip route |  |

### NetworkManager (RHEL, also Ubuntu desktops)

| Command | Description | Note / background |
| --- | --- | --- |
| `nmcli general status / nmcli dev status` | Overall state / every device and its connection |  |
| `nmcli con show / nmcli con show eth0` | List connection profiles / show every setting of one | A connection is a saved profile; a device is the hardware. |
| `nmcli con mod eth0 ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns "1.1.1.1 8.8.8.8" ipv4.method manual` | Set a static IPv4 address persistently | ipv4.method manual is what makes it static. |
| `nmcli con mod eth0 ipv4.method auto` | Switch back to DHCP |  |
| `nmcli con mod eth0 +ipv4.addresses 10.0.0.5/24` | Add a second address | + adds, - removes, plain sets. |
| `nmcli con mod eth0 ipv6.addresses 2001:db8::10/64 ipv6.method manual` | Set a static IPv6 address |  |
| `nmcli con mod eth0 ipv4.dns-search example.com` | Set the DNS search domain |  |
| `nmcli con up eth0 / nmcli con down eth0` | Activate a profile (applies changes) / deactivate it |  |
| `nmcli con add type ethernet con-name office ifname eth1 ip4 10.0.0.5/24 gw4 10.0.0.1` | Create a new connection profile |  |
| `nmcli con del office / nmcli con reload` | Delete a profile / reread profile files edited by hand |  |
| `nmcli con mod eth0 connection.autoconnect yes` | Bring the profile up at boot |  |
| `nmcli dev wifi list / nmcli dev wifi connect SSID password PASS` | Scan for and join a wireless network |  |
| `nmtui` | Text menu for NetworkManager |  |
| `/etc/NetworkManager/system-connections/*.nmconnection` | Where profiles are stored (RHEL 9+) | Older RHEL used /etc/sysconfig/network-scripts/ifcfg-*. |

### netplan (Ubuntu server)

| Command | Description | Note / background |
| --- | --- | --- |
| `ls /etc/netplan/` | Netplan YAML files | YAML: indent with spaces, never tabs. Files should be mode 600. |
| `netplan get / netplan get ethernets.eth0` | Show the merged configuration |  |
| `netplan set ethernets.eth0.dhcp4=false` | Change a value from the command line |  |
| `netplan try` | Apply with automatic rollback after 120 s unless confirmed | Safe over SSH. |
| `netplan apply` | Applies the current netplan configuration to a running system |  |
| `netplan generate / netplan --debug apply` | Render backend files / show what it does | Renderer is systemd-networkd on servers, NetworkManager on desktops. |
| `networkctl / networkctl status eth0` | Show links managed by systemd-networkd |  |
| `/etc/network/interfaces + ifup eth0 / ifdown eth0` | Older Debian ifupdown configuration |  |

### Example: static IP with netplan

```bash
# /etc/netplan/01-static.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.0.0.0/24
          via: 192.168.1.254
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
        search: [example.com]

# then: sudo netplan try
```

### Routing

| Command | Description | Note / background |
| --- | --- | --- |
| `ip route show / ip r` | Display the IPv4 routing table of a router | ip -6 route for IPv6. |
| `ip route get 8.8.8.8` | Show which route, interface and source address a destination uses |  |
| `ip route add 10.0.0.0/24 via 192.168.1.254 / dev eth1` | Add a static route through a gateway / out of an interface (temporary) |  |
| `ip route add default via 192.168.1.1` | Set the default gateway (temporary) |  |
| `ip route del 10.0.0.0/24 / ip route replace ...` | Delete / replace a route |  |
| **Ubuntu (netplan):** `routes: - to: 10.0.0.0/24 via: 192.168.1.254`<br>**RHEL:** `nmcli con mod eth0 +ipv4.routes "10.0.0.0/24 192.168.1.254"; nmcli con up eth0` | Add a persistent static route |  |
| `ip rule / ip route show table all` | Policy routing rules / every routing table |  |
| `sysctl -w net.ipv4.ip_forward=1` | Enable routing between interfaces (temporary) | Persist with a file in /etc/sysctl.d/. |

### Hostname and name resolution (DNS)

| Command | Description | Note / background |
| --- | --- | --- |
| `hostnamectl set-hostname web1.example.com` | Set the hostname persistently |  |
| `hostname / hostname -f / hostname -I` | Short name / fully qualified name / all IP addresses |  |
| `/etc/hosts` | Static name-to-address mappings | Checked before DNS by default. |
| `/etc/nsswitch.conf (hosts: files dns)` | Order of name lookup sources |  |
| `/etc/resolv.conf` | DNS servers and search domains | On Ubuntu it points to systemd-resolved (127.0.0.53); edit netplan instead. On RHEL NetworkManager writes it. |
| **Ubuntu:** `resolvectl status / resolvectl query example.com`<br>**RHEL:** `nmcli dev show \| grep DNS` | Show the DNS servers in use / resolve a name |  |
| `resolvectl flush-caches` | Clear the systemd-resolved cache |  |
| `getent hosts example.com` | Resolve a name the way applications do | Includes /etc/hosts. |
| `dig example.com / dig +short example.com` | Query DNS | Package dnsutils (Ubuntu) / bind-utils (RHEL). |
| `dig example.com MX / NS / TXT / AAAA` | Query a specific record type |  |
| `dig @1.1.1.1 example.com` | Ask a particular DNS server |  |
| `dig -x 8.8.8.8` | Reverse lookup: address to name |  |
| `dig +trace example.com` | Follow resolution from the root servers down |  |
| `host example.com / nslookup example.com` | Simpler DNS lookup tools |  |
| `whois example.com` | Domain registration details |  |

### Connectivity testing and diagnostics

| Command | Description | Note / background |
| --- | --- | --- |
| `ping -c 4 host / ping -6 host` | Test reachability over ICMP / IPv6 | -i sets the interval, -s the packet size, -M do sets don't-fragment. |
| `traceroute host / tracepath host` | Show each router on the path | traceroute -T -p 443 uses TCP when ICMP is blocked. |
| `mtr host` | Continuous traceroute with loss per hop |  |
| `arping -I eth0 192.168.1.1` | Ping at layer 2 | Finds duplicate IP addresses. |
| `nc -zv host 443 / nc -zv host 20-25` | Test whether TCP ports are open | Package netcat / nmap-ncat. |
| `nc -l 8080 / nc host 8080` | Quick listener and client for testing |  |
| `curl -v http://host / curl -I https://host` | Test an HTTP service, show headers only |  |
| `curl -k https://host / curl --resolve host:443:10.0.0.5 https://host` | Ignore certificate errors / force an address |  |
| `wget -O file URL / wget -r -np URL` | Download / download recursively |  |
| `nmap -sT -p 1-1024 host / nmap -sn 192.168.1.0/24` | Scan ports / find live hosts | Only scan networks you are allowed to. |
| `telnet host 25` | Raw TCP connection, for testing text protocols |  |
| `iperf3 -s / iperf3 -c server` | Measure bandwidth between two hosts |  |
| `ss -s` | Socket summary |  |

### Ports and sockets

| Command | Description | Note / background |
| --- | --- | --- |
| `ss -tunlp` | Show processes on our system are listening for incoming network connections, on the TCP and UDP protocols | t TCP, u UDP, n numeric, l listening, p process. |
| `ss -tn state established` | Show established TCP connections |  |
| `ss -tnp '( dport = :443 or sport = :443 )'` | Filter connections by port |  |
| `netstat -tulpn` | Get the list of all incoming open ports on this system | net-tools; ss replaces it. |
| `lsof -i :80 / fuser 80/tcp` | Which process uses a port |  |
| `/etc/services` | Well-known port numbers and names | grep -w 443 /etc/services. |

### Packet capture

| Command | Description | Note / background |
| --- | --- | --- |
| `tcpdump -i eth0` | Capture packets on an interface | Needs root. -n skips name lookups. |
| `tcpdump -i eth0 port 80 / host 10.0.0.5 / icmp` | Filter by port, host or protocol | Combine with and, or, not. |
| `tcpdump -i any -nn -c 100 -w cap.pcap` | Save 100 packets for later analysis | Open the file in Wireshark or with tcpdump -r cap.pcap. |
| `tcpdump -A port 80` | Print packet contents as text |  |
| `tshark -i eth0` | Wireshark's command-line capture tool |  |

### Firewall: ufw (Ubuntu)

| Command | Description | Note / background |
| --- | --- | --- |
| `ufw status verbose / ufw status numbered` | Show the firewall state / list numbered firewall rules |  |
| `ufw enable / ufw disable` | Turn on UFW / off | Allow SSH first or you may cut yourself off. |
| `ufw default deny incoming / ufw default allow outgoing` | Set default policies |  |
| `ufw allow 22 / ufw allow ssh / ufw allow 8000:8100/tcp` | Allow a port / a named service / a range | Rules persist automatically. |
| `ufw deny 443/tcp` | Deny incoming traffic to this machine on port 443, through the TCP protocol |  |
| `ufw reject 23` | Refuse with an error instead of silently dropping |  |
| `ufw delete deny 443/tcp` | Delete a firewall rule denying incoming traffic to this machine on port 443, through the TCP protocol |  |
| `ufw delete 8` | Delete a numbered firewall rule | Numbers shift after each delete. |
| `ufw allow from 207.45.232.181` | Allow all traffic that is coming from the following IP address 207.45.232.181 |  |
| `ufw allow from 10.11.12.0/24` | Allow all traffic that is coming from any IP in this network range: 10.11.12.0 to 10.11.12.255 (i.e 10.11.12.0/24) |  |
| `ufw allow from 10.0.0.0/8 to any port 22 proto tcp` | Allow one port from one network |  |
| `ufw insert 1 deny from 1.2.3.4` | Put a rule at the top | First match wins. |
| `ufw limit ssh` | Rate-limit connections (brute-force protection) |  |
| `ufw app list / ufw allow "Nginx Full"` | Use application profiles |  |
| `ufw logging on / ufw reset` | Log blocked packets / remove all rules |  |
| `/etc/ufw/before.rules (*nat section)` | Where ufw NAT and port-forward rules go | Also set DEFAULT_FORWARD_POLICY in /etc/default/ufw. |

### Firewall: firewalld (RHEL)

| Command | Description | Note / background |
| --- | --- | --- |
| `firewall-cmd --state / systemctl status firewalld` | Is firewalld running? |  |
| `firewall-cmd --get-default-zone / --get-active-zones / --get-zones` | Zones: default / active with interfaces / all | A zone is a set of rules for the interfaces or sources assigned to it. |
| `firewall-cmd --list-all / --list-all --zone=internal` | Show the rules of a zone |  |
| `firewall-cmd --permanent --add-service=http` | Allow a predefined service | --permanent writes it to disk; it applies only after --reload. |
| `firewall-cmd --permanent --add-port=8080/tcp` | Open a port |  |
| `firewall-cmd --reload` | Load the permanent configuration | Without --permanent a rule is runtime-only and lost on reload or reboot. |
| `firewall-cmd --runtime-to-permanent` | Save the current runtime rules permanently |  |
| `firewall-cmd --permanent --remove-service=http / --remove-port=8080/tcp` | Remove a rule |  |
| `firewall-cmd --get-services / firewall-cmd --info-service=http` | List known services / show what one opens |  |
| `firewall-cmd --set-default-zone=internal` | Change the default zone |  |
| `firewall-cmd --permanent --zone=internal --change-interface=eth1` | Assign an interface to a zone |  |
| `firewall-cmd --permanent --zone=trusted --add-source=10.0.0.0/24` | Assign traffic from a network to a zone |  |
| `firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.11.12.0/24" service name="ssh" accept'` | Rich rule: allow a service from one network | Rich rules handle sources, logging, limits and rejects. |
| `firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="1.2.3.4" drop'` | Block one address |  |
| `firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080` | Redirect a port on this host | Add toaddr=10.0.0.5 to forward to another host (needs masquerade). |
| `firewall-cmd --permanent --add-masquerade` | Enable NAT for traffic leaving this zone |  |
| `firewall-cmd --panic-on / --panic-off` | Drop all traffic immediately / restore |  |
| `firewall-cmd --get-log-denied / --set-log-denied=all` | Log rejected packets |  |

### Firewall: iptables and nftables

| Command | Description | Note / background |
| --- | --- | --- |
| `iptables -L -n -v --line-numbers` | List filter rules with counters and positions | Tables: filter, nat, mangle. Chains: INPUT, OUTPUT, FORWARD, PREROUTING, POSTROUTING. |
| `iptables -A INPUT -p tcp --dport 22 -j ACCEPT` | Append a rule allowing SSH | -A adds at the end, -I at the top (or at a position: -I INPUT 3). |
| `iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT` | Allow replies to outgoing connections | Usually the first rule. |
| `iptables -A INPUT -s 10.0.0.0/24 -j ACCEPT` | Allow a source network |  |
| `iptables -P INPUT DROP` | Set the default policy | Add your allow rules first. |
| `iptables -D INPUT 3 / iptables -F` | Delete rule 3 / flush all rules in a table |  |
| `iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 8080` | Redirect inbound port 80 to local port 8080 | Rules are checked top to bottom: put specific -s rules before general ones. |
| `iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 10.0.0.5:8080` | Forward a port to another host | Needs ip_forward=1 and a FORWARD accept rule. |
| `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE` | Share an internet connection (source NAT) |  |
| `iptables -t nat -L -n -v --line-numbers` | List NAT rules |  |
| `iptables-save > rules.v4 / iptables-restore < rules.v4` | Export / import all rules |  |
| **Ubuntu:** `apt install iptables-persistent; netfilter-persistent save`<br>**RHEL:** `dnf install iptables-services; service iptables save; systemctl enable iptables` | Make iptables rules survive a reboot | Saved to /etc/iptables/rules.v4 (Ubuntu) or /etc/sysconfig/iptables (RHEL). |
| `ip6tables ...` | The same commands for IPv6 |  |
| `nft list ruleset` | Show all nftables rules | nftables is the current kernel firewall; ufw, firewalld and modern iptables use it underneath. |
| `nft add table inet filter; nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'` | Create a table and a chain | inet covers IPv4 and IPv6 together. |
| `nft add rule inet filter input tcp dport 22 accept` | Add a rule |  |
| `nft add rule ip nat prerouting tcp dport 80 redirect to :8080` | Port redirect with nftables | Needs a nat table and prerouting chain. |
| `nft -a list ruleset; nft delete rule inet filter input handle 7` | Show rule handles / delete a rule by handle |  |
| **Ubuntu:** `/etc/nftables.conf; systemctl enable nftables`<br>**RHEL:** `/etc/sysconfig/nftables.conf; systemctl enable nftables` | Make nftables rules persistent | nft list ruleset > the file saves the current rules. |

### Bonding, teaming, bridges and VLANs

| Command | Description | Note / background |
| --- | --- | --- |
| `nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup,miimon=100"` | Create a bond | Modes: balance-rr (0), active-backup (1), balance-xor (2), broadcast (3), 802.3ad/LACP (4), balance-tlb (5), balance-alb (6). |
| `nmcli con add type ethernet con-name bond0-p1 ifname eth1 master bond0` | Add a port to the bond | Newer syntax: port-type bond controller bond0. |
| `nmcli con mod bond0 ipv4.addresses 10.0.0.5/24 ipv4.method manual; nmcli con up bond0` | Address and activate the bond |  |
| `cat /proc/net/bonding/bond0` | Show bond status and the active port |  |
| `nmcli con add type bridge con-name br0 ifname br0; nmcli con add type ethernet ifname eth1 master br0` | Create a bridge and attach a port | Bridges let VMs and containers share the physical network. |
| `bridge link / bridge fdb` | Show bridge ports / learned MAC addresses |  |
| `nmcli con add type vlan con-name vlan10 dev eth0 id 10 ip4 10.10.0.5/24` | Create a VLAN interface |  |
| `ip link add link eth0 name eth0.10 type vlan id 10` | Create a VLAN (temporary) |  |
| `ip link add bond0 type bond mode active-backup; ip link set eth1 master bond0` | Create a bond with ip (temporary) |  |
| `bonds: / bridges: / vlans: sections in netplan` | Bonds, bridges and VLANs on Ubuntu | Same YAML file as the ethernets section. |
| `teamd / nmcli con add type team` | Network teaming | Deprecated in RHEL 9; use bonding. |

### Time synchronisation (NTP)

| Command | Description | Note / background |
| --- | --- | --- |
| `timedatectl` | Check for the Time zone | Also shows whether the clock is synchronised. |
| `timedatectl list-timezones / timedatectl set-timezone America/New_York` | List zones / set the time zone to America, New York |  |
| `timedatectl set-time "2026-12-06 15:00:00"` | Set the clock manually | Only works with NTP turned off. |
| `timedatectl set-ntp true` | Turn on automatic time synchronisation | Uses systemd-timesyncd (Ubuntu) or chronyd (RHEL). |
| `timedatectl timesync-status` | Show systemd-timesyncd status (Ubuntu) | Config /etc/systemd/timesyncd.conf (NTP=...). |
| **Ubuntu:** `apt install chrony (config /etc/chrony/chrony.conf)`<br>**RHEL:** `dnf install chrony (config /etc/chrony.conf)` | Install chrony | Add lines like server ntp.example.com iburst or pool pool.ntp.org iburst; restart chronyd. |
| `chronyc sources -v` | List time sources and their state | ^* is the source in use, ^+ acceptable, ^? unreachable, ^x falseticker. |
| `chronyc tracking` | Show offset and accuracy of the local clock |  |
| `chronyc makestep` | Step the clock now instead of slewing slowly |  |
| `chronyd -q 'pool pool.ntp.org iburst'` | Synchronise once without running a daemon | Fails if chronyd is already running. |
| `ntpdate pool.ntp.org` | One-off sync (Ubuntu) | Not available on RHEL 8+. |
| `hwclock --show / hwclock --systohc` | Read the hardware clock / copy system time into it |  |
| `allow 192.168.1.0/24 (in chrony.conf)` | Let a network use this host as its time server | Open UDP 123 in the firewall. |

### OpenSSH server

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install openssh-server; systemctl enable --now ssh`<br>**RHEL:** `dnf install openssh-server; systemctl enable --now sshd` | Install and start the SSH server | Unit name ssh on Ubuntu, sshd on RHEL. |
| `/etc/ssh/sshd_config and /etc/ssh/sshd_config.d/*.conf` | Server configuration files | For most settings the first value read wins, so drop-ins (included at the top) override the main file. |
| `sshd -t` | Check the configuration for errors | Always run before reloading. |
| `sshd -T / sshd -T -C user=jack,host=x,addr=1.2.3.4` | Print the effective settings / for one user and address |  |
| **Ubuntu:** `systemctl reload ssh`<br>**RHEL:** `systemctl reload sshd` | Apply configuration changes | Reload keeps existing sessions. |
| `PermitRootLogin no / prohibit-password` | Block root logins / allow root by key only |  |
| `PasswordAuthentication no` | Allow key-based logins only | Install keys first. |
| `KbdInteractiveAuthentication yes` | Allow keyboard-interactive (PAM challenge) logins | Old name: ChallengeResponseAuthentication. |
| `PubkeyAuthentication yes / AuthorizedKeysFile .ssh/authorized_keys` | Key-based login settings |  |
| `AllowUsers alice bob / AllowGroups sshusers / DenyUsers guest` | Restrict who may log in |  |
| `Port 2222 / ListenAddress 10.0.0.5` | Change the port / listen on one address | RHEL: also semanage port -a -t ssh_port_t -p tcp 2222 and open the firewall. |
| `Match User jack (block at the end of the file)` | Apply settings to one user, group or address | A Match block runs until the next Match or the end of the file. |
| `ClientAliveInterval 300 / MaxAuthTries 3 / X11Forwarding no` | Common hardening settings |  |
| `ssh-keygen -A / ls /etc/ssh/ssh_host_*` | Regenerate missing host keys / list them |  |
| `journalctl -u ssh / -u sshd` | SSH server log | Also /var/log/auth.log (Ubuntu) or /var/log/secure (RHEL). |

### Web services, reverse proxies and load balancers

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install apache2 (config /etc/apache2/)`<br>**RHEL:** `dnf install httpd (config /etc/httpd/)` | Install the Apache web server | Service name apache2 vs httpd. |
| **Ubuntu:** `apache2ctl configtest`<br>**RHEL:** `apachectl configtest / httpd -t` | Check Apache configuration |  |
| **Ubuntu:** `a2ensite site / a2dissite site / a2enmod proxy_http`<br>**RHEL:** `.conf files in /etc/httpd/conf.d/; modules in /etc/httpd/conf.modules.d/` | Enable sites and modules |  |
| `apt install nginx / dnf install nginx` | Install nginx | Config /etc/nginx/; sites in sites-available (Ubuntu) or conf.d (RHEL). |
| `nginx -t / systemctl reload nginx` | Test / apply nginx configuration |  |
| `location / { proxy_pass http://127.0.0.1:8080; proxy_set_header Host $host; }` | nginx reverse proxy | Forwards requests to a back-end application. |
| `upstream app { server 10.0.0.11; server 10.0.0.12; }  +  proxy_pass http://app;` | nginx load balancer | Round-robin by default; least_conn or ip_hash change the method. backup marks a standby server. |
| `ProxyPass / http://127.0.0.1:8080/ + ProxyPassReverse` | Apache reverse proxy | Needs mod_proxy and mod_proxy_http. |
| `frontend web bind *:80 default_backend app / backend app balance roundrobin server s1 10.0.0.11:80 check` | HAProxy load balancer (haproxy.cfg) | haproxy -c -f /etc/haproxy/haproxy.cfg checks the file. |
| `setsebool -P httpd_can_network_connect on` | Allow nginx or Apache to connect to back ends (RHEL) | SELinux blocks reverse proxying without it. |
| `curl -I http://localhost / curl -H "Host: site.example.com" http://10.0.0.5` | Test a site / test a virtual host by name |  |

### NFS and file sharing over the network

| Command | Description | Note / background |
| --- | --- | --- |
| `showmount -e server / exportfs -v` | List a server's exports / list your own | See the Storage section for setting up exports and mounts. |
| `rpcinfo -p server` | List RPC services NFS relies on |  |
| `smbclient -L //server -U bob` | List shares on an SMB server |  |

## Storage

### Inspecting disks and filesystems

| Command | Description | Note / background |
| --- | --- | --- |
| `lsblk / lsblk -f` | Display block devices, such as disks or partitions / with filesystems, labels and UUIDs |  |
| `blkid` | Show UUIDs and filesystem types | Use the UUID in /etc/fstab; names like /dev/vdb can change between boots. |
| `fdisk -l / parted -l` | List partition tables |  |
| `df -h / df -hT / df -i` | Space used per filesystem / with types / inode use | A full inode table stops file creation even with free space. |
| `df /` | Identify what % space of / partition is in use on our system |  |
| `du -sh /bin/` | Show storage space of the /bin/ directory |  |
| `du -h --max-depth=1 /var \| sort -h` | Find the largest subdirectories |  |
| `ncdu /` | Interactive disk usage browser | Package ncdu. |
| `findmnt / findmnt /dev/vda1` | Tree of mounted filesystems / show mount options used with /dev/vda1 |  |
| `findmnt --verify` | Check /etc/fstab for mistakes |  |
| `lsof +L1` | Find deleted files still held open (space not freed) | Restart the process holding them. |
| `smartctl -a /dev/sda` | Read disk health (SMART) | Package smartmontools. |
| `ls -l /dev/disk/by-uuid/ /dev/disk/by-id/` | Stable names for disks |  |

### Partitioning

| Command | Description | Note / background |
| --- | --- | --- |
| `fdisk /dev/vdb` | Update primary partitions on /dev/vdb | Interactive: g GPT table, o MBR table, n new, d delete, t type, p print, w write, q quit without saving. |
| `gdisk /dev/vdb` | GPT partitioning tool |  |
| `cfdisk` | To create, delete, and modify partitions on a disk device | Menu-driven. |
| `parted /dev/vdb mklabel gpt` | Create a GPT partition table | Wipes existing partitions. |
| `parted /dev/vdb mkpart primary xfs 1MiB 10GiB` | Create a partition non-interactively |  |
| `parted /dev/vdb set 1 lvm on` | Flag a partition for LVM |  |
| `sgdisk -n 1:0:+10G -t 1:8e00 /dev/vdb` | Scriptable GPT partitioning | Type 8e00 = Linux LVM, 8300 = Linux filesystem, 8200 = swap, ef00 = EFI. |
| `partprobe /dev/vdb / udevadm settle` | Make the kernel reread the partition table |  |
| `wipefs -a /dev/vdb` | Remove filesystem and partition signatures | Destroys data. |
| `growpart /dev/vda 1` | Grow a partition into free space after it | Package cloud-guest-utils (Ubuntu) / cloud-utils-growpart (RHEL). |

### Creating and managing filesystems

| Command | Description | Note / background |
| --- | --- | --- |
| `mkfs.xfs -L "DataDisk" /dev/vdb` | To create an xfs filesystem with the label "DataDisk" on /dev/vdb | XFS is RHEL's default. It can grow but never shrink. |
| `mkfs.ext4 /dev/vdc1 / mkfs.ext4 -N 2048 /dev/vdc` | Create ext4 / with a number of 2048 inodes on /dev/vdc | ext4 is Ubuntu's default; it can grow and shrink (offline). |
| `mkfs.vfat -F 32 /dev/vdd1` | Create a FAT32 filesystem | For EFI partitions and USB sticks. |
| `mkfs.btrfs /dev/vde` | Create a Btrfs filesystem | Not supported on RHEL. |
| `xfs_admin -L "SwapFS" /dev/vdb` | Change the label for /dev/vdb filesystem to SwapFS | Unmount first. |
| `e2label /dev/vdc1 DATA / tune2fs -L DATA /dev/vdc1` | Label an ext4 filesystem |  |
| `tune2fs -l /dev/vdc1 / dumpe2fs -h /dev/vdc1` | Show ext4 settings |  |
| `tune2fs -c 30 -i 1m /dev/vdc1` | Check the filesystem every 30 mounts or monthly |  |
| `xfs_info /data` | Show XFS settings |  |
| `xfs_growfs /data` | Grow XFS to fill its device | Takes the mount point; the filesystem stays mounted. |
| `resize2fs /dev/vdc1 / resize2fs /dev/vdc1 5G` | Grow ext4 to fill its device / shrink it to 5 GiB | Shrinking needs the filesystem unmounted and checked first. |
| `xfs_repair /dev/vdb / xfs_repair -n /dev/vdb` | Check /dev/vdb XFS filesystem for errors / check without changing | The filesystem must be unmounted. |
| `fsck /dev/vdc1 / e2fsck -f /dev/vdc1` | Check and repair ext4 | Never on a mounted filesystem. |
| `fstrim -av` | Tell SSDs which blocks are free | fstrim.timer does it weekly. |

### Mounting and /etc/fstab

| Command | Description | Note / background |
| --- | --- | --- |
| `mount /dev/vdb /mnt` | Mount /dev/vdb in the /mnt/ directory | Temporary; add an fstab line for boot. |
| `mount -o ro,noexec,nosuid /dev/vdb1 /mnt` | Mount /dev/vdb1 into the /mnt/ directory, use mount options: ro,noexec,nosuid |  |
| `mount UUID=1234-abcd /data / mount LABEL=DataDisk /data` | Mount by UUID or label |  |
| `mount -o remount,rw /` | Change options of a mounted filesystem | Used in emergency mode. |
| `mount -o loop disk.iso /mnt` | Mount an image file |  |
| `mount --bind /src /dst` | Make a directory visible in a second place |  |
| `umount /mnt / umount -l /mnt` | Unmount the filesystem mounted in the /mnt/ directory / lazily | "target is busy" means something still uses it: fuser -vm /mnt or lsof +f -- /mnt. |
| `UUID=1234-abcd  /data  xfs  defaults  0 0` | /etc/fstab line: device, mount point, type, options, dump, fsck order | fsck order: 1 for /, 2 for others, 0 to skip. |
| `defaults,noatime,nofail,_netdev,x-systemd.automount` | Common fstab options | nofail: boot even if missing. _netdev: wait for the network. x-systemd.automount: mount on first access. |
| `mount -a` | Mount everything in /etc/fstab now | Run after editing fstab; an error here would stop the next boot. |
| `systemctl daemon-reload` | Make systemd read a changed /etc/fstab | systemd turns fstab lines into .mount units. |
| `systemctl list-units --type=mount` | Show mount units |  |

### Virtual and special filesystems

| Filesystem | Mounted at | Purpose |
| --- | --- | --- |
| `proc` | /proc | Processes and kernel tunables (/proc/sys) |
| `sysfs` | /sys | Devices, drivers and kernel objects |
| `devtmpfs` | /dev | Device files, created by the kernel and udev |
| `tmpfs` | /run, /dev/shm, often /tmp | In memory; emptied at reboot |
| `cgroup2` | /sys/fs/cgroup | Resource control groups |
| `securityfs, debugfs, configfs` | /sys/kernel/... | Security modules, debugging, configuration |

| Command | Description | Note / background |
| --- | --- | --- |
| `mount -t tmpfs -o size=512M tmpfs /mnt/ram` | Create an in-memory filesystem | fstab: tmpfs /mnt/ram tmpfs size=512M 0 0. |
| `findmnt -t proc,sysfs,tmpfs` | List virtual filesystems that are mounted |  |
| `udevadm info /dev/sda / udevadm monitor` | Show device properties / watch device events | Custom rules go in /etc/udev/rules.d/. |

### Swap

| Command | Description | Note / background |
| --- | --- | --- |
| `mkswap /dev/vdb2` | Format the /dev/vdb2 partition as swap |  |
| `swapon /dev/vdb2 / swapon -a` | Activate swap for /dev/vdb2 partition / everything in fstab |  |
| `swapoff /dev/vdb2` | Stop the /dev/vdb2 partition as swap | Its contents must fit in RAM or other swap first. |
| `swapon --show / free -h / cat /proc/swaps` | Identify the swapfile and swap in use |  |
| `UUID=...  none  swap  defaults,pri=10  0 0` | Activate swap at boot | Higher pri is used first. |
| `fallocate -l 1G /swapfile; chmod 600 /swapfile; mkswap /swapfile; swapon /swapfile` | Create and activate a swap file | Use dd if=/dev/zero of=/swapfile bs=1M count=1024 on filesystems without fallocate support. |
| `sysctl vm.swappiness=10` | Make the kernel less eager to swap | Persist in /etc/sysctl.d/. |

### LVM

| Command | Description | Note / background |
| --- | --- | --- |
| `pvcreate /dev/vdb /dev/vdc` | Add these two disks as PVs (Physical Volumes) to LVM: /dev/vdb, /dev/vdc | Layers: physical volumes -> volume group -> logical volumes -> filesystems. |
| `pvs / pvdisplay / pvscan` | Display a list of Physical Volumes (PVs) used by LVM |  |
| `pvmove /dev/vdc` | Move data off a physical volume, online |  |
| `pvremove /dev/vdc` | Remove the /dev/vdc physical volume from LVM | Remove it from its volume group first. |
| `pvresize /dev/vdb` | Use extra space after a disk was enlarged |  |
| `vgcreate volume1 /dev/vdb / vgcreate -s 16M volume1 /dev/vdb` | Create a Volume Group (VG) named volume1 which created on Physical Volume: /dev/vdb / with 16 MiB extents | Extent size is fixed at creation; default 4 MiB. |
| `vgextend volume1 /dev/vdc` | Increases a volume group's capacity by adding one or more free physical volumes |  |
| `vgreduce volume1 /dev/vdc` | Remove /dev/vdc from the volume group volume1 | pvmove first if it holds data. |
| `vgs / vgdisplay` | Displays all of the volume groups | VFree is the space left for new volumes. |
| `vgrename volume1 data / vgremove volume1` | Rename / remove a volume group |  |
| `vgchange -ay / vgchange -an volume1` | Activate / deactivate volume groups |  |
| `lvcreate -L 5G -n data volume1` | Create a Logical Volume (LV) of 5 GiB |  |
| `lvcreate -l 100%FREE -n data volume1 / lvcreate -l 50%VG ...` | Size an LV by extents or percentage |  |
| `lvs / lvdisplay / lvscan` | List logical volumes | Paths: /dev/<vg>/<lv> and /dev/mapper/<vg>-<lv>. |
| `lvextend -r -L +1G /dev/volume1/data` | Grow an LV and its filesystem online | +1G adds; without + it sets the total. -r resizes the filesystem too. |
| `lvextend -r -l +100%FREE /dev/volume1/data` | Grow an LV into all remaining space |  |
| `lvresize --size 752M volume1/smalldata` | Resize the Logical Volume called smalldata to 752 MB (volume group called volume1) | Add -r to resize the filesystem as well; XFS cannot shrink. |
| `lvreduce -r -L 2G /dev/volume1/data` | Shrink an ext4 LV and its filesystem |  |
| `mkfs.xfs /dev/volume1/smalldata` | Create an XFS filesystem on the logical volume called smalldata (volume group called volume1) |  |
| `lvrename volume1 data appdata` | Rename a logical volume |  |
| `lvremove volume1/smalldata` | Remove the Logical Volume called smalldata | Unmount first; the data is lost. |
| `lvcreate -s -L 1G -n snap /dev/volume1/data` | Snapshot an LV | lvconvert --merge volume1/snap rolls back to the snapshot. |
| `lvcreate -L 10G --thinpool pool volume1; lvcreate -V 50G --thin -n thin1 volume1/pool` | Thin provisioning | Thin volumes can be larger than the pool; watch Data% in lvs. |
| `lvcreate --type raid1 -m 1 -L 5G -n mirror volume1` | Mirrored LV |  |
| `vgcfgbackup / vgcfgrestore volume1` | Back up / restore LVM metadata | Automatic backups are in /etc/lvm/archive/. |

### Stratis and VDO (RHEL)

| Command | Description | Note / background |
| --- | --- | --- |
| `dnf install stratisd stratis-cli; systemctl enable --now stratisd` | Install Stratis | Pool-based storage with thin filesystems on XFS. |
| `stratis pool create pool1 /dev/vdb / stratis pool add-data pool1 /dev/vdc` | Create a pool / add a disk |  |
| `stratis filesystem create pool1 fs1 / stratis filesystem list` | Create / list filesystems | Mount /dev/stratis/pool1/fs1. |
| `UUID=... /fs1 xfs defaults,x-systemd.requires=stratisd.service 0 0` | fstab line for a Stratis filesystem | Without the requires option the boot can fail. |
| `stratis filesystem snapshot pool1 fs1 fs1-snap` | Snapshot a Stratis filesystem |  |
| `lvcreate --type vdo -L 10G -V 50G -n vdo1 volume1` | Create a deduplicating, compressing volume (RHEL 9 LVM-VDO) |  |

### Software RAID (mdadm)

| Command | Description | Note / background |
| --- | --- | --- |
| `mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/vdb /dev/vdc` | Create a level 1 RAID array, at /dev/md0, with two devices: /dev/vdb and /dev/vdc | Levels: 0 striping, 1 mirror, 5 parity (3+ disks), 6 double parity, 10 mirrored stripes. |
| `cat /proc/mdstat / mdadm --detail /dev/md0` | Show array status and rebuild progress |  |
| `mdadm /dev/md0 --fail /dev/vdc --remove /dev/vdc` | Mark a disk failed and remove it |  |
| `mdadm /dev/md0 --add /dev/vdd` | Add a replacement or spare disk | The array rebuilds automatically. |
| `mdadm --grow /dev/md0 --raid-devices=3` | Add a disk to the array's active set |  |
| **Ubuntu:** `mdadm --detail --scan >> /etc/mdadm/mdadm.conf; update-initramfs -u`<br>**RHEL:** `mdadm --detail --scan >> /etc/mdadm.conf` | Assemble the array at boot |  |
| `mdadm --stop /dev/md0; mdadm --zero-superblock /dev/vdb` | Stop an array / wipe RAID metadata from a disk |  |

### Encryption (LUKS)

| Command | Description | Note / background |
| --- | --- | --- |
| `cryptsetup luksFormat /dev/vdd` | Encrypt a device | Destroys existing data; asks for a passphrase. |
| `cryptsetup open /dev/vdd secret / cryptsetup close secret` | Unlock / lock it | The unlocked device is /dev/mapper/secret; create a filesystem on it. |
| `cryptsetup luksDump /dev/vdd` | Show the LUKS header and key slots |  |
| `cryptsetup luksAddKey /dev/vdd keyfile / luksRemoveKey` | Add / remove a passphrase or key file |  |
| `secret UUID=... none (in /etc/crypttab)` | Unlock at boot | Then mount /dev/mapper/secret from /etc/fstab. |

### Disk quotas

| Command | Description | Note / background |
| --- | --- | --- |
| `UUID=... /data xfs defaults,uquota,gquota 0 0` | Enable XFS quotas (mount option) | Must be set at mount time, not remount; /home on root needs a reboot. |
| `xfs_quota -x -c 'limit bsoft=100m bhard=500m john' /dev/vda1` | Edit disk quotas for the user called john. Set a soft limit of 100 megabytes and hard limit of 500 megabytes on /dev/vda1 partition | Soft may be exceeded during a grace period; hard never. |
| `xfs_quota -x -c 'report -h' /data` | Report XFS quota usage |  |
| `UUID=... /data ext4 defaults,usrquota,grpquota 0 0; quotacheck -cugm /data; quotaon /data` | Enable ext4 quotas | Package quota. |
| `setquota -u john 100M 500M 0 0 /data / edquota john` | Set ext4 quota limits |  |
| `repquota -a / quota -u john` | Report usage / one user's quota |  |

### Network storage: NFS, SMB, iSCSI

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install nfs-kernel-server`<br>**RHEL:** `dnf install nfs-utils; systemctl enable --now nfs-server` | Install the NFS server |  |
| `/srv/share client1(rw,sync,insecure) 10.0.0.0/24(ro)  (in /etc/exports)` | Export a directory | No space between host and parentheses: "host (rw)" gives everyone rw. root_squash is the default. |
| `exportfs -r / exportfs -v` | To reexport the /etc/exports configuration / show current exports |  |
| `firewall-cmd --permanent --add-service={nfs,rpc-bind,mountd}; firewall-cmd --reload` | Open NFS in firewalld (RHEL) |  |
| **Ubuntu:** `apt install nfs-common`<br>**RHEL:** `dnf install nfs-utils` | Install the NFS client |  |
| `showmount -e server` | List a server's exports |  |
| `mount -t nfs server:/srv/share /mnt` | Mount an NFS share |  |
| `server:/srv/share /mnt nfs defaults,_netdev 0 0` | Mount NFS at boot |  |
| **Ubuntu:** `apt install cifs-utils samba`<br>**RHEL:** `dnf install cifs-utils samba` | SMB client / server packages | Samba shares are defined in /etc/samba/smb.conf; smbpasswd -a bob adds a user. |
| `mount -t cifs //server/share /mnt -o username=bob,credentials=/root/.smbcred` | Mount an SMB/Windows share |  |
| `sshfs bob@server:/data /mnt` | Mount a remote directory over SSH | fusermount -u /mnt unmounts. |
| **Ubuntu:** `apt install open-iscsi`<br>**RHEL:** `dnf install iscsi-initiator-utils` | Install the iSCSI initiator (network block device client) | Initiator name in /etc/iscsi/initiatorname.iscsi. |
| `iscsiadm -m discovery -t sendtargets -p 10.0.0.5` | Discover targets on a storage server |  |
| `iscsiadm -m node -T iqn.2026-01.com.example:disk1 -p 10.0.0.5 --login` | Log in to a target | The disk appears in lsblk; use _netdev in fstab. |
| `iscsiadm -m session / iscsiadm -m node -u` | List sessions / log out |  |
| `targetcli` | Create iSCSI targets on a server (RHEL) |  |
| `nbd-client server 10809 /dev/nbd0` | Attach a Network Block Device | modprobe nbd first. |

### Automounting

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install autofs`<br>**RHEL:** `dnf install autofs` | Install autofs | systemctl enable --now autofs. |
| `/shares /etc/auto.shares --timeout=60  (in /etc/auto.master.d/shares.autofs)` | Master map entry: a mount point and its map | Files in auto.master.d must end in .autofs. |
| `data -rw,soft server:/export/data  (in /etc/auto.shares)` | Indirect map: /shares/data mounts on access |  |
| `* -rw server:/home/&` | Wildcard map: each user's home on demand | & is replaced by the key that was looked up. |
| `/- /etc/auto.direct  +  /mnt/data -rw server:/data` | Direct map: an absolute mount point |  |
| `automount -m` | Show the maps autofs is using |  |
| `UUID=... /data xfs defaults,x-systemd.automount,x-systemd.idle-timeout=60 0 0` | Automount with systemd instead of autofs |  |

### Storage performance

| Command | Description | Note / background |
| --- | --- | --- |
| `iostat -dx 2` | I/O statistics per disk every 2 seconds | Package sysstat. %util near 100 = saturated; r_await/w_await = latency in ms. |
| `iotop -o / iotop -oPa` | Processes doing I/O now / accumulated | Needs root. |
| `pidstat -d 2` | Disk I/O per process | Package sysstat. |
| `vmstat -d / vmstat 2` | Disk counters / overall I/O wait (wa column) |  |
| `sar -d 2 5` | Historical and live disk activity |  |
| `dd if=/dev/zero of=/data/test bs=1M count=1024 oflag=direct` | Rough sequential write speed test | oflag=direct bypasses the cache. Delete the test file afterwards. |
| `fio --name=test --rw=randread --bs=4k --size=1G --filename=/data/fio` | Proper I/O benchmark | Package fio. |
| `hdparm -tT /dev/sda` | Quick read speed test |  |
| `cat /sys/block/sda/queue/scheduler` | Show the I/O scheduler | Typical: mq-deadline, none (NVMe), bfq. |

## Performance and Troubleshooting

### CPU, memory and load

| Command | Description | Note / background |
| --- | --- | --- |
| `uptime / cat /proc/loadavg` | Load averages over 1, 5 and 15 minutes | Above the CPU count means processes are queuing. |
| `top / htop / atop / btop` | Live overview of CPU, memory and processes |  |
| `vmstat 2 5` | CPU, memory, swap and I/O every 2 seconds | r = run queue, si/so = swapping, wa = waiting for I/O. |
| `mpstat -P ALL 2` | Usage per CPU core | High %iowait points to storage; %steal to an overloaded hypervisor. |
| `pidstat 2 / pidstat -r 2` | CPU / memory per process |  |
| `free -h / free --mega` | Memory usage | Read "available", not "free": spare RAM is used as cache. |
| `ps aux --sort=-%mem \| head / --sort=-%cpu` | Top memory / CPU consumers |  |
| `smem -tk` | Memory per process including shared pages |  |
| `sar -u / sar -r / sar -q` | History of CPU / memory / load | Enable collection with systemctl enable --now sysstat. |
| `nproc / lscpu` | Number of CPUs / CPU details |  |

### Tuning and resource control

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install tuned; systemctl enable --now tuned`<br>**RHEL:** `systemctl enable --now tuned` | Install / start the tuning daemon |  |
| `tuned-adm list / active / recommend` | List profiles / current profile / suggested profile |  |
| `tuned-adm profile throughput-performance` | Apply a tuning profile | Others: virtual-guest, latency-performance, powersave, balanced. |
| `systemctl set-property nginx.service CPUQuota=50% MemoryMax=512M` | Limit a service with cgroups | Persistent; uses cgroup v2. |
| `systemd-cgtop / systemd-cgls` | Live resource use per cgroup / the cgroup tree |  |
| `systemd-run --scope -p MemoryMax=1G cmd` | Run one command with a memory limit |  |
| `nice / renice / ionice / taskset` | Adjust CPU priority, I/O priority, CPU affinity | See Operations Deployment. |

### Tracing and debugging

| Command | Description | Note / background |
| --- | --- | --- |
| `strace -p <PID> / strace -f -e trace=open,read cmd` | Trace system calls of a process or command | Shows what a hung or failing program is doing. |
| `ltrace cmd` | Trace library calls |  |
| `perf top / perf record -g cmd; perf report` | CPU profiling | Package perf (RHEL) / linux-tools (Ubuntu). |
| `gdb -p <PID>` | Attach a debugger to a running process |  |
| `coredumpctl list / coredumpctl info <PID>` | List and inspect crashed program dumps |  |
| `dmesg -T \| tail -50` | Recent kernel messages | Hardware errors, OOM kills, segfaults. |
| `journalctl -p err -b` | All errors since boot |  |
| `systemctl --failed` | Units that failed |  |

### A troubleshooting checklist

| Symptom | First commands | Usual cause |
| --- | --- | --- |
| Service will not start | systemctl status svc; journalctl -xeu svc; the service's config test (nginx -t, sshd -t, apachectl configtest) | Config syntax, port in use, permissions, SELinux label or port |
| Disk full | df -h; df -i; du -h --max-depth=1 / \| sort -h; lsof +L1 | Logs, old kernels, deleted files still open |
| System slow | uptime; top; vmstat 2; iostat -dx 2 | CPU-bound process, swapping, saturated disk |
| Cannot reach a host | ip a; ip r; ping gateway; ping 8.8.8.8; dig name; ss -tulpn; firewall rules | Address, route, DNS, firewall, service not listening |
| Permission denied as root | ls -lZ; ausearch -m AVC -ts recent; lsattr | SELinux label, immutable attribute, read-only mount |
| Boot fails | Boot to rescue or emergency target; journalctl -b -1; check /etc/fstab | Broken fstab, missing driver in initramfs, bad kernel |
| Cannot log in | passwd -S user; chage -l user; faillock --user user; journalctl -t sshd | Locked or expired account, wrong shell, SSH settings |

### Backup and recovery

| Command | Description | Note / background |
| --- | --- | --- |
| `rsync -aAXH --delete /src/ /backup/` | Mirror a directory keeping ACLs, attributes and hard links | --delete removes files deleted at the source; test with -n. |
| `tar --selinux --acls --xattrs -czpf /backup/etc.tgz /etc` | Archive a directory with all metadata |  |
| `dd if=/dev/sda of=/backup/sda.img bs=4M status=progress` | Image a whole disk | Unmount or use a snapshot for a consistent copy. |
| `lvcreate -s -L 2G -n snap /dev/vg/root` | Snapshot before risky changes |  |
| **Ubuntu:** `update-initramfs -u`<br>**RHEL:** `dracut -f` | Rebuild the initramfs | See Boot Process for recovery procedures. |
