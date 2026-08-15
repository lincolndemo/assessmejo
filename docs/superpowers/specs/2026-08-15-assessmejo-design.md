# AssessMejo — Design Spec

**Date:** 2026-08-15
**Status:** Approved for planning
**Owner:** Ola (TedPrime)

## 1. Product

AssessMejo assesses how a working professional currently uses AI, and returns a personalised, role-specific plan of what they should learn next to do their actual job better.

It is not a course platform. It does not try to teach anyone "AI" as a subject. An HR manager does not need to know what a transformer is. They need to build an onboarding agent. A teacher needs lesson notes and instructional materials. A finance analyst needs models and variance analysis. AssessMejo works out which of those practical outcomes is worth the most to this specific person right now, and hands them the steps.

### Primary user

A working professional in one of three roles, most likely arriving from Ola's YouTube channel or LinkedIn.

### Success criteria for v1

1. A user completes the assessment in under 8 minutes.
2. The resulting plan is specific enough that the user could start the first module the same day.
3. Completion-to-email conversion is measurable and reported.
4. The three role task maps are accurate enough that a practitioner in that role recognises their own week in them.

### V1 roles

| Slug | Role |
|---|---|
| `educator` | Educator / Teacher / Lecturer |
| `public-sector` | Government and public sector professional |
| `finance` | Finance professional |

## 2. Competence model

### Two axes

A single "AI skill score" is what makes competing tools feel generic. AssessMejo measures two things separately.

**Breadth** — how many of the role's task domains the user applies AI to at all.

**Depth** — how sophisticated that application is, per domain, on a five rung ladder:

| Rung | Name | What it looks like |
|---|---|---|
| 0 | Unaware | Does not use AI for this task |
| 1 | Casual | Ad hoc chatting, no repeatability |
| 2 | Applied | Repeatable prompts used on real work |
| 3 | Systematised | Saved workflows, custom assistants, own data |
| 4 | Builder | Agents, automation, integration with other systems |

A user who chats to an assistant about everything is wide and shallow. A user who has automated one reconciliation is narrow and deep. They need opposite plans. One number cannot separate them, which is precisely why there are two axes.

### Task maps

Each role has exactly five task domains.

**Educator**
1. Lesson planning
2. Instructional materials
3. Assessment and feedback
4. Student and parent communication
5. Admin and reporting

**Government / public sector**
1. Report and policy drafting
2. Citizen and stakeholder communication
3. Data analysis for planning
4. Procurement and documentation
5. Internal process automation

**Finance**
1. Financial modelling
2. Variance and analysis
3. Reporting and board packs
4. Forecasting
5. Reconciliation and audit prep

## 3. Assessment mechanics

### Intake

Collects, in this order:

1. Role (one of three).
2. Which task domains are core to their daily work. Multi select across the five domains for their role.
3. Which AI tools they currently use, if any.
4. One free text box: "What is the last thing you used AI for at work?"

Free text is never scored. It exists only as context for personalisation.

### Scenario questions

Twelve per role:

- **10 domain questions**, two per task domain.
- **2 cross-cutting questions** covering verification of AI output, and what the user would paste into a public tool.

All are multiple choice. Every option is authored to map to a specific depth rung. Scoring is therefore deterministic, reproducible, and free to run. This is a deliberate rejection of free text scoring, which is expensive, non-reproducible, and impossible to defend when a user disputes their result.

A second free text box appears after the scenarios: "What is the one task you most wish AI could take off your plate?" Also unscored, also used for personalisation.

### Scoring

Pure function. No AI, no network.

For each domain, the user's rung is the **lower** of the two answered rungs for that domain. Claiming a high rung on one question while answering the paired question at rung 1 indicates inconsistent practice rather than competence, and the conservative reading produces a more useful plan.

Derived profile values:

