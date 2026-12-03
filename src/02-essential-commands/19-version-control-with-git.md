# Version control with git

Git appears on the LFCS and in the RHCE ("clone a repository, add files"). It is also how you should be managing `/etc` and your playbooks at work.

## The model

Four places a file can be, and most git confusion comes from not knowing which one you are looking at:

| Place | What it is |
| --- | --- |
| **Working tree** | the actual files on disk |
| **Index** (staging area) | what will go into the next commit |
| **Local repository** | the commits in `.git/` |
| **Remote** | another copy, usually on a server |

`git add` moves changes from the working tree to the index. `git commit` moves the index into the local repository. `git push` sends commits to the remote.

## Setup

```bash
git config --global user.name  'Your Name'
git config --global user.email 'you@example.com'
git config --global init.defaultBranch main
git config --global core.editor vim
git config --list                      # everything in effect
git config --list --show-origin        # and which file each came from
```

Without `user.name` and `user.email`, `git commit` refuses to run — a common first-five-minutes failure in an exam.

## Starting a repository

```bash
git init                               # new repository here
git init --bare /srv/git/project.git   # a server-side repository with no working tree

git clone https://github.com/user/repo.git
git clone git@github.com:user/repo.git           # over SSH
git clone https://... /opt/myapp                 # into a specific directory
git clone --depth 1 https://...                  # shallow: latest commit only
git clone --branch dev https://...               # a specific branch
```

## The daily cycle

```bash
git status                    # the single most useful command
git status -s                 # short format

git add file.txt              # stage one file
git add .                     # stage everything under here
git add -A                    # stage everything, including deletions
git add -p                    # stage selected hunks interactively

git commit -m 'Add nginx vhost for staging'
git commit -am 'Fix typo'     # -a stages all TRACKED files, skipping git add
git commit --amend            # rewrite the last commit (only if unpushed)

git log
git log --oneline
git log --oneline --graph --all --decorate    # the branch picture
git log -p file.txt                           # with diffs
git log --since='2 weeks ago'
git log --author='alice'
git log --stat

git diff                      # working tree vs index
git diff --staged             # index vs last commit  (also --cached)
git diff HEAD                 # working tree vs last commit
git diff main..dev            # between branches
git diff --name-only          # just the filenames

git show HEAD                 # the last commit in full
git show abc1234:path/file    # a file as it was in that commit
```

`git log --oneline --graph --all --decorate` is worth an alias — it is the only way to see branch structure at a glance:

```bash
git config --global alias.lg "log --oneline --graph --all --decorate"
git lg
```

## Branching and merging

```bash
git branch                    # list local branches
git branch -a                 # include remote-tracking branches
git branch -v                 # with the last commit on each
git branch feature-x          # create
git switch feature-x          # move to it  (modern)
git checkout feature-x        # the same  (older, still everywhere)
git switch -c feature-x       # create and move in one step
git checkout -b feature-x     # the older equivalent

git branch -d feature-x       # delete, refusing if unmerged
git branch -D feature-x       # delete regardless
git branch -m old new         # rename

git merge feature-x           # merge into the current branch
git merge --no-ff feature-x   # always create a merge commit
git merge --abort             # back out of a conflicted merge
```

Resolving a conflict:

```bash
git merge dev
# CONFLICT (content): Merge conflict in config.yaml

git status                    # lists the conflicted files
vim config.yaml               # remove the <<<<<<< ======= >>>>>>> markers
git add config.yaml           # staging it marks it resolved
git commit                    # finish the merge
```

## Remotes

```bash
git remote -v                             # list remotes
git remote add origin https://...
git remote set-url origin git@github.com:user/repo.git
git remote remove origin

git fetch origin              # download, change nothing locally
git pull                      # fetch + merge into the current branch
git pull --rebase             # fetch + rebase - a tidier history
git push origin main
git push -u origin feature-x  # push and set upstream tracking
git push --all
git push --tags
```

`git fetch` then `git log HEAD..origin/main` is the safe way to see what is coming before you merge it.

## Undoing things

The commands people get wrong, with what each actually does:

