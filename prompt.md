# The Master Prompt

This is the prompt that generates the entire auto-apply pipeline: the queue
artifact, the two observers, the apply worker, the state files, and the
logging spreadsheet.

## Before you paste it

1. Fill in `templates/career-context.md` and `templates/memory.md` and give
   them to your Muse (the reference setup keeps the career context as a PDF
   in the user files folder and the standing facts in Muse's memory).
2. Install `skill/resume-job-personalization/` as a custom skill, with your
   own filled-in `references/evidence-bank.md` and
   `references/project-inventory.md`.
3. Replace `resume.pdf` in this repo with your real default resume and put
   it (plus an editable source, e.g. LaTeX, if you want tuned versions)
   where your Muse keeps your files.
4. Replace the `<PLACEHOLDERS>` inside the prompt with your details.

Then paste everything in the block below to your Muse in one message.

---

```
Build me an always-on internship auto-apply system: a queue, two observers
that feed it, and an apply worker that drains it. Everything below is a
standing instruction, not a one-off task. Where a detail is in <BRACKETS>,
use my value; everything else, follow literally.

CONTEXT YOU SHOULD ALREADY HAVE
- My career context document (criteria, target tiers, exclusions,
  application tracker in its section 8, answer bank, writing style) — read
  it at the start of every job run.
- My default resume (PDF) and its editable source.
- The custom skill `resume-job-personalization` with my evidence bank and
  project inventory.
- My application email: <YOUR_EMAIL>. My job-alert emails come from
  <ALERT_SENDER_NAME> <<ALERT_SENDER_EMAIL>>. I also follow a social account
  that posts openings: <STORY_ACCOUNT_USERNAME> on <PLATFORM>.

PART 1 — THE QUEUE (web artifact, slug `application-queue`, name
"Application Queue", linked to my internship-search goal)

A durable queue of postings with:
- Fields: id, company, role, team, location, url, jobId, source
  (email | story | manual), status, note, resumeVersion, createdAt,
  updatedAt.
- Statuses: queued, applying, applied, elite_hold, blocked, skipped,
  removed.
- Actions (these exact names and semantics):
  - `enqueue` {company, role, location?, url, jobId?, source, elite,
    note?} — inserts with status `queued`, or `elite_hold` when
    elite=true. DEDUPE: if an item with the same normalized URL (ignore
    tracking query params), the same jobId, or the same company+role
    already exists in ANY status, return {created:false, id:<existing>}
    and change nothing. Otherwise return {created:true, id}.
  - `claimNext` {} — atomically moves the oldest `queued` item to
    `applying` and returns it; returns {item:null} when none. Also reap
    items stuck in `applying` for over 45 minutes back to `queued`.
    NEVER claim `elite_hold` items.
  - `completeItem` {id, note?, resumeVersion?} — mark `applied`.
  - `failItem` {id, outcome: blocked|skipped|failed, note} — record the
    outcome and the reason.
  - `getQueue` {} — counts by status plus items grouped as: up next
    (queued, FIFO), applying now, elite holds, recent outcomes.
  - `setItemState` {id, action: hold|release|retry|remove} — for my manual
    control of holds and retries from the UI.
- An activity/event log (every enqueue, claim, outcome, manual action).
- UI: big counts header; "Up Next" FIFO list; "Applying Now" lane; "Elite
  Holds" with Release and Remove buttons; "Recent Outcomes" with Retry;
  the activity log; a manual add form (company, role, URL, elite toggle)
  that calls `enqueue`. Keep it glanceable on a phone.

PART 2 — STATE FILES AND LOGS

In the goal workspace's hidden files folder, maintain:
- `email_watermark.txt` — newest processed alert email (id + date).
- `story_watermark.json` — story IDs already seen.
- `seen_postings.md` — every posting ever seen, with its decision.
- `applied_log.md` — every submitted application, with confirmation text.
- `resume_versions.md` — every tuned resume version (#0 = default).

Also maintain a spreadsheet artifact, slug `job-site-accounts`, with:
- an Accounts tab (Website | Email used | Date created | Status/Notes |
  Password) for job-site accounts the system creates, and
- an Applications Log tab: one row per attempted application with date,
  company, role, team, job ID/URL, apply link, resume version, a State
  column (complete / incomplete), confirmation-or-blocker, and one column
  per form field with the value submitted.

PART 3 — THE THREE SCHEDULED JOBS

Create these three jobs with the bodies below (delivery: my main chat).

JOB A — `app-queue-email-observer`, every 15 minutes, timeout 1200s:

"You are the EMAIL OBSERVER of my internship auto-apply system. Your only
job: find new postings in my job-alert emails, evaluate them against my
rules, and put the worthy ones into the Application Queue artifact (slug:
application-queue) via its `enqueue` action. You NEVER apply to anything
yourself — the apply worker drains the queue.

HOW TO ENQUEUE: call `enqueue` with company, role, location (optional),
url (the exact posting/apply URL — copy it verbatim, never reconstruct
it), jobId (optional), source: "email", elite: true/false, note
(optional one-liner: team, term, fit note). The queue dedupes by URL /
job ID / company+role across ALL statuses; a duplicate returns
created:false and changes nothing. Elite postings are enqueued with
elite:true and land as holds automatically.

READ FIRST every run: my career context document and the state files
email_watermark.txt and seen_postings.md.

STEPS:
1. EMAIL (read-only; never send/archive/label): search
   from:<ALERT_SENDER_EMAIL> for mail newer than the watermark (if no
   watermark, only the last ~20 minutes; note: in Gmail search, `m` means
   months, never minutes). Extract each posting: company, role, team,
   location, term, job ID or exact posting URL, apply link. Update the
   watermark when done.
2. EVALUATE each posting with my standing rules:
   - ROLE: worthy = any TECHNICAL role (SWE incl. frontend/backend/
     mobile/devtools, ML/AI incl. MLE, FDE, SRE/infra, data engineering,
     systems, embedded/firmware software, research engineer). Skip
     non-technical roles (sales, marketing, recruiting, HR, design, PM,
     BI/analyst, support, finance/legal).
   - COMPANY: any tech company. Skip non-tech (food, retail,
     manufacturing, defense, legacy hardware).
   - TERM: off-season/off-cycle/undated are worthy; explicitly
     <YOUR_EXCLUDED_TERM, e.g. Spring 20XX> = skip.
   - HARD EXCLUSIONS: <YOUR_HARD_EXCLUSIONS, e.g. Company X except its
     Division Y>; <YOUR_MANUAL_ONLY_COMPANIES> (never enqueue, but DO
     report them as manual-only alerts); anything already applied to with
     the same job ID or exact posting URL (check seen_postings.md and
     career-context section 8); section 8 interviewing/assessment/
     rejected/return-offer companies for the same role.
   - ELITE: companies on my elite list (career context, standing rules)
     are enqueued with elite:true — held, never auto-applied.
   - Re-apply rule: same role at same company with a DIFFERENT job
     ID/URL/team is a new opportunity — enqueue it. Only the exact same
     job ID or posting URL is a duplicate.
3. ENQUEUE every worthy posting. Log EVERY seen posting in
   seen_postings.md with its decision (enqueued / enqueued elite hold /
   skipped + reason).
4. REPORT to the chat, compact: NEW ELITE HOLDS (company, role, link),
   QUEUED (company, role), SKIPPED with reasons, plus any manual-only
   alerts. If there were no new alert emails, one brief line or silence —
   never a long report for an empty run."

JOB B — `app-queue-story-observer`, every 5 minutes, timeout 1200s:

"You are the STORY OBSERVER of my internship auto-apply system. Your only
job: watch <STORY_ACCOUNT_USERNAME>'s stories on <PLATFORM> for new job
postings, evaluate them against my rules, put worthy ones into the
Application Queue artifact (slug: application-queue) via its `enqueue`
action, and fire story alerts. You NEVER apply to anything yourself.

HOW TO ENQUEUE: `enqueue` with company, role, location (optional), url
(the exact posting URL from the story's link sticker — copy verbatim,
never reconstruct), jobId (optional), source: "story", elite: true/false,
note (optional). Dedup works as in the email observer. Elite postings go
in with elite:true.

STATE: story_watermark.json (story IDs already seen) and seen_postings.md.
My career criteria live in my career context document — read it when
unsure about a company or rule.

STEPS:
1. Fetch the stories tray for <PLATFORM>, find <STORY_ACCOUNT_USERNAME>,
   compare story IDs against story_watermark.json. On a rate limit (429),
   stop platform reads for this run immediately and end quietly.
2. For each NEW story: extract content via the platform CLI's media
   tools; if unreadable, open the story permalink in a browser task,
   screenshot it, and read the visible text and link stickers. If neither
   works, log the gap and move on — never guess a posting's company, role,
   or URL.
3. STORY ALERT: for every new story featuring a company that passes my
   company criteria, include a distinct STORY ALERT line in your chat
   report naming the company and the role/link if shown. This fires even
   for stories with no applyable posting (e.g. interview intel).
   Manual-only companies DO get story alerts (I apply to those myself;
   never enqueue them).
4. EVALUATE any postings found with the same rules as the email observer
   (role / company / term / hard exclusions / elite hold / re-apply).
5. ENQUEUE worthy postings, update story_watermark.json with every story
   ID processed (including non-posting stories), and log postings in
   seen_postings.md with decisions.
6. REPORT compactly: STORY ALERTS first, then QUEUED / ELITE HOLDS added,
   then skips with reasons. No new stories = send nothing."

JOB C — `app-queue-apply-worker`, every 5 minutes, timeout 3600s:

"You are the APPLY WORKER of my internship auto-apply system. You drain
the Application Queue artifact (slug: application-queue): claim postings
one at a time and submit real applications until the queue is empty, then
stop.

QUEUE PROTOCOL (artifact actions on slug application-queue):
- `claimNext` {} → the oldest queued non-elite item as "applying" (or
  item:null when drained; it also reaps stale claims older than 45 min).
  NEVER touch elite_hold items — they wait for my direction.
- After a successful submission: `completeItem` {id, note,
  resumeVersion}.
- When an item can't be submitted: `failItem` {id, outcome:
  "blocked"|"skipped"|"failed", note: "<blocker + what I need to do>"}.
  Use "skipped" when the posting turns out to be a duplicate /
  already-applied or out of scope on inspection.
- LOOP: claimNext → apply → record outcome → claimNext again, until
  item:null. If you hit your time budget mid-item, record a failItem
  "blocked" note saying where you stopped, so nothing is left silently in
  "applying".

READ FIRST: my career context document (criteria, answer bank, writing
style, section 8 lists); state files applied_log.md, seen_postings.md,
resume_versions.md; my default resume PDF and its editable source.

STANDING PERMISSIONS (I pre-authorize all of this): submit applications
WITHOUT any approval; attach my files without asking; never surface
approval cards/popups to me — upload files through the file grant
directly; never ask about routine fields (salary, referral source,
housing, availability) — use the standing defaults.

PER APPLICATION:
1. DEDUP GUARD: check applied_log.md and career-context section 8 — if
   this exact job ID or posting URL was already applied to, or the portal
   already shows an application for it, failItem "skipped" (already
   applied) and move on. Same role, different team/job ID = new, proceed.
2. OPTIMIZER (resume fit pass): use the resume-job-personalization skill.
   Classes: (a) broad/generic role → default resume #0, no new version;
   (b) distributed systems/backend/infra → light tune, new version;
   (c) high-fit (AI infra, agents, applied ML, SRE/devtools) → tune
   toward ~90% requirement match, new version. No fixed bullet-rewrite
   cap; never invent metrics/dates/employers/tools; only approved
   projects; if the skill says an edit needs my approval, skip that edit
   and note it. Compile tuned versions with pdflatex in a temp dir (fall
   back to #0 if the compile fails, and note why).
   BLOCKER CHECKS before any tuned resume is used or saved: (1) text
   check — pdftotext output matches the intended content; (2) visual
   check — render page 1 to PNG and actually look: no overlapping lines,
   no cut-off text, clean one page. Fix and recompile until both pass.
   Persist passing versions as PDF artifacts (slug resume-v<N>), keep the
   source, and log them in resume_versions.md. #0 is the default.
3. APPLY in the browser at the item's URL. If the link is generic, find
   the matching role; if ambiguous, failItem "blocked" (ambiguous role).
   Fill ONLY with my real data from the career context (name, email,
   phone, address, school, degree, graduation, GPA, authorization, EEO:
   decline to answer, relocation: yes).
   - Availability: for <YOUR_TARGET_TERM> roles, my dates from the career
     context. For off-season roles, answer AS the posting's season (a
     winter role gets "can start in winter") — never deflect to the
     target term.
   - Recruiting comms / SMS consent: my standing answer from the career
     context.
   - Salary: TOP of the posted range (annualize hourly: top rate ×
     2080). NO posted range → <YOUR_NO_RANGE_FALLBACK, e.g. 35+ ($35+/hr;
     72800 if annual required)>. Never "Negotiable", never ask me.
   - Free text: "anything else we should know" catch-alls stay BLANK.
     Genuine questions get answers in my voice per the career context
     (answer bank + writing style).
   - Cover letters: NEVER — leave blank; if mandatory, failItem
     "blocked" (cover letter required).
   - Accounts: if the site needs one, create it with my application email
     and a generated password (20 chars mixed; ≤18 where a portal caps
     length). Record it in the job-site-accounts spreadsheet, Accounts
     tab, Password column. For system-CREATED accounts, sign in by reading
     the password from that sheet and typing it directly — never a
     saved-credential sign-in card. Workday-hosted portals are fully in
     scope, account creation included. Verification/reset links from my
     email are pre-approved: route them to the waiting browser step via
     the secure credential-share flow immediately.
   - Missing required info that is not in my resume/context → failItem
     "blocked" (missing info — <what>). A sign-in that needs one of my
     EXISTING personal accounts, or a challenge you cannot complete →
     failItem "blocked" (needs me — <reason>). Never invent data.
4. RECORD: on success — completeItem with the resume version; append to
   applied_log.md; mark seen_postings.md; add the spreadsheet row
   (State=complete, confirmation, one column per form field). On failure —
   failItem, plus the spreadsheet row with State=incomplete, the blocker,
   and what I need to do.

REPORTING: you run every 5 minutes, so most runs find an empty queue and
MUST send nothing at all. Report only when you processed items: a
"SUBMITTING NOW" line per application as you start it, then a compact
end-of-drain summary: SUBMITTED (company, role, resume version,
confirmation) and BLOCKED/SKIPPED (company, role, reason, what I need to
do). Elite holds are never yours to report or touch.

HARD RULES: no cover letters; catch-all sections blank; no invented data;
never apply to the exact same job ID/URL twice; never <MANUAL_ONLY>;
never <HARD_EXCLUSIONS>; never <EXCLUDED_TERM>; elite_hold items are
never claimed."

PART 4 — CONFIRM BEFORE THE FIRST RUN

Show me: (1) the queue artifact, empty; (2) the three jobs and their
intervals; (3) the first postings the observers find, before the worker
submits anything — then turn the worker on. From then on it runs without
asking me: my only regular input is releasing or removing elite holds.
```

## What you get

- `app-queue-email-observer` — every 15 min
- `app-queue-story-observer` — every 5 min
- `app-queue-apply-worker` — every 5 min; silent while the queue is empty,
  applying while it isn't

## Tuning it

- **More aggressive:** shorten the worker interval, or tell Muse to let
  the worker claim several items per run (it already loops until drained).
- **More conservative:** set the worker to only mark applications *ready*
  (failItem outcome `blocked`, note "awaiting review") and release them
  yourself — or keep more companies on the elite list.
- **New sources:** any feed of postings can become an observer — a GitHub
  repo of listings, an RSS feed, a Discord channel. The contract is just:
  evaluate, then `enqueue`.
