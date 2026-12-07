# Git_Cheat_Sheet

Git commands for daily work, collaboration and recovery. Git behaves the same on every Linux distribution; only the install command differs, shown as **Ubuntu:** and **RHEL:** lines where it applies.

## Contents

1. [Git Concepts](#git-concepts)
2. [Installation and Configuration](#installation-and-configuration)
3. [Creating and Cloning Repositories](#creating-and-cloning-repositories)
4. [Staging and Committing](#staging-and-committing)
5. [Inspecting History and Changes](#inspecting-history-and-changes)
6. [Branching](#branching)
7. [Merging](#merging)
8. [Rebasing and Rewriting History](#rebasing-and-rewriting-history)
9. [Undoing Changes](#undoing-changes)
10. [Remote Repositories](#remote-repositories)
11. [Stashing](#stashing)
12. [Tags and Releases](#tags-and-releases)
13. [Debugging with Git](#debugging-with-git)
14. [Patches](#patches)
15. [Submodules, Subtrees and Worktrees](#submodules-subtrees-and-worktrees)
16. [Hooks, Attributes and Large Files](#hooks-attributes-and-large-files)
17. [Maintenance and Internals](#maintenance-and-internals)
18. [Common Workflows](#common-workflows)

## Git Concepts

Git records snapshots of a project. A change moves through three places before it is shared: you edit it in the working tree, stage it in the index, and record it in a commit. Pushing sends commits to a remote repository.

```text
working tree  --git add-->  index (staging area)  --git commit-->  local repository  --git push-->  remote
              <--git restore--                  <--git restore --staged--                  <--git fetch / pull--
```

| Term | Meaning | Note |
| --- | --- | --- |
| Repository | The project plus its full history, stored in the .git directory | Every clone is a complete repository |
| Working tree | The files you see and edit |  |
| Index (staging area) | The snapshot that the next commit will record | git add puts changes here |
| Commit | A saved snapshot with author, date, message and parent commit(s) | Identified by a SHA hash such as a1b2c3d |
| HEAD | The commit you currently have checked out | Usually points to a branch; "detached HEAD" means it points to a commit directly |
| Branch | A movable name that points to the latest commit of a line of work | main or master is the default |
| Remote | Another copy of the repository you exchange commits with | origin is the default name for where you cloned from |
| Upstream (tracking branch) | The remote branch your local branch pushes to and pulls from | git branch -vv shows it |
| Merge | Join two lines of history with a merge commit |  |
| Rebase | Replay commits on top of another base, rewriting them | Do not rebase commits others have already pulled |
| Tag | A fixed name for one commit, typically a release |  |
| HEAD~1, HEAD~2, HEAD^ | The parent, grandparent and first parent of HEAD | main~3 works for any branch |

## Installation and Configuration

### Installing

| Command | Description | Note / background |
| --- | --- | --- |
| **Ubuntu:** `apt install git`<br>**RHEL:** `dnf install git` | Install Git | git-all (Ubuntu) / git-all (RHEL) adds the GUI and extra tools. |
| `git --version` | Show the installed version |  |
| `git help commit / git commit -h / man git-commit` | Full help / short help / manual for a command |  |
| `git help -g` | List Git's concept guides (tutorial, workflows, glossary) |  |

### Identity and settings

| Command | Description | Note / background |
| --- | --- | --- |
| `git config --global user.name "Ann Lee"` | Set your name for commits | Required before the first commit. |
| `git config --global user.email ann@example.com` | Set your email for commits |  |
| `git config user.email ann@work.com` | Set a value for the current repository only | Repository settings override global ones. |
| `git config --global init.defaultBranch main` | Name the first branch of new repositories |  |
| `git config --global core.editor vim` | Choose the editor for commit messages |  |
| `git config --global pull.rebase false` | Make git pull merge (true would rebase) | Git asks you to choose until this is set. |
| `git config --global push.autoSetupRemote true` | Set the upstream automatically on the first push |  |
| `git config --global core.autocrlf input` | Convert Windows line endings to LF when committing | Use true on Windows. |
| `git config --global color.ui auto` | Coloured output |  |
| `git config --global alias.st status` | Create a shortcut: git st |  |
| `git config --global alias.lg "log --oneline --graph --all"` | Alias for a compact history graph |  |
| `git config --global credential.helper cache` | Remember HTTPS credentials for a while | store saves them in plain text; prefer SSH keys or a credential manager. |
| `git config --list --show-origin` | Show every setting and the file it comes from |  |
| `git config --get user.email / git config --unset user.email` | Read / remove one setting |  |
| `git config --global --edit` | Edit the global configuration file | Files: system /etc/gitconfig, global ~/.gitconfig, local .git/config. |

### SSH keys for remote hosting

| Command | Description | Note / background |
| --- | --- | --- |
| `ssh-keygen -t ed25519 -C "ann@example.com"` | Create an SSH key | Add the .pub key to your GitHub/GitLab account. |
| `ssh -T git@github.com` | Test SSH authentication to GitHub |  |
| `git config --global gpg.format ssh; git config --global user.signingkey ~/.ssh/id_ed25519.pub` | Sign commits with your SSH key |  |
| `git config --global commit.gpgsign true` | Sign every commit | git log --show-signature verifies them. |

## Creating and Cloning Repositories

| Command | Description | Note / background |
| --- | --- | --- |
| `git init` | Create a repository in the current directory | Creates the hidden .git directory. |
| `git init myproject` | Create a new directory with a repository in it |  |
| `git init --bare project.git` | Create a bare repository (no working tree) | Used as a shared central repository on a server. |
| `git clone https://github.com/user/repo.git` | Clone a repository over HTTPS | Sets the remote origin and checks out the default branch. |
| `git clone git@github.com:user/repo.git` | Clone over SSH |  |
| `git clone URL mydir` | Clone into a directory with another name |  |
| `git clone --branch v2.0 URL` | Clone and check out a particular branch or tag |  |
| `git clone --depth 1 URL` | Shallow clone: only the latest commit | Much faster for large histories; git fetch --unshallow gets the rest. |
| `git clone --recurse-submodules URL` | Clone including submodules |  |
| `git clone --mirror URL` | Clone every ref, for backup or migration |  |

## Staging and Committing

### Checking the state

| Command | Description | Note / background |
| --- | --- | --- |
| `git status` | Show changed, staged and untracked files | Run before every add and commit. |
| `git status -s` | Short status | Two columns: index then working tree. M modified, A added, D deleted, ?? untracked. |

### Staging

| Command | Description | Note / background |
| --- | --- | --- |
| `git add file.txt` | Stage one file |  |
| `git add *.cpp` | Stage all the files with the .cpp extension to prepare them for a future commit |  |
| `git add .` | Stage everything under the current directory |  |
| `git add -A` | Stage all changes in the repository, including deletions |  |
| `git add -u` | Stage changes to tracked files only, not new files |  |
| `git add -p` | Choose which parts (hunks) of a file to stage | y stage, n skip, s split, e edit. |
| `git add -N file` | Record that a new file will be added, without staging its content | Makes it show in git diff. |
| `git restore --staged file` | Unstage a file, keeping your edits | Older form: git reset HEAD file. |

### Committing

| Command | Description | Note / background |
| --- | --- | --- |
| `git commit` | Commit the staged changes, writing the message in the editor | First line: short summary (about 50 characters), blank line, then details. |
| `git commit -m "Message"` | Commit the files with the commit message |  |
| `git commit -am "Message"` | Stage all tracked files and commit in one step | New (untracked) files are not included. |
| `git commit --amend` | Change the last commit's message or add forgotten changes | Rewrites the commit: avoid once it is pushed. |
| `git commit --amend --no-edit` | Add staged changes to the last commit, keeping its message |  |
| `git commit --amend --author="Ann <ann@x.com>"` | Fix the author of the last commit |  |
| `git commit --allow-empty -m "Trigger build"` | Commit with no changes |  |
| `git commit --fixup a1b2c3d` | Make a commit meant to be squashed into an earlier one | Use with git rebase -i --autosquash. |
| `git commit -S -m "Message"` | Sign the commit |  |

### Moving, removing and ignoring files

| Command | Description | Note / background |
| --- | --- | --- |
| `git mv old.txt new.txt` | Rename or move a tracked file | Same as mv then git add of both paths. |
| `git rm file.txt` | Delete a file and stage the deletion |  |
| `git rm --cached file.txt` | Stop tracking a file but keep it on disk | Use after adding it to .gitignore. |
| `git rm -r --cached dir/` | Stop tracking a directory |  |
| `.gitignore` | Patterns of files Git should not track | e.g. *.log, build/, .env, !keep.log (! re-includes). |
| `.git/info/exclude` | Ignore patterns for this clone only | Not committed. |
| `git config --global core.excludesFile ~/.gitignore_global` | Ignore patterns for all your repositories |  |
| `git check-ignore -v file` | Show which ignore rule matches a file |  |
| `git ls-files / git ls-files --others --exclude-standard` | List tracked files / untracked, not ignored files |  |
| `git update-index --assume-unchanged file` | Tell Git to ignore local edits to a tracked file | --no-assume-unchanged reverses it. |

## Inspecting History and Changes

### Differences

| Command | Description | Note / background |
| --- | --- | --- |
| `git diff` | Show unstaged changes |  |
| `git diff --staged` | Show staged changes: what the next commit will contain | --cached is the same. |
| `git diff HEAD` | All changes since the last commit, staged or not |  |
| `git diff main..feature` | Compare two branches |  |
| `git diff main...feature` | Changes on feature since it branched from main | Three dots compare with the common ancestor. |
| `git diff a1b2c3d e4f5g6h -- file` | Compare one file between two commits |  |
| `git diff --stat / --name-only / --name-status` | Summary of changed files |  |
| `git diff --word-diff` | Show changed words instead of lines |  |
| `git difftool` | Open differences in a visual diff tool |  |

### History

| Command | Description | Note / background |
| --- | --- | --- |
| `git log` | Show commit history | q quits the pager. |
| `git log --oneline` | One line per commit |  |
| `git log --oneline --graph --all --decorate` | History of every branch as a graph |  |
| `git log --raw` | Check for the file modified in the latest commit | Add -1 for only the latest commit. |
| `git log -p / git log --stat` | Show each commit's diff / changed-file summary |  |
| `git log -5 / git log --since="2 weeks ago" --until=yesterday` | Limit by number or date |  |
| `git log --author="Ann"` | Commits by an author |  |
| `git log --grep="fix"` | Commits whose message matches |  |
| `git log -S "functionName"` | Commits that added or removed a string ("pickaxe") | -G takes a regex instead. |
| `git log -- path/file` | History of one file or directory | --follow tracks the file across renames. |
| `git log main..feature` | Commits on feature that are not on main |  |
| `git log --merges / --no-merges` | Only / exclude merge commits |  |
| `git log --pretty=format:"%h %an %ar %s"` | Custom format | %h short hash, %an author, %ar relative date, %s subject. |
| `git shortlog -sn` | Commit counts per author |  |
| `git show` | Show the last commit and its diff |  |
| `git show a1b2c3d / git show v1.0` | Show a commit / a tag |  |
| `git show HEAD~2:path/file` | Show a file as it was in an earlier commit |  |
| `git blame file` | Show who last changed each line, and in which commit | -L 10,20 limits lines; -w ignores whitespace. |
| `git reflog` | History of where HEAD has pointed, including deleted commits | Your safety net: find "lost" commits here. |
| `git grep "TODO"` | Search tracked files | git grep "TODO" v1.0 searches a tagged version. |
| `git describe --tags` | Name the current commit relative to the nearest tag | e.g. v1.2-5-ga1b2c3d. |

## Branching

| Command | Description | Note / background |
| --- | --- | --- |
| `git branch` | List local branches | * marks the current one. |
| `git branch -a / git branch -r` | List all / remote-tracking branches |  |
| `git branch -vv` | Show each branch's latest commit and upstream | Shows ahead/behind counts. |
| `git branch testing` | Create a branch with the name testing | Does not switch to it. |
| `git branch testing a1b2c3d` | Create a branch at a particular commit |  |
| `git switch testing / git checkout testing` | Switch to a branch | switch is the newer, branch-only command. |
| `git checkout master` | Check out to master branch |  |
| `git switch -c feature / git checkout -b feature` | Create a branch and switch to it |  |
| `git switch -c feature origin/feature` | Create a local branch from a remote branch | git switch feature does this automatically when the name exists on one remote. |
| `git switch -` | Switch back to the previous branch |  |
| `git switch --detach a1b2c3d` | Look at an old commit (detached HEAD) | Create a branch before committing there, or the commits are easily lost. |
| `git branch -m old new / git branch -m new` | Rename a branch / rename the current branch |  |
| `git branch --delete testing / git branch -d testing` | Delete the testing branch | Refuses if the branch is not merged. |
| `git branch -D testing` | Force-delete an unmerged branch | Its commits remain reachable through git reflog for a while. |
| `git branch --merged / --no-merged` | Branches already merged / not yet merged into the current one |  |
| `git branch -u origin/feature` | Set the upstream of the current branch |  |
| `git push origin --delete feature` | Delete a branch on the remote |  |

## Merging

| Command | Description | Note / background |
| --- | --- | --- |
| `git merge "branch name"` | Merge the branch to the master branch | Run it on the branch that receives the changes. |
| `git merge feature` | Merge feature into the current branch | Fast-forwards if the current branch has no new commits; otherwise creates a merge commit. |
| `git merge --no-ff feature` | Always create a merge commit | Keeps the branch visible in history. |
| `git merge --ff-only feature` | Merge only if it can fast-forward |  |
| `git merge --squash feature; git commit` | Combine all of feature's changes into one new commit |  |
| `git merge --abort` | Cancel a merge that has conflicts | Returns to the state before the merge. |
| `git merge --continue` | Finish a merge after resolving conflicts |  |
| `git status` | List conflicted files ("both modified") |  |
| `<<<<<<< HEAD ... ======= ... >>>>>>> feature` | Conflict markers in a file | Edit the file to the correct result, delete the markers, then git add it. |
| `git checkout --ours file / git checkout --theirs file` | Take one side's version of a conflicted file | During a rebase, ours and theirs are swapped. |
| `git mergetool` | Resolve conflicts in a visual tool |  |
| `git diff --name-only --diff-filter=U` | List files that still have conflicts |  |
| `git config --global rerere.enabled true` | Reuse recorded conflict resolutions | Helps when the same conflict comes back. |

## Rebasing and Rewriting History

Rebasing and amending create new commits with new hashes. Only rewrite commits that you have not shared; rewriting pushed commits forces everyone else to repair their copies.

| Command | Description | Note / background |
| --- | --- | --- |
| `git rebase main` | Replay the current branch's commits on top of main | Gives a straight history without merge commits. |
| `git rebase -i HEAD~3` | Interactively edit the last 3 commits | In the list: pick, reword, edit, squash, fixup, drop; reorder lines to reorder commits. |
| `git rebase -i --autosquash main` | Squash fixup! commits into their targets automatically |  |
| `git rebase --continue / --skip / --abort` | Continue after fixing a conflict / skip this commit / cancel |  |
| `git rebase --onto main old-base feature` | Move a branch to a new base |  |
| `git pull --rebase` | Fetch and rebase your local commits instead of merging |  |
| `git cherry-pick a1b2c3d` | Copy one commit onto the current branch | -x records the original hash in the message. |
| `git cherry-pick a1b2c3d..e4f5g6h` | Copy a range of commits | The first commit is excluded; use a1b2c3d^..e4f5g6h to include it. |
| `git cherry-pick --abort / --continue` | Cancel / continue a cherry-pick with conflicts |  |
| `git commit --amend` | Rewrite the last commit |  |
| `git push --force-with-lease` | Push rewritten history safely | Refuses if someone else pushed in the meantime; plain --force does not check. |
| `git filter-repo --path secret.txt --invert-paths` | Remove a file from all history | Separate tool (git-filter-repo); replaces the old git filter-branch. |

## Undoing Changes

| Situation | Command | Effect |
| --- | --- | --- |
| Discard edits to a file | git restore file | Back to the last committed version; the edits are lost |
| Unstage a file | git restore --staged file | Edits stay in the working tree |
| Undo the last commit, keep changes staged | git reset --soft HEAD~1 | Commit gone, index and files unchanged |
| Undo the last commit, keep changes unstaged | git reset HEAD~1 | Default (--mixed) |
| Throw away the last commit completely | git reset --hard HEAD~1 | Commit and its changes gone (recoverable via reflog) |
| Undo a pushed commit | git revert a1b2c3d | New commit that reverses it; history is not rewritten |
| Get back a deleted branch or commit | git reflog, then git switch -c rescue <hash> | Works until garbage collection removes it |

| Command | Description | Note / background |
| --- | --- | --- |
| `git restore file / git checkout -- file` | Discard uncommitted changes to a file | Cannot be undone. |
| `git restore --source=HEAD~2 file` | Restore a file from an earlier commit |  |
| `git restore --staged --worktree file` | Unstage and discard in one step |  |
| `git reset --soft HEAD~1` | Undo the last commit, keep its changes staged |  |
| `git reset HEAD~1` | Undo the last commit, keep its changes unstaged |  |
| `git reset --hard HEAD~1` | Delete the last commit and its changes | Destructive. |
| `git reset --hard origin/main` | Make the branch match the remote exactly | Discards all local commits and changes. |
| `git reset a1b2c3d -- file` | Unstage a file back to an earlier version |  |
| `git revert a1b2c3d` | Create a commit that undoes another | Safe for shared branches. |
| `git revert -m 1 <merge-hash>` | Revert a merge commit | -m 1 keeps the first parent's side. |
| `git revert --no-commit a1b2c3d..HEAD` | Revert several commits as one change |  |
| `git clean -n` | Show which untracked files would be deleted | Always run this first. |
| `git clean -fd` | Delete untracked files and directories | Add -x to remove ignored files too. |
| `git reflog / git reset --hard HEAD@{2}` | Show HEAD's history / go back to an earlier state from it |  |

## Remote Repositories

| Command | Description | Note / background |
| --- | --- | --- |
| `git remote -v` | List remotes and their URLs |  |
| `git remote add origin URL` | Add a remote |  |
| `git remote add upstream URL` | Add the original project as a second remote (for forks) |  |
| `git remote set-url origin git@github.com:user/repo.git` | Change a remote's URL | e.g. switch from HTTPS to SSH. |
| `git remote rename origin old / git remote remove old` | Rename / remove a remote |  |
| `git remote show origin` | Details of a remote: branches and tracking |  |
| `git fetch / git fetch origin` | Download new commits without changing your branches | Updates origin/* remote-tracking branches. |
| `git fetch --all --prune` | Fetch every remote and remove deleted remote branches |  |
| `git pull` | Fetch and merge the upstream branch | pull = fetch + merge (or rebase). |
| `git pull origin master` | Pull in the latest commits from the remote repository |  |
| `git pull --rebase / git pull --ff-only` | Pull by rebasing / only if it can fast-forward |  |
| `git push` | Push the current branch to its upstream |  |
| `git push origin master` | Push changes to master branch of remote repository |  |
| `git push -u origin feature` | Push a new branch and set its upstream | Afterwards a plain git push works. |
| `git push origin --all / git push origin --tags` | Push every branch / every tag |  |
| `git push --force-with-lease` | Push rewritten history safely |  |
| `git push origin --delete feature` | Delete a remote branch |  |
| `git push origin local:remote` | Push a local branch to a differently named remote branch |  |
| `git fetch upstream; git merge upstream/main` | Update a fork from the original project |  |
| `git ls-remote origin` | List the remote's branches and tags without fetching |  |

## Stashing

| Command | Description | Note / background |
| --- | --- | --- |
| `git stash` | Set uncommitted changes aside and clean the working tree | Lets you switch branches without committing. |
| `git stash push -m "wip login"` | Stash with a description |  |
| `git stash -u / git stash -a` | Also stash untracked / untracked and ignored files |  |
| `git stash push file.txt` | Stash only some files |  |
| `git stash list` | List stashes | stash@{0} is the most recent. |
| `git stash show -p stash@{1}` | Show a stash's changes |  |
| `git stash pop` | Reapply the latest stash and remove it | If it conflicts, the stash is kept. |
| `git stash apply stash@{1}` | Reapply a stash and keep it |  |
| `git stash branch newbranch` | Create a branch from a stash | Useful when the stash no longer applies cleanly. |
| `git stash drop stash@{1} / git stash clear` | Delete one / all stashes |  |

## Tags and Releases

| Command | Description | Note / background |
| --- | --- | --- |
| `git tag` | List tags | git tag -l "v1.*" filters. |
| `git tag v1.0` | Create a lightweight tag on the current commit | Just a name for a commit. |
| `git tag -a v1.0 -m "Release 1.0"` | Create an annotated tag | Stores tagger, date and message; recommended for releases. |
| `git tag -a v0.9 a1b2c3d` | Tag an earlier commit |  |
| `git tag -s v1.0 -m "Release"` | Create a signed tag | git tag -v v1.0 verifies it. |
| `git show v1.0` | Show a tag and its commit |  |
| `git push origin v1.0 / git push --tags` | Push one tag / all tags | Tags are not pushed by default. |
| `git tag -d v1.0 / git push origin --delete v1.0` | Delete a tag locally / on the remote |  |
| `git switch --detach v1.0` | Check out the code at a tag |  |
| `git archive --format=tar.gz -o release.tar.gz v1.0` | Export a tagged version as an archive | Contains files only, no .git directory. |

## Debugging with Git

| Command | Description | Note / background |
| --- | --- | --- |
| `git bisect start` | Start a binary search for the commit that introduced a bug |  |
| `git bisect bad / git bisect good v1.0` | Mark the current commit as broken / a known-good commit | Git then checks out the commit halfway between. |
| `git bisect good / git bisect bad` | Mark each commit Git checks out | Repeat until Git names the first bad commit. |
| `git bisect run ./test.sh` | Automate bisect with a test script | Exit 0 means good, 1-127 bad, 125 skip. |
| `git bisect reset` | End the bisect and return to your branch |  |
| `git blame -L 40,60 file` | Who changed lines 40 to 60 |  |
| `git log -S "text" -p` | Find the commit that added or removed some text |  |
| `git grep -n "pattern" $(git rev-list --all)` | Search every commit in history | Can be slow on large repositories. |

## Patches

| Command | Description | Note / background |
| --- | --- | --- |
| `git diff > change.patch` | Save uncommitted changes as a patch file |  |
| `git apply change.patch` | Apply a patch to the working tree | git apply --check tests it first. |
| `git format-patch -1 a1b2c3d / git format-patch main` | Turn commits into email-ready patch files | Keeps author and message. |
| `git am 0001-fix.patch` | Apply patch files as commits | git am --abort cancels. |
| `git send-email *.patch` | Email patches to a mailing list | Package git-email. |
| `git range-diff main..v1 main..v2` | Compare two versions of a patch series |  |

## Submodules, Subtrees and Worktrees

### Submodules

| Command | Description | Note / background |
| --- | --- | --- |
| `git submodule add URL libs/lib` | Include another repository at a path | Records the exact commit in .gitmodules and the index. |
| `git submodule update --init --recursive` | Fetch submodules after cloning |  |
| `git submodule update --remote` | Update submodules to their latest upstream commit |  |
| `git submodule status / git submodule foreach git pull` | Show submodule commits / run a command in each |  |
| `git submodule deinit libs/lib; git rm libs/lib` | Remove a submodule |  |

### Subtrees

| Command | Description | Note / background |
| --- | --- | --- |
| `git subtree add --prefix=libs/lib URL main --squash` | Copy another repository into a subdirectory | Simpler for users than submodules: the code is part of your repository. |
| `git subtree pull --prefix=libs/lib URL main --squash` | Update the subtree |  |

### Worktrees

| Command | Description | Note / background |
| --- | --- | --- |
| `git worktree add ../hotfix hotfix-branch` | Check out another branch in a second directory | Work on two branches at once without stashing. |
| `git worktree list / git worktree remove ../hotfix` | List / remove worktrees |  |

## Hooks, Attributes and Large Files

| Command | Description | Note / background |
| --- | --- | --- |
| `ls .git/hooks/` | Sample hook scripts | Remove .sample and make executable to enable one. |
| `.git/hooks/pre-commit` | Script run before each commit | A non-zero exit aborts the commit (e.g. run a linter). |
| `.git/hooks/commit-msg / pre-push / post-merge` | Other common hooks |  |
| `git config core.hooksPath .githooks` | Use hooks stored in the repository | Hooks in .git/hooks are not shared by cloning. |
| `git commit --no-verify` | Skip pre-commit and commit-msg hooks once |  |
| `.gitattributes (*.sh text eol=lf / *.png binary)` | Per-path settings: line endings, binary files, diff drivers |  |
| `git lfs install; git lfs track "*.iso"` | Store large files with Git LFS | Package git-lfs; commit the generated .gitattributes. |
| `git lfs ls-files / git lfs pull` | List / download LFS files |  |

## Maintenance and Internals

| Command | Description | Note / background |
| --- | --- | --- |
| `git gc` | Compress history and remove unreachable objects | Runs automatically from time to time. |
| `git maintenance start` | Schedule regular background maintenance |  |
| `git fsck` | Check the repository for corruption | --lost-found recovers dangling commits. |
| `git count-objects -vH` | Show repository size |  |
| `git prune / git reflog expire --expire=now --all` | Remove unreachable objects / expire the reflog | Makes deleted commits unrecoverable. |
| `git rev-parse HEAD / git rev-parse --short HEAD` | Print the full / short hash of a commit |  |
| `git rev-parse --show-toplevel` | Print the repository's root directory | Useful in scripts. |
| `git rev-list --count HEAD` | Count commits |  |
| `git cat-file -p a1b2c3d / git cat-file -t a1b2c3d` | Show a Git object's content / type | Types: commit, tree, blob, tag. |
| `git ls-tree HEAD` | List the files in a commit's tree |  |
| `git bundle create repo.bundle --all / git clone repo.bundle` | Pack a repository into one file / clone from it | For moving repositories without a network. |
| `git archive --format=zip -o code.zip HEAD` | Export the current files as an archive |  |

## Common Workflows

### Start a project and publish it

```bash
git init myproject && cd myproject
echo "# My project" > README.md
git add README.md
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:user/myproject.git
git push -u origin main
```

### Feature branch

```bash
git switch main && git pull               # start from the latest main
git switch -c feature/login               # new branch
# ...edit files...
git add -A && git commit -m "Add login form"
git push -u origin feature/login          # then open a pull request
# after review:
git switch main && git pull
git branch -d feature/login               # tidy up
```

### Keep a feature branch up to date

```bash
git fetch origin
git rebase origin/main                    # or: git merge origin/main
# fix any conflicts, git add the files, then:
git rebase --continue
git push --force-with-lease               # only after a rebase
```

### Fix the last commit before pushing

```bash
git add forgotten-file.txt
git commit --amend --no-edit
```
