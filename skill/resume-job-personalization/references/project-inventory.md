# Project Inventory and Swap Rules — TEMPLATE

This inventory separates projects that are ready for autonomous use from
projects that need your confirmation first. The tailoring system may use or
swap **only** entries marked **approved**, and only under the rules below.

## How to fill this in

For every project that could appear on your resume, record:

- **Status:** Approved / Confirm first / Not approved.
- **Best fit:** the role families where this project is the strongest signal.
- **Stack:** languages and tools you can honestly claim.
- **Evidence:** what you built and the measured/validated results — only
  numbers you can defend in an interview.
- **Do not claim:** targets stated as results, production adoption you don't
  have, features that are designed but not built.
- **Selection / swap rule:** when this project may replace another on the
  resume, and which one it replaces. At most **one** swap per resume, and
  only between two approved projects.

Also name your **default project pair** (or single project): what stays on
the resume for most roles.

---

## Default projects: retain for most technical roles

### <Project A — short descriptive name>

- **Status:** Approved.
- **Best fit:** <role families>.
- **Stack:** <languages, tools>.
- **Evidence:** <what it does, how it works, measured results>.
- **Do not claim:** <targets, unbuilt features, others' work>.

### <Project B — short descriptive name>

- **Status:** Approved.
- **Best fit:** <role families>.
- **Stack:** <languages, tools>.
- **Evidence:** <...>.
- **Do not claim:** <...>.

## Swappable projects

### <Project C — short descriptive name>

- **Status:** Approved.
- **Best fit:** <role families>.
- **Selection rule:** May replace <Project A or B> when the listing
  emphasizes <topics>. Never replaces both.
- **Evidence:** <...>.
- **Do not claim:** <...>.

## Confirm-first / not approved

### <Project D>

- **Status:** Confirm first — <what is missing before it can be used, e.g.
  no verified metrics yet, or not actually built>.

### <Project E>

- **Status:** Not approved — <why, e.g. a group project where your part is
  not separable, or a tutorial clone>.

---

## Worked example (fictional — replace with your own)

### CacheLab: Redis-compatible cache in Rust

- **Status:** Approved.
- **Best fit:** systems, backend performance, infrastructure.
- **Stack:** Rust, tokio.
- **Evidence:** RESP protocol, LRU + TTL eviction, 38k ops/sec on a laptop
  benchmark vs 41k for real Redis on the same machine; 24 tests passing.
- **Do not claim:** production use, clustering (designed, not built), or
  "faster than Redis" (the benchmark says the opposite).

### StudyBoard: collaborative whiteboard

- **Status:** Approved.
- **Best fit:** product engineering, frontend-leaning roles.
- **Selection rule:** May replace CacheLab for product/frontend listings
  only.
- **Evidence:** React + WebSockets, 200-student class pilot, conflict-free
  cursors via CRDT library.
- **Do not claim:** sole authorship (built with two teammates; your part:
  the sync layer).
