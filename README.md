# CodeTracer — Designer Onboarding Guide (macOS)

This guide walks you through checking out the code, building CodeTracer from source on macOS, and running it locally so you can review and test UI changes without needing help from the dev team every time.

---

## Prerequisites

You only need to do this section once.

### 1. Install Homebrew

Homebrew is macOS's package manager. Open **Terminal** and run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After it finishes, follow any printed instructions about adding Homebrew to your PATH (usually a line like `eval "$(/opt/homebrew/bin/brew shellenv)"`). Add it to your `~/.zprofile` so it persists across Terminal sessions.

### 2. Install Git

```bash
brew install git
```

Verify:

```bash
git --version
```

### 3. Install the `just` command runner

```bash
brew install just
```

---

## First-time setup: clone the repository

```bash
cd ~
git clone https://github.com/metacraft-labs/codetracer.git
cd codetracer
git submodule update --init --recursive
```

> `git submodule update --init --recursive` downloads the libraries that CodeTracer depends on. Without it the build will fail.

---

## Day-to-day workflow

### Switching to a specific branch

When a developer tells you "check out branch `feat-new-ui`" (or any branch name):

```bash
cd ~/codetracer

# Download the latest list of branches from the server
git fetch origin

# Switch to the branch
git checkout feat-new-ui
```

To switch back to the **main** branch (the stable default):

```bash
git checkout main
```

### Pull the latest changes

After switching to a branch, always pull so you have the newest code:

```bash
git pull
```

### Update submodules

Whenever you pull, also sync the submodules so their internal versions match:

```bash
git submodule update --init --recursive
```

> Think of submodules as nested packages locked to specific versions. Skipping this step can cause the build to use outdated internals and produce unexpected results.

---

## Building CodeTracer on macOS

From the repo root, run:

```bash
bash non-nix-build/build.sh
```

**What this does:**

- On the first run it installs all required tools (Rust, Node.js, Nim compiler, Nargo, etc.). This takes **10–20 minutes** the first time.
- Subsequent builds are much faster (**3–5 minutes**) because the tools are cached in `non-nix-build/deps/`.
- Produces `non-nix-build/CodeTracer.app` — the macOS app bundle.
- Produces `non-nix-build/CodeTracer.dmg` — a drag-to-install disk image.

If the build prints an error, copy the last 30 lines of output and send them to a developer.

---

## Installing and running CodeTracer

### Option A — Install via the DMG (best for realistic app testing)

1. Open `non-nix-build/CodeTracer.dmg` in Finder.
2. Drag `CodeTracer` into your **Applications** folder.
3. Launch CodeTracer from Applications or Spotlight.

If macOS shows **"CodeTracer is damaged and can't be opened"**, run this once in Terminal then try opening again:

```bash
xattr -cr /Applications/CodeTracer.app
```

### Option B — Run directly from the app bundle (faster for quick iteration)

Skip the DMG entirely and launch straight from the build output:

```bash
open non-nix-build/CodeTracer.app
```

This is the fastest way to check a rebuild without reinstalling each time.

---

## Full update cycle

This is everything you need to do each time a developer asks you to test a branch:

```bash
cd ~/codetracer

# 1. Fetch the latest branches and commits from the server
git fetch origin

# 2. Switch to the branch the developer specified
git checkout feat-new-ui        # replace with the actual branch name

# 3. Pull the latest commits on that branch
git pull

# 4. Sync submodules to the versions required by this branch
git submodule update --init --recursive

# 5. Rebuild the app
bash non-nix-build/build.sh

# 6. Launch it
open non-nix-build/CodeTracer.app
```

To test the **main** branch instead, use `git checkout main` in step 2.

---

## Loading a trace file for testing

CodeTracer loads recorded trace files rather than running programs live. The repo ships with example traces you can open right away:

```bash
ls ~/codetracer/examples/recordings/
```

Launch CodeTracer, click **Open Trace**, and navigate to one of those files. This gives you a realistic UI state to inspect without needing to record anything yourself.

---

## Common issues

| Problem | Fix |
|---|---|
| `bash: brew: command not found` | Homebrew isn't on your PATH — follow the post-install instructions it printed, or add `eval "$(/opt/homebrew/bin/brew shellenv)"` to `~/.zprofile` and open a new Terminal |
| `git: command not found` | Run `brew install git` |
| Build fails with a missing tool error | Run `brew install <tool-name>` as shown in the error, then re-run `bash non-nix-build/build.sh` |
| "CodeTracer is damaged" on open | Run `xattr -cr /Applications/CodeTracer.app` in Terminal |
| App looks outdated after a rebuild | Make sure you ran `git pull` and `git submodule update --init --recursive` before rebuilding |
| Not sure which branch to check out | Ask the developer — they will give you the exact branch name |
| Build succeeds but app won't open | Try `open non-nix-build/CodeTracer.app` instead of double-clicking, and check Terminal for error output |

---

## Quick-reference card

```bash
# ── One-time setup ──────────────────────────────────────────
git clone https://github.com/metacraft-labs/codetracer.git ~/codetracer
cd ~/codetracer
git submodule update --init --recursive
bash non-nix-build/build.sh

# ── Each time you test a branch ─────────────────────────────
cd ~/codetracer
git fetch origin
git checkout <branch-name>            # or: git checkout main
git pull
git submodule update --init --recursive
bash non-nix-build/build.sh
open non-nix-build/CodeTracer.app
```
