# Git Commands — Index

Use this table as a quick reference for categories and the main commands under each.

| Category                               | Commands                                                                               |
| -------------------------------------- | -------------------------------------------------------------------------------------- |
| Setup & configuration                  | `git config`, `git init`, `git help`, aliases (via `git config alias.*`)               |
| Getting a repo                         | `git clone`, `git init` (new vs. existing)                                             |
| Recording changes (staging & commits)  | `git add`, `git commit`, `git restore --staged`                                        |
| Inspecting state & history             | `git status`, `git diff`, `git log`, `git show`, `git blame`                           |
| Branches & tags                        | `git branch`, `git switch`, `git checkout`, `git tag`                                  |
| Integrating changes                    | `git merge`, `git rebase`, `git cherry-pick`, `git revert`                             |
| Remotes & collaboration                | `git remote`, `git fetch`, `git pull`, `git push`                                      |
| Shelving & multi-work trees            | `git stash`, `git worktree`                                                            |
| Undo & recovery                        | `git reset`, `git restore`, `git checkout`, `git reflog`                               |
| Search & debugging history             | `git grep`, `git bisect`                                                               |
| Releases & patch workflow              | `git describe`, `git archive`, `git format-patch`, `git am`, `git apply`               |
| Submodules & monorepo helpers          | `git submodule` (optionally `git subtree` if installed)                                |
| Maintenance & cleanup                  | `git gc`, `git fsck`, `git prune`, `git repack`, `git clean`, `git maintenance`        |
| Auth & signing                         | `git credential`, `git commit -S`, `git tag -s`, `git verify-commit`, `git verify-tag` |
| Low-level (plumbing) commands          | `git rev-parse`, `git cat-file`, `git ls-tree`, `git update-ref`, `git hash-object`    |
| Hooks & automation                     | Git hooks (client/server scripts in `.git/hooks`)                                      |
| Ignore & attributes (supporting files) | `.gitignore`, `.gitattributes`                                                         |


# Setup & Configuration

## `git config`

**Quick description:** Set or read Git settings (your name/email on commits, defaults like branch name, editor, colors, etc.).
Settings live in scopes: `--local` (this repo) > `--global` (your user) > `--system` (machine-wide).

> **Does this change my identity?**
>
> `git config --global user.name` / `user.email` affect **new commits you create on this machine**.
>
> They do **not** rewrite old commits and do **not** change your GitHub profile.

### Commonly used (practical)

#### Identify yourself (for new commits from this machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Verify
git config --get user.name
git config --get user.email
```

#### Good defaults (what they do & why)

* `init.defaultBranch main` — When you run `git init`, the default branch will be **main** (instead of `master`).
* `pull.rebase true` — Makes `git pull` behave as **fetch + rebase**, keeping history linear instead of auto-merge.
* `fetch.prune true` — After fetching, removes local tracking refs for **remote branches deleted** on the server.
* `color.ui auto` — Enables **colored** command output where supported (status, diff, etc.).
* `core.editor "code --wait"` — Opens **VS Code** to write commit messages; `--wait` makes Git pause until you close the editor.

Set them:

```bash
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global fetch.prune true
git config --global color.ui auto
git config --global core.editor "code --wait"
```

#### Per-repo override (use inside a repo)

Use this when a single project needs different settings (e.g., a different email for open source).

```bash
git config --local user.email "my-oss-noreply@users.noreply.github.com"
```

#### See current settings

```bash
# Effective config (merged from all scopes) + where each value comes from
git config --list --show-origin --show-scope

# Read a single value
git config --get pull.rebase
```

#### Edit config in your editor

```bash
git config -e --local   # edit .git/config (this repo)
git config -e --global  # edit ~/.gitconfig (your user)
git config -e --system  # machine-wide (admin only, rarely needed)
```

#### Optional: line endings across OSes

Only set these if you’re actually collaborating across Windows/macOS/Linux and see line-ending noise in diffs.

```bash
# Windows: convert LF -> CRLF on checkout, back to LF on commit
git config --global core.autocrlf true