- `rungs`: map of domain to rung, 0 to 4.
- `breadth`: count of domains at rung 2 or above, 0 to 5.
- `depth`: highest rung reached in any domain.
- `shape`: one of `beginner`, `wide-shallow`, `narrow-deep`, `balanced`, derived from breadth and depth by fixed thresholds.

The two cross-cutting questions do **not** produce a domain rung. They set a `practiceQuality` flag of `ok` or `at-risk`. `at-risk` means the user neither verifies output nor thinks about what they paste into public tools.

### Gap ranking

Pure function.

For each domain:

- `impact` = 3 if the user named it core at intake, 2 if it belongs to their role but was not named core, 1 otherwise. (In practice every domain belongs to the role, so values are 3 or 2.)
- `headroom` = 4 minus current rung.
- `gapScore` = `impact` × `headroom`.

Domains at rung 4 score zero and are never recommended. The top three by `gapScore` become the plan. Ties break by lower current rung first, then by domain order in `role.json`, so ranking is fully deterministic.

The recommended target is always **current rung plus one**. A three rung jump is a fantasy and presenting one destroys trust in the whole plan.

If `practiceQuality` is `at-risk`, the third slot is replaced by the shared guardrail module. Poor verification habits compound every other thing the user learns, so this outranks a domain gap.

## 4. Content model

### Structure

```
content/roles/<role>/
  role.json          # task map, 5 domains, display copy
  scenarios.json     # 12 questions, each option mapped to a rung
  modules/*.mdx      # 10 modules, 2 per domain
content/shared/
  modules/*.mdx      # 2 guardrail modules (verification, data handling)
```

All content is validated with Zod at build time. Malformed content fails CI. It never reaches a user.

### Modules

A module is **one practical outcome**, never a topic. "Build an onboarding agent for new staff", not "Introduction to Agents".

Every role has exactly **two modules per domain**:

- **foundation**, targeting rung 2 (Applied). Selected when the user's current rung is 0 or 1.
- **advanced**, targeting rung 3 or 4. Selected when the user's current rung is 2 or 3.

This two band structure exists to make coverage provable. Ten modules cannot cover twenty arbitrary domain-rung pairs, but they cover two bands across five domains exactly. Since rung 4 domains are never ranked, every rankable gap is guaranteed a module.

Total v1 content backlog: **3 role task maps, 36 scenario questions, 32 modules.**

### Module template

Fixed frontmatter and sections:

| Field | Purpose | AI may rewrite |
|---|---|---|
| `domain`, `band`, `targetRung` | Selection metadata | No |
| `title` | The outcome | No |
| `intro` | Why this matters in this role | Yes |
| `tools` | What they need | No |
| `steps` | Numbered procedure | No |
| `promptSeed` | The prompt or spec to copy | Yes, domain content only |
| `example` | A worked example | Yes |
| `verify` | How to confirm it worked | No |
| `pitfall` | The usual failure | No |

`steps` and `verify` render verbatim from source. These are the parts Ola approved and the parts a user will act on. The AI personalises framing and examples, never procedure.

## 5. Personalisation

Exactly one model call per completed assessment.

**Input:** the profile, both free text answers, the user's stated tools, and the full source of the three selected modules.

**Output:** structured JSON containing, per module, a rewritten `intro`, `example`, and `promptSeed`, plus a short plan level summary tying the three modules to the user's stated work.

**Model:** Claude Sonnet 5 (`claude-sonnet-5`). Adequate for constrained rewriting, and the cost profile suits an unauthenticated free funnel.

**Fallback is mandatory.** If the call fails, times out, or returns unparseable output, the user still receives their plan, rendered from curated source with no personalisation. Module selection is already complete by that point because it is done by pure functions. Personalisation is an enhancement, never a dependency. An outage must never produce "sorry, try again".

Fallback rate is logged and monitored.

## 6. Architecture

### Stack

Next.js (App Router), TypeScript, Tailwind. Postgres via Supabase. Resend for email. Zod for validation. Vitest for unit tests, Playwright for end to end. Deployed on Vercel.

