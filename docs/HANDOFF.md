# Handoff: DNY Sales QA Agent

Written 1 Dec 2026, before moving to another computer. The README covers setup and the database. This
file covers what the README doesn't: what's done, what's still open, and what was decided in chat.
Longer session notes are in `docs/claude-sessions/`.

Live app: https://dny-call-qa.vercel.app · Repos: `TechDNYsanchay/dny-call-qa` (main copy) and
`tariquescript/dny-call-qa` · Database: schema `qa` in the shared Supabase project `dny-agents`.

## 1. What's done

**Scoring**
- **Phone calls (Callyzer).** Calls are synced every 15 min. Calls over 2 minutes from active phones
  are transcribed by Deepgram and scored overnight by the Claude routine "DNY nightly call scoring"
  (01:00 and 04:00 IST) against the First Call Sheet.
- **Google Meet sales meetings (tl;dv).**
  - A 10-minute check (`tldv-recent`, 08:30 to 23:30 IST) stores new sales meetings, using tl;dv's own
    transcript. It then starts the scoring routine straight away through its API trigger.
  - Score to app in about 6 minutes after the meeting ends (proven 18 Nov). The nightly runs catch
    anything missed.
- **Sorting sales from client meetings.** A meeting counts as sales if any of these is true:
  - it was booked or added in the app (matched by Meet code);
  - its title says "Vision call";
  - the client's first call fixed a meeting around that date.
  
  Client meetings are left to the Call to Action app.
- **Second opinions.** Red and borderline calls are rescored by a later run, and disagreements are
  flagged for a founder.

**Meetings**
- **Book a sales meeting** (Meetings page). The app creates the Google Calendar event on tech@'s
  calendar with an open Meet, so tl;dv joins with no Admit click.
- **Add an existing meeting** (Meetings page, `/meetings/existing`). For meetings set up on someone's
  own calendar: paste the Meet link before it starts, and the app adds a silent copy to tech@'s
  calendar so tl;dv records it.
  - Nobody is emailed.
  - The host still clicks Admit when tl;dv knocks.
  - "Remove" deletes only the copy, quietly.

**Reports**
- **One daily email, 8 am IST,** to yash@, nikita@ and tech@. It covers:
  - yesterday in 30 seconds;
  - phone calls per person, with one coaching line each and at most 2 calls to listen to;
  - Google Meet meetings (score, what was agreed, went well, to fix);
  - "Needs you today" (missed calls not returned, call-backs due, interested leads with no meeting,
    disputed scores, scorings that disagree);
  - today's meetings;
  - the weekly roll-up on Mondays and the monthly one on the 1st;
  - a score key and a data check.
  
  While this mode is on, no other report email goes out. Technical failure alerts still go to tech@.
  A short email goes on days with no calls.