```bash
# Discard working-tree changes to one file - IRREVERSIBLE
git restore file.txt
git checkout -- file.txt           # the older spelling

# Unstage, keeping the edits
git restore --staged file.txt
git reset HEAD file.txt            # the older spelling

# Move the branch back, keeping changes staged
git reset --soft HEAD~1
# Move back, keeping changes in the working tree  (the default)
git reset --mixed HEAD~1
# Move back and DESTROY the changes
git reset --hard HEAD~1

# Undo a commit by making a new, opposite commit - safe on shared branches
git revert abc1234

# Recover something you thought you destroyed
git reflog                         # every position HEAD has held
git reset --hard HEAD@{3}
```

**`git reset --hard` is the only genuinely destructive one**, and even then `git reflog` usually saves you, because commits survive for weeks before garbage collection. Uncommitted work is the thing that is truly gone.

The rule for shared branches: **`revert` what has been pushed, `reset` only what has not.**

## Stashing

```bash
git stash                      # shelve working-tree changes
git stash -u                   # include untracked files
git stash push -m 'wip: tls'
git stash list
git stash show -p stash@{0}
git stash pop                  # restore and remove from the stash
git stash apply                # restore but keep it stashed
git stash drop stash@{0}
git stash clear
```

## Ignoring files, and the empty-directory problem

```bash
cat > .gitignore <<'EOF'
*.log
*.swp
.env
node_modules/
__pycache__/
/build/
!important.log
EOF

git check-ignore -v somefile      # which rule is ignoring this?
git rm --cached file.txt          # stop tracking, keep on disk
git rm -r --cached .              # re-apply .gitignore to a whole repo
```

**Git does not track directories, only files.** An empty directory cannot be committed — this is an exam question. The convention is a placeholder:

```bash
mkdir logs
touch logs/.gitkeep          # or .keep - the name is only convention
git add logs/.gitkeep
git commit -m 'Add logs directory'
```

## Searching history

The RHCE-style task "find which branch contains a given string in a given file":

```bash
git grep 'pattern'                                   # in the working tree
git grep 'pattern' origin/dev4 -- config.yaml        # in one branch, one file
git grep -l 'pattern' origin/dev4 origin/dev5 -- config.yaml   # -l: names only
git grep -n 'pattern' $(git rev-list --all)          # every commit ever - slow

git log -S 'password'            # commits that ADDED or REMOVED this string
git log -G 'regex'               # commits whose diff matches a regex
git log --all --source -- path/to/file

git blame file.txt               # who last changed each line
git blame -L 10,20 file.txt

git bisect start
git bisect bad                   # this commit is broken
git bisect good v1.2             # this one was fine
# git checks out midpoints; mark each good or bad until it names the culprit
git bisect reset
```

`git log -S'string'` is the "when did this appear?" command and is worth remembering for incident work.

## Tags

```bash
git tag                         # list
git tag v1.0.0                  # lightweight
git tag -a v1.0.0 -m 'Release 1.0.0'    # annotated - prefer this
git show v1.0.0
git push origin v1.0.0
git push --tags
git tag -d v1.0.0
git checkout v1.0.0
```

## Tracking `/etc` with git

A genuinely useful production practice, and the fastest way to answer "what changed on this server?":

```bash
cd /etc
sudo git init
sudo git add -A
sudo git commit -m 'Baseline after installation'

# After any change
sudo git -C /etc add -A
sudo git -C /etc commit -m 'Enable ip_forward, open port 8080'
sudo git -C /etc log --oneline
sudo git -C /etc diff HEAD~1
```

Set `/etc/.git` to mode `700` so ordinary users cannot read shadow-file history out of it. On RHEL and Debian the packaged tool `etckeeper` does all of this properly, including hooking into `dnf`/`apt` so every package operation is committed automatically.

## Exam traps

1. **No `user.email` configured.** `git commit` fails. Set it first.
2. **Empty directories cannot be committed.** Add a `.gitkeep`.
3. **`git add` then forgetting to commit.** `git status` is staged, not saved.
4. **`git pull` on a dirty tree** fails or merges confusingly. Commit or stash first.
5. **`git checkout` is two commands in one** — switching branches and discarding file changes. Use `git switch` and `git restore` to keep them separate.
6. **`git reset --hard` on pushed commits** rewrites shared history. Use `git revert`.
7. **HTTPS clones prompt for credentials** in a non-interactive exam shell. Use SSH, or a local path.
