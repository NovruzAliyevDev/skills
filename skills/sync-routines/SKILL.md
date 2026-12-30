---
name: sync-routines
description: Sync the user's Claude cloud scheduled tasks between their accounts through the private claude-routines repository. Use when the user says "sync et", "taskları sync et", or asks to share, copy or update scheduled tasks across Claude accounts, and right after creating or changing a cloud scheduled task.
---

The clone is `~/claude-routines`. If it is missing: `gh repo clone NovruzAliyevDev/claude-routines ~/claude-routines`. If that fails, ask the user to run `gh auth login` with an account that has access, and stop.

Run `git pull --ff-only` there, then read `SYNC.md` and follow it exactly. Everything else about the sync is in that file.
