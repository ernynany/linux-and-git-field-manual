# Regular expressions

## Three flavours, and why your pattern "does not work"

Linux has three regex dialects. The same pattern behaves differently in each, and this is the single biggest source of frustration:

| Flavour | Used by | Grouping and alternation |
| --- | --- | --- |
| **BRE** — Basic | `grep`, `sed`, `vi` by default | need backslashes: `\(`, `\|`, `\{`, `\+`, `\?` |
| **ERE** — Extended | `grep -E`, `sed -E`, `awk`, `egrep` | plain: `(`, \` |
| **PCRE** — Perl-compatible | `grep -P`, `perl`, most languages | ERE plus `\d`, `\w`, `\s`, lazy quantifiers, lookaround |

```bash
# The same job, three ways
grep  'cat\|dog'  file       # BRE: escape the alternation
grep -E 'cat|dog' file       # ERE: natural
grep -P 'cat|dog' file       # PCRE
```

**The practical advice: use `-E` almost always.** `grep -E` and `sed -E` give you the syntax everyone already knows from other languages, and the backslashes disappear. Reach for `-P` only when you need `\d`, `\s` or lookahead.

## The metacharacters

| Pattern | Matches |
| --- | --- |
| `.` | any single character except newline |
| `*` | zero or more of the **preceding** item |
| `+` | one or more (ERE; `\+` in BRE) |
| `?` | zero or one (ERE; `\?` in BRE) |
| `^` | start of line |
| `$` | end of line |
| `[abc]` | any one of a, b, c |
| `[^abc]` | any character **except** a, b, c |
| `[a-z]` | a range |
| `\|` / \` | \` |
| `()` / `\(\)` | grouping and capture |
| `{n,m}` | between n and m repetitions |
| `\` | escape the next metacharacter |
| `\b` | word boundary |
| `\<` `\>` | start / end of word (GNU) |

Repetition in detail:

| Form | Meaning |
| --- | --- |
| `a*` | zero or more `a` |
| `a+` | one or more `a` |
| `a?` | zero or one `a` |
| `a{3}` | exactly three |
| `a{3,}` | three or more |
| `a{3,5}` | three to five |
| `.*` | anything, including nothing |

**`*` applies to the single item before it**, not to the whole expression. `ab*` matches `a`, `ab`, `abb`. To repeat a group, parenthesise it: `(ab)*`.

## Character classes

POSIX classes work in every flavour and are locale-aware, which matters when files contain accented characters:

| Class | Equivalent | Matches |
| --- | --- | --- |
| `[[:digit:]]` | `[0-9]` | digits |
| `[[:alpha:]]` | `[A-Za-z]` | letters |
| `[[:alnum:]]` | `[A-Za-z0-9]` | letters and digits |
| `[[:space:]]` | space, tab, newline | whitespace |
| `[[:upper:]]`, `[[:lower:]]` | `[A-Z]`, `[a-z]` | case |
| `[[:punct:]]` |  | punctuation |
| `[[:xdigit:]]` | `[0-9A-Fa-f]` | hex digits |

The PCRE shorthands, available with `grep -P`:

| Shorthand | Equals |
| --- | --- |
| `\d` | `[0-9]` |
| `\D` | `[^0-9]` |
| `\w` | `[A-Za-z0-9_]` |
| `\W` | not a word character |
| `\s` | whitespace |
| `\S` | not whitespace |

Note the double brackets: `[[:digit:]]` — the outer `[ ]` is the character class, the inner `[: :]` is the POSIX name. Writing `[:digit:]` alone matches the characters `d`, `i`, `g`, `t` and `:`, which is a classic silent bug.

## Anchors and boundaries

```bash
grep '^root' /etc/passwd          # lines STARTING with root
grep 'bash$' /etc/passwd          # lines ENDING with bash
grep '^$' file                    # empty lines
grep -v '^$' file                 # remove empty lines
grep '^#' file                    # comment lines
grep -v '^\s*#' file              # non-comments, allowing leading space
grep -E '^[[:space:]]*$' file     # blank lines (spaces or tabs only)

grep '\broot\b' file              # the WORD root, not 'rootkit'
grep -w root file                 # the same, using grep's own flag
```

The `-w` flag is simpler than word boundaries and is what exam answers usually expect.

The idiom that strips comments *and* blank lines from a config file, which you will use constantly:

```bash
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config
```

That one line turns a 150-line file with 120 comment lines into the dozen lines that actually matter. Worth an alias.

## Greedy versus lazy

Quantifiers are **greedy** by default — they match as much as possible:

```bash
echo '<b>bold</b> and <i>italic</i>' | grep -oE '<.*>'
# <b>bold</b> and <i>italic</i>        <- matched everything

