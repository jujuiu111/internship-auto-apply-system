---
name: resume-job-personalization
description: Make small, truthful, role-specific resume edits from a job listing while preserving the candidate's baseline facts, structure, and voice. Use for tailoring an existing resume, not for creating a new resume or inventing achievements.
---

# Resume Job Personalization

Tailor the candidate's existing resume to a supplied job description. The goal is to improve relevance in a recruiter scan and ATS search without turning one application into a different resume.

Read [the evidence bank](references/evidence-bank.md) before editing. It contains the approved accomplishments, target-role variants, and the bullet-writing standard. If considering a project swap or tailoring for frontend/product roles, also read [the project inventory](references/project-inventory.md).

## Scope and decision rule

Default to a **light personalization pass**. Preserve all facts, dates, employers, metrics, and overall resume narrative.

Allowed without asking:

- Reorder existing bullets within a role or project to lead with the most relevant true evidence.
- Rewrite bullets using only facts in the evidence bank or baseline resume. (No fixed rewrite-count cap; edits must stay truthful and relevance-driven.)
- Add a skill or exact job-description keyword only when it is already supported by the candidate's work, coursework, or skills.
- Select a documented bullet variation or use a more relevant truthful technical noun.
- De-emphasize an unrelated bullet when space is needed, but do not delete it.
- Make at most one project swap only when both projects are explicitly marked as approved in the project inventory and the swap makes the application materially more relevant.

Require explicit user approval before:

- Adding or deleting an experience, credential, employer, degree, metric, or date.
- Reordering entire sections, changing a job title, or changing the targeted resume type.
- Adding a claim that is not explicitly supported by the evidence bank or source resume.
- Replacing a strong completed result with a speculative/ongoing project.
- Swapping a project not explicitly approved in the project inventory, or materially altering formatting.

Never invent a metric, user count, revenue result, deployment, ownership claim, tool, customer, security/compliance outcome, or causal result. Do not convert a target, hypothesis, design, or ongoing task into a completed outcome.

## Workflow

1. Read the target job description and baseline resume.
2. Identify the job family and three to five high-signal requirements. Classify each as: direct evidence, adjacent evidence, or no evidence.
3. Choose the smallest set of edits that improves direct-evidence visibility. Prefer bullet order, keyword precision, and the approved variants over broad rewrites.
4. Rewrite each changed bullet using the standard below. Keep the original tense: present progressive for active work, past tense for completed work.
5. Update the skills section only with supported keywords, and remove nothing unless space requires it.
6. Return a concise tailoring note listing changed bullets, keywords intentionally not claimed, and any approval needed. Compile/render the resume when the workflow edits LaTeX/PDF artifacts.

## Bullet standard

Every bullet must answer:

1. What did the candidate personally build, change, diagnose, or own?
2. What difficult mechanism or technical judgment did it require?
3. What bounded system, workload, or scope did it affect?
4. What credible outcome, validation, or enabling capability resulted?

Use: **Action + technical object + mechanism + bounded scope + outcome.**

Lead with a measured result only when it is the strongest true signal. Otherwise, lead with the artifact. Keep one primary verb, active voice, and normally one or two visual lines. Use no more than two or three technical mechanisms unless each is essential.

Strong verbs: Built, Created, Implemented, Designed, Diagnosed, Validated, Instrumented, Hardened, Automated, Reduced, Accelerated, Eliminated.

Avoid: Responsible for, Worked on, Leveraged, Used, Helped with, Will work on, Expected to.

## Targeting guidance

Write this section for YOUR OWN experience. For each job family you target,
note which entries in your evidence bank lead, and which claims are off
limits. Examples of families most candidates need:

- **Backend, distributed systems, databases, infrastructure** — surface
  correctness, fault tolerance, observability, concurrency, performance
  validation, and the strongest systems evidence in your bank.
- **AI infrastructure / agent systems / ML platforms** — surface runtime,
  serving, tooling, or pipeline evidence. Do not add model-training or
  serving claims beyond what your bank documents.
- **Applied ML / data** — surface pipeline reliability, data quality, and
  measured model/system outcomes from your bank.
- **General SWE / product engineering** — surface shipped product impact and
  the clearest completed outcomes. Replace niche terms only when a plainer
  true description helps comprehension.
- **Frontend** — consider a single approved frontend/project swap from the
  project inventory. Prefer documented product and user-facing impact over a
  superficial keyword match; do not claim frameworks or frontend ownership
  without evidence.
- **SRE / reliability / developer tools** — surface fault injection,
  incident, observability, and automation evidence from your bank.

## Safe keyword examples

Keywords from a listing may be used only when your evidence supports them.
For each keyword family in your bank, note the approved terms and the
related claims that are NOT supported. Pattern:

- If the listing says `<keyword family>`, prioritize `<approved terms from
  your work>`. Do not claim `<unsupported adjacent claims>`.

## Final check

Before applying changes, verify:

- Every changed claim is traceable to the baseline resume or evidence bank.
- The job listing's most important requirements appear only where supported implicitly or explicitly.
- No metric or scope was broadened.
- At least one changed bullet clearly improves relevance on a ten-second scan.
- The result is still one page and visually consistent.
