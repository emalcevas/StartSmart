# Git workflow

`main` always holds a version that works. Every change reaches it through a short-lived branch and a pull request.

## This repository is public

Anyone can read every file and every past commit. Before each commit, check that it contains no:

- passwords, tokens, keys, certificates, `.ovpn` or `.rdp` files
- VPN profile names, server names or network addresses
- private calendar links or personal details

Real values go in `config.toml`, which Git ignores. `config.example.toml` shows the same settings with made-up values. `.gitignore` catches common secret files, but it does not check what is written inside other files.

If a secret is ever pushed, change or revoke it first. Deleting it in a later commit does not remove it from the history.

## Making a change

1. Start from an up-to-date `main`:

   ```powershell
   git switch main
   git pull --ff-only
   git switch -c phase-1/working-days
   ```

2. Make one focused change, with its tests and documentation.
3. Review it before committing:

   ```powershell
   git status
   git diff
   git add core/calendar.py tests/test_calendar.py
   git diff --staged
   git commit -m "Add working-day check"
   ```

   Add files by name instead of using `git add .`.

4. Push the branch and open a pull request:

   ```powershell
   git push -u origin phase-1/working-days
   ```

5. Check the pull request, merge it with **Squash and merge**, then delete the branch.

Do not commit directly to `main`, and never force-push to it.

## Branch names

| Prefix | Use | Example |
|---|---|---|
| `phase-N/` | Work on a phase of the plan | `phase-2/vpn-connect` |
| `fix/` | A bug fix | `fix/rss-timeout` |
| `docs/` | Documentation only | `docs/setup-guide` |

Branches made by Claude start with `claude/`. A phase can take several small pull requests. Finish one phase before starting the next.

## Commit messages

Write a short instruction that says what the commit does, such as "Add VPN connection check". Explain why in the body when it is not obvious.

## Pull requests

Each pull request says what changed, how it was tested and what remains. Merge only when the tests pass. Anything that depends on Windows, the VPN or Remote Desktop must also be tried on the real PC.

## Versions

When a phase is finished and checked on the PC, tag it. Phase 1 is `v0.1.0`, Phase 2 is `v0.2.0`, and the finished app is `v1.0.0`. Fixes raise the last number.

```powershell
git switch main
git pull --ff-only
git tag -a v0.1.0 -m "Phase 1: core and startup"
git push origin v0.1.0
```

`C:\MorningOS` runs a tagged version. Develop in a separate folder, so that unfinished work never runs in the morning. To update it, or to return to an earlier version:

```powershell
cd C:\MorningOS
git fetch --tags
git switch --detach v0.1.0
```

## Undoing a merged change

Use **Revert** on the pull request. It adds a new commit that undoes the change and keeps the history intact.

## The old project

Until December 2026 this repository held `advanced-alarm`, an Expo phone app from May 2024. Its files are no longer on `main`, but they remain in the history. The last commit with them is `088c3bd`:

```powershell
git switch --detach 088c3bd    # look at the old files
git switch main                # come back
```
