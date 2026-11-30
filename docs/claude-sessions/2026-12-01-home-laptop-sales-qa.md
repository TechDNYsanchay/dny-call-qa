# Session handoff: home laptop, DNY Sales QA Agent (19 Oct to 1 Dec 2026)

Saved 1 Dec 2026 from the home laptop's long-running session "Sales call transcript AI scoring app", so the
office laptop's Claude can continue. The full project notes are in `memory/dny-sales-call-qa-agent.md`;
this file is the summary and the current state.

## Who and what

- **Tarique Shaikh** (tariq@dnyhospitality.com, GitHub `tariquescript`) builds this for **DNY Hospitality**.
  The founders are **Yash Dalwani** ("Yash sir", yash@) and **Nikita** ("Nikita ma'am", nikita@).
  Tarique writes short, informal messages; answer in plain, short English and explain before building
  when he says "first tell me".
- **The app:** DNY Sales QA Agent (`dny-call-qa`), live at https://dny-call-qa.vercel.app. It scores DNY's
  sales calls against the brief's scorecards and reports to the founders.
  - Phone calls come from **Callyzer**.
  - Google Meet sales meetings ("vision calls") come from **tl;dv**.

## Ground rules (keep these)

- **Secrets:** never print, paste or commit them. They're in `.env.local` and Vercel only. When a secret
  has to go into Vercel, Tarique runs `vercel env add` himself; the permission classifier blocks
  Claude from doing it.
- **Vercel (DNY account only):** use `--global-config ~/.local/share/vercel-dny --scope tech-dny` and
  check `vercel whoami` shows `tech-5297`. Never use the personal tariquescript account for DNY.
  - On the home laptop the classifier blocks Claude's `vercel deploy --prod`, so Tarique deploys:
    `cd ~/Documents/"DNY Sales Agent" && ~/.local/bin/vercel deploy --prod --yes --global-config ~/.local/share/vercel-dny --scope tech-dny`
- **Git:** push every commit to both remotes, `dny` (TechDNYsanchay/dny-call-qa) and `personal`
  (tariquescript/dny-call-qa). Author: Tarique Shaikh <tariquescript@gmail.com>. End each commit with
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Test one first:** before anything that spends credits per item (transcription, scoring,
  backfills), run one item, show the result, then do the rest.
- **Don't touch the Call to Action app** (repo DNY-call-to-action, schema `public`). Another session
  owns it. Read it for reference only.
- **Don't change who gets emails** without Tarique. When adding recipients, keep the existing ones.
  Tarique corrected this once when tech@ was dropped.
- **Sidebar and sessions:** make only the sidebar groups he names. TRS (restaurant store) work belongs
  to its own sessions, not this one.

## What's live (all deployed)

