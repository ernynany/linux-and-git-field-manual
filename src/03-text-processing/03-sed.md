# sed

`sed` is a **stream editor**: it reads input one line at a time, applies your commands to each line, and prints the result. It never loads the whole file, so it handles files of any size.

```bash
sed 'COMMAND' file
sed -e 'CMD1' -e 'CMD2' file
sed -f script.sed file
command | sed 'COMMAND'
```

## Substitution — the command you will use most

```
s/PATTERN/REPLACEMENT/FLAGS
```

```bash
sed 's/old/new/' file          # FIRST occurrence on each line
sed 's/old/new/g' file         # every occurrence
sed 's/old/new/2' file         # only the 2nd occurrence on each line
sed 's/old/new/gi' file        # global, case insensitive
sed 's/old/new/w changed.txt' file    # write changed lines to a file
```

The delimiter does not have to be `/`. When the pattern contains slashes — as paths always do — change it and avoid a wall of backslashes:

```bash
sed 's/\/usr\/local\/bin/\/opt\/bin/' file      # unreadable
sed 's#/usr/local/bin#/opt/bin#' file           # much better
sed 's|/usr/local/bin|/opt/bin|' file           # also fine
```

Any character works as the delimiter. `#`, `|` and `,` are the usual choices.

## Special characters in the replacement

| Symbol | Means |
| --- | --- |
| `&` | the entire matched text |
| `\1` … `\9` | capture groups from the pattern |
| `\n`, `\t` | newline, tab |
| `\U`, `\L` | uppercase / lowercase everything that follows (GNU) |
| `\u`, `\l` | uppercase / lowercase the next character (GNU) |

```bash
sed 's/error/[&]/g' file                 # wrap matches in brackets
sed -E 's/(\w+)@(\w+)/\2 at \1/' file    # swap around the @
sed 's/.*/\U&/' file                     # uppercase every line
sed -E 's/\b(\w)/\u\1/g' file            # Title Case Every Word
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/' file   # ISO -> DD/MM/YYYY
```

## Addressing — choosing which lines

A command without an address applies to every line. With an address, only to the lines it selects.

| Address | Selects |
| --- | --- |
| `5` | line 5 |
| `5,10` | lines 5 to 10 |
| `5,$` | line 5 to the end |
| `$` | the last line |
| `/regex/` | every line matching |
| `/start/,/end/` | from the first match of `start` to the next `end` |
| `5,/regex/` | from line 5 to the next match |
| `0~3` | every third line (GNU) |
| `1~2` | odd-numbered lines (GNU) |
| `/regex/!` | lines **not** matching |

```bash
sed '3d' file                      # delete line 3
sed '2,5d' file                    # delete lines 2 to 5
sed '$d' file                      # delete the last line
sed '/^#/d' file                   # delete comment lines
sed '/^$/d' file                   # delete blank lines
sed '/^\s*#/d; /^\s*$/d' file      # both, two commands separated by ;
sed -n '10,20p' file               # print only lines 10 to 20
sed -n '/BEGIN/,/END/p' file       # print a block between two markers
sed '/debug/!d' file               # delete everything EXCEPT debug lines
sed '5,10s/old/new/g' file         # substitute only within a line range
sed '/^\[database\]/,/^\[/s/port=.*/port=5433/' app.ini   # only in one INI section
```

That last one is a genuinely useful pattern: it changes a setting **only inside one section** of an INI-style file, which a naive global substitution would get wrong.

## `-n` and `p`

By default `sed` prints every line. `-n` suppresses that, so only what you explicitly `p`rint appears. The pair is how you make `sed` behave like `grep`:

```bash
sed -n '/error/p' file             # like grep error
sed -n '5p' file                   # just line 5
sed -n '$p' file                   # just the last line
sed -n '1,10p' file                # like head -10
sed -n 's/old/new/p' file          # print ONLY the lines that changed
sed -n '/error/=' file             # print the line NUMBERS of matches
```

**`sed -n 's/old/new/p'` is the read-only twin of `sed -i 's/old/new/'`.** Run it first, every time, to see precisely which lines your edit will touch.

## Other commands

| Command | Does |
| --- | --- |
| `d` | delete the line |
| `p` | print it |
| `a\text` | append after the line |
| `i\text` | insert before the line |
| `c\text` | replace the whole line |
| `y/abc/xyz/` | transliterate characters, like `tr` |
| `q` | quit |
| `r FILE` | read a file in after this line |
| `w FILE` | write the line to a file |
| `=` | print the line number |
| `n`, `N` | load the next line |

