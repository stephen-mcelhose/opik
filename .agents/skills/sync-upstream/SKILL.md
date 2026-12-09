---
name: sync-upstream
description: Sync this fork (stephen-mcelhose/opik) with upstream (comet-ml/opik) on demand. Use when the user asks to sync with upstream, pull latest from origin/upstream, or bring the fork up to date.
---

# Sync Fork with Upstream (`comet-ml/opik`)

Bring `stephen-mcelhose/opik` (`main`) up to date with `comet-ml/opik` (`main`) while preserving fork-specific commits (such as `.agents/skills/sync-upstream/`).

## Configuration

- **Fork (`origin`):** `stephen-mcelhose/opik`
- **Upstream (`upstream`):** `comet-ml/opik`
- **Default branch:** `main`

## Workflow

1. **Check working tree**
   ```bash
   git status --porcelain
   ```
   If uncommitted changes exist, stop and ask the user whether to stash or commit them before syncing.

2. **Ensure remotes are configured**
   ```bash
   git remote -v
   ```
   - Confirm `origin` points to `stephen-mcelhose/opik`.
   - If `upstream` is missing, add it using the same protocol (SSH or HTTPS) as `origin`:
     ```bash
     git remote add upstream git@github.com:comet-ml/opik.git
     # or: git remote add upstream https://github.com/comet-ml/opik.git
     ```

3. **Fetch both remotes**
   ```bash
   git fetch origin
   git fetch upstream
   ```

4. **Check divergence**
   ```bash
   git rev-list --left-right --count origin/main...upstream/main
   ```
   Output is `<ahead>\t<behind>`.
   - If `<behind>` is `0`, report that the fork is already up to date with `comet-ml/opik@main` and stop.

5. **Update `main`**
   - Switch to `main` and fast-forward to `origin/main`:
     ```bash
     git checkout main
     git pull --ff-only origin main
     ```
   - If `<ahead>` is `0`, fast-forward directly:
     ```bash
     git merge --ff-only upstream/main
     ```
   - Otherwise, merge `upstream/main` into `main` to preserve fork-specific commits without rewriting history:
     ```bash
     git merge --no-edit upstream/main
     ```
     (Only rebase onto `upstream/main` if the user explicitly asks to rebase; always confirm before force-pushing.)

6. **Handle conflicts (if any)**
   - Run `git status` to inspect conflicted files.
   - Preserve fork-only additions (such as `.agents/skills/sync-upstream/`).
   - If conflicts touch upstream code modified in this fork, stop and ask the user how to resolve them.

7. **Push to fork**
   ```bash
   git push origin main
   ```
   If `main` is protected, push a `sync-upstream-YYYYMMDD` branch and open a PR against `stephen-mcelhose/opik` (`--repo stephen-mcelhose/opik --base main`). Never open a PR against `comet-ml/opik`.

8. **Report summary**
   Report:
   - Previous `main` SHA → new `main` SHA
   - Number of upstream commits integrated
   - Any conflicts resolved or follow-up actions needed