# macOS/Linux: keep LF on checkout/commit; ignore CRLF
git config --global core.autocrlf input
```

# Getting a repo

## `git clone`

**Quick description:** Download a repository from a remote (GitHub/GitLab/etc.) to your machine. Sets a remote named `origin` automatically.

### Commonly used (practical)

#### Clone via SSH (preferred)

```bash
git clone git@github.com:org/repo.git   # download the repo; sets 'origin'
cd repo                                  # enter the project folder
git remote -v                            # list remote names/URLs (verify 'origin')
```

#### Clone via HTTPS (when SSH isn’t set up)

```bash
git clone https://github.com/org/repo.git  # same as above, but uses HTTPS auth
```

#### Choose a different local folder name

```bash
git clone git@github.com:org/repo.git my-repo  # clone into ./my-repo
```

---

## `git init` (new folder vs. existing folder)

**Quick description:** Make the **current folder** a new Git repository by creating a `.git` directory inside it. `git init` doesn’t create the folder; it just turns an existing folder into a repo.

> **What’s the difference?**
>
> * **New folder (new project):** You first create an empty directory, then run `git init` inside it.
> * **Existing folder (already has files):** You already have a project folder with files; you run `git init` there to start tracking them.

### Initialize a new folder (no files yet)

```bash
mkdir my-app && cd my-app                 # create and enter a new folder (shell command, not Git)
git init -b main                          # make this folder a Git repo; start branch 'main'
echo "# my-app" > README.md               # create your first file
git add -A                                # stage files for commit
git commit -m "Initial commit"            # create the first commit
```

### Initialize an existing folder (already has files)

```bash
cd path/to/existing-folder                # go to your existing project folder
git init -b main                          # make this folder a Git repo
# optional: create/edit .gitignore before staging
git add -A                                # stage current files
git commit -m "Initial commit"            # first commit of existing work
```

### Link to a remote and push (when you’re ready)

```bash
git remote add origin git@github.com:you/repo.git  # connect local repo to GitHub as 'origin'
git push -u origin main                             # push and set upstream tracking
```

# Recording changes (staging & commits)

**Mental model (the three states):**

* **Working tree** — your files on disk right now.
* **Staging area / *index*** — a snapshot you’re preparing for the next commit (think: a “shopping cart” of changes).
* **HEAD** — the last committed snapshot.

**Key moves:**

* `git add` → copy changes from **working tree → index**.
* `git restore --staged` → remove from **index → back to working tree** (keeps file content).
* `git commit` → turn **index → new commit (HEAD)**.

## `git add`

**Quick description:** Stage changes (move edits from the working tree into the staging area).

### Commonly used (practical)

```bash
git add -A                         # stage all changes (new/modified/deleted) in the repo
git add .                          # stage changes in the current directory
git add path/to/file               # stage a specific file or path
git add -p                         # interactively pick hunks to stage (review before committing)
```

## `git commit`

**Quick description:** Save the staged changes as a snapshot with a message.

### Commonly used (practical)

```bash
git commit -m "feat: add login"     # create a commit with a message
git commit                          # open your editor to write a full message (subject + body)

git commit --amend                  # replace the last commit with the current staged changes; opens editor
# Note: if the old commit was already pushed/shared, prefer creating a new commit instead of amending.
```

## `git restore --staged`

**Quick description:** Unstage files — move them from the **index (staging area)** back to “unstaged”. Your file contents stay the same on disk.

### Commonly used (practical)

````bash
git restore --staged path/to/file   # unstage a file but keep its edits in the working tree
git restore --staged .              # unstage everything
```bash
git restore --staged path/to/file   # unstage a file but keep its changes in the working tree
git restore --staged .              # unstage everything in the repo
````

---

# Inspecting state & history

## `git status`

**Quick description:** Show what’s staged, unstaged, and untracked, plus branch/ahead-behind info.

### Commonly used (practical)

```bash
git status                          # snapshot of current state; tips for next actions
```

## `git diff`