Chosen to match the existing `Dev/jobfit` project so the workspace stays consistent.

### Flow

1. Intake, client side.
2. Twelve scenarios, client side. Nothing persisted yet.
3. `POST /api/assess` returns the profile. **Displayed free, on screen, with no email required.**
4. Email plus explicit consent checkbox unlocks the full plan.
5. `POST /api/plan` scores gaps, selects modules, calls the model, stores, emails, and returns a plan id.
6. `/plan/<id>` renders the plan. The id is an unguessable UUID, so the user can return to it without an account. Printable to PDF via browser.

Showing the score before requesting the email is deliberate. The user has invested twelve questions and just learned something about themselves. That is the cheapest possible moment to ask.

### Data model

`assessments`: `id`, `role`, `intake` jsonb, `answers` jsonb, `profile` jsonb, `created_at`.

`leads`: `id`, `email`, `assessment_id`, `plan` jsonb, `consent` boolean, `emailed_at`, `created_at`.

No auth, no sessions, no passwords. Nothing to leak beyond an email address and a competence profile.

### Components

| Component | Type | Responsibility |
|---|---|---|
| Intake form | Client | Role, core domains, tools, free text |
| Scenario runner | Client | Twelve questions, local state, progress |
| Scorer | Pure fn | Answers to rungs, breadth, depth, shape, practiceQuality |
| Gap ranker | Pure fn | Profile to ranked top three plus target rungs |
| Module selector | Pure fn | Gaps to module ids via domain and band |
| Personaliser | Server | One model call, with fallback |
| Plan renderer | Server component | Curated source plus personalised fields |
| Mailer | Server | Resend, failure tolerant |

Scorer, ranker and selector are pure and exhaustively testable without a network. They are the part that must be correct.

## 7. Error handling

| Failure | Behaviour |
|---|---|
| Model call fails or times out | Deliver un-personalised plan. Log. Never surface an error |
| Model returns invalid JSON | Same as above. Zod validates the response |
| Email send fails | Plan page still exists. Show the link on screen. Log |
| Invalid API payload | Zod rejects at the boundary, 400 with a usable message |
| Repeated `/api/plan` calls | IP rate limit, to protect the API budget |
| Malformed content | Build fails in CI. Never reaches production |
| User abandons mid assessment | Nothing persisted. No orphan records |

## 8. Testing

**Scorer, ranker, selector** — exhaustive unit tests. Three archetype personas per role (wide-and-shallow, narrow-and-deep, beginner) with expected profiles as golden fixtures. Scoring drift breaks these.

**Content integrity** — asserts that every scenario option maps to a valid rung, every domain has exactly two questions, every domain has exactly one `foundation` and one `advanced` module, and every rankable gap resolves to a module. That last assertion prevents the worst available bug: naming a user's top gap and having nothing to offer them.

**Personaliser** — snapshot test against a mocked model response, plus an explicit test that invalid output triggers the fallback path.

**End to end** — one Playwright happy path per role, plus the model failure fallback path, plus the email failure path.

## 9. Content pipeline

The code is roughly three to four weeks. The content is the schedule risk.

The pipeline: AI drafts a module against the fixed template and the role's task map, opens a pull request, Ola reviews and merges. **Merging is the approval.** Curation means human approved, not human typed from scratch.

Scenario options need closer review than modules. Rubric mapping is where the assessment's credibility lives. A badly mapped option produces a wrong rung, which produces a wrong gap, which produces a plan the user can tell is wrong.

## 10. Privacy

Explicit opt in checkbox at email capture, worded plainly. A short privacy note covering what is stored, why, and how to request deletion. This builds a marketing list, so it is worth getting right at the start rather than retrofitting under pressure.

## 11. Out of scope for v1

No accounts. No payments. No in-platform learning delivery. No progress tracking. No re-assessment. No organisation dashboard. No admin CMS. No additional roles. No internationalisation.

Each is a reasonable v2 conversation. None is needed to find out whether the diagnostic lands.
