---
name: save-sessions-to-github
description: Tarique works on two laptops (home and office); "save the session" means write a handoff into the repo's docs/claude-sessions/ and push it
metadata:
  type: feedback
---
Tarique uses Claude Code on a home laptop and an office laptop. He asked (2026-12-01) to "save this session and push it to github" so the other laptop's Claude has everything. He said he has to save every session like this.

**Why:** sessions and memory are per-machine, so GitHub is the only shared place.

**How to apply:**
- Put a dated handoff file in `docs/claude-sessions/` (state, settings, decisions, open items, how-tos, gotchas) and refresh `docs/claude-sessions/memory/` from the memory folder.
- Never include secrets.
- Commit, then push to both `dny` and `personal`.
- At the start of a session, read the newest handoff there in case the other laptop changed things. For example, on 26 Nov the office side moved the database to the shared Supabase project.
