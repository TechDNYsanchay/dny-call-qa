# Claude sessions (handoffs between laptops)

Tarique uses Claude Code on two laptops (home and office). Each session is saved here before switching
machines, so the next Claude can pick up with the same context.

**Claude, before you start work in this repo:**

1. Read the newest file in this folder (by date in the name). It has the state of the app, decisions,
   open items and how-tos.
2. Read `memory/`. These are the previous Claude's memory notes, copied as they were. Import the ones
   you don't already have into your own memory, and keep them up to date there.
3. When the session ends (or Tarique asks to "save the session"), add a new dated file here and update
   `memory/`. Commit, then push to both remotes (`dny` and `personal`).

Never put secrets here (keys, tokens, passwords, webhook URLs with `?secret=`). They live only in
`.env.local` and on Vercel.