- **The app's screens:** Team, call pages with transcripts and quotes, Follow-ups, Leads, Roll-ups,
  Scorecards (founders' calibration), Examples, call-sheet versions, Team members, CSV downloads.

**Team (13 Nov), roles chosen from each person's job**
- Founders: Yash and Nikita.
- Managers: Aayush Negandhi and Sanchay Goel.
- Executives: Kinjal Soni, Yash Pandey and Tarique; plus the Support, Finance and Keyur (supply chain)
  phones.
- Consultants: Chef Shishir, Ashwini Bhambhani, Prisha Thakkar, Muhammed Ansari, Keyur Patel, Amal
  Patel and Nilima Giri.
- Admin: tech@.

**Recent commits:** 3024e55 daily email · e8057c7 instant meeting scoring · 14775b4 / 319be67 add
an existing meeting · cc0535a meeting labels · 454d764 move to the shared Supabase project (done in another session).

## 2. Pending, or promised next

- **Keyur's supply-chain phone** (+91 70213 19998, was shown as "Manav") is still switched on. All 31
  of its recorded calls were supplier calls, skipped as "not a sales call". Switching it off was
  recommended; Tarique only asked for the rename, so it's waiting on his yes.
- **Phone lines named by label:** "Support" and "Finance" calls show under those labels. Waiting for
  who uses each phone, so the email and screens can name the person.
- **Recordings retention:** the 10-day deletion job is built only as a plan. Waiting for Yash sir to
  confirm the period. Scores and quotes are kept regardless.
- **The 13 Nov test meeting** (Yash sir playing the consultant, call 9c1533dd, 30 Red) is filed under
  Tarique. Moving it under Yash was offered; no answer yet.
- **tl;dv's own webhook** for meetings isn't set up. It's optional: the 10-minute check covers it, and
  the webhook would only save a few minutes.
- **The disabled recap routine** (`trig_01KtngjzGCYo5kkfmhEzZ5ug`): Tarique deletes it at
  claude.ai/code/routines (the API can't delete routines).

## 3. Client feedback not yet acted on

From DNY (Yash sir, Nikita ma'am and the team), via Tarique:

- **Callyzer coverage.** Only 3 of the 15 phones in Callyzer are in use (Support, Keyur's supply-chain
  phone, Finance). The other 12 haven't synced for months; Ashwini's last call was Jan 2026. Those
  phones need the Callyzer app reinstalled or signed in again to be tracked. That's DNY's action.
- **Callyzer gap.** The subscription lapsed from 13 to 17 Nov, and Callyzer has no calls for those days.
  Nothing to fetch, but founders should know those days are missing from reports.
- **Booking habit.** Nikita's 19 Nov meeting with Jinal was set up on her own calendar and **wasn't
  recorded**. The team needs to book sales meetings from the app, or add them with "Add an existing
  meeting" before they start. Not yet communicated to the team.
- **Yash sir's open decisions** (since Oct–Nov):
  - whether telling the client "this call is recorded" is mandatory (then it joins the Opening score);
  - the retention period;
  - the backup admin and a dedicated recording account (meetings@ in place of tech@);
  - the final roles.

## 4. Decisions from our chat that aren't in the docs yet

The README still says "sends each person a QA report at 8 am"; in practice, one daily email mode is on.

- **One email a day** to founders, with everything in it, and a short one on no-call days (Tarique,
  17 Nov). Recipients: yash@, nikita@, **and tech@**. Keep tech@: dropping it was a mistake Tarique
  corrected.
- **Keep the 10-minute tl;dv check.** It uses no Claude tokens; only scoring uses tokens, once per
  sales meeting. Tarique chose it over "check only around booked meetings" (17 Nov) because it also
  catches meetings not booked through the app.
- **Scoring right after meetings** runs on the existing Claude Max routine via its API trigger, the
  same way the Call to Action app does it. No Anthropic API key (DNY's earlier decision stands).
- **Deepgram** stays on pay-as-you-go: about $0.0065/min, roughly ₹400/month at today's volume, still on
  the free $200 credit. The $4k/year Growth plan isn't needed. Top-ups are by card at
  console.deepgram.com/billing.
- **Roles for non-sales staff:** culinary, ops, procurement, marketing and finance people are
  "consultant" (they see only their own meetings). The Sales Manager and Founder's Office are
  "manager".
- **Rename "Manav" to "Keyur (supply chain)":** Callyzer itself renamed the phone (19 Nov).
- **Test one before bulk:** for anything that spends credits per item, do one, show it, then the rest.
- **"Add an existing meeting" needs no database change.** It marks its bookings with
  `calendar_event_id = "existing:<id>"`. The `meeting_bookings.existing` column added by hand on the
  old project is unused.

## 5. Run and deploy

**Run locally.** See the README. In short:
```bash
npm install
npm run dev -- -p 3100      # port 3000 is taken by another app on the home laptop
npm test && npm run typecheck && npm run lint
```
`next dev` may stop on its first start to show an upgrade notice; just start it again. Don't run
`next build` locally before `next dev`; delete `.next/` if you do.

**Deploy (DNY's Vercel account only, team `tech-dny`, project `dny-call-qa`).** Check the login first:
```bash
~/.local/bin/vercel whoami --global-config ~/.local/share/vercel-dny     # must say tech-5297
cd ~/Documents/"DNY Sales Agent" && ~/.local/bin/vercel deploy --prod --yes --global-config ~/.local/share/vercel-dny --scope tech-dny
```
Git isn't connected to Vercel, so every deploy is by hand. Push each commit to both remotes:
`git push dny main` and `git push personal main`.

**Database migrations:** read the README's Database section first (schema `qa`, the `*_cta_*`
placeholders), then run `npx supabase db push --linked --yes`. On the home laptop `npx supabase` hung
while downloading; check it works on the new machine.

**Environment variables.** Names only; values are in `.env.local` and on Vercel. Never commit them.

| Group | Names |
|---|---|
| App and Supabase | `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` |
| Sign-in | `GOOGLE_SIGN_IN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` (the last two are only for `supabase config push`) |
| Booking meetings (Google Calendar) | `GOOGLE_CALENDAR_CLIENT_ID`, `GOOGLE_CALENDAR_CLIENT_SECRET`, `RECORDING_ACCOUNT_EMAIL` (optional, default tech@) |
| Callyzer | `CALLYZER_API_BASE`, `CALLYZER_API_KEY`, `CALLYZER_WEBHOOK_SECRET` |
| tl;dv | `TLDV_API_KEY`, `TLDV_WEBHOOK_SECRET`, `TLDV_API_BASE` (optional) |
| Transcription | `TRANSCRIBE_PROVIDER`, `DEEPGRAM_API_KEY` (also `SARVAM_API_KEY` and `ELEVENLABS_API_KEY` from the comparison test) |
| Scoring | `SCORING_TOKEN` (the routine calls the app with it), `SCORING_ROUTINE_FIRE_URL`, `SCORING_ROUTINE_FIRE_TOKEN` (the app starts the routine with them) |
| Scheduled jobs | `CRON_SECRET` |
| Email | `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_HOST` and `SMTP_PORT` (optional, Gmail by default), `REPORTS_TO` (test inbox fallback), `ALERTS_TO` (optional, default `SMTP_USER`), `RESEND_API_KEY` (unused) |
| Monitoring | `SENTRY_DSN` |

**Accounts and services:**
- **Supabase:** `dny-agents` (ref iaxjxefipmdumfukttvv), in tech@'s organisation.
- **Vercel:** team `tech-dny`.
- **tl;dv and Google Calendar:** tech@.
- **Scoring routine:** `trig_01A1dd3CEF1v7ZSmuLbADGfV`, on the Claude Max account shown as "Yash".
- **Callyzer:** the sandbox API host is in use; the production host needs the paid API add-on.
- **Deepgram:** pay-as-you-go.