| Feature | Commit |
|---|---|
| **One daily email.** At 8 am IST one plain-words email goes to yash@, nikita@ and tech@ (setting `app_settings.daily_email_to`; changed on Team members → "Where reports go"). It covers phone calls, Google Meet meetings, "Needs you today", today's meetings, the roll-up on Mondays and the 1st, and a data check. While it's on, no other report email goes out; only technical alerts go to tech@. A short email still goes on days with no calls. | 3024e55 |
| **Meetings scored minutes after they end.** A `tldv-recent` cron runs every 10 min from 08:30 to 23:30 IST. When a sales meeting's transcript is in, the app fires the scoring routine through its API trigger (`SCORING_ROUTINE_FIRE_URL` and `SCORING_ROUTINE_FIRE_TOKEN` on Vercel). Proven on 18 Nov: about 6 min from the end of the meeting to a score. The 10-min check uses no Claude tokens. | e8057c7 |
| **Add an existing meeting** (`/meetings/existing`). For a sales meeting set up on someone's own calendar: paste the Meet link, and the app puts a silent copy on tech@'s calendar so tl;dv records it, and registers it as sales. Its booking stores `calendar_event_id` as `existing:<id>`; removing it deletes only the copy, quietly. The host must still click Admit when tl;dv knocks (Google's rule). | 14775b4, 319be67 |
| **tl;dv intake.** A meeting booked or added in the app counts as sales even with no outside guest listed. Leads take the booking's client name. | 14775b4 |
| **Meetings page labels.** "Recorded · not scored" for calls under 2 min or not sales calls. | cc0535a |
| Meeting booking from the app (tech@ organises, Meet is open, tl;dv joins with no Admit) | 7efd9e6 |

Since 26 Nov, **Sales QA's database is schema `qa` in the shared Supabase project `dny-agents`
(ref iaxjxefipmdumfukttvv)**, shared with Call to Action. Read README → Database before any
migration; Call to Action's migrations need empty `*_cta_*` placeholders here. The old project
(jlqppprkvlwhtbvhgiik) is deleted.

## Current settings and data (as of 1 Dec)

- **Daily email to:** yash@, nikita@, tech@.
- **Active team:**
  - Founders: Yash and Nikita.
  - Managers: Aayush Negandhi (Sales Manager) and Sanchay Goel (Founder's Office).
  - Executives: Kinjal Soni, Yash Pandey and Tarique; plus three phone lines: Support, Finance, and
    Keyur (supply chain).
  - Consultants: Chef Shishir, Ashwini Bhambhani, Prisha Thakkar, Muhammed Ansari, Keyur Patel, Amal
    Patel and Nilima Giri.
  - Admin: DNY Tech (tech@).
  - Roles were chosen from each person's job (13 Nov).
- **Phone lines:** only 3 of 15 are active in Callyzer: Support, the Keyur supply-chain phone
  (+91 70213 19998, shown as "Manav" until 19 Nov) and Finance.
  - Keyur's phone is all supplier calls. Last time, the scoring run skipped all 31 of its calls as not
    sales. Tarique was asked whether to switch it off and only asked for the rename, so it's still on.
  - Ashwini's Callyzer phone hasn't synced since Apr 2026.
- **Callyzer:** the subscription lapsed from 13 to 17 Nov, so there are no calls for those days (Callyzer
  has none). It has worked again since 18 Nov; the latest call is 30 Nov.
- **Deepgram:** transcribes phone calls only (tl;dv gives meeting transcripts). It's pay-as-you-go,
  about $0.0065/min (nova-3 multilingual plus keyterms), roughly ₹400/month at current volume, still
  on the free $200 credit. The Growth plan ($4k/yr) isn't needed.
- **Routines** (on the Claude Max account shown as "Yash"):
  - `trig_01A1dd3CEF1v7ZSmuLbADGfV` "DNY nightly call scoring": 01:00 and 04:00 IST, plus its API
    trigger.
  - `trig_01KtngjzGCYo5kkfmhEzZ5ug` (recaps): disabled; Tarique deletes it on claude.ai.

## Tests and examples in the data

- 13 Nov "Vision call: Yash × DNY Hospitality" (call 9c1533dd): 30 Red. Yash sir played the consultant
  and Tarique the client. It's filed under Tarique because he booked it.
- 18 Nov "Vision call: Tarique × DNY Hospitality" (call 49b338e3): 10 Red, scored automatically about
  6 minutes after it ended.
- 19 Nov Jinal (host Nikita, arj-csyw-exe): registered by hand, **not recorded**. tl;dv never joined
  because it was on Nikita's own calendar and no Record now was started.

## Open items

- **Switch off "Keyur (supply chain)":** recommended, waiting on Tarique.
- **Phone lines named by label:** Support and Finance should show real people; ask who uses each phone.
- **Team booking habit:** sales meetings should be booked from the app, or added with "Add an existing
  meeting" before they start; otherwise tl;dv doesn't record them.
- **Retention deletion job** (10 days): waiting for Yash sir to confirm the period.
- **Recording consent line on first calls:** Yash sir to decide.
- **Other phones:** need the Callyzer app reinstalled to be tracked (only 3 of 15 are active).

## How-tos

- **Score a call by hand:** `npm run score -- next --call <id>` → write the result JSON → `npm run score -- save <id> <file> --dry-run`, then without `--dry-run`. Guides: `scoring/*.md`.
- **Pull tl;dv meetings now:** `GET /api/cron/tldv-recent` (6 h) or `/api/cron/tldv-sync` (3 days), with
  `Authorization: Bearer $CRON_SECRET` from `.env.local`.
- **Backfill Callyzer:** `/api/cron/callyzer-sync?from=YYYY-MM-DD&to=YYYY-MM-DD` (at most 15 days).
- **Preview the daily email:** `/api/cron/send-reports?day=YYYY-MM-DD&preview=1`. Without `preview` it
  sends once per day; `report_sends` stops repeats.
- **People:** `npm run people -- list | add | deactivate`. Adding with `--callyzer-phone` updates the
  person who has that phone and switches them on.
- **Routine runs:** RemoteTrigger `list_runs` / `get_run_log` on trig_01A1dd3CEF1v7ZSmuLbADGfV.

## Gotchas (home laptop)

- **Supabase CLI:** `npx supabase` hung downloading its binary, both in Claude's sandbox and in
  Tarique's terminal, so migrations couldn't be pushed from there. Office laptop: check
  `npx supabase --version` works before relying on it.
- **Terminal Run button:** the desktop app's Run button once pasted a command twice
  (`…--yescd ~/Documents…`), so the command failed.
- **`next dev`:** stops on its first start to show an upgrade nudge; start it again. Never run
  `next build` locally before `next dev` (delete `.next/` if you do).
- **Ports:** port 3000 is Tarique's WhatsApp bridge. Use 3100 for the dev server.
