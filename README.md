# Internship Auto-Apply System for Muse

An always-on pipeline that finds internship postings, queues the ones worth
applying to, and submits real applications for you — with a human (you) kept
in the loop only where you choose to be.

It is built entirely out of things Muse already has: scheduled jobs, a web
artifact used as a queue, a browser, and a resume-tailoring skill. No external
services, no code to host.

## How it works

```
                 ┌─────────────────────┐
  job-alert      │   EMAIL OBSERVER    │  every 15 min
  emails ───────►│  filter + enqueue   ├──────┐
                 └─────────────────────┘      │
                                              ▼
                 ┌─────────────────────┐   ┌───────────────┐
  story posts    │   STORY OBSERVER    │   │  APPLICATION  │
  from a job- ──►│  filter + enqueue   ├──►│     QUEUE     │
  posting acct   └─────────────────────┘   │  (artifact)   │
                                           └──────┬────────┘
                 ┌─────────────────────┐          │ claim next
                 │    APPLY WORKER     │◄─────────┘
                 │  every 5 min: while │
                 │  the queue is not   │
                 │  empty, tailor the  │
                 │  resume and submit  │
                 └─────────────────────┘
```

- **Observers** never apply to anything. They watch a source (your job-alert
  emails; a social account that posts openings), evaluate each posting
  against your rules, and enqueue the worthy ones. Duplicates are rejected by
  the queue itself (same URL, job ID, or company+role can never be queued
  twice).
- **The queue** is a web artifact with lanes: *Up Next*, *Applying Now*,
  *Elite Holds* (top-tier companies that are never auto-applied — you release
  or remove them yourself), *Recent Outcomes*, and an activity log. It also
  has a manual add form, so you can drop in a link yourself.
- **The apply worker** wakes every 5 minutes. While the queue is non-empty it
  claims the oldest posting, runs a resume fit pass (below), fills and submits
  the application in the browser, and records the outcome back into the queue,
  an applied log, and an accounts/applications spreadsheet.

## The resume optimizer

Every application gets a fit pass from the `resume-job-personalization` skill
in `skill/`:

- broad/generic role → your default resume, untouched
- backend / distributed / infra role → a light tune (reorder + a few rewrites)
- high-fit role → a deeper tune toward the listing's requirements

The skill is *truthfulness-bound*: it may only reorder, rephrase, and select
from facts in your **evidence bank**, and may only use projects marked
**approved** in your **project inventory**. It never invents metrics, dates,
employers, or tools. Every tuned resume must pass two checks before it is
used: a text check (extracted PDF text matches the source) and a visual check
(render page 1 and look at it — one clean page, no overlaps or cut-offs).

## Rules the system runs on (all configurable)

- Apply to any technical role at any tech company; skip non-technical roles
  and non-tech companies.
- Off-season / off-cycle postings count. Availability answers match the
  posting's own season.
- **Elite hold:** companies on your elite list are queued as holds and never
  auto-applied. You decide on those.
- **No cover letters, ever.** "Anything else we should know" boxes stay blank.
  Real questions get real answers, in your voice, from your answer bank.
- **Salary fields** get the top of the posted range (hourly × 2080). No range
  posted → a configurable fallback (default: `35+`).
- **Re-apply rule:** the same role at the same company is fine *unless* it is
  the exact same job ID / posting URL.
- **Accounts:** the worker creates job-site accounts with generated passwords
  and records them in the spreadsheet — never in the chat.
- Nothing is ever invented. If a form needs a fact that is not in your
  documents, the application is marked blocked with the reason.

## Set it up for your own Muse

1. **Fill in the templates** (30–60 min, one time):
   - `templates/career-context.md` → your criteria, target companies,
     exclusions, personal form data, answer bank, writing style. Save it
     where your Muse keeps your files (the reference setup uses a PDF, any
     readable doc works).
   - `templates/memory.md` → the standing rules and facts your Muse should
     always remember.
   - `skill/resume-job-personalization/references/evidence-bank.md` → every
     accomplishment you can prove, with approved phrasing variations.
   - `skill/resume-job-personalization/references/project-inventory.md` →
     which projects the system may use or swap in, and what it must never
     claim about them.
2. **Replace `resume.pdf`** with your real default resume. Keep a LaTeX (or
   other editable) source next to it if you want tuned versions compiled.
3. **Give Muse the prompt** in [`prompt.md`](prompt.md). It creates the
   queue artifact, installs the three scheduled jobs with their full
   instructions, and wires up the state files and spreadsheet.
4. **Connect the sources**: a Gmail (or other mail) account Muse can read,
   and — for the story observer — a logged-in account for whichever social
   feed you follow for postings. Tell Muse which alert sender / account to
   watch.
5. Watch the queue board. Release elite holds you want applied; remove the
   ones you don't.

## Repository layout

| Path | What it is |
|---|---|
| `prompt.md` | The master prompt that generates the whole pipeline |
| `skill/resume-job-personalization/SKILL.md` | The resume-tailoring skill |
| `skill/resume-job-personalization/references/evidence-bank.md` | Template: your provable accomplishments |
| `skill/resume-job-personalization/references/project-inventory.md` | Template: approved projects + swap rules |
| `templates/career-context.md` | Template: criteria, tiers, exclusions, answer bank, style |
| `templates/memory.md` | Template: standing facts, preferences, and rules |
| `resume.pdf` | Placeholder — replace with your default resume |

## Honest notes

- Some sites fight automation (CAPTCHAs that loop, locked accounts). The
  worker logs those as *blocked* with what you need to do; a few applications
  will always need a human minute.
- The system submits real applications with your real data. Read the rules in
  `prompt.md` before switching it on, and keep your elite list current.
- Start conservative: watch the first days of submissions, then loosen.
