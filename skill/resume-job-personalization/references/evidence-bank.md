# Evidence Bank and Approved Variations — TEMPLATE

This file is the single source of truth the tailoring skill may draw from.
If a fact is not here (or on the baseline resume), the system must never put
it on a tailored resume.

## How to fill this in

- One section per employer / experience. Under each, list **supported
  facts**: things you personally did, with the real numbers, tools, and
  scope. Be precise and bounded — "across 40+ incidents" is usable,
  "huge scale" is not.
- Under the facts, add **variations**: pre-approved rephrasings of the same
  facts aimed at different role families (backend, AI infra, data, product,
  ...). The skill selects and lightly adapts these instead of inventing new
  phrasing.
- Add a **Do not claim** line wherever a tempting claim is NOT true (a
  target you haven't hit, a tool you only read about, a result owned by the
  wider team rather than you).
- Keep it honest and current. When a number changes, update it here once —
  every future tailored resume inherits the correction.

## Canonical bullet-writing framework

**Action + technical object + mechanism + bounded scope + outcome.**

Use a result-first opening only for a clear, attributable metric. Otherwise,
lead with the artifact. Keep a single primary verb, preserve tense, and
retain technical detail only when it proves difficulty, judgment, or fit.

Evidence hierarchy:

1. Direct user, business, cost, latency, correctness, or reliability result.
2. Bounded operational result: incidents resolved, failures reproduced, teams enabled, services migrated.
3. Workload or scale directly handled by the implementation.
4. Technical validation: benchmarks, fault tests, deterministic checksums.
5. Background system scale or prestige.

Do not attribute surrounding system scale to your personal impact. Example:
say you built a triage tool for the payments platform; do not say you
"automated a trillion transactions."

---

## <Employer 1 — Team / Product>

### Supported facts

- <Fact: what you built or owned, with the real mechanism and scope.>
- <Fact with a measured outcome: metric, before → after, across how many
  incidents / users / requests.>
- <Fact about a hard diagnosis, migration, or reliability improvement.>
- **Do not claim:** <adjacent claim that is not true for you.>

### <Role-family> variation

- <The same facts, rephrased to lead with what this family cares about.>
- <One or two bullets is typical.>

### <Other role-family> variation

- <Same facts, different lead.>

## <Employer 2 — Team / Product>

### Supported facts

- <...>

### <Role-family> variation

- <...>

<!-- Repeat per experience. Add research, teaching, or leadership sections
the same way if they are on your resume. -->

---

## Worked example (fictional — replace with your own)

## Northwind Labs — Platform Team

### Supported facts

- Built a log-search service in Go over 2B stored events; p95 query latency
  fell from 900ms to 210ms after adding a tiered index.
- Wrote the team's first chaos test suite; it caught 3 failover bugs before
  they reached production.
- **Do not claim:** Kubernetes administration (the platform team owned the
  clusters), or the 40% cost saving from the storage migration (a teammate's
  project).

### Backend / infrastructure variation

- Built a Go log-search service over 2B events, cutting p95 query latency
  900ms → 210ms with a tiered index.
- Created the team's first chaos test suite for failover paths; caught 3
  production-bound bugs pre-release.

### Data variation

- Built a Go log-search service indexing 2B events with tiered storage,
  cutting p95 query latency from 900ms to 210ms.