```bash
sed '/^\[main\]/a\debug = true' app.conf        # add a line after a marker
sed '1i\#!/bin/bash' script.sh                  # insert at the top
sed '/^deprecated/c\# removed' app.conf         # replace the whole line
sed '3r extra.txt' file                         # insert a file after line 3
sed '10q' file                                  # like head -10, but stops reading
sed 'y/abc/ABC/' file                           # character translation
```

`sed '10q'` is faster than `head -10` on a huge file because it stops reading as soon as it has what it needs.

## In-place editing

```bash
sed -i 's/old/new/g' file              # edit the file itself
sed -i.bak 's/old/new/g' file          # and keep file.bak
sed -i'.orig' 's/old/new/g' *.conf     # several files, each with a backup
sed -i -e 's/a/b/' -e 's/c/d/' file    # several commands
```

**`sed -i` rewrites the file and has no undo.** Three rules:

1. Preview with `sed -n 's///p'` first.
2. Use `-i.bak` while you are learning, or on anything important.
3. Note that `-i` **replaces the file** — it creates a new inode. Hard links break, and SELinux contexts and ACLs can be lost on some versions. For system files, verify afterwards with `ls -lZ` and `getfacl`.

On macOS and BSD, `-i` requires an argument (`sed -i '' ...`). On Linux it does not. Scripts that must run on both should avoid `-i`.

## The system administration recipes

These are the `sed` commands you will actually type:

```bash
# Enable a commented-out setting
sudo sed -i 's/^#\(PermitRootLogin\).*/\1 no/' /etc/ssh/sshd_config

# Change a setting whether or not it is commented
sudo sed -i -E 's/^#?\s*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config

# Comment out a line
sudo sed -i '/^Listen 80$/s/^/#/' /etc/httpd/conf/httpd.conf

# Uncomment a line
sudo sed -i '/^#\s*Listen 8080/s/^#\s*//' /etc/httpd/conf/httpd.conf

# Delete lines matching a pattern
sudo sed -i '/^deprecated_option/d' /etc/app.conf

# Strip trailing whitespace from every line
sed -i 's/[[:space:]]*$//' file

# Remove Windows line endings
sed -i 's/\r$//' script.sh

# Replace a whole line that matches
sed -E 's/^container\.web.*Running.*24h$/SENSITIVE LINE REMOVED/' server.log

# Replace a value only inside one INI section
sed -i '/^\[server\]/,/^\[/ s/^port *=.*/port = 8443/' app.ini

# Squeeze blank lines down to one
sed -i '/^$/N;/^\n$/D' file

# Print a config without comments or blanks
sed -e 's/#.*//' -e '/^\s*$/d' /etc/ssh/sshd_config
```

The "whether or not it is commented" form — `^#?\s*Setting.*` — is the robust one, and the one worth memorising: it works on a fresh config where the line is commented out *and* on one where it has already been changed.

## Multiple files, and `find`

```bash
sed -i 's/old/new/g' /etc/app/*.conf

# Everywhere under a tree
find /srv -name '*.conf' -exec sed -i 's/old.example.com/new.example.com/g' {} +

# Only in files that actually contain it - faster and safer
grep -rl 'old.example.com' /srv --include='*.conf' | \
  xargs sed -i 's/old.example.com/new.example.com/g'
```

That `grep -rl | xargs sed -i` pairing is the standard bulk-edit idiom: `grep` finds the files worth touching, `sed` edits only those.

## Multi-line work

`sed` is line-oriented, which makes spanning lines awkward. For anything genuinely multi-line, use `awk` or `perl -0777`. But two `sed` idioms are worth knowing:

```bash
# Join every line with the next
sed 'N;s/\n/ /' file

# Operate on the whole file as one string (slurp)
sed -z 's/foo\nbar/replaced/' file

# The perl alternative, usually clearer
perl -0777 -pe 's/foo\nbar/replaced/' file
```

## Exam traps

1. **`sed -i` with no backup and no preview.** Always `sed -n 's///p'` first.
2. **`s/a/b/` changes only the first match per line.** Add `g`.
3. **BRE by default.** `sed 's/(a|b)/x/'` looks for a literal `(a|b)`. Use `-E`.
4. **Slashes in paths.** Change the delimiter to `#` or `|`.
5. **`&` in the replacement is the whole match**, not a literal ampersand. Escape it as `\&` when you want the character.
6. **`sed -i` breaks hard links and may drop SELinux context.** Check afterwards on system files.
7. **Unquoted scripts.** The shell will expand `$`, `*` and backticks. Single-quote the whole `sed` program.
