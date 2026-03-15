# ⎇ Git Dojo

An interactive terminal game to practice git — one challenge at a time.

## What it is

Git Dojo sets up a real temporary git repository for each challenge. You run git commands to achieve the goal, type `exit` when done, and your work is checked automatically. Points, streaks, and levels keep track of your progress.

## Usage

```bash
bash git-dojo
```

Requires `git` in your `PATH`. Each challenge arena is a real git repo — nothing is simulated.

## How it works

1. Pick a lesson from the menu
2. Read the challenge description and current repo state
3. Press Enter — a shell opens inside the repo
4. Run git commands to complete the challenge
5. Type `exit` — your result is checked automatically

Before opening the shell you can press:
- `h` — show a hint (earns half points)
- `s` — skip the challenge

## Lessons

| # | Lesson | Key commands |
|---|--------|-------------|
| 1 | Git Basics | `init` `add` `commit` `log` `diff` |
| 2 | Undoing Things | `amend` `restore` `reset` `revert` |
| 3 | Branching | `branch` `switch` `merge` |
| 4 | Rebasing | `rebase` `rebase -i` squash/fixup |
| 5 | Remote Repositories | `remote` `fetch` `pull` `push` |
| 6 | Stashing | `stash` `pop` `apply` `-u` |
| 7 | Tagging | `tag -a` past commits `tag -d` |
| 8 | Git Tools | `cherry-pick` `reflog` `clean` `blame` |
| r | Random Challenge | grab bag from all topics |
| ? | Quick Reference | cheat sheet |

## Inspiration

Git Dojo is based on **[Pro Git](https://git-scm.com/book)** by Scott Chacon & Ben Straub (free online). Lessons follow the book's chapter order — Basics → Branching → Remotes → Tools.