echo '<b>bold</b> and <i>italic</i>' | grep -oP '<.*?>'
# <b>
# </b>
# <i>
# </i>                                 <- lazy, one tag at a time
```

Lazy quantifiers (`*?`, `+?`) are PCRE only. In ERE, achieve the same with a negated class, which is faster anyway:

```bash
grep -oE '<[^>]*>' file
```

`[^>]*` means "anything that is not a closing bracket", which cannot overshoot. **Preferring a negated character class over a lazy quantifier is the mark of someone who knows regex well.**

## Back-references and capture groups

```bash
# Find doubled words
grep -E '\b(\w+) \1\b' file

# Lines where the first and last character are the same
grep -E '^(.).*\1$' file

# Capture and reuse in sed
echo '2026-12-01' | sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/'
# 01/12/2026

# Swap two columns
sed -E 's/^([^:]+):(.*)$/\2:\1/' file
```

Groups are numbered left to right by their opening parenthesis; `\1` through `\9` refer back to them. In `sed` replacements `&` means the whole match:

```bash
sed 's/error/[&]/g' file        # wraps every 'error' in brackets
```

## Lookaround (PCRE only)

```bash
# A number followed by MB, matching only the number
grep -oP '\d+(?=MB)' file

# A number preceded by 'size: '
grep -oP '(?<=size: )\d+' file

# Lines with 'error' but NOT 'ignore'
grep -P '^(?!.*ignore).*error' file
```

Lookaround lets you match context without consuming it. It is not available in ERE, which is why `-P` exists.

## Patterns worth keeping

```bash
# IPv4 address (loose - matches 999.999.999.999 too)
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log

# IPv4, strict
grep -oE '\b((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\b'

# Email address, practical rather than RFC-perfect
grep -oE '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' file

# MAC address
grep -oE '([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2}'

# ISO date, and a timestamp
grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}'
grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}[ T][0-9]{2}:[0-9]{2}:[0-9]{2}'

# A UUID
grep -oiE '[0-9a-f]{8}-([0-9a-f]{4}-){3}[0-9a-f]{12}'

# Anything that looks like a secret - useful for an audit
grep -rniE '(password|passwd|secret|api[_-]?key|token)[[:space:]]*[=:]' /etc 2>/dev/null
```

That last one is genuinely useful in a security review, and it is a realistic exam task.

## Globs are not regexes

Worth repeating from the Essential commands chapter, because the symbols overlap with different meanings:

| Symbol | As a shell glob | As a regex |
| --- | --- | --- |
| `*` | any string | zero or more of the previous item |
| `?` | exactly one character | zero or one of the previous item |
| `.` | a literal dot | any character |
| `[abc]` | one of a, b, c | **the same** |

```bash
ls *.txt                  # glob: filenames ending .txt
grep '.*\.txt' file       # regex: the same idea, very different syntax
find . -name '*.txt'      # glob (find's -name uses glob syntax)
find . -regex '.*\.txt'   # regex (find's -regex matches the whole path)
```

## Testing a pattern before you depend on it

Always check a regex against real data before putting it in a script or an in-place edit:

```bash
# See exactly what matched, not the whole line
grep -o 'pattern' file
grep -oE 'pattern' file | sort | uniq -c | sort -rn

# Count matches
grep -c 'pattern' file

# Highlight in context
grep --color=always -n 'pattern' file | less -R

# For sed: PRINT the result before using -i
sed -E 's/old/new/g' file | diff - file
sed -n 's/old/new/p' file        # -n with /p shows only changed lines
```

That `sed -n 's///p'` form is the read-only twin for every `sed -i` command, and running it first is the habit that prevents a mangled config file.

## Exam traps

1. **BRE versus ERE.** `grep '(a|b)'` looks for a literal `(a|b)`. Add `-E`.
2. **`[:digit:]` without the outer brackets.** It must be `[[:digit:]]`.
3. **Unescaped dots.** `grep '192.168.1.1'` also matches `192x168y1z1`. Escape them: `192\.168\.1\.1`.
4. **Greedy `.*` swallowing the line.** Use `[^x]*` instead.
5. **Forgetting to quote the pattern.** The shell expands `*`, `?` and `$` before the tool sees them. Single-quote every pattern.
6. **`\d` in `grep` without `-P`.** It is not ERE; use `[0-9]` or `[[:digit:]]`.
7. **Locale affecting ranges.** `[a-z]` can include accented letters in some locales. Use `[[:lower:]]`, or set `LC_ALL=C`.
