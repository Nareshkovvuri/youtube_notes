# 🎮 Git: The Complete Fun Guide
### From "What is a Commit?" to "I Actually Know What I'm Doing"

> **Who this is for:** Someone who has heard "just push it to main" and smiled while having zero idea what that means.
> **Promise:** You'll understand Git deeply AND have fun doing it.
> **Vibe:** Senior dev explaining it over coffee + video game save points + a tiny bit of chaos.

---

```
⚡ QUICK STAT:
   Git was created by Linus Torvalds in 2005 in 10 DAYS
   because he was frustrated with existing tools.
   He named it "git" which is British slang for "unpleasant person."
   He said: "I'm an egotistical bastard, so I name all my projects after myself.
   First Linux, now git."
```

---

# 📚 TABLE OF CONTENTS

1. [The Problem Git Solves — The Horror Story](#1-the-problem-git-solves)
2. [What Git Actually Is — No Fluff](#2-what-git-actually-is)
3. [Installing and Configuring Git](#3-installing-and-configuring-git)
4. [The Git Mental Model — The ONE Thing to Understand](#4-the-git-mental-model)
5. [Your First Repository](#5-your-first-repository)
6. [git status — Your Best Friend Forever](#6-git-status)
7. [git add — The Staging Area Explained](#7-git-add)
8. [git commit — Saving a Snapshot Forever](#8-git-commit)
9. [git log — The Time Machine](#9-git-log)
10. [git diff — The Detective Tool](#10-git-diff)
11. [Undoing Things — The Panic Room](#11-undoing-things)
12. [Branches — Parallel Universes](#12-branches)
13. [Merging — Bringing the Universe Back Together](#13-merging)
14. [.gitignore — The Secret Keeper](#14-gitignore)
15. [Common Beginner Mistakes — Learn From Pain](#15-common-beginner-mistakes)
16. [Mental Model Summary](#16-mental-model-summary)
17. [Full Cheat Sheet](#17-full-cheat-sheet)
18. [Hands-On Exercises](#18-hands-on-exercises)
19. [What's Next — The Road Ahead](#19-whats-next)


# 1. The Problem Git Solves

## 😱 Horror Story #1: The File Naming Nightmare

You've seen this on your own computer:

```
assignment.docx
assignment_final.docx
assignment_final2.docx
assignment_FINAL_v2.docx
assignment_FINAL_v2_AJAY.docx
assignment_FINAL_v2_AJAY_reviewed.docx
assignment_USE_THIS_ONE.docx
assignment_USE_THIS_ONE_actually.docx
```

Now imagine this with:
- 10,000 lines of code
- 500 files
- 8 developers
- All working at the same time
- On Friday afternoon before a deadline

```
💀 This is how projects died before Git.
```

## 😱 Horror Story #2: "Who Broke It?"

```
Monday morning. Production is down. Error everywhere.
CEO is angry. Users are tweeting.

Developer A: "I didn't change anything"
Developer B: "My code was fine yesterday"
Developer C: "I just changed one tiny line"
Developer D: (on vacation, phone off)

Nobody knows what changed.
Nobody knows who changed it.
Nobody knows when it changed.
It takes 3 days to find a 3-line bug.
```

## ✅ What Git Gives You Instead

```
Git = Time Machine + Collaboration Superpower + Safety Net + Blame Tool
```

Specifically:
```
✅ Complete history of EVERY change ever made — forever
✅ WHO made each change (with their name and email)
✅ WHEN they made it (exact timestamp)
✅ WHY they made it (the commit message)
✅ Ability to instantly jump back to any moment in history
✅ Multiple people editing the same file without overwriting each other
✅ Experiment freely — you can ALWAYS undo
✅ "Who broke this?" — answered in 10 seconds
```

> 🎯 **One Sentence:** Git is a **time machine for your code** that also lets 100 people edit the same project without chaos.

---

# 2. What Git Actually Is

Most tutorials skip this. That's why people stay confused forever.

## Git is NOT GitHub

```
Git    = The tool (runs on your computer)
GitHub = A website that hosts Git repositories online

Git existed for years before GitHub.
You can use Git with zero internet connection.
GitHub, GitLab, Bitbucket are all just websites
that store your Git history online.
```

## Git is NOT a Backup Tool

Dropbox, Google Drive = automatically syncs everything, constantly.
Git = You manually decide what to save and when, with a description of what you did.

## Git is NOT a File Sync Tool

Git doesn't continuously watch your folder. It only does something when you run Git commands.

## So What IS Git?

**Git is a program that:**
1. Watches a folder you tell it to watch
2. Tracks changes to files inside that folder
3. Lets you save snapshots of those changes with descriptions
4. Lets you jump between snapshots
5. Lets you work on multiple versions simultaneously (branches)
6. Lets you combine different people's work (merge)

## 🔬 How Git Stores Data (The Secret Most People Don't Know)

Most people think Git saves full copies of files for each version. **Wrong.**

```
❌ Wrong mental model:
Commit 1: [full copy of file A] [full copy of file B]
Commit 2: [full copy of file A] [full copy of file B — updated]
Commit 3: [full copy of file A — updated] [full copy of file B — updated]
(massive storage waste)

✅ Correct mental model:
Commit 1: file A = "Hello World"
Commit 2: file A unchanged (pointer to commit 1), file B += line 5
Commit 3: file A += line 3, file B unchanged (pointer to commit 2)
(stores only what changed)
```

Git stores **snapshots of differences (diffs)**. Only the changes get stored. This makes Git incredibly fast and space-efficient.

## 🧱 Git's Four Internal Building Blocks

Git has four types of objects in its database (`.git/objects/`):

| Object | What it is | Analogy |
|--------|-----------|---------|
| **blob** | The contents of one file | A document |
| **tree** | A directory listing (points to blobs) | A folder |
| **commit** | A snapshot (points to a tree + parent commit + message) | A photo in an album |
| **tag** | A named pointer to a commit | A sticky note on a photo |

Every object gets a **SHA-1 hash** — a 40-character fingerprint like:
```
a3f8c21d4b6e8f2a5c9d7b3e1f4a6c8e2b5d7fa
```

> 🧠 **Why hashes matter:** The hash is computed from the CONTENT. If even one character changes, the hash changes completely. This is how Git guarantees your history was never corrupted or tampered with.

---

# 3. Installing and Configuring Git

## Check if Git is Already Installed

```bash
git --version
```

✅ Output if installed:
```
git version 2.43.0
```

❌ Output if not:
```
command not found: git
```

**Install it:**
- **Mac:** `brew install git` or `xcode-select --install`
- **Ubuntu/Debian:** `sudo apt install git`
- **Windows:** Download from [git-scm.com](https://git-scm.com)

---

## 🪪 One-Time Setup — Tell Git Who You Are

```bash
git config --global user.name "Ajay Kumar"
git config --global user.email "ajay@example.com"
```

**Why?** Every single commit you make gets stamped with your name and email. Like signing every page of a contract. Without this, Git works but your commits are unlabeled.

```bash
# Set your preferred code editor
git config --global core.editor "code --wait"   # VS Code ← recommended
git config --global core.editor "nano"           # Nano (easiest for beginners)
git config --global core.editor "vim"            # For people who enjoy pain

# Set default branch name to 'main'
git config --global init.defaultBranch main
```

## ✅ Verify Your Config

```bash
git config --global --list
```

Output:
```
user.name=Ajay Kumar
user.email=ajay@example.com
core.editor=code --wait
init.defaultBranch=main
```

## 🗂️ Where is This Stored?

```bash
cat ~/.gitconfig
```

It's just a plain text file:
```ini
[user]
    name = Ajay Kumar
    email = ajay@example.com
[core]
    editor = code --wait
[init]
    defaultBranch = main
```

You can edit it directly if you want — no magic here.

## 🏗️ Three Levels of Config (Priority Order)

```
Level 1: --system   → all users on this computer  (/etc/gitconfig)
Level 2: --global   → just you                     (~/.gitconfig)      ← we use this
Level 3: --local    → one specific repo             (.git/config)

Lower number = lower priority.
Local overrides Global, which overrides System.
```

So you can have global settings for all projects but override them for specific repos:
```bash
# Override email just for work projects
cd ~/work/company-project
git config --local user.email "ajay@company.com"
```

---

# 4. The Git Mental Model

> ⭐ **This is the most important section. Everything else is just remembering commands.**
> If you get this section, Git will make sense forever.

## 🏠 The Three Areas — Your Apartment Analogy

Imagine your apartment:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                   │
│   🛋️ LIVING ROOM          📦 HALLWAY           🏛️ MUSEUM         │
│   (Working Directory)     (Staging Area)       (Repository)      │
│                                                                   │
│   Where you actually      Where you put         Permanent        │
│   live and make           things before         collection.      │
│   a mess.                 packing them.         Can't undo.      │
│                                                                   │
│   Your code files         git add →             git commit →     │
│   as you edit them        "I want to            "This is now     │
│                           include this"         saved forever"   │
│                                                                   │
│   ◄──── git restore ────                                         │
│                           ◄─── git restore --staged ────         │
└─────────────────────────────────────────────────────────────────┘
```

### Area 1 — Working Directory (The Living Room)
This is your normal folder with your files. Where you edit code in VS Code. Git watches it but hasn't saved anything yet. You can make as much mess as you want here — nothing is committed.

### Area 2 — Staging Area / Index (The Hallway)
This is a waiting room between your edits and your permanent history. You **explicitly choose** what goes in here with `git add`. You can add some files but not others. You can add some lines from a file but not all of them.

**Why does staging exist?**
Imagine you fixed a bug AND added a feature in the same session. Without staging, you'd have to commit them together as one messy blob. With staging, you pick exactly what goes into each snapshot. Clean, meaningful history.

### Area 3 — Repository (.git/) (The Museum)
The permanent record. Once a commit goes here, it's recorded in history. This is Git's actual database living in `.git/objects/`.

---

## 📷 The Photography Analogy (Even Simpler)

```
WORKING DIRECTORY = The scene in front of you (chaotic reality, work in progress)

STAGING AREA      = Looking through your camera viewfinder, choosing the frame
                    (git add = "yes, include this in the photo")

COMMIT            = Taking the photo and putting it in the album permanently
                    (git commit = "click — this moment is saved forever")
```

You might have 20 things happening in the scene, but you only photograph 5. You're the director.

---

## 🚦 File States — The Four Possibilities

Every file in your repo is always in one of these states:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                   │
│   UNTRACKED          UNMODIFIED         MODIFIED        STAGED   │
│   Git has never  →   Git knows it   →   You changed  →  Ready   │
│   seen this file     nothing changed    it             to commit │
│                                                                   │
│        git add ──────────────────────────────────────►          │
│                                                                   │
│                       git restore ◄─────────────────────         │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

```
Untracked  = Brand new file Git doesn't know about
Unmodified = Git knows it, nothing changed since last commit
Modified   = Git knows it, you changed it, not yet staged
Staged     = Changed + ready to go into the next commit
```

---

# 5. Your First Repository

## 🏗️ Create and Initialize

```bash
mkdir my-project
cd my-project
git init
```

Output:
```
Initialized empty Git repository in /Users/ajay/my-project/.git/
```

**What happened?** Git created a `.git/` hidden folder. That folder IS your entire Git database.

```bash
ls -la
# You see .git listed

ls .git/
# HEAD    config    description    hooks/    info/    objects/    refs/
```

> 🔥 **Golden Rule:** Never touch `.git/` manually. If you delete it, your entire Git history for this project is gone. The files survive, but all the history disappears.

## 🧭 What is HEAD?

```bash
cat .git/HEAD
```

Output:
```
ref: refs/heads/main
```

`HEAD` is a pointer that answers the question: **"Where am I right now?"**

It points to your current branch, which points to the latest commit on that branch. Like a "YOU ARE HERE" marker on a mall map.

```
HEAD → main → Commit C → Commit B → Commit A
        ↑
   (your current branch)
```

When you switch branches, HEAD moves with you:
```
git checkout feature
HEAD → feature → Commit X → Commit B → Commit A
```

---

# 6. git status

> 🏆 `git status` is the command you'll type more than ALL others combined. Run it constantly. Before committing. After committing. When confused. Always.

## The Basics

```bash
git status
```

**Example — fresh repo, one new file:**
```
On branch main             ← which branch you're on

No commits yet             ← nothing saved yet

Untracked files:           ← Git sees this file but isn't tracking it
  (use "git add ..." to include in what will be committed)
        README.md          ← the untracked file

nothing added to commit but untracked files present
```

**Example — after some changes:**
```
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:          ← STAGED (will go into next commit)
  (use "git restore --staged ..." to unstage)
        new file: login.html      ← new staged file
        modified: README.md       ← existing file, changes staged

Changes not staged for commit:    ← MODIFIED but NOT staged
  (use "git add ..." to update what will be committed)
  (use "git restore ..." to discard changes)
        modified: styles.css      ← changed but not staged yet

Untracked files:                  ← Git doesn't know about these
  (use "git add ...")
        node_modules/             ← shouldn't commit this (use .gitignore)
```

**Reading this output:**
- `Changes to be committed` = staging area (green zone, ready to commit)
- `Changes not staged` = working directory changes (yellow zone, not ready)
- `Untracked files` = Git has never seen these (red zone, ignored unless you add)

## Short Status (for the impatient)

```bash
git status -s
```

Output:
```
A  login.html      ← Added (staged)
M  README.md       ← Modified (staged)
 M styles.css      ← Modified (NOT staged — space before M)
?? node_modules/   ← Untracked
```

**Reading the two columns:**
```
XY filename

X = staging area    Y = working directory

M = Modified        A = Added
D = Deleted         R = Renamed
? = Untracked       ! = Ignored
```

`_M` = not staged, modified in working dir
`M_` = staged, clean in working dir
`MM` = staged AND also has more unstaged changes

---

# 7. git add

`git add` moves changes from your working directory into the staging area. You're saying "include this in my next photo."

## Add a Specific File

```bash
git add README.md
```

## Add Multiple Files at Once

```bash
git add README.md login.html styles.css
```

## Add Everything in Current Directory

```bash
git add .
```

> ⚠️ **Danger zone:** `git add .` adds EVERYTHING — including your `.env` file with API keys, `node_modules/` (300MB), and that embarrassing debug file. Always run `git status` first. Always have a `.gitignore` (covered later).

## Add All Files of a Specific Type

```bash
git add *.js          # all JavaScript files
git add src/          # everything inside src/ folder
git add *.js *.css    # all JS and CSS
```

## 🎯 Superpower: Add Parts of a File (Interactive)

This is one of Git's most underused features. You can stage specific *lines* from a file, not the whole file:

```bash
git add -p README.md
```

Git shows you each chunk of changes:
```diff
@@ -1,3 +1,6 @@
 # My Project
+
+## Installation
+Run `npm install`
 This is my project
Stage this hunk [y,n,q,a,d,s,?]?
```

Options:
```
y = yes, stage this chunk
n = no, skip this chunk
s = split into even smaller pieces
q = quit, stop asking
? = help
```

**Real world use case:** You were working late and fixed 4 unrelated bugs in one session. With `-p` you make 4 separate commits, each with one bug fix and a clear message. Your teammates can understand the history. You look professional. 🏆

## What Happens Under the Hood When You Add

When you run `git add`, Git:
1. Reads the current content of your file
2. Computes a SHA-1 hash of the content
3. Stores the content as a **blob object** in `.git/objects/`
4. Updates the **index** (`.git/index`) to reference this blob

You can peek at this:
```bash
git ls-files --stage
```

Output:
```
100644 8ab686e8c7b9f2d1a3c4e5f6b7d8e9f0a1b2c3d 0    README.md
```

That 40-character hash IS the content of your file, stored permanently in Git's database.

---

# 8. git commit

`git commit` takes everything in the staging area and burns it permanently into the repository. Like printing a photo and putting it in the album — it's now part of the record.

## Basic Commit

```bash
git commit -m "feat: add login page with email and password fields"
```

Output:
```
[main a3f8c21] feat: add login page with email and password fields
 2 files changed, 48 insertions(+), 1 deletion(-)
 create mode 100644 login.html
```

Breaking this down:
- `main` → which branch got the commit
- `a3f8c21` → the short hash (7 chars of the 40-char hash)
- `2 files changed` → summary of what changed

## 📝 Writing Good Commit Messages — A Life Skill

This separates developers who people enjoy working with from those who don't.

### Bad messages (from real repos, I'm not joking):
```
fix
update
changes
asdf
lol
wip
please work
i give up
final
FINAL
FINAL FINAL
ok THIS is the final one
```

### The Standard Format:

```
<type>: <short summary under 72 characters>

<optional body — explain WHY, not what>
<the code shows what, the message explains why>

<optional footer — reference to issue/ticket>
```

**Types:**
```
feat:     ✨ A brand new feature
fix:      🐛 A bug fix
docs:     📝 Documentation only changes
style:    💄 Formatting, no logic change
refactor: ♻️  Restructuring code without changing behavior
test:     🧪 Adding or updating tests
chore:    🔧 Build process, tooling, dependencies
hotfix:   🚑 Emergency fix for production
```

**Examples of GOOD commit messages:**
```
feat: add countdown timer to meeting room
fix: timer double-incrementing on mobile when useTimer called twice
refactor: extract setInterval into useTimerTick to prevent duplicate intervals
docs: add Firefox video loading troubleshooting to README
chore: update node from 18 to 20
```

> 💡 **The trick:** Complete this sentence:
> "If applied, this commit will ___"
> - "If applied, this commit will **add countdown timer to meeting room**" ✅
> - "If applied, this commit will **fix**" ❌ (fix what?!)

## Commit Without Staging First (Shortcut)

```bash
git commit -am "fix: typo in welcome message"
```

`-a` automatically stages all **modified tracked files** and commits them. Does NOT include brand new untracked files. Quick and useful but less precise.

## Open Editor for Longer Commit Message

```bash
git commit
```

Your editor opens. Write:
```
feat: add JWT authentication to all API endpoints

Previously any request could access user data without authentication.
This commit adds JWT validation middleware that checks every request
against the OIDC provider before allowing access.

Performance impact: adds ~5ms per request (measured with wrk).
Alternative considered: API keys, but JWT allows user-level revocation.

Closes #142
```

## 🔬 What's Actually Inside a Commit?

```bash
git cat-file -p HEAD
```

Output:
```
tree 9b8e4f2d8c7a1e3b5f6d4c2a8e9b7f1d3c5a7e9b
parent a3f8c21d4b6e8f2a5c9d7b3e1f4a6c8e2b5d7fa
author Ajay Kumar <ajay@example.com> 1720152000 +0530
committer Ajay Kumar <ajay@example.com> 1720152000 +0530

feat: add login page
```

Every commit contains:
- **tree** → pointer to a snapshot of your entire directory
- **parent** → pointer to the previous commit (this creates the chain of history)
- **author** → who wrote the code + timestamp
- **committer** → who made the commit (different in open source — you write code, maintainer commits it)
- **message** → your description

The `parent` link is how Git builds a timeline. Each commit knows who came before it.

```
Commit A (no parent — first commit)
    ↑
Commit B (parent = A)
    ↑
Commit C (parent = B)
    ↑
HEAD
```

---

# 9. git log

`git log` is your time machine. It shows the complete history of everything that ever happened.

## Basic Log

```bash
git log
```

Output:
```
commit b7d3e2a1f8c4b9e6d2f7a3c5e8b1d4f7a2c5e8b  ← full 40-char hash
Author: Ajay Kumar <ajay@example.com>
Date:   Sat Jul 5 10:30:00 2026 +0530

    feat: add user login page

commit a3f8c21d4b6e8f2a5c9d7b3e1f4a6c8e2b5d7fa
Author: Ajay Kumar <ajay@example.com>
Date:   Sat Jul 5 10:00:00 2026 +0530

    Initial commit
```

Press `q` to exit, arrow keys to scroll.

## Compact One-Line View (What You'll Use Daily)

```bash
git log --oneline
```

Output:
```
b7d3e2a feat: add user login page
a3f8c21 Initial commit
```

## 🌳 Visual Branch Graph (Incredible for Understanding History)

```bash
git log --oneline --graph --all
```

Simple output:
```
* b7d3e2a (HEAD -> main) feat: add user login page
* a3f8c21 Initial commit
```

With branches:
```
*   d4f8c21 (HEAD -> main) Merge branch 'feature/login'
|\
| * b7d3e2a (feature/login) feat: add login button
| * c3a9f12 feat: add login form validation
* | e2b5d8a fix: header padding on mobile
|/
* a3f8c21 Initial commit
```

This visual tree is one of the most useful things in Git. You can see exactly how branches diverged and merged.

## 🔍 Searching and Filtering

```bash
# Show commits by a specific person
git log --author="Ajay"

# Find commits with a word in the message
git log --grep="timer"
git log --grep="fix" --grep="bug" --all-match   # must match ALL

# Find commits that changed a specific file
git log -- styles.css

# Last 5 commits only
git log -5

# Commits since/after a date
git log --since="2 weeks ago"
git log --after="2026-01-01"
git log --before="2026-06-01"
git log --after="2026-01-01" --before="2026-06-01"
```

## See What Changed in Each Commit

```bash
git log -p                # shows full diff for every commit
git log -p -- README.md  # shows diff history for one file only
```

## Stats View (How Many Lines Changed)

```bash
git log --stat --oneline
```

Output:
```
b7d3e2a feat: add user login page
 login.html | 45 ++++++++++++++++++++++++
 styles.css |  8 ++++
 2 files changed, 53 insertions(+)

a3f8c21 Initial commit
 README.md | 2 ++
 1 file changed, 2 insertions(+)
```

## Inspect a Specific Commit

```bash
git show a3f8c21              # full details + diff
git show HEAD                 # latest commit
git show HEAD~1               # commit before latest
git show HEAD~3               # 3 commits ago
```

---

# 10. git diff

`git diff` is your detective tool. It shows exactly what changed, line by line. Like a before-and-after X-ray.

## See Unstaged Changes

```bash
git diff
```

Compares working directory vs staging area (what's NOT staged yet).

Output:
```diff
diff --git a/README.md b/README.md
index 8ab686e..4d3f7c2 100644
--- a/README.md          ← old version (before)
+++ b/README.md          ← new version (after)
@@ -1,2 +1,5 @@
 # My Project            ← unchanged line (context)
 This is my project      ← unchanged line (context)
+
+## Installation         ← ADDED line (green in terminal)
+Run `npm install`       ← ADDED line (green in terminal)
-Old line I removed      ← REMOVED line (red in terminal)
```

**Reading a diff:**
- `---` = old version (before)
- `+++` = new version (after)
- Lines starting with `+` = added (shown in green)
- Lines starting with `-` = removed (shown in red)
- Lines with nothing = unchanged context (shown in white/gray)
- `@@ -1,2 +1,5 @@` = chunk header (old: starts at line 1, 2 lines; new: starts at line 1, 5 lines)

## See Staged Changes (What Goes Into Next Commit)

```bash
git diff --staged
# or
git diff --cached   # same thing, older syntax
```

Compares staging area vs last commit.

## Compare Two Commits

```bash
git diff a3f8c21 b7d3e2a          # between two commits
git diff HEAD~3 HEAD               # 3 commits ago vs now
git diff HEAD~1                    # last commit vs now
```

## Compare Branches

```bash
git diff main..feature/login       # what's in feature that's not in main
git diff main feature/login        # same thing
```

## Compare a Single File

```bash
git diff HEAD~1 README.md          # this file between commits
git diff main..feature -- README.md # this file between branches
```

## Quick File-Only List (No Line Details)

```bash
git diff --name-only               # just filenames
git diff --name-status             # filenames + M/A/D status
```

---

# 11. Undoing Things — The Panic Room

> 🦸 **Good news:** Git makes it nearly impossible to permanently lose work. There's almost always a way out. Take a breath.

Here's your escape room key for every scenario:

## 🚨 Scenario 1: I changed a file but haven't staged it. UNDO!

```bash
git restore README.md
```

⚠️ **IRREVERSIBLE** — This throws away your working directory changes permanently. The file goes back to exactly how it was at the last commit.

Old syntax (still works):
```bash
git checkout -- README.md
```

## 🚨 Scenario 2: I staged a file but don't want it in the commit.

```bash
git restore --staged README.md
```

This **unstages** the file. Your edits are NOT lost — the file still has your changes, it's just back to "modified but not staged." Safe operation.

## 🚨 Scenario 3: I committed with a typo in the message.

```bash
git commit --amend -m "feat: correct message here"
```

`--amend` replaces the last commit with a new one (new message, same changes). The old commit disappears from history.

⚠️ **Only do this BEFORE pushing to remote.** If you amend a commit that others have already pulled, you'll cause problems for them.

## 🚨 Scenario 4: I committed the wrong files!

```bash
# Undo the commit, put changes back in staging
git reset --soft HEAD~1

# Now unstage the wrong file
git restore --staged wrong-file.txt

# Re-commit with the right files
git commit -m "feat: correct files this time"
```

## 🚨 Scenario 5: My last commit is completely wrong. Delete it.

```bash
# Undo commit, keep changes (unstaged)     ← most common
git reset HEAD~1

# Undo commit, keep changes (staged)
git reset --soft HEAD~1

# Undo commit, throw away ALL changes ⚠️
git reset --hard HEAD~1
```

**Understanding HEAD~N:**
```
HEAD    = current (latest) commit
HEAD~1  = 1 commit ago (parent)
HEAD~2  = 2 commits ago (grandparent)
HEAD~5  = 5 commits ago

It's like saying: "go back N generations"
```

## 🚨 Scenario 6: I want to undo a commit I ALREADY PUSHED. (Safe version)

```bash
git revert a3f8c21
```

`revert` creates a **brand new commit** that undoes the changes from the specified commit. It doesn't touch history — it adds to it. This is the safe way.

```
Before:  A → B → C (HEAD)
After revert B: A → B → C → D (HEAD, where D undoes everything B did)
```

vs `reset --hard` which would be:
```
Before:  A → B → C (HEAD)
After:   A (HEAD, B and C are gone)
```

**Rule of thumb:**
- Commit not pushed yet → use `reset`
- Commit already pushed → use `revert`

## 🚨 Scenario 7: I deleted a file and want it back!

```bash
# Find which commit last had the file
git log --all --full-history -- deleted-file.txt

# Restore it from that commit
git checkout a3f8c21 -- deleted-file.txt

# Commit the restoration
git commit -m "restore: bring back deleted-file.txt"
```

## 🚨 Scenario 8: EVERYTHING IS ON FIRE. I want yesterday's code.

```bash
# See Git's own history of where HEAD has been
git reflog
```

Output:
```
b7d3e2a HEAD@{0}: commit: feat: broke everything completely
a3f8c21 HEAD@{1}: commit: feat: this one was working fine
c9f2d4e HEAD@{2}: checkout: moving from feature to main
f4e3b2a HEAD@{3}: commit: fix: minor styling
```

```bash
# Go back to the working state
git reset --hard a3f8c21
```

> 🦸 **`git reflog` is your ultimate superpower.**
> Even after `reset --hard`, even after deleting branches, even after merges gone wrong — `reflog` keeps a log of every place HEAD has been for **90 days**.
>
> You can recover from almost any Git mistake using `reflog`.
> When someone says "I lost my work in Git" — 95% of the time, `reflog` can save them.

---

# 12. Branches — Parallel Universes

## What is a Branch (Really)?

> 🤯 A branch is literally just a **text file containing a commit hash.** That's it.

```bash
cat .git/refs/heads/main
```

Output:
```
b7d3e2a1f8c4b9e6d2f7a3c5e8b1d4f7a2c5e8b1
```

That's the whole file. It's just pointing to a commit. When you make a new commit, Git updates this file with the new hash. That's "moving the branch forward."

## Why Branches? The Problem Without Them

```
WITHOUT BRANCHES — the disaster:
main: fix → fix → half-built feature → oops broke login → half-built feature v2
     ↑ LIVE PRODUCTION IS WATCHING THIS ↑ 😱

WITH BRANCHES — professional workflow:
main:         fix → fix ──────────────────────────────────► always stable, always deployable
feature:             └─ feature v1 → feature v2 → done ─►  isolated sandbox
hotfix:              └─ emergency fix ───────────────────►  parallel urgent fix
```

Branches let you:
1. Keep `main` clean and always working
2. Experiment without consequences
3. Multiple people work on different things simultaneously
4. Make emergency fixes while features are in progress

## See All Branches

```bash
git branch           # local branches only
git branch -r        # remote branches only
git branch -a        # all (local + remote)
git branch -v        # branches with latest commit info
```

Output of `git branch -v`:
```
* main                 b7d3e2a feat: add login page   ← * = you are here
  feature/timer        a3f8c21 feat: add timer UI
  fix/mobile-crash     c9f2d4e fix: null pointer on iOS
```

## Create a Branch

```bash
git branch feature/dark-mode
```

Creates the branch but you're still on your current branch.

## Switch to a Branch

```bash
git checkout feature/dark-mode
# OR (newer Git syntax)
git switch feature/dark-mode
```

## Create + Switch in One Step (What You'll Always Use)

```bash
git checkout -b feature/dark-mode
# OR
git switch -c feature/dark-mode
```

## 🌟 Branch Naming Conventions (Be Professional)

```
feature/timer-countdown       ← new features
fix/double-increment-bug      ← bug fixes
hotfix/production-crash       ← urgent production issues
chore/update-dependencies     ← maintenance
refactor/extract-timer-hook   ← code cleanup
docs/api-documentation        ← documentation
release/v2.0.0                ← release preparation
```

Using `/` creates a visual hierarchy in tools. Your teammates will thank you.

## What Actually Happens When You Switch Branches

This is what freaks people out at first:

```bash
# On main — has README.md, no login.html
ls
# README.md

# Switch to feature branch (which has login.html)
git checkout feature/login
ls
# README.md   login.html   ← appeared from nowhere!

# Switch back to main
git checkout main
ls
# README.md               ← login.html vanished!
```

**Git is rewriting your files instantly** to match the state of the branch you're switching to. The file isn't gone — it's on the other branch, safely. Switch back, it reappears.

## ⚠️ Can't Switch with Uncommitted Changes

```bash
git checkout feature/other
```

Output (if you have unsaved changes):
```
error: Your local changes to the following files would be overwritten by checkout:
        README.md
Please commit your changes or stash them before you switch branches.
```

Git won't let you lose your work. Options:
1. Commit your current changes
2. `git stash` them temporarily (covered in Day 2)
3. `git restore README.md` to throw them away (if you don't want them)

## Detached HEAD — The Spooky State

```bash
git checkout a3f8c21   # checking out a specific commit, not a branch
```

Output:
```
You are in 'detached HEAD' state.
```

This means HEAD is pointing directly to a commit, not a branch. Like standing on a map without a "current location" pin.

```
Normal:     HEAD → main → Commit C
Detached:   HEAD ──────────────► Commit B (directly)
```

Any commits you make here are "floating" — not attached to any branch. If you switch away, they can be lost.

**Fix it:**
```bash
git checkout -b my-experiment   # create a branch here to "catch" those commits
```

## Delete a Branch

```bash
git branch -d feature/dark-mode    # safe (warns if not merged)
git branch -D feature/dark-mode    # force (no warning)
```

## Rename a Branch

```bash
git branch -m old-name new-name    # rename any branch
git branch -m new-name             # rename the current branch
```

---

# 13. Merging — Bringing the Universe Back Together

Merging takes the changes from one branch and combines them into another.

## Type 1: Fast-Forward Merge (The Easy One)

Happens when there's been no divergence — one branch is just ahead of the other in a straight line:

```
Before:
main:    A → B
feature:      └─ C → D

After `git merge feature`:
main:    A → B → C → D
                      ↑
                    HEAD
```

Git just moves the main pointer forward. No extra commit needed. Clean.

```bash
git checkout main
git merge feature/dark-mode
```

Output:
```
Updating a3f8c21..d4f7c23
Fast-forward
 dark-mode.css | 45 ++++++++++++++++++++++++
 1 file changed, 45 insertions(+)
```

## Type 2: Three-Way Merge (When Both Branches Did Work)

Both branches have commits the other doesn't:

```
Before:
main:    A → B → E        (main added commit E after branching)
feature:      └─ C → D    (feature added C and D)

After merge (creates new merge commit F):
main:    A → B → E ─── F  (merge commit — has two parents!)
                  ↑    ↑
feature:      └─ C → D─┘
```

Git creates a **merge commit** (F) that has two parent commits (E and D).

```bash
git checkout main
git merge feature/dark-mode
```

Output:
```
Merge made by the 'ort' strategy.
 dark-mode.css | 45 ++++++++++++++++++++++++
```

## 💥 Merge Conflicts — The Scary Thing That Isn't Scary

A conflict happens when BOTH branches changed the exact same line in the same file. Git can't decide which version is right, so it asks you to decide.

```bash
git merge feature/dark-mode
```

Output when conflict:
```
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

Open the conflicted file. You'll see this:

```
# My Project

<<<<<<< HEAD
This is the MAIN BRANCH version of this line.
It was written by Developer A.
=======
This is the FEATURE BRANCH version of this line.
It was written by Developer B.
>>>>>>> feature/dark-mode

## Installation
```

**The markers explained:**
```
<<<<<<< HEAD        ← start of YOUR version (current branch)
YOUR CONTENT
=======             ← separator between the two versions
THEIR CONTENT
>>>>>>> branch-name ← end of THEIR version (being merged in)
```

**Resolve the conflict:**
1. Delete the markers (`<<<<<<<`, `=======`, `>>>>>>>`)
2. Keep what you want (could be A, could be B, could be a combination)
3. Save the file

```markdown
# My Project

This is the combined best version from both Developer A and B.

## Installation
```

```bash
git add README.md              # mark as resolved
git commit                     # complete the merge (editor opens for merge commit message)
```

## Check for Conflicts Across All Files

```bash
git status
```

Output during a merge conflict:
```
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   README.md
        both modified:   styles.css
```

Fix each file listed, `git add` each one, then `git commit`.

## Cancel a Merge (Start Over)

```bash
git merge --abort
```

This puts everything back to before you started the merge. Clean slate.

## 🏆 Tips for Fewer Conflicts

```
1. Merge main into your feature branch frequently
   (git checkout feature && git merge main)
   → Your branch stays up to date with what others are doing

2. Keep branches short-lived
   → Don't let a branch sit for 3 weeks untouched

3. Communicate: "I'm working on auth.js, don't touch it"

4. Write small, focused commits
   → Easier to understand what each person did

5. Use Pull Requests for team review before merging
```

---

# 14. .gitignore — The Secret Keeper

Some files should **NEVER** be committed. Ever. No exceptions.

```
🚫 NEVER COMMIT:
- API keys, passwords, secrets (.env files)
- node_modules/ — 300MB, gets regenerated with npm install
- Build artifacts (dist/, build/, __pycache__/)
- IDE settings (.vscode/, .idea/)
- OS files (.DS_Store on Mac, Thumbs.db on Windows)
- Log files (*.log)
- Local configuration that differs per developer
- Database files
- Test coverage reports
```

`.gitignore` is a file where you list patterns and Git will act like those files don't exist.

## Create .gitignore

```bash
touch .gitignore
```

Commit this file! It should be the first thing in your repo.

## The Syntax — Simple and Powerful

```gitignore
# Lines starting with # are comments — ignored

# Ignore a specific file anywhere in the project
.env
secrets.json
config.local.js

# Ignore a file type (anywhere in project)
*.log
*.tmp
*.cache

# Ignore a specific folder
node_modules/
dist/
build/
.cache/
coverage/
__pycache__/

# Ignore files only in the root, not subdirectories
/config.local.js        ← / at start = root only

# Ignore everything in a folder but keep the folder itself
logs/*                  ← everything inside logs/
!logs/.gitkeep          ← EXCEPT this file (! = negation)

# Ignore a file with a specific name in a specific path
src/config/database.local.js

# Wildcard patterns
*.min.js                ← any minified JS
**/*.test.js            ← test files anywhere in the tree
```

## 📋 Starter .gitignore for Node.js / React Projects

```gitignore
# ──────────────── DEPENDENCIES ──────────────────
node_modules/
.pnp
.pnp.js

# ──────────────── BUILD OUTPUT ──────────────────
dist/
build/
.next/
.nuxt/
out/
.cache/

# ──────────────── ENVIRONMENT VARIABLES ─────────
# NEVER COMMIT THESE. NEVER.
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# ──────────────── LOGS ──────────────────────────
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# ──────────────── OS FILES ──────────────────────
.DS_Store              # Mac
Thumbs.db              # Windows
Desktop.ini            # Windows

# ──────────────── IDE ───────────────────────────
.vscode/
.idea/
*.swp
*.swo
*.sublime-project
*.sublime-workspace

# ──────────────── TESTING ───────────────────────
coverage/
.nyc_output/

# ──────────────── MISC ──────────────────────────
*.pem
.vercel
.turbo
```

## OMG I Already Committed a Secret File. Help!

```bash
# Step 1: Remove from Git tracking (keep file on disk)
git rm --cached .env

# Step 2: Add to .gitignore
echo ".env" >> .gitignore

# Step 3: Commit the fix
git add .gitignore
git commit -m "chore: remove .env from tracking, add to gitignore"

# Step 4: IMMEDIATELY rotate your secrets
# Change all API keys, passwords, tokens that were in the file.
# Even if you remove them from Git history, someone may have already seen them.
```

> ☢️ **Critical warning:** Removing a file from Git does NOT remove it from history. Anyone who clones your repo can still see the old commits that had the file. To fully purge it from history requires rewriting history with `git filter-repo` (an advanced operation). Plus: if you pushed to GitHub/GitLab, the file may be cached in their systems.
>
> **The real fix:** Treat any exposed secret as compromised. Rotate it immediately.

## Global .gitignore (For Your Computer, All Repos)

Create one file that applies to ALL your repos:

```bash
git config --global core.excludesfile ~/.gitignore_global
```

```bash
cat ~/.gitignore_global
```

```gitignore
# OS files (you don't need to add these to every project)
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
Thumbs.db
Desktop.ini

# IDE (your personal preference, not the project's)
.idea/
.vscode/
*.swp
*.swo
```

Now these are ignored in every repo on your machine. No need to put them in every `.gitignore`.

---

# 15. Common Beginner Mistakes

## ❌ Mistake 1: Working Directly on Main

```bash
# The danger zone
git checkout main
# ... coding for 3 days ...
git commit -m "huge change to everything"
```

**Why it's catastrophic:** Main is supposed to always be stable and deployable. When you work directly on it, one mistake or half-finished feature breaks production for everyone.

**The fix — always branch:**
```bash
git checkout -b feature/my-thing
# ... do your work ...
git commit -m "feat: my thing, clean and tested"
git checkout main
git merge feature/my-thing    # only when ready
```

## ❌ Mistake 2: One Giant Commit for Everything

```bash
# Monday morning catch-up
git add .
git commit -m "lots of stuff"
```

**Why it hurts:**
- Impossible to review (100 files changed)
- Impossible to revert one specific fix
- History is useless for understanding what happened

**The fix:** Small, focused commits. One logical change = one commit.
```bash
git add src/auth/
git commit -m "feat: add JWT middleware"

git add src/components/LoginForm.tsx
git commit -m "feat: add login form UI"

git add tests/auth.test.ts
git commit -m "test: add auth middleware tests"
```

## ❌ Mistake 3: Committing .env or API Keys

```bash
# The worst thing you can do
git add .env
git commit -m "add config"
git push
# 💀 Your keys are now public on the internet
```

**Real consequence:** Bots scan GitHub 24/7 for API keys. AWS keys exposed on GitHub have been found and used within **7 minutes**, sometimes leading to $50,000+ cloud bills.

**The fix:** Put `.env` in `.gitignore` BEFORE your first commit.

## ❌ Mistake 4: Not Pulling Before Working

```bash
# You start coding...
# Meanwhile, your teammate pushed 10 commits...
git push
# Error: remote has changes you don't have
# Now you have to deal with merging unexpectedly
```

**The fix — start every session with a pull:**
```bash
git pull
# now code
git push
```

## ❌ Mistake 5: Force Pushing to Shared Branches

```bash
# 💀 Career-limiting move
git push --force origin main
```

This rewrites the remote history. Everyone who already pulled will have diverged history. You may permanently delete teammates' work.

**The fix:** Only force push to branches that ONLY YOU are working on. Never to `main`, `develop`, or any shared branch.

```bash
# The safer version (force push but only if you're still ahead)
git push --force-with-lease
```

## ❌ Mistake 6: Blind git add .

```bash
# Without checking what's included
git add .
git commit -m "feat: add feature"
# Oops — you just committed node_modules/ (450MB) and your .env
```

**The fix:**
```bash
git status           # ALWAYS check first
git diff --staged    # see exactly what's staged
# THEN commit
```

## ❌ Mistake 7: Meaningless Commit Messages

The future you (and your teammates) will read these messages when debugging at 2am. Be kind to them.

```
fix         ← fix what?!
update      ← update what?!
changes     ← I can see that, genius
wip         ← we know it's wip, what IS it?
lol         ← 🤦
```

---

# 16. Mental Model Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                   │
│  THE FIVE RULES OF GIT                                           │
│                                                                   │
│  1. Working Dir → Staging (git add) → Repository (git commit)   │
│                                                                   │
│  2. Every commit = permanent snapshot + unique hash              │
│                                                                   │
│  3. Branches = just named pointers to commits                    │
│                                                                   │
│  4. HEAD = "You Are Here" marker                                 │
│                                                                   │
│  5. git reflog can save you from almost anything                 │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

## The 6 Concepts That Make Everything Else Make Sense

| Concept | What it actually is | Analogy |
|---------|--------------------|---------|
| **Repository** | Folder + `.git/` database | A filing cabinet with full history |
| **Commit** | A snapshot with hash + parent + message | A photo in an album |
| **Branch** | A text file with a commit hash | A sticky note pointing to a photo |
| **HEAD** | Pointer to your current position | "You Are Here" on a map |
| **Merge** | Combining two branches' histories | Merging two document revision histories |
| **Staging** | Choosing what goes in the next commit | Selecting what to photograph |

---

# 17. Full Cheat Sheet

```bash
# ════════════════════════════════════════════════
# SETUP — Do once per computer
# ════════════════════════════════════════════════
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global --list                     # see all settings

# ════════════════════════════════════════════════
# START A REPO
# ════════════════════════════════════════════════
git init                       # new repo in current folder
git init my-project            # new repo in new folder
git clone <url>                # copy someone else's repo
git clone <url> my-folder      # clone into specific folder name

# ════════════════════════════════════════════════
# DAILY WORKFLOW
# ════════════════════════════════════════════════
git status                     # what's going on? (run this constantly)
git status -s                  # short version
git diff                       # what changed but NOT staged?
git diff --staged              # what IS staged (going into next commit)?

git add <file>                 # stage one file
git add .                      # stage everything (check status first!)
git add -p <file>              # stage specific lines from a file

git commit -m "type: message"  # commit with inline message
git commit                     # commit, opens editor for longer message
git commit -am "message"       # stage all tracked changes + commit

# ════════════════════════════════════════════════
# HISTORY
# ════════════════════════════════════════════════
git log                        # full history
git log --oneline              # compact one-liner per commit
git log --oneline --graph --all # visual branch tree (use this often)
git log -5                     # last 5 commits only
git log -p                     # with full diff for each commit
git log --stat --oneline       # with file change counts
git log --author="name"        # filter by author
git log --grep="word"          # filter by commit message keyword
git log -- <file>              # history of one specific file
git log --since="2 weeks ago"  # recent commits
git show <hash>                # show one specific commit
git show HEAD~2                # show 2 commits ago

# ════════════════════════════════════════════════
# COMPARING
# ════════════════════════════════════════════════
git diff HEAD~1                # working dir vs 1 commit ago
git diff main..feature         # what feature has that main doesn't
git diff <hash1> <hash2>       # between two specific commits
git diff --name-only           # just file names that changed
git blame <file>               # who wrote each line and when

# ════════════════════════════════════════════════
# BRANCHES
# ════════════════════════════════════════════════
git branch                     # list local branches
git branch -a                  # list all branches (local + remote)
git branch -v                  # branches with last commit info
git checkout -b <name>         # CREATE + switch to new branch ← use this
git switch -c <name>           # same (newer syntax)
git checkout <name>            # switch to existing branch
git switch <name>              # same (newer syntax)
git branch -d <name>           # delete branch (safe)
git branch -D <name>           # delete branch (force)
git branch -m <new-name>       # rename current branch

# ════════════════════════════════════════════════
# MERGING
# ════════════════════════════════════════════════
git merge <branch>             # merge branch into current branch
git merge --no-ff <branch>     # always create a merge commit
git merge --abort              # cancel a conflict, go back to before

# ════════════════════════════════════════════════
# UNDOING — From safest to most dangerous
# ════════════════════════════════════════════════
git restore --staged <file>    # unstage a file (safe, keeps edits)
git restore <file>             # undo working dir changes (IRREVERSIBLE)
git commit --amend -m "msg"    # fix last commit message (before push only)
git reset --soft HEAD~1        # undo commit, keep changes staged
git reset HEAD~1               # undo commit, keep changes unstaged (default)
git reset --hard HEAD~1        # undo commit + throw away changes ⚠️
git revert <hash>              # safe undo via new commit (use after push)
git reflog                     # EMERGENCY: see all recent HEAD positions

# ════════════════════════════════════════════════
# REMOTE (GitHub / GitLab / etc)
# ════════════════════════════════════════════════
git remote -v                  # show connected remotes
git remote add origin <url>    # connect your repo to a remote
git push origin <branch>       # upload commits
git push -u origin <branch>    # upload + set default upstream
git pull                       # download + merge remote changes
git fetch                      # download remote changes (don't merge yet)
git fetch --all                # fetch from all remotes

# ════════════════════════════════════════════════
# STASHING — Save work temporarily
# ════════════════════════════════════════════════
git stash                      # save dirty state, clean working dir
git stash pop                  # restore stashed changes
git stash list                 # see all your stashes
git stash drop                 # delete top stash
git stash save "message"       # stash with a name

# ════════════════════════════════════════════════
# USEFUL TRICKS
# ════════════════════════════════════════════════
git log --oneline --graph --all     # best visual overview
git shortlog -sn                    # commits per person
git grep "search term"              # search text in tracked files
git tag v1.0.0                      # tag a version/release
git cherry-pick <hash>              # copy one commit to current branch
git bisect start                    # start binary search for bug commit
```

---

# 18. Hands-On Exercises

## 🎮 Exercise 1: The Time Machine (10 min)

Build a story across commits and time travel through it:

```bash
mkdir time-machine && cd time-machine
git init

# Write chapter 1
echo "Chapter 1: It was a dark and stormy night." > story.txt
git add story.txt
git commit -m "feat: add chapter 1"

# Write chapter 2
echo "Chapter 2: Suddenly, a git commit appeared." >> story.txt
git add story.txt
git commit -m "feat: add chapter 2"

# Write chapter 3
echo "Chapter 3: The developer said 'git log' and all was revealed." >> story.txt
git add story.txt
git commit -m "feat: add chapter 3"

# Write chapter 4
echo "Chapter 4: They merged the feature branch and lived happily ever after." >> story.txt
git add story.txt
git commit -m "feat: add chapter 4"

echo "--- Your current story ---"
cat story.txt

echo ""
echo "--- Time travel: go back to chapter 1 ---"
git checkout HEAD~3       # go back 3 commits

cat story.txt             # chapters 2, 3, 4 gone! But safe.

echo ""
echo "--- Returning to the present ---"
git checkout main

cat story.txt             # all chapters back
git log --oneline
```

**What you learned:** You can visit any point in history without losing anything. The "lost" content was never really gone.

---

## 🌿 Exercise 2: Branch Like a Pro (15 min)

Two people working on the same project at the same time:

```bash
mkdir team-project && cd team-project
git init

# Shared starting point
echo "# Team Project" > app.txt
echo "Version: 1.0" >> app.txt
git add app.txt
git commit -m "feat: initial project"

echo "PROJECT STATE: $(cat app.txt)"
echo ""

# ── Developer A: works on a feature ──────────────────────
git checkout -b feature/dark-mode
echo "dark mode: enabled" >> app.txt
git add app.txt
git commit -m "feat: add dark mode setting"

echo "--- Dark mode feature added ---"
git log --oneline

# ── Meanwhile, Developer B fixes a bug on main ──────────
git checkout main
echo "bugfix: null check on startup" >> app.txt
git add app.txt
git commit -m "fix: null pointer on startup"

echo "--- Bug fixed on main ---"
git log --oneline --graph --all

# ── Now merge the feature into main ──────────────────────
git merge feature/dark-mode

echo ""
echo "--- After merge ---"
cat app.txt
git log --oneline --graph --all
```

**What you learned:** Both people worked independently, neither blocked the other, and Git combined their work automatically.

---

## 💥 Exercise 3: Survive a Merge Conflict (15 min)

The most important thing to practice:

```bash
mkdir conflict-lab && cd conflict-lab
git init

# Starting point
echo "Welcome to the app!" > message.txt
git add message.txt
git commit -m "feat: initial message"

# Branch A changes the message
git checkout -b branch-a
echo "Welcome from Branch A — the best branch!" > message.txt
git add message.txt
git commit -m "feat: branch A updates message"

# Branch B ALSO changes the message
git checkout main
git checkout -b branch-b
echo "Welcome from Branch B — obviously superior!" > message.txt
git add message.txt
git commit -m "feat: branch B updates message"

# Now try to merge branch A into branch B
git merge branch-a
```

You'll see:
```
CONFLICT (content): Merge conflict in message.txt
```

```bash
cat message.txt   # see the conflict markers
```

Now open `message.txt` and resolve it:
- Delete the `<<<<<<<`, `=======`, `>>>>>>>` lines
- Write the correct final content
- Save the file

```bash
git add message.txt
git commit -m "merge: resolve message conflict"
git log --oneline --graph --all
```

**What you learned:** Conflicts are normal, not scary. You just edit the file to what it should be and continue.

---

## 🛡️ Exercise 4: The .gitignore Shield (5 min)

Learn what to protect before it's too late:

```bash
mkdir secret-lab && cd secret-lab
git init

# Create sensitive files
echo "OPENAI_API_KEY=sk-abc123verysecret" > .env
echo "DB_PASSWORD=supersecret123" >> .env
echo "console.log('Hello app')" > app.js
echo "body { margin: 0 }" > styles.css

# Without .gitignore — check what Git sees
echo "--- WITHOUT .gitignore ---"
git status
# 😱 .env is listed! Anyone committing would expose secrets

# Create the shield
cat > .gitignore << 'EOF'
.env
*.log
node_modules/
EOF

echo ""
echo "--- WITH .gitignore ---"
git status
# .env is invisible to Git now!

git add .gitignore app.js styles.css
git commit -m "feat: initial app files, secrets protected"

echo ""
echo "--- Verify .env was never tracked ---"
git log --all -- .env
# Nothing. It was never in history.
```

**What you learned:** `.gitignore` makes Git completely ignore files. The secrets were never in your history.

---

## 🚑 Exercise 5: The Reflog Rescue (10 min)

Simulate losing work and recovering it:

```bash
mkdir rescue-lab && cd rescue-lab
git init

# Do some real work
echo "Important feature A" > feature-a.txt
git add feature-a.txt
git commit -m "feat: important feature A"

echo "Important feature B" > feature-b.txt
git add feature-b.txt
git commit -m "feat: important feature B — took me 2 hours"

echo "--- Current state ---"
git log --oneline

# OOPS — reset hard too far back (accident!)
git reset --hard HEAD~2
echo "--- After accidental reset ---"
git log --oneline
ls
# Both features are GONE! 😱

# THE RESCUE
echo "--- Reflog to the rescue ---"
git reflog
# You can see the old commits listed!

# Find the hash of "feat: important feature B" in reflog output
# Then recover:
LOST_COMMIT=$(git reflog | grep "feat: important feature B" | head -1 | cut -c1-7)
git reset --hard $LOST_COMMIT

echo "--- Recovered! ---"
git log --oneline
ls
# Both features are back! 🎉
```

**What you learned:** `git reflog` is your ultimate safety net. Almost nothing is truly lost in Git for 90 days.

---

## 🏆 Final Challenge: The Full Workflow (15 min)

Put everything together in a real-world simulation:

```bash
mkdir portfolio-project && cd portfolio-project
git init

# Create .gitignore FIRST (professional habit)
cat > .gitignore << 'EOF'
.env
node_modules/
dist/
*.log
.DS_Store
EOF

# Initial commit
echo "# My Portfolio" > README.md
git add .gitignore README.md
git commit -m "chore: project setup with gitignore"

# Feature 1: About page
git checkout -b feature/about-page
echo "<h1>About Me</h1>" > about.html
echo "I am a developer learning Git." >> about.html
git add about.html
git commit -m "feat: add about page"
echo "More details about my experience" >> about.html
git add about.html
git commit -m "feat: expand about page with experience"

# Check the branch history
git log --oneline

# Merge feature to main
git checkout main
git merge feature/about-page
git branch -d feature/about-page   # cleanup

# Feature 2: Contact page (on a new branch)
git checkout -b feature/contact-page
echo "<h1>Contact</h1>" > contact.html
git add contact.html
git commit -m "feat: add contact page"

# Simulate a hotfix needed on main while feature is in progress
git checkout main
echo "fix: corrected grammar in README" >> README.md
git add README.md
git commit -m "fix: grammar in README"

# Back to feature, finish it
git checkout feature/contact-page
echo "<p>Email: me@example.com</p>" >> contact.html
git add contact.html
git commit -m "feat: add email to contact page"

# Merge feature into main
git checkout main
git merge feature/contact-page
git branch -d feature/contact-page

# Tag this version
git tag v1.0.0

# See the beautiful history
git log --oneline --graph --all

echo ""
echo "🎉 You just completed a real Git workflow!"
echo "Branches created: 2"
echo "Hotfix applied: 1"
echo "Version tagged: v1.0.0"
```

---

# 19. What's Next — The Road Ahead

You've completed Day 1. Here's where the journey goes:

## Day 2 Topics

```
git stash          → Temporarily shelve work, switch contexts, come back
git rebase         → Cleaner alternative to merge (rewrites history)
git cherry-pick    → Take one specific commit from any branch
Remote repos       → GitHub, GitLab, pushing and pulling
Pull Requests      → How teams review code before merging to main
```

## Day 3 Topics

```
git bisect         → Binary search through history to find which commit introduced a bug
git reflog         → Deep dive into recovery techniques
git worktree       → Multiple working directories for one repo
Signing commits    → Verify your identity with GPG
Rebasing workflows → Advanced history rewriting
```

## Day 4+ Topics

```
Git hooks          → Scripts that run automatically on git events
CI/CD with Git     → Automated testing and deployment on push
Monorepo strategies → Managing many packages in one repo
Advanced merging   → Octopus merges, subtree merges
```

---

## 🧠 The 5 Things to Remember Forever

| # | The Thing | Why It Matters |
|---|-----------|---------------|
| 1 | **Stage, then commit** | You control exactly what goes into each snapshot |
| 2 | **Branch early, branch often** | Keep main clean, experiment safely |
| 3 | **Commit messages are love letters to future you** | "fix stuff" will haunt you at 2am |
| 4 | **Never commit secrets** | Bots find exposed keys in minutes |
| 5 | **git reflog saves lives** | Almost nothing is permanently lost |

---

## 💬 Parting Words

Every senior developer still Googles Git commands. The difference is they understand **what they're doing** — not just **what to type**. You now have that understanding.

The best way to learn Git is to use it on real code. Make mistakes. Recover from them with `reflog`. Commit often. Branch freely. Write good messages.

And remember: Git was built by a developer who was frustrated enough to write a version control system from scratch in 10 days. That same energy — figuring things out when nothing works — is exactly what makes a great developer.

```
Go build something. Commit it. Break it. Fix it. Commit the fix.
That's the loop. You're already in it.
```

---

*Made for anyone who's ever typed `git commit -m "final"` and then made 14 more commits. We've all been there.*

*Git commits in this guide: imaginary but perfectly formatted.*