**Quick description:** Show line-by-line differences between two states (working tree, staging area/**index**, or commits).

### Commonly used (practical)

```bash
git diff                     # working tree vs index (changes NOT yet staged)
git diff --staged            # index vs HEAD (what IS staged for the next commit)
git diff HEAD                # working tree vs HEAD (all local changes, staged + unstaged)
git diff HEAD~1 HEAD         # compare two commits (previous vs last)
git diff <commit1> <commit2> # compare any two commits/refs
```

## `git log`

# Commonly used (practical)

```bash
git diff                            # unstaged changes vs HEAD (what you haven’t added yet)
git diff --staged                   # staged changes that will be committed
git diff HEAD~1 HEAD                # compare two commits (previous vs last)
git diff <commit1> <commit2>        # general form to compare any two commits/refs
```

## `git log`

**Quick description:** Browse commit history.

### Commonly used (practical)

```bash
git log                             # full history for the current branch
git log --oneline --graph --decorate  # concise graph view with branch/tag names
git log -n 10                       # last 10 commits
git log -- path/to/file             # history for a specific file/path
```

## `git show`

**Quick description:** Display details for a single commit (message, author, patch) or show a file at a given commit.

### Commonly used (practical)

```bash
git show HEAD                       # show the most recent commit
git show HEAD~2                     # show an older commit (2 back)
git show HEAD -- path/to/file       # show how a specific file looks at HEAD
```

## `git blame`

**Quick description:** Show who last changed each line of a file (when and in which commit).

### Commonly used (practical)

```bash
git blame path/to/file              # annotate each line with author and commit
git blame -L 20,60 path/to/file     # limit to a line range (e.g., lines 20–60)
```

# Branches & tags

**Mental model:**

* A **branch** is a movable pointer (name) to a commit; it moves when you commit.
* A **tag** is a named pointer to a specific commit that doesn’t move (often used for releases).

## `git branch`

**Quick description:** Create, list, or delete branches (does **not** switch your working copy).

```bash
git branch                       # list local branches
git branch -r                    # list remote-tracking branches (origin/main, etc.)
git branch feature/login         # create a new branch (stay on current branch)
git branch -d feature/login      # delete a local branch (only if fully merged)
```

## `git switch` (preferred) / `git checkout` (older)

**Quick description:** Switch branches; `switch -c`/`checkout -b` also creates a branch and moves you to it.

```bash
git switch main                  # switch to an existing branch
git switch -c feature/login      # create and switch to a new branch

# Older equivalent (still common):
git checkout main                # switch branch (older syntax)
git checkout -b feature/login    # create + switch (older syntax)
```

> Use `git restore` for restoring file content; use `switch`/`checkout` for **branches**.

## `git tag`

**Quick description:** Mark a specific commit (commonly for releases). Tags don’t move.

```bash
git tag                          # list tags
git tag -a v1.0 -m "v1.0"       # create an annotated tag on the current commit (HEAD)
git show v1.0                    # show tag details and the tagged commit
git push origin v1.0             # push a specific tag to the remote
```

---

# Integrating changes

## `git merge`

**Quick description:** Combine another branch into your current branch (keeps both histories).

```bash
git switch main                  # go to the branch you want to update
git merge feature/login          # merge that branch into main
# If there are conflicts, edit files, then:
git add <resolved-file>          # mark conflicts resolved
git commit                       # complete the merge commit
```

## `git rebase`

**Quick description:** Replay your branch’s commits on top of another branch to get a linear history.

```bash
git switch feature/login         # go to the branch that should be updated
git rebase main                  # move its commits to sit on top of 'main'
# On conflicts: fix files, then
git add <resolved-file>
git rebase --continue            # continue the rebase
# To back out entirely:
git rebase --abort               # stop and return to the previous state
```

## `git cherry-pick`

**Quick description:** Copy a specific commit onto your current branch.

```bash
git cherry-pick <commit>         # apply the changes from that single commit here
```

## `git revert`

**Quick description:** Create a new commit that undoes the effect of an earlier commit (safe for shared branches).

```bash
git revert <commit>              # make a new commit that reverses that change
```

> **Revert vs. reset:** `revert` adds a new undo commit; `reset` rewrites history (covered in Undo & recovery).

---

# Remotes & collaboration

## `git remote`

**Quick description:** Manage remote names/URLs (e.g., GitHub as `origin`).

```bash
git remote -v                               # show remote names and their URLs
git remote add origin git@github.com:you/repo.git  # add a remote named 'origin'
git remote set-url origin git@github.com:you/repo.git  # change the URL for 'origin'
```

## `git fetch`

**Quick description:** Download new commits and branches from the remote; your files don’t change.

```bash
git fetch origin                    # update remote-tracking refs (e.g., origin/main)
git fetch origin main               # fetch just 'main' from origin
```

## `git pull`

**Quick description:** Fetch **and** integrate into your current branch (merge or rebase, depending on your settings).

```bash
git pull                            # update the current branch from its upstream
# (Alternative when not tracking yet)
git pull origin main                # bring 'origin/main' into the current branch
```

## `git push`

**Quick description:** Upload your commits to the remote.

```bash
git push -u origin main             # first push: upload and set upstream tracking
git push                            # subsequent pushes (uses the tracked upstream)

git push -u origin feature/login    # publish a new branch and set upstream
```


# Shelving & multi-work trees

## `git stash`

**Quick description:** Save your uncommitted changes aside and clean the working tree; re-apply them later.

### Commonly used (practical)

```bash
git stash push -m "wip: login form"   # save tracked changes with a message; working tree becomes clean
git stash list                         # show saved stashes
git stash show -p stash@{0}            # preview what a stash contains (patch)
git stash apply                        # re-apply latest stash (keeps it on the list)
git stash pop                          # re-apply latest stash and remove it from the list
git stash drop stash@{0}               # delete a specific stash
```

## `git worktree`

**Quick description:** Check out another branch into a separate folder so you can work on multiple branches at once.

### Commonly used (practical)

```bash
git worktree list                                      # list all linked working trees
git worktree add ../feature-login feature/login        # check out existing branch into a new folder
git worktree add -b hotfix/bug ../hotfix-bug main      # create new branch from 'main' in a new folder
git worktree remove ../feature-login                   # detach/remove that extra working tree (branch stays)
```

---

# Undo & recovery

**Mental model:**

* `reset` moves the branch pointer (and optionally the index/working tree).
* `restore` discards file changes by copying content from a commit.
* `checkout` is the older, combined command; today prefer `switch`/`restore`.
* `reflog` is your time machine (records where `HEAD` and branches have been).

## `git reset`

**Quick description:** Move `HEAD` (the current branch) to another commit and optionally adjust the index/working tree.

### Commonly used (practical)

```bash
git reset --soft HEAD~1        # move HEAD back one commit; keep changes staged
git reset --mixed HEAD~1       # (default) move HEAD back; keep changes unstaged in working tree
git reset --hard HEAD~1        # move HEAD back and DISCARD those changes (dangerous)

git reset path/to/file         # unstage a file (same effect as 'git restore --staged path')
```

> **Danger:** `--hard` deletes local changes. Use only when you’re sure.

## `git restore`

**Quick description:** Discard local file changes or restore file content from a commit.

### Commonly used (practical)

```bash
git restore path/to/file                # discard unstaged changes in that file
git restore .                           # discard all unstaged changes in the repo (careful)
git restore --source=HEAD~1 path/to/file  # bring a file back from a specific commit
```

## `git checkout` (older syntax)

**Quick description:** Older command used both for switching branches and restoring files. Prefer `git switch`/`git restore` now, but you’ll still see this in docs/scripts.

### Commonly used (practical)

```bash
git checkout main                # switch branches (older equivalent of 'git switch main')
git checkout <commit> -- path    # restore a file from a specific commit (older style)
```

## `git reflog`

**Quick description:** Show where `HEAD`/branches pointed over time; lets you recover lost commits/branches.

### Commonly used (practical)

```bash
git reflog                              # list recent HEAD positions with timestamps
git checkout -b recover HEAD@{2}        # create a branch at a previous position to recover work
```

---

# Search & debugging history

## `git grep`

**Quick description:** Fast text search across tracked files in the repo.

### Commonly used (practical)

```bash
git grep "TODO"                     # search for TODO across the repo
git grep -n "handler"               # include line numbers
git grep -n "useEffect" -- "*.tsx"  # limit by glob pattern
```

## `git bisect`

**Quick description:** Binary-search the commit history to find the first commit that introduced a bug.

### Commonly used (practical)

```bash
git bisect start                     # begin a bisect session
git bisect bad                       # mark current commit as bad (bug present)
git bisect good v1.2.3               # mark a known-good commit (tag, branch, or hash)
# Git checks out a midpoint; run your test, then mark:
git bisect good                      # or 'git bisect bad' depending on the result
# Repeat until Git prints the first bad commit:
git bisect reset                     # end session and return to your original branch
```

# Shelving & multi-work trees

## `git stash`

**Quick description:** Save your uncommitted changes aside and clean the working tree; re-apply them later.

### Commonly used (practical)

```bash
git stash push -m "wip: login form"   # save tracked changes with a message; working tree becomes clean
git stash list                         # show saved stashes
git stash show -p stash@{0}            # preview what a stash contains (patch)
git stash apply                        # re-apply latest stash (keeps it on the list)
git stash pop                          # re-apply latest stash and remove it from the list
git stash drop stash@{0}               # delete a specific stash
```

## `git worktree`

**Quick description:** Check out another branch into a separate folder so you can work on multiple branches at once.

### Commonly used (practical)

```bash
git worktree list                                      # list all linked working trees
git worktree add ../feature-login feature/login        # check out existing branch into a new folder
git worktree add -b hotfix/bug ../hotfix-bug main      # create new branch from 'main' in a new folder
git worktree remove ../feature-login                   # detach/remove that extra working tree (branch stays)
```

---

# Undo & recovery

**Mental model:**

* `reset` moves the branch pointer (and optionally the index/working tree).
* `restore` discards file changes by copying content from a commit.
* `checkout` is the older, combined command; today prefer `switch`/`restore`.
* `reflog` is your time machine (records where `HEAD` and branches have been).

## `git reset`

**Quick description:** Move `HEAD` (the current branch) to another commit and optionally adjust the index/working tree.

### Commonly used (practical)

```bash
git reset --soft HEAD~1        # move HEAD back one commit; keep changes staged
git reset --mixed HEAD~1       # (default) move HEAD back; keep changes unstaged in working tree
git reset --hard HEAD~1        # move HEAD back and DISCARD those changes (dangerous)

git reset path/to/file         # unstage a file (same effect as 'git restore --staged path')
```

> **Danger:** `--hard` deletes local changes. Use only when you’re sure.

## `git restore`

**Quick description:** Discard local file changes or restore file content from a commit.

### Commonly used (practical)

```bash
git restore path/to/file                # discard unstaged changes in that file
git restore .                           # discard all unstaged changes in the repo (careful)
git restore --source=HEAD~1 path/to/file  # bring a file back from a specific commit
```

## `git checkout` (older syntax)

**Quick description:** Older command used both for switching branches and restoring files. Prefer `git switch`/`git restore` now, but you’ll still see this in docs/scripts.

### Commonly used (practical)

```bash
git checkout main                # switch branches (older equivalent of 'git switch main')
git checkout <commit> -- path    # restore a file from a specific commit (older style)
```

## `git reflog`

**Quick description:** Show where `HEAD`/branches pointed over time; lets you recover lost commits/branches.

### Commonly used (practical)

```bash
git reflog                              # list recent HEAD positions with timestamps
git checkout -b recover HEAD@{2}        # create a branch at a previous position to recover work
```

---

# Search & debugging history

## `git grep`

**Quick description:** Fast text search across tracked files in the repo.

### Commonly used (practical)

```bash
git grep "TODO"                     # search for TODO across the repo
git grep -n "handler"               # include line numbers
git grep -n "useEffect" -- "*.tsx"  # limit by glob pattern
```

## `git bisect`

**Quick description:** Binary-search the commit history to find the first commit that introduced a bug.

### Commonly used (practical)

```bash
git bisect start                     # begin a bisect session
git bisect bad                       # mark current commit as bad (bug present)
git bisect good v1.2.3               # mark a known-good commit (tag, branch, or hash)
# Git checks out a midpoint; run your test, then mark:
git bisect good                      # or 'git bisect bad' depending on the result
# Repeat until Git prints the first bad commit:
git bisect reset                     # end session and return to your original branch
```

# Releases & patch workflow

## `git describe`

**Quick description:** Print a human‑readable name for the current commit, based on the most recent tag (e.g., `v1.4-3-gabc1234`). Handy for build/version strings.

### Commonly used (practical)

```bash
git describe --tags --always   # show nearest tag + commits since + abbrev SHA; fallback to SHA if no tags
```

## `git archive`

**Quick description:** Create a tar/zip snapshot of the repo **without** the `.git` folder (good for source releases).

### Commonly used (practical)

```bash
git archive --format=zip -o release.zip HEAD        # zip of current checkout
git archive --prefix=proj-1.0/ -o proj-1.0.tar.gz v1.0  # tar.gz of tag v1.0 with a top-level folder
```

## `git format-patch`

**Quick description:** Generate `.patch` files from commits (for email/code-review workflows).

### Commonly used (practical)

```bash
git format-patch -1                    # patch for the last commit
git format-patch main..feature/login   # patches for commits on feature not in main
```

## `git am`

**Quick description:** Apply mail-format patches **as commits** (reads `git format-patch` output or mbox mailboxes).

### Commonly used (practical)

```bash
git am 0001-some-change.patch         # apply and create a commit with original author/message
```

## `git apply`

**Quick description:** Apply a patch to the working tree (does **not** create a commit by itself).

### Commonly used (practical)

```bash
git apply changes.patch               # apply patch to files; review and commit afterward
```

> Use `git am` when you want commits preserved (author/date/message). Use `git apply` for a quick local patch.

---

# Submodules & monorepo helpers

## `git submodule`

**Quick description:** Embed another Git repo inside your repo at a path; your repo tracks a specific commit of the submodule.

### Commonly used (practical)

```bash
git submodule add https://github.com/org/lib.git libs/lib     # add a submodule at libs/lib
git submodule update --init --recursive                       # after clone: fetch and check out submodules
git submodule status                                          # show submodule paths and pinned SHAs
# Update a submodule to a new commit:
cd libs/lib && git fetch && git checkout <new-sha-or-tag> && cd -
git add libs/lib && git commit -m "chore(submodule): bump lib"
```

> Submodules track commits, not branches. When you update the submodule, commit the new pointer in the parent repo.

### Optional: `git subtree` (if available)

**Quick description:** Vendor another repo into a subdirectory without submodule pointers.

```bash
git subtree add --prefix=packages/lib https://github.com/org/lib.git main --squash
# later
git subtree pull --prefix=packages/lib https://github.com/org/lib.git main --squash
```

---

# Maintenance & cleanup

## `git gc`

**Quick description:** Clean up and optimize the repo (prune unreachable objects, pack files). Usually runs automatically.

### Commonly used (practical)

```bash
git gc    # run garbage collection now
```

## `git fsck`

**Quick description:** Verify the integrity of Git objects and references (detect corruption).

### Commonly used (practical)

```bash
git fsck  # check repo health; prints issues if found
```

## `git prune`

**Quick description:** Remove unreachable objects. Typically invoked by `git gc`; rarely used directly.

### Commonly used (practical)

```bash
git prune  # remove objects not reachable from any refs (advanced; usually let gc handle this)
```

## `git repack`

**Quick description:** Pack loose objects to save space and speed up operations.

### Commonly used (practical)

```bash
git repack -d  # repack objects and delete redundant packs
```

## `git clean`

**Quick description:** Delete **untracked** files/dirs from the working tree.

### Commonly used (practical)

```bash
git clean -n        # dry run — show what would be removed (safe)
git clean -fd       # remove untracked files (-f) and dirs (-d)
```

> **Danger:** `git clean -fd` deletes files permanently. Always run `-n` first.

## `git maintenance`

**Quick description:** Run or schedule background maintenance tasks (modern wrapper around gc and friends).

### Commonly used (practical)

```bash
git maintenance run    # run maintenance tasks now
git maintenance start  # enable background maintenance for this repository
git maintenance stop   # disable it
```

# Auth & signing

## `git credential`

**Quick description:** Configure how Git stores/recalls credentials (username/password or tokens). You usually set a **credential helper**; you rarely run `git credential` directly.

### Commonly used (practical)

```bash
# Choose a helper (pick the one for your OS):
git config --global credential.helper manager     # Windows (Git Credential Manager)
# or
git config --global credential.helper osxkeychain # macOS Keychain
# or (plain-text file; avoid on shared machines)
git config --global credential.helper store

# Clear cached credentials for the current repo (helper-dependent):
git credential-cache exit  # if using 'cache'; otherwise remove via OS keychain/manager
```

---

### Commit/Tag signing — setup (pick one)

#### Option A: SSH-based signing (simple)

```bash
git config --global gpg.format ssh
# point to your public key (ed25519 recommended)
git config --global user.signingkey "$(cat ~/.ssh/id_ed25519.pub)"
git config --global commit.gpgsign true  # sign commits by default
```

#### Option B: GPG-based signing (classic)

```bash
# find your key ID
gpg --list-secret-keys --keyid-format=long
# tell Git which key to use (replace KEYID)
git config --global user.signingkey KEYID
git config --global commit.gpgsign true  # sign commits by default
```

> You can also sign **only when needed** by adding `-S` to specific commands.

## `git commit -S`

**Quick description:** Create a **signed** commit (cryptographic signature attached).

### Commonly used (practical)

```bash
git commit -S -m "feat: add login form"   # sign this commit
```

## `git tag -s`

**Quick description:** Create a **signed** tag (commonly for releases).

### Commonly used (practical)

```bash
git tag -s v1.2.0 -m "v1.2.0"   # signed, annotated tag
```

## `git verify-commit` / `git verify-tag`

**Quick description:** Verify the cryptographic signature on a commit or tag.

### Commonly used (practical)

```bash
git verify-commit <commit>
git verify-tag v1.2.0
```

> Verification succeeds if the signature matches a trusted key (SSH public key or GPG key you’ve marked as trusted).

---

# Low-level (plumbing) commands

> These are building blocks used by scripts and advanced workflows. Great for inspecting the object database when you need to understand “what Git is really doing.”

## `git rev-parse`

**Quick description:** Resolve names (refs) to SHAs; print paths and other details.

### Commonly used (practical)

```bash
git rev-parse HEAD            # full SHA of the current commit
git rev-parse --short HEAD    # abbreviated SHA
git rev-parse --show-toplevel # absolute path to the repo root
```

## `git cat-file`

**Quick description:** Inspect Git objects (commit/tree/blob) by SHA.

### Commonly used (practical)

```bash
git cat-file -t HEAD          # type of object (commit)
git cat-file -p HEAD          # pretty-print the commit content
# show a blob’s contents by SHA
git cat-file -p <blob-sha>
```

## `git ls-tree`

**Quick description:** List the contents of a tree (directory) at a given commit.

### Commonly used (practical)

```bash
git ls-tree --name-only HEAD          # file names at HEAD’s root
git ls-tree -r --name-only HEAD src/  # files under src/ recursively at HEAD
```

## `git update-ref`

**Quick description:** Move or create references (like `refs/heads/main`) — low-level way to retarget branches/tags.

### Commonly used (practical)

```bash
# Point 'refs/heads/dev' at a specific commit (advanced; be careful)
git update-ref refs/heads/dev <commit-sha>
```

## `git hash-object`

**Quick description:** Compute the SHA for content and optionally store it in the object database.

### Commonly used (practical)

```bash
echo "hello" | git hash-object -w --stdin   # write blob; print its SHA
```

---

# Hooks & automation

**What they are:** Scripts that run on certain Git events. Client-side hooks live in `.git/hooks/` and run locally (e.g., before a commit or push). Server-side hooks run on a Git server (in bare repos).

**Where they live:** `.git/hooks/` contains sample files (e.g., `pre-commit.sample`). Rename to remove the `.sample` suffix and make executable.

## Common client-side hooks

### `pre-commit` — run checks before a commit is created

```bash
# .git/hooks/pre-commit (make executable: chmod +x .git/hooks/pre-commit)
#!/usr/bin/env bash
set -e
# format or lint
npm run lint --silent 2>/dev/null || true
# prevent committing TODOs
if git grep -n "TODO" -- . ':!*.md' >/dev/null; then
  echo "\n✖ Found TODOs. Commit aborted." >&2
  exit 1
fi
```

### `commit-msg` — validate the commit message

```bash
# .git/hooks/commit-msg (chmod +x .git/hooks/commit-msg)
#!/usr/bin/env bash
msgfile="$1"
subject=$(head -n1 "$msgfile")
if [ ${#subject} -gt 72 ]; then
  echo "✖ Subject line too long (>${72})." >&2
  exit 1
fi
```

### `pre-push` — run tests before pushing

```bash
# .git/hooks/pre-push (chmod +x .git/hooks/pre-push)
#!/usr/bin/env bash
set -e
npm test --silent 2>/dev/null || true
```

> Tip: To share hooks with your team, manage them in the repo (e.g., `./hooks/`) and set:

```bash
git config core.hooksPath hooks
```

> Popular managers: **Husky** (JS) and **pre-commit** (Python). They help version hooks and keep them consistent across machines.

# Ignore & attributes (supporting files)

These aren’t Git *commands* — they’re repo files that influence how Git treats paths.

* **`.gitignore`** tells Git which **untracked** files to ignore.
* **`.gitattributes`** attaches **attributes/behaviors** to paths (text/binary, diff/merge rules, export, LFS, etc.).

---

## `.gitignore`

**Quick description:** Patterns for files/folders Git should ignore **if they’re not tracked yet** (build outputs, OS junk, env files, etc.).

> If a file is already tracked, adding it to `.gitignore` won’t stop tracking it. Use `git rm --cached <file>` once, then commit.

### Commonly used (practical)

```gitignore
# OS and editor noise
.DS_Store
Thumbs.db
*.swp
.idea/
.vscode/

# Dependencies & build outputs
node_modules/
dist/
build/
*.log

# Environment & secrets (store real secrets in a proper secret manager)
.env
.env.*
```

#### Global ignore file (applies to all your repos)

```bash
# set up once
git config --global core.excludesfile ~/.gitignore_global
```

Example `~/.gitignore_global`:

```gitignore
.DS_Store
Thumbs.db
*.swp
```

#### Useful checks

```bash
git status --ignored          # show ignored files as well
git check-ignore -v path/file # why a path is ignored and which rule matched
```

#### Stop tracking a file that should be ignored

```bash
git rm --cached path/file     # remove from index only; keep file locally
```

---

## `.gitattributes`

**Quick description:** Map patterns to attributes that control text normalization, diff/merge behavior, binary detection, exports, and filters (e.g., Git LFS).

### Commonly used (practical)

```gitattributes
# Normalize text files so they commit with LF and diff cleanly across OSes
* text=auto

# Mark binary files (don’t try to show diffs)
*.png binary
*.jpg binary
*.pdf binary

# Use Git LFS for large/binary assets (requires LFS set up in the repo)
*.psd filter=lfs diff=lfs merge=lfs -text

# Improve diffs for specific formats (example: treat lockfiles as text but simple diffs)
package-lock.json text

# Exclude paths from source archives (git archive)
docs/drafts/ export-ignore

# Substitute keywords on archive (helpful for embedding version info)
VERSION.txt export-subst
```

#### Inspect which attributes apply

```bash
git check-attr -a -- path/to/file
```

**Tips**

* Keep `.gitignore` and `.gitattributes` **tracked** at the repo root so everyone gets the same behavior.
* Use a **global** ignore for personal/editor/OS files; keep project‑specific ignores in the repo.
* Prefer `.gitattributes` for cross‑OS text normalization rather than per‑user config so the rule is consistent for all contributors.
