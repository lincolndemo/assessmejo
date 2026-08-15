# AssessMejo v1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a web app where a professional takes a 12-question role-specific assessment and receives a personalised, practical AI learning plan by email.

**Architecture:** Next.js App Router. Curated content lives as validated files in the repo. Scoring, gap ranking and module selection are pure functions with no network access, so the part that must be correct is exhaustively testable. Exactly one Claude call personalises the selected modules, with a mandatory fallback to un-personalised curated content on any failure.

**Tech Stack:** Next.js 15 (App Router), TypeScript, Tailwind CSS 4, Zod, Vitest, Playwright, Supabase (Postgres), Resend, `@anthropic-ai/sdk`.

**Spec:** `docs/superpowers/specs/2026-08-15-assessmejo-design.md`

## Global Constraints

Every task's requirements implicitly include this section.

- Roles are exactly three, with these slugs: `educator`, `public-sector`, `finance`.
- Each role has exactly 5 task domains.
- Each role has exactly 12 scenario questions: 10 domain questions (2 per domain) and 2 cross-cutting questions.
- Each role has exactly 10 modules: 2 per domain, one `foundation` band and one `advanced` band.
- There are exactly 2 shared guardrail modules, used by all roles.
- Depth ladder is 5 rungs: `0` Unaware, `1` Casual, `2` Applied, `3` Systematised, `4` Builder.
- A domain's rung is the **lower** of its two answered question rungs.
- Recommended target rung is always **current + 1**, capped at 4. Never more.
- Free text answers are **never scored**. They are personalisation context only.
- Exactly **one** model call per completed assessment. Model: `claude-sonnet-5`.
- Personalisation may rewrite only `intro`, `example` and `promptSeed`. `steps` and `verify` always render verbatim from curated source.
- Model failure, timeout, or invalid output **must** deliver the un-personalised plan. Never an error page.
- No authentication, no sessions, no passwords anywhere in v1.
- Email capture requires an explicit opt-in checkbox. Consent is stored.

---

## File Structure

```
src/
  lib/
    domain/
      types.ts          # Rung, RoleSlug, Band, Profile, Gap, Intake, Answers
      scorer.ts         # answers + scenarios -> Profile          (pure)
      ranker.ts         # Profile + Intake -> Gap[]               (pure)
      selector.ts       # Gap[] + Profile -> SelectedModule[]     (pure)
    content/
      schema.ts         # Zod schemas for role.json, scenarios.json, module frontmatter
      loader.ts         # read + validate content from disk, cached
    personalise/
      schema.ts         # Zod schema for model output
      prompt.ts         # prompt construction                     (pure)
      personalise.ts    # model call + validation + fallback
    db/
      client.ts         # Supabase client
      repository.ts     # saveAssessment, savePlan, getPlan
    email/
      mailer.ts         # Resend send, failure tolerant
    rateLimit.ts        # in-memory IP limiter for /api/plan
  app/
    page.tsx                    # landing, role picker
    assess/[role]/page.tsx      # intake + scenarios + result + email capture
    plan/[id]/page.tsx          # rendered plan
    privacy/page.tsx            # privacy note
    api/assess/route.ts         # score only, returns Profile
    api/plan/route.ts           # rank, select, personalise, store, email
  components/
    IntakeForm.tsx
    ScenarioRunner.tsx
    ProfileResult.tsx
    EmailCapture.tsx
    PlanView.tsx
    ModuleCard.tsx
content/
  roles/<role>/role.json
  roles/<role>/scenarios.json
  roles/<role>/modules/*.mdx
  shared/modules/*.mdx
tests/
  unit/**            # Vitest
  fixtures/**        # archetype personas, synthetic content
  e2e/**             # Playwright
supabase/
  migrations/0001_init.sql
```

Files split by responsibility, not layer. `scorer`, `ranker` and `selector` are separate because each is independently testable and a reviewer could reject one while approving another.

---

## Task 1: Project scaffold and test harness

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `vitest.config.ts`, `playwright.config.ts`, `.env.example`
- Create: `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/globals.css`
- Test: `tests/unit/smoke.test.ts`

**Interfaces:**
- Consumes: nothing
- Produces: working `npm test`, `npm run dev`, `npm run build`, `npm run e2e`

- [ ] **Step 1: Scaffold Next.js**

```bash
npx create-next-app@latest . --typescript --tailwind --app --eslint --src-dir --import-alias "@/*" --no-turbopack --yes
```

- [ ] **Step 2: Add project dependencies**

```bash
npm install zod @anthropic-ai/sdk @supabase/supabase-js resend gray-matter
npm install -D vitest @vitejs/plugin-react vite-tsconfig-paths @playwright/test
npx playwright install chromium
```

- [ ] **Step 3: Create `vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [tsconfigPaths()],
  test: {
    environment: 'node',
    include: ['tests/unit/**/*.test.ts'],
  },
});
```

- [ ] **Step 4: Create `playwright.config.ts`**

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  use: { baseURL: 'http://localhost:3000' },
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

- [ ] **Step 5: Add scripts to `package.json`**

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "test": "vitest run",
    "test:watch": "vitest",
    "e2e": "playwright test"
  }
}
```

- [ ] **Step 6: Create `.env.example`**

```
ANTHROPIC_API_KEY=
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
RESEND_API_KEY=
PLAN_FROM_EMAIL=plans@assessmejo.com
```

- [ ] **Step 7: Write the smoke test**

```ts
// tests/unit/smoke.test.ts
import { describe, it, expect } from 'vitest';

describe('harness', () => {
  it('runs', () => {
    expect(1 + 1).toBe(2);
  });
});
```

- [ ] **Step 8: Run the test suite**

Run: `npm test`
Expected: PASS, 1 test.

- [ ] **Step 9: Verify the build**

Run: `npm run build`
Expected: build succeeds.

- [ ] **Step 10: Commit**

```bash
git add -A
git commit -m "chore: scaffold Next.js app with vitest and playwright"
```

---

## Task 2: Domain types and content schemas

**Files:**
- Create: `src/lib/domain/types.ts`, `src/lib/content/schema.ts`
- Test: `tests/unit/content-schema.test.ts`

**Interfaces:**
- Consumes: nothing
- Produces:
  - `type Rung = 0 | 1 | 2 | 3 | 4`
  - `type RoleSlug = 'educator' | 'public-sector' | 'finance'`
  - `type Band = 'foundation' | 'advanced'`
  - `type Shape = 'beginner' | 'wide-shallow' | 'narrow-deep' | 'balanced'`
  - `type PracticeQuality = 'ok' | 'at-risk'`
  - `interface Intake { role: RoleSlug; coreDomains: string[]; tools: string[]; lastUse: string; wishOffPlate: string }`
  - `type Answers = Record<string, number>` (questionId to chosen option index)
  - `interface Profile { role, rungs: Record<string, Rung>, breadth: number, depth: Rung, shape: Shape, practiceQuality: PracticeQuality }`
  - `interface Gap { domainId: string; current: Rung; target: Rung; impact: number; score: number }`
  - `roleSchema`, `scenariosSchema`, `moduleFrontmatterSchema` from `@/lib/content/schema`
  - `type Role`, `type Scenarios`, `type ScenarioQuestion`, `type ModuleFrontmatter`

- [ ] **Step 1: Write `src/lib/domain/types.ts`**

```ts
export const ROLE_SLUGS = ['educator', 'public-sector', 'finance'] as const;
export type RoleSlug = (typeof ROLE_SLUGS)[number];

export type Rung = 0 | 1 | 2 | 3 | 4;
export type Band = 'foundation' | 'advanced';
export type Shape = 'beginner' | 'wide-shallow' | 'narrow-deep' | 'balanced';
export type PracticeQuality = 'ok' | 'at-risk';

export interface Intake {
  role: RoleSlug;
  coreDomains: string[];
  tools: string[];
  lastUse: string;
  wishOffPlate: string;
}

export type Answers = Record<string, number>;

export interface Profile {
  role: RoleSlug;
  rungs: Record<string, Rung>;
  breadth: number;
  depth: Rung;
  shape: Shape;
  practiceQuality: PracticeQuality;
}

export interface Gap {
  domainId: string;
  current: Rung;
  target: Rung;
  impact: number;
  score: number;
}

export interface SelectedModule {
  moduleId: string;
  domainId: string | null;
  reason: 'gap' | 'guardrail';
}
```

- [ ] **Step 2: Write the failing schema test**

```ts
// tests/unit/content-schema.test.ts
import { describe, it, expect } from 'vitest';
import { roleSchema, scenariosSchema, moduleFrontmatterSchema } from '@/lib/content/schema';

const validRole = {
  slug: 'educator',
  title: 'Educator',
  domains: [
    { id: 'lesson-planning', label: 'Lesson planning' },
    { id: 'instructional-materials', label: 'Instructional materials' },
    { id: 'assessment-feedback', label: 'Assessment and feedback' },
    { id: 'student-communication', label: 'Student communication' },
    { id: 'admin-reporting', label: 'Admin and reporting' },
  ],
};

describe('roleSchema', () => {
  it('accepts a role with exactly five domains', () => {
    expect(roleSchema.parse(validRole).domains).toHaveLength(5);
  });

  it('rejects a role with four domains', () => {
    const bad = { ...validRole, domains: validRole.domains.slice(0, 4) };
    expect(() => roleSchema.parse(bad)).toThrow();
  });

  it('rejects duplicate domain ids', () => {
    const bad = { ...validRole, domains: [...validRole.domains.slice(0, 4), validRole.domains[0]] };
    expect(() => roleSchema.parse(bad)).toThrow();
  });
});

describe('scenariosSchema', () => {
  const question = (id: string, domainId: string | null) => ({
    id,
    domainId,
    prompt: 'Which best describes what you do?',
    options: [0, 1, 2, 3, 4].map((rung) => ({ rung, label: `option ${rung}` })),
  });

  it('accepts twelve questions', () => {
    const domains = ['a', 'b', 'c', 'd', 'e'];
    const questions = domains.flatMap((d, i) => [question(`q${i}a`, d), question(`q${i}b`, d)]);
    questions.push(question('x1', null), question('x2', null));
    expect(scenariosSchema.parse({ role: 'educator', questions }).questions).toHaveLength(12);
  });

  it('rejects eleven questions', () => {
    const questions = Array.from({ length: 11 }, (_, i) => question(`q${i}`, null));
    expect(() => scenariosSchema.parse({ role: 'educator', questions })).toThrow();
  });

  it('rejects a question whose options do not cover rungs 0 to 4', () => {
    const bad = { ...question('q', 'a'), options: [{ rung: 0, label: 'x' }] };
    const questions = [bad, ...Array.from({ length: 11 }, (_, i) => question(`q${i}`, null))];
    expect(() => scenariosSchema.parse({ role: 'educator', questions })).toThrow();
  });
});

describe('moduleFrontmatterSchema', () => {
  const valid = {
    id: 'lesson-planning-foundation',
    domainId: 'lesson-planning',
    band: 'foundation',
    targetRung: 2,
    title: 'Turn a syllabus outline into a week of lesson notes',
    tools: ['Claude', 'Google Docs'],
  };

  it('accepts valid frontmatter', () => {
    expect(moduleFrontmatterSchema.parse(valid).band).toBe('foundation');
  });

  it('rejects a foundation module targeting rung 4', () => {
    expect(() => moduleFrontmatterSchema.parse({ ...valid, targetRung: 4 })).toThrow();
  });

  it('rejects an advanced module targeting rung 2', () => {
    expect(() =>
      moduleFrontmatterSchema.parse({ ...valid, band: 'advanced', targetRung: 2 }),
    ).toThrow();
  });
});
```

- [ ] **Step 3: Run to verify it fails**

Run: `npx vitest run tests/unit/content-schema.test.ts`
Expected: FAIL, cannot resolve `@/lib/content/schema`.

- [ ] **Step 4: Write `src/lib/content/schema.ts`**

```ts
import { z } from 'zod';
import { ROLE_SLUGS } from '@/lib/domain/types';

const rungSchema = z.union([z.literal(0), z.literal(1), z.literal(2), z.literal(3), z.literal(4)]);

const domainSchema = z.object({
  id: z.string().min(1),
  label: z.string().min(1),
});

export const roleSchema = z.object({
  slug: z.enum(ROLE_SLUGS),
  title: z.string().min(1),
  domains: z
    .array(domainSchema)
    .length(5)
    .refine((d) => new Set(d.map((x) => x.id)).size === 5, 'domain ids must be unique'),
});

const optionSchema = z.object({
  rung: rungSchema,
  label: z.string().min(1),
});

const questionSchema = z.object({
  id: z.string().min(1),
  domainId: z.string().min(1).nullable(),
  prompt: z.string().min(1),
  options: z
    .array(optionSchema)
    .length(5)
    .refine(
      (o) => [0, 1, 2, 3, 4].every((r) => o.some((x) => x.rung === r)),
      'options must cover rungs 0 to 4 exactly once',
    ),
});

export const scenariosSchema = z.object({
  role: z.enum(ROLE_SLUGS),
  questions: z
    .array(questionSchema)
    .length(12)
    .refine((q) => new Set(q.map((x) => x.id)).size === q.length, 'question ids must be unique'),
});

export const moduleFrontmatterSchema = z
  .object({
    id: z.string().min(1),
    domainId: z.string().min(1).nullable(),
    band: z.enum(['foundation', 'advanced', 'guardrail']),
    targetRung: rungSchema,
    title: z.string().min(1),
    tools: z.array(z.string().min(1)),
  })
  .refine(
    (m) => m.band !== 'foundation' || m.targetRung === 2,
    'foundation modules must target rung 2',
  )
  .refine(
    (m) => m.band !== 'advanced' || m.targetRung === 3 || m.targetRung === 4,
    'advanced modules must target rung 3 or 4',
  );

export type Role = z.infer<typeof roleSchema>;
export type Scenarios = z.infer<typeof scenariosSchema>;
export type ScenarioQuestion = z.infer<typeof questionSchema>;
export type ModuleFrontmatter = z.infer<typeof moduleFrontmatterSchema>;
```

- [ ] **Step 5: Run to verify it passes**

Run: `npx vitest run tests/unit/content-schema.test.ts`
Expected: PASS, 9 tests.

- [ ] **Step 6: Commit**

```bash
git add src/lib/domain/types.ts src/lib/content/schema.ts tests/unit/content-schema.test.ts
git commit -m "feat: add domain types and content schemas"
```

---

## Task 3: Content loader and educator role definition

**Files:**
- Create: `src/lib/content/loader.ts`
- Create: `content/roles/educator/role.json`, `content/roles/educator/scenarios.json`
- Test: `tests/unit/loader.test.ts`

**Interfaces:**
- Consumes: `roleSchema`, `scenariosSchema`, `moduleFrontmatterSchema` from Task 2
- Produces:
  - `loadRole(slug: RoleSlug): Role`
  - `loadScenarios(slug: RoleSlug): Scenarios`
  - `loadModules(slug: RoleSlug): ContentModule[]`
  - `loadSharedModules(): ContentModule[]`
  - `interface ContentModule { frontmatter: ModuleFrontmatter; body: string }`

Loaders read from `content/` at the repo root, validate with Zod, and throw on invalid content. They are module-level cached so repeated calls in one process do not re-read disk.

- [ ] **Step 1: Write `content/roles/educator/role.json`**

```json
{
  "slug": "educator",
  "title": "Educator",
  "domains": [
    { "id": "lesson-planning", "label": "Lesson planning" },
    { "id": "instructional-materials", "label": "Instructional materials" },
    { "id": "assessment-feedback", "label": "Assessment and feedback" },
    { "id": "student-communication", "label": "Student and parent communication" },
    { "id": "admin-reporting", "label": "Admin and reporting" }
  ]
}
```

- [ ] **Step 2: Write the failing loader test**

```ts
// tests/unit/loader.test.ts
import { describe, it, expect } from 'vitest';
import { loadRole, loadScenarios } from '@/lib/content/loader';

describe('loadRole', () => {
  it('loads the educator role with five domains', () => {
    const role = loadRole('educator');
    expect(role.title).toBe('Educator');
    expect(role.domains).toHaveLength(5);
    expect(role.domains[0].id).toBe('lesson-planning');
  });
});

describe('loadScenarios', () => {
  it('loads twelve educator questions', () => {
    expect(loadScenarios('educator').questions).toHaveLength(12);
  });

  it('has exactly two questions per domain and two cross-cutting', () => {
    const { questions } = loadScenarios('educator');
    const crossCutting = questions.filter((q) => q.domainId === null);
    expect(crossCutting).toHaveLength(2);

    for (const domain of loadRole('educator').domains) {
      expect(questions.filter((q) => q.domainId === domain.id)).toHaveLength(2);
    }
  });
});
```

- [ ] **Step 3: Run to verify it fails**

Run: `npx vitest run tests/unit/loader.test.ts`
Expected: FAIL, cannot resolve `@/lib/content/loader`.

- [ ] **Step 4: Write `src/lib/content/loader.ts`**

```ts
import fs from 'node:fs';
import path from 'node:path';
import matter from 'gray-matter';
import { roleSchema, scenariosSchema, moduleFrontmatterSchema } from '@/lib/content/schema';
import type { Role, Scenarios, ModuleFrontmatter } from '@/lib/content/schema';
import type { RoleSlug } from '@/lib/domain/types';

export interface ContentModule {
  frontmatter: ModuleFrontmatter;
  body: string;
}

const CONTENT_ROOT = path.join(process.cwd(), 'content');

const roleCache = new Map<string, Role>();
const scenarioCache = new Map<string, Scenarios>();
const moduleCache = new Map<string, ContentModule[]>();

function readJson(file: string): unknown {
  return JSON.parse(fs.readFileSync(file, 'utf8'));
}

export function loadRole(slug: RoleSlug): Role {
  const cached = roleCache.get(slug);
  if (cached) return cached;
  const parsed = roleSchema.parse(readJson(path.join(CONTENT_ROOT, 'roles', slug, 'role.json')));
  roleCache.set(slug, parsed);
  return parsed;
}

export function loadScenarios(slug: RoleSlug): Scenarios {
  const cached = scenarioCache.get(slug);
  if (cached) return cached;
  const parsed = scenariosSchema.parse(
    readJson(path.join(CONTENT_ROOT, 'roles', slug, 'scenarios.json')),
  );
  scenarioCache.set(slug, parsed);
  return parsed;
}

function readModuleDir(dir: string, cacheKey: string): ContentModule[] {
  const cached = moduleCache.get(cacheKey);
  if (cached) return cached;
  const files = fs.existsSync(dir) ? fs.readdirSync(dir).filter((f) => f.endsWith('.mdx')) : [];
  const modules = files.map((file) => {
    const raw = fs.readFileSync(path.join(dir, file), 'utf8');
    const { data, content } = matter(raw);
    return { frontmatter: moduleFrontmatterSchema.parse(data), body: content.trim() };
  });
  moduleCache.set(cacheKey, modules);
  return modules;
}

export function loadModules(slug: RoleSlug): ContentModule[] {
  return readModuleDir(path.join(CONTENT_ROOT, 'roles', slug, 'modules'), `role:${slug}`);
}

export function loadSharedModules(): ContentModule[] {
  return readModuleDir(path.join(CONTENT_ROOT, 'shared', 'modules'), 'shared');
}
```

- [ ] **Step 5: Author the twelve educator scenario questions**

Create `content/roles/educator/scenarios.json`. Two questions per domain, plus two cross-cutting. Every question has exactly five options, one per rung, ordered 0 to 4.

The rung meanings each option must express:

| Rung | The option must describe |
|---|---|
| 0 | Not using AI for this at all |
| 1 | Ad hoc, one-off chatting with no reuse |
| 2 | A repeatable prompt applied to real work |
| 3 | A saved workflow, custom assistant, or own documents/data in the loop |
| 4 | Automation, agents, or integration with another system |

Here is the first question, complete, as the pattern for all twelve:

```json
{
  "role": "educator",
  "questions": [
    {
      "id": "lesson-planning-1",
      "domainId": "lesson-planning",
      "prompt": "How do you currently produce a week of lesson plans?",
      "options": [
        { "rung": 0, "label": "Entirely by hand. I have not used AI for lesson planning." },
        { "rung": 1, "label": "I sometimes ask an AI tool for ideas, then write the plans myself from scratch." },
        { "rung": 2, "label": "I have a prompt I reuse that turns my topic list into draft lesson plans I then edit." },
        { "rung": 3, "label": "I have a saved assistant loaded with my syllabus and school format that drafts the week to my template." },
        { "rung": 4, "label": "My plans are generated automatically from my scheme of work and land in my planning system without me starting them." }
      ]
    }
  ]
}
```

Draft the remaining eleven using this prompt verbatim, once per question:

> You are drafting one scenario question for AssessMejo, a practical AI competence assessment for educators. The domain is `<domain label>`. Write one question asking how the respondent currently performs a concrete, recurring task in that domain. Then write exactly five answer options, one for each rung of this ladder: 0 not using AI for this, 1 ad hoc chatting with no reuse, 2 a repeatable prompt applied to real work, 3 a saved workflow or custom assistant with their own documents in the loop, 4 automation or integration with another system. Each option must describe observable behaviour a teacher would recognise in themselves, never self-rated skill. No option may use the words beginner, intermediate, advanced, or any rung number. Output JSON matching: {id, domainId, prompt, options: [{rung, label}]}.

The two cross-cutting questions use `"domainId": null` and cover, respectively, **how the respondent checks AI output before using it** and **what they would paste into a free public AI tool**. Same five-rung structure: rung 0 means no verification habit at all / would paste anything including student records, rung 4 means a systematic check step / a clear rule about what never leaves their control.

Review each drafted question against this checklist before accepting it:
- Does each option describe a behaviour, not a skill level?
- Could a real educator point at exactly one option as theirs?
- Is the rung 2 option genuinely repeatable use, not just frequent chatting?
- Is the rung 4 option genuinely automated, not just thorough?

- [ ] **Step 6: Run to verify the loader tests pass**

Run: `npx vitest run tests/unit/loader.test.ts`
Expected: PASS, 3 tests.

- [ ] **Step 7: Commit**

```bash
git add src/lib/content/loader.ts content/roles/educator tests/unit/loader.test.ts
git commit -m "feat: add content loader and educator role definition"
```

---

## Task 4: Scorer

**Files:**
- Create: `src/lib/domain/scorer.ts`
- Create: `tests/fixtures/content.ts`
- Test: `tests/unit/scorer.test.ts`

**Interfaces:**
- Consumes: `Answers`, `Profile`, `Rung`, `RoleSlug` from Task 2; `Scenarios`, `Role` from Task 2
- Produces: `score(role: Role, scenarios: Scenarios, answers: Answers): Profile`

Rules, restated so the implementer needs no other document:
- Domain rung is the **lower** of that domain's two answered rungs.
- An unanswered question counts as rung 0.
- `breadth` = count of domains at rung 2 or above.
- `depth` = highest rung across domains.
- `shape`: `depth <= 1` gives `beginner`; else `breadth >= 3 && depth <= 2` gives `wide-shallow`; else `breadth <= 2 && depth >= 3` gives `narrow-deep`; else `balanced`. Evaluated in that order.
- `practiceQuality` is `at-risk` when the **higher** of the two cross-cutting rungs is 1 or less, otherwise `ok`.

- [ ] **Step 1: Write the synthetic content fixture**

```ts
// tests/fixtures/content.ts
import type { Role, Scenarios } from '@/lib/content/schema';

export const DOMAINS = ['d1', 'd2', 'd3', 'd4', 'd5'] as const;

export const testRole: Role = {
  slug: 'educator',
  title: 'Test Role',
  domains: DOMAINS.map((id) => ({ id, label: id.toUpperCase() })),
};

const options = [0, 1, 2, 3, 4].map((rung) => ({ rung: rung as 0 | 1 | 2 | 3 | 4, label: `r${rung}` }));

export const testScenarios: Scenarios = {
  role: 'educator',
  questions: [
    ...DOMAINS.flatMap((d) => [
      { id: `${d}-a`, domainId: d, prompt: `${d} a`, options },
      { id: `${d}-b`, domainId: d, prompt: `${d} b`, options },
    ]),
    { id: 'x1', domainId: null, prompt: 'verify', options },
    { id: 'x2', domainId: null, prompt: 'data', options },
  ],
};

/** Build an answers map. Option index equals rung, since fixture options are ordered 0..4. */
export function answersFor(
  perDomain: Record<string, [number, number]>,
  crossCutting: [number, number] = [3, 3],
): Record<string, number> {
  const answers: Record<string, number> = {};
  for (const [domain, [a, b]] of Object.entries(perDomain)) {
    answers[`${domain}-a`] = a;
    answers[`${domain}-b`] = b;
  }
  answers.x1 = crossCutting[0];
  answers.x2 = crossCutting[1];
  return answers;
}
```

- [ ] **Step 2: Write the failing scorer test**

```ts
// tests/unit/scorer.test.ts
import { describe, it, expect } from 'vitest';
import { score } from '@/lib/domain/scorer';
import { testRole, testScenarios, answersFor } from '../fixtures/content';

describe('score', () => {
  it('takes the lower of the two answers for a domain', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [4, 1], d2: [0, 0], d3: [0, 0], d4: [0, 0], d5: [0, 0] }),
    );
    expect(profile.rungs.d1).toBe(1);
  });

  it('treats an unanswered question as rung 0', () => {
    const answers = answersFor({ d1: [3, 3], d2: [0, 0], d3: [0, 0], d4: [0, 0], d5: [0, 0] });
    delete answers['d1-b'];
    expect(score(testRole, testScenarios, answers).rungs.d1).toBe(0);
  });

  it('counts breadth as domains at rung 2 or above', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [2, 2], d2: [2, 3], d3: [1, 4], d4: [0, 0], d5: [3, 3] }),
    );
    expect(profile.breadth).toBe(3);
    expect(profile.depth).toBe(3);
  });

  it('classifies a beginner', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [1, 1], d2: [0, 0], d3: [1, 0], d4: [0, 0], d5: [0, 0] }),
    );
    expect(profile.shape).toBe('beginner');
  });

  it('classifies wide and shallow', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [2, 2], d2: [2, 2], d3: [2, 2], d4: [2, 2], d5: [2, 2] }),
    );
    expect(profile.shape).toBe('wide-shallow');
  });

  it('classifies narrow and deep', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [4, 4], d2: [0, 0], d3: [0, 0], d4: [0, 0], d5: [0, 0] }),
    );
    expect(profile.shape).toBe('narrow-deep');
  });

  it('classifies balanced', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [4, 4], d2: [3, 3], d3: [2, 2], d4: [2, 2], d5: [0, 0] }),
    );
    expect(profile.shape).toBe('balanced');
  });

  it('flags practice as at-risk when both cross-cutting answers are low', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [2, 2], d2: [0, 0], d3: [0, 0], d4: [0, 0], d5: [0, 0] }, [1, 0]),
    );
    expect(profile.practiceQuality).toBe('at-risk');
  });

  it('does not flag practice when one cross-cutting answer is high', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [2, 2], d2: [0, 0], d3: [0, 0], d4: [0, 0], d5: [0, 0] }, [0, 3]),
    );
    expect(profile.practiceQuality).toBe('ok');
  });

  it('never scores a domain above rung 4 or below 0', () => {
    const profile = score(
      testRole,
      testScenarios,
      answersFor({ d1: [4, 4], d2: [0, 0], d3: [0, 0], d4: [0, 0], d5: [0, 0] }),
    );
    expect(Object.values(profile.rungs).every((r) => r >= 0 && r <= 4)).toBe(true);
  });
});
```

- [ ] **Step 3: Run to verify it fails**

Run: `npx vitest run tests/unit/scorer.test.ts`
Expected: FAIL, cannot resolve `@/lib/domain/scorer`.

- [ ] **Step 4: Write `src/lib/domain/scorer.ts`**

```ts
import type { Role, Scenarios } from '@/lib/content/schema';
import type { Answers, Profile, Rung, Shape, PracticeQuality } from '@/lib/domain/types';

function rungFor(scenarios: Scenarios, questionId: string, answers: Answers): Rung {
  const question = scenarios.questions.find((q) => q.id === questionId);
  if (!question) return 0;
  const index = answers[questionId];
  const option = index === undefined ? undefined : question.options[index];
  return option ? option.rung : 0;
}

function classify(breadth: number, depth: Rung): Shape {
  if (depth <= 1) return 'beginner';
  if (breadth >= 3 && depth <= 2) return 'wide-shallow';
  if (breadth <= 2 && depth >= 3) return 'narrow-deep';
  return 'balanced';
}

export function score(role: Role, scenarios: Scenarios, answers: Answers): Profile {
  const rungs: Record<string, Rung> = {};

  for (const domain of role.domains) {
    const paired = scenarios.questions.filter((q) => q.domainId === domain.id);
    const values = paired.map((q) => rungFor(scenarios, q.id, answers));
    rungs[domain.id] = (values.length ? Math.min(...values) : 0) as Rung;
  }

  const values = Object.values(rungs);
  const breadth = values.filter((r) => r >= 2).length;
  const depth = (values.length ? Math.max(...values) : 0) as Rung;

  const crossCutting = scenarios.questions
    .filter((q) => q.domainId === null)
    .map((q) => rungFor(scenarios, q.id, answers));
  const practiceQuality: PracticeQuality =
    (crossCutting.length ? Math.max(...crossCutting) : 0) <= 1 ? 'at-risk' : 'ok';

  return { role: role.slug, rungs, breadth, depth, shape: classify(breadth, depth), practiceQuality };
}
```

- [ ] **Step 5: Run to verify it passes**

Run: `npx vitest run tests/unit/scorer.test.ts`
Expected: PASS, 10 tests.

- [ ] **Step 6: Commit**

```bash
git add src/lib/domain/scorer.ts tests/fixtures/content.ts tests/unit/scorer.test.ts
git commit -m "feat: add deterministic scorer"
```

---

## Task 5: Gap ranker

**Files:**
- Create: `src/lib/domain/ranker.ts`
- Test: `tests/unit/ranker.test.ts`

**Interfaces:**
- Consumes: `Profile`, `Gap`, `Intake` from Task 2; `Role` from Task 2
- Produces: `rankGaps(role: Role, profile: Profile, intake: Intake): Gap[]` returning at most 3

Rules:
- `impact` = 3 when the domain id is in `intake.coreDomains`, otherwise 2.
- `headroom` = `4 - current`.
- `score` = `impact * headroom`.
- Domains with `headroom === 0` are excluded entirely.
- Sort by `score` descending, then `current` ascending, then by the domain's index in `role.domains`.
- `target` = `min(current + 1, 4)`.
- Return the top 3.

- [ ] **Step 1: Write the failing ranker test**

```ts
// tests/unit/ranker.test.ts
import { describe, it, expect } from 'vitest';
import { rankGaps } from '@/lib/domain/ranker';
import { testRole } from '../fixtures/content';
import type { Intake, Profile, Rung } from '@/lib/domain/types';

const profileWith = (rungs: Record<string, Rung>): Profile => ({
  role: 'educator',
  rungs,
  breadth: 0,
  depth: 0,
  shape: 'beginner',
  practiceQuality: 'ok',
});

const intakeWith = (coreDomains: string[]): Intake => ({
  role: 'educator',
  coreDomains,
  tools: [],
  lastUse: '',
  wishOffPlate: '',
});

describe('rankGaps', () => {
  it('returns at most three gaps', () => {
    const gaps = rankGaps(
      testRole,
      profileWith({ d1: 0, d2: 0, d3: 0, d4: 0, d5: 0 }),
      intakeWith([]),
    );
    expect(gaps).toHaveLength(3);
  });

  it('excludes domains already at rung 4', () => {
    const gaps = rankGaps(
      testRole,
      profileWith({ d1: 4, d2: 4, d3: 4, d4: 4, d5: 1 }),
      intakeWith([]),
    );
    expect(gaps).toHaveLength(1);
    expect(gaps[0].domainId).toBe('d5');
  });

  it('weights core domains above non-core at equal rung', () => {
    const gaps = rankGaps(
      testRole,
      profileWith({ d1: 1, d2: 1, d3: 1, d4: 1, d5: 1 }),
      intakeWith(['d3']),
    );
    expect(gaps[0].domainId).toBe('d3');
    expect(gaps[0].impact).toBe(3);
  });

  it('always targets exactly one rung above current', () => {
    const gaps = rankGaps(
      testRole,
      profileWith({ d1: 0, d2: 1, d3: 2, d4: 3, d5: 3 }),
      intakeWith([]),
    );
    for (const gap of gaps) {
      expect(gap.target).toBe(gap.current + 1);
      expect(gap.target).toBeLessThanOrEqual(4);
    }
  });

  it('breaks ties by lower current rung first', () => {
    // d2 impact 3 headroom 2 = 6; d4 impact 2 headroom 3 = 6. Lower current wins.
    const gaps = rankGaps(
      testRole,
      profileWith({ d1: 4, d2: 2, d3: 4, d4: 1, d5: 4 }),
      intakeWith(['d2']),
    );
    expect(gaps[0].domainId).toBe('d4');
  });

  it('is deterministic across repeated calls', () => {
    const args = [testRole, profileWith({ d1: 1, d2: 1, d3: 1, d4: 1, d5: 1 }), intakeWith([])] as const;
    expect(rankGaps(...args)).toEqual(rankGaps(...args));
  });

  it('returns an empty list when every domain is maxed', () => {
    const gaps = rankGaps(
      testRole,
      profileWith({ d1: 4, d2: 4, d3: 4, d4: 4, d5: 4 }),
      intakeWith([]),
    );
    expect(gaps).toEqual([]);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `npx vitest run tests/unit/ranker.test.ts`
Expected: FAIL, cannot resolve `@/lib/domain/ranker`.

- [ ] **Step 3: Write `src/lib/domain/ranker.ts`**

```ts
import type { Role } from '@/lib/content/schema';
import type { Gap, Intake, Profile, Rung } from '@/lib/domain/types';

export function rankGaps(role: Role, profile: Profile, intake: Intake): Gap[] {
  const order = new Map(role.domains.map((d, i) => [d.id, i]));

  return role.domains
    .map((domain): Gap => {
      const current = (profile.rungs[domain.id] ?? 0) as Rung;
      const impact = intake.coreDomains.includes(domain.id) ? 3 : 2;
      const headroom = 4 - current;
      return {
        domainId: domain.id,
        current,
        target: Math.min(current + 1, 4) as Rung,
        impact,
        score: impact * headroom,
      };
    })
    .filter((gap) => gap.score > 0)
    .sort(
      (a, b) =>
        b.score - a.score ||
        a.current - b.current ||
        (order.get(a.domainId) ?? 0) - (order.get(b.domainId) ?? 0),
    )
    .slice(0, 3);
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `npx vitest run tests/unit/ranker.test.ts`
Expected: PASS, 7 tests.

- [ ] **Step 5: Commit**

```bash
git add src/lib/domain/ranker.ts tests/unit/ranker.test.ts
git commit -m "feat: add gap ranker"
```

---

## Task 6: Module selector

**Files:**
- Create: `src/lib/domain/selector.ts`
- Test: `tests/unit/selector.test.ts`

**Interfaces:**
- Consumes: `Gap`, `Profile`, `SelectedModule` from Task 2; `ContentModule` from Task 3
- Produces: `selectModules(gaps: Gap[], profile: Profile, roleModules: ContentModule[], sharedModules: ContentModule[]): SelectedModule[]`

Rules:
- For each gap, band is `foundation` when `current <= 1`, otherwise `advanced`.
- Pick the role module whose `domainId` matches the gap and whose `band` matches. Task 7's integrity test guarantees exactly one exists.
- When `profile.practiceQuality === 'at-risk'`, the **third** entry is replaced by a guardrail module with `reason: 'guardrail'`. If fewer than 3 gaps exist, the guardrail is appended instead.
- Guardrail choice is deterministic: the shared module with id `verify-before-you-send` is used. (The second shared module, `what-never-leaves-your-control`, is reserved for v2 when the cross-cutting questions are scored separately.)

- [ ] **Step 1: Write the failing selector test**

```ts
// tests/unit/selector.test.ts
import { describe, it, expect } from 'vitest';
import { selectModules } from '@/lib/domain/selector';
import type { ContentModule } from '@/lib/content/loader';
import type { Gap, Profile, Rung } from '@/lib/domain/types';

const mod = (id: string, domainId: string | null, band: 'foundation' | 'advanced' | 'guardrail', targetRung: Rung): ContentModule => ({
  frontmatter: { id, domainId, band, targetRung, title: id, tools: [] },
  body: 'body',
});

const roleModules: ContentModule[] = ['d1', 'd2', 'd3', 'd4', 'd5'].flatMap((d) => [
  mod(`${d}-foundation`, d, 'foundation', 2),
  mod(`${d}-advanced`, d, 'advanced', 3),
]);

const sharedModules: ContentModule[] = [
  mod('verify-before-you-send', null, 'guardrail', 2),
  mod('what-never-leaves-your-control', null, 'guardrail', 2),
];

const gap = (domainId: string, current: Rung): Gap => ({
  domainId,
  current,
  target: (current + 1) as Rung,
  impact: 3,
  score: 3 * (4 - current),
});

const profile = (practiceQuality: 'ok' | 'at-risk'): Profile => ({
  role: 'educator',
  rungs: {},
  breadth: 0,
  depth: 0,
  shape: 'beginner',
  practiceQuality,
});

describe('selectModules', () => {
  it('picks the foundation module for rungs 0 and 1', () => {
    const selected = selectModules([gap('d1', 0), gap('d2', 1)], profile('ok'), roleModules, sharedModules);
    expect(selected.map((s) => s.moduleId)).toEqual(['d1-foundation', 'd2-foundation']);
  });

  it('picks the advanced module for rungs 2 and 3', () => {
    const selected = selectModules([gap('d1', 2), gap('d2', 3)], profile('ok'), roleModules, sharedModules);
    expect(selected.map((s) => s.moduleId)).toEqual(['d1-advanced', 'd2-advanced']);
  });

  it('replaces the third slot with the guardrail when practice is at risk', () => {
    const selected = selectModules(
      [gap('d1', 0), gap('d2', 0), gap('d3', 0)],
      profile('at-risk'),
      roleModules,
      sharedModules,
    );
    expect(selected).toHaveLength(3);
    expect(selected[2].moduleId).toBe('verify-before-you-send');
    expect(selected[2].reason).toBe('guardrail');
  });

  it('keeps the first two gap modules when the guardrail applies', () => {
    const selected = selectModules(
      [gap('d1', 0), gap('d2', 2), gap('d3', 0)],
      profile('at-risk'),
      roleModules,
      sharedModules,
    );
    expect(selected.slice(0, 2).map((s) => s.moduleId)).toEqual(['d1-foundation', 'd2-advanced']);
  });

  it('appends rather than replaces when there are fewer than three gaps', () => {
    const selected = selectModules([gap('d1', 0)], profile('at-risk'), roleModules, sharedModules);
    expect(selected.map((s) => s.moduleId)).toEqual(['d1-foundation', 'verify-before-you-send']);
  });

  it('throws when a gap has no matching module', () => {
    expect(() =>
      selectModules([gap('unknown', 0)], profile('ok'), roleModules, sharedModules),
    ).toThrow(/no module/i);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `npx vitest run tests/unit/selector.test.ts`
Expected: FAIL, cannot resolve `@/lib/domain/selector`.

- [ ] **Step 3: Write `src/lib/domain/selector.ts`**

```ts
import type { ContentModule } from '@/lib/content/loader';
import type { Band, Gap, Profile, SelectedModule } from '@/lib/domain/types';

export const GUARDRAIL_MODULE_ID = 'verify-before-you-send';

function bandFor(current: number): Band {
  return current <= 1 ? 'foundation' : 'advanced';
}

export function selectModules(
  gaps: Gap[],
  profile: Profile,
  roleModules: ContentModule[],
  sharedModules: ContentModule[],
): SelectedModule[] {
  const selected: SelectedModule[] = gaps.map((gap) => {
    const band = bandFor(gap.current);
    const match = roleModules.find(
      (m) => m.frontmatter.domainId === gap.domainId && m.frontmatter.band === band,
    );
    if (!match) {
      throw new Error(`No module found for domain "${gap.domainId}" in band "${band}"`);
    }
    return { moduleId: match.frontmatter.id, domainId: gap.domainId, reason: 'gap' as const };
  });

  if (profile.practiceQuality !== 'at-risk') return selected;

  const guardrail = sharedModules.find((m) => m.frontmatter.id === GUARDRAIL_MODULE_ID);
  if (!guardrail) throw new Error(`No module found with id "${GUARDRAIL_MODULE_ID}"`);

  const entry: SelectedModule = {
    moduleId: guardrail.frontmatter.id,
    domainId: null,
    reason: 'guardrail',
  };

  if (selected.length < 3) return [...selected, entry];
  return [...selected.slice(0, 2), entry];
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `npx vitest run tests/unit/selector.test.ts`
Expected: PASS, 6 tests.

- [ ] **Step 5: Commit**

```bash
git add src/lib/domain/selector.ts tests/unit/selector.test.ts
git commit -m "feat: add module selector with guardrail substitution"
```

---

## Task 7: Educator modules and content integrity tests

**Files:**
- Create: `content/roles/educator/modules/*.mdx` (10 files)
- Create: `content/shared/modules/verify-before-you-send.mdx`, `content/shared/modules/what-never-leaves-your-control.mdx`
- Test: `tests/unit/content-integrity.test.ts`

**Interfaces:**
- Consumes: `loadRole`, `loadScenarios`, `loadModules`, `loadSharedModules` from Task 3; `rankGaps` from Task 5; `selectModules` from Task 6
- Produces: authored content plus the coverage guarantee every later task depends on

This is the task that prevents the product's worst bug: naming a user's top gap and having nothing to offer them.

- [ ] **Step 1: Write the failing integrity test**

```ts
// tests/unit/content-integrity.test.ts
import { describe, it, expect } from 'vitest';
import { loadRole, loadScenarios, loadModules, loadSharedModules } from '@/lib/content/loader';
import { rankGaps } from '@/lib/domain/ranker';
import { selectModules } from '@/lib/domain/selector';
import { GUARDRAIL_MODULE_ID } from '@/lib/domain/selector';
import type { Intake, Profile, Rung, RoleSlug } from '@/lib/domain/types';

const ROLES: RoleSlug[] = ['educator'];

describe.each(ROLES)('content integrity: %s', (slug) => {
  const role = loadRole(slug);
  const scenarios = loadScenarios(slug);
  const modules = loadModules(slug);

  it('has exactly two questions per domain', () => {
    for (const domain of role.domains) {
      expect(scenarios.questions.filter((q) => q.domainId === domain.id)).toHaveLength(2);
    }
  });

  it('has exactly two cross-cutting questions', () => {
    expect(scenarios.questions.filter((q) => q.domainId === null)).toHaveLength(2);
  });

  it('references only real domain ids', () => {
    const ids = new Set(role.domains.map((d) => d.id));
    for (const q of scenarios.questions) {
      if (q.domainId !== null) expect(ids.has(q.domainId)).toBe(true);
    }
  });

  it('has exactly ten modules, one foundation and one advanced per domain', () => {
    expect(modules).toHaveLength(10);
    for (const domain of role.domains) {
      const forDomain = modules.filter((m) => m.frontmatter.domainId === domain.id);
      expect(forDomain.filter((m) => m.frontmatter.band === 'foundation')).toHaveLength(1);
      expect(forDomain.filter((m) => m.frontmatter.band === 'advanced')).toHaveLength(1);
    }
  });

  it('has unique module ids', () => {
    const ids = modules.map((m) => m.frontmatter.id);
    expect(new Set(ids).size).toBe(ids.length);
  });

  it('resolves a module for every reachable gap', () => {
    const shared = loadSharedModules();
    const intake: Intake = { role: slug, coreDomains: [], tools: [], lastUse: '', wishOffPlate: '' };

    // Every combination of rungs 0..3 for every domain is reachable. Sample every
    // uniform rung plus every single-domain variation, which covers each band boundary.
    for (const base of [0, 1, 2, 3] as Rung[]) {
      for (const domain of role.domains) {
        const rungs = Object.fromEntries(role.domains.map((d) => [d.id, base])) as Record<string, Rung>;
        rungs[domain.id] = 0;
        const profile: Profile = {
          role: slug,
          rungs,
          breadth: 0,
          depth: base,
          shape: 'balanced',
          practiceQuality: 'ok',
        };
        const gaps = rankGaps(role, profile, intake);
        expect(() => selectModules(gaps, profile, modules, shared)).not.toThrow();
      }
    }
  });
});

describe('shared modules', () => {
  it('includes the guardrail module the selector requires', () => {
    const ids = loadSharedModules().map((m) => m.frontmatter.id);
    expect(ids).toContain(GUARDRAIL_MODULE_ID);
  });

  it('has exactly two shared modules', () => {
    expect(loadSharedModules()).toHaveLength(2);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `npx vitest run tests/unit/content-integrity.test.ts`
Expected: FAIL, module counts are 0 rather than 10 and 2.

- [ ] **Step 3: Author the reference module**

Create `content/roles/educator/modules/lesson-planning-foundation.mdx` exactly as below. This is the template every other module copies.

```mdx
---
id: lesson-planning-foundation
domainId: lesson-planning
band: foundation
targetRung: 2
title: Turn your scheme of work into a week of lesson notes you would actually teach
tools:
  - Claude
  - Google Docs
---

## intro

You already know what you are teaching this term. What eats your evenings is turning
that outline into lesson notes in your school's format, week after week. This gives you
one prompt you reuse every week instead of starting from a blank page every time.

## steps

1. Open a new chat and paste your scheme of work for the coming week.
2. Paste one lesson note you have already written and are happy with. This is the format sample.
3. Send the prompt below.
4. Read the output against your class. Change anything that assumes a resource you do not have.
5. Save the prompt somewhere you can find it next week. This is the part that makes it repeatable.

## promptSeed

You are helping a secondary school teacher prepare lesson notes.

Here is my scheme of work for the week:
[PASTE SCHEME OF WORK]

Here is a lesson note I wrote previously, which shows the format my school expects:
[PASTE SAMPLE LESSON NOTE]

Write lesson notes for each lesson in the week, matching the format of my sample exactly.
For each lesson include the objective, the materials needed, the activity sequence with
timings, and one check for understanding. Only use materials a teacher can produce with
paper, a board, or a projector. Do not invent textbook page numbers.

## example

A JSS2 Basic Science teacher pastes a three-lesson week on the particulate nature of matter
plus one previous lesson note. The output comes back in the school's own format with a
sublimation demonstration using camphor, timings that fit a 40 minute period, and an exit
question per lesson. Twenty minutes of editing replaces an evening of writing.

## verify

Check three things before you teach from it. Does every activity use a material you can
actually get this week? Does the timing add up to your real period length? Is every factual
claim one you would be comfortable defending to a curious student? If any answer is no,
the prompt needs your correction, not your trust.

## pitfall

Teachers accept the first output because it looks complete. It is a draft written by
something that has never met your class. The time saved is in the drafting, never in the
judgement.
```

- [ ] **Step 4: Author the remaining nine educator modules**

Nine more files in `content/roles/educator/modules/`, one per remaining (domain, band) pair, using the same section structure and frontmatter shape. Naming convention: `<domainId>-<band>.mdx`, and `id` matches the filename stem.

Required set:

| File | domainId | band | targetRung |
|---|---|---|---|
| `lesson-planning-advanced.mdx` | lesson-planning | advanced | 3 |
| `instructional-materials-foundation.mdx` | instructional-materials | foundation | 2 |
| `instructional-materials-advanced.mdx` | instructional-materials | advanced | 3 |
| `assessment-feedback-foundation.mdx` | assessment-feedback | foundation | 2 |
| `assessment-feedback-advanced.mdx` | assessment-feedback | advanced | 3 |
| `student-communication-foundation.mdx` | student-communication | foundation | 2 |
| `student-communication-advanced.mdx` | student-communication | advanced | 3 |
| `admin-reporting-foundation.mdx` | admin-reporting | foundation | 2 |
| `admin-reporting-advanced.mdx` | admin-reporting | advanced | 3 |

Draft each with this prompt verbatim:

> You are drafting one module for AssessMejo, which teaches working professionals the specific AI practice their job needs. Role: educator. Domain: `<domain label>`. Band: `<foundation|advanced>`. A foundation module takes someone from ad hoc chatting to one repeatable prompt they use on real work. An advanced module takes someone from repeatable prompts to a saved workflow or assistant with their own documents in the loop. The title must name a concrete outcome the teacher gets, never a topic. Produce these sections in this order: intro (why this matters for this role, 3 to 4 sentences, second person), steps (numbered, each one action), promptSeed (a copy-paste prompt with bracketed placeholders for the teacher's own inputs), example (one specific worked scenario with real subject matter), verify (how to confirm it actually worked, phrased as checks), pitfall (the single most common way this goes wrong). Write for a Nigerian secondary or tertiary educator. Never use em dashes. Never promise time savings you cannot substantiate.

Review each against this checklist before merging:
- Does the title name an outcome rather than a topic?
- Could the reader do step 1 today with the tools listed?
- Does `verify` describe an observable check, not a feeling?
- For advanced modules, is there genuinely a saved artefact or workflow, not just a better prompt?

- [ ] **Step 5: Author the two shared guardrail modules**

`content/shared/modules/verify-before-you-send.mdx` with `id: verify-before-you-send`, `domainId: null`, `band: guardrail`, `targetRung: 2`. Same sections. It teaches a fixed check step before any AI output is used on real work.

`content/shared/modules/what-never-leaves-your-control.mdx` with `id: what-never-leaves-your-control`, `domainId: null`, `band: guardrail`, `targetRung: 2`. It teaches a simple rule for what data never goes into a public tool.

- [ ] **Step 6: Run to verify integrity tests pass**

Run: `npx vitest run tests/unit/content-integrity.test.ts`
Expected: PASS, 8 tests.

- [ ] **Step 7: Run the whole suite**

Run: `npm test`
Expected: PASS, all tests.

- [ ] **Step 8: Commit**

```bash
git add content tests/unit/content-integrity.test.ts
git commit -m "content: add educator modules and shared guardrails with integrity tests"
```

---

## Task 8: Assessment API route

**Files:**
- Create: `src/app/api/assess/route.ts`
- Create: `src/lib/api/schemas.ts`
- Test: `tests/unit/assess-route.test.ts`

**Interfaces:**
- Consumes: `score` (Task 4), `loadRole`, `loadScenarios` (Task 3)
- Produces:
  - `POST /api/assess` accepting `{ intake: Intake, answers: Answers }`, returning `{ profile: Profile }`
  - `assessRequestSchema`, `planRequestSchema` from `@/lib/api/schemas`

- [ ] **Step 1: Write the failing route test**

```ts
// tests/unit/assess-route.test.ts
import { describe, it, expect } from 'vitest';
import { POST } from '@/app/api/assess/route';

function request(body: unknown): Request {
  return new Request('http://localhost/api/assess', {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(body),
  });
}

const intake = {
  role: 'educator',
  coreDomains: ['lesson-planning'],
  tools: ['ChatGPT'],
  lastUse: 'Wrote a parent letter',
  wishOffPlate: 'Marking',
};

describe('POST /api/assess', () => {
  it('returns a profile for a valid submission', async () => {
    const response = await POST(request({ intake, answers: { 'lesson-planning-1': 2 } }));
    expect(response.status).toBe(200);
    const body = await response.json();
    expect(body.profile.role).toBe('educator');
    expect(Object.keys(body.profile.rungs)).toHaveLength(5);
  });

  it('rejects an unknown role with 400', async () => {
    const response = await POST(request({ intake: { ...intake, role: 'plumber' }, answers: {} }));
    expect(response.status).toBe(400);
  });

  it('rejects a malformed body with 400', async () => {
    const response = await POST(request({ nonsense: true }));
    expect(response.status).toBe(400);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `npx vitest run tests/unit/assess-route.test.ts`
Expected: FAIL, cannot resolve `@/app/api/assess/route`.

- [ ] **Step 3: Write `src/lib/api/schemas.ts`**

```ts
import { z } from 'zod';
import { ROLE_SLUGS } from '@/lib/domain/types';

export const intakeSchema = z.object({
  role: z.enum(ROLE_SLUGS),
  coreDomains: z.array(z.string()).max(5),
  tools: z.array(z.string()).max(20),
  lastUse: z.string().max(2000),
  wishOffPlate: z.string().max(2000),
});

export const answersSchema = z.record(z.string(), z.number().int().min(0).max(4));

export const assessRequestSchema = z.object({
  intake: intakeSchema,
  answers: answersSchema,
});

export const planRequestSchema = z.object({
  intake: intakeSchema,
  answers: answersSchema,
  email: z.string().email(),
  consent: z.literal(true),
});
```

- [ ] **Step 4: Write `src/app/api/assess/route.ts`**

```ts
import { NextResponse } from 'next/server';
import { assessRequestSchema } from '@/lib/api/schemas';
import { loadRole, loadScenarios } from '@/lib/content/loader';
import { score } from '@/lib/domain/scorer';

export async function POST(request: Request) {
  let payload: unknown;
  try {
    payload = await request.json();
  } catch {
    return NextResponse.json({ error: 'Invalid JSON body' }, { status: 400 });
  }

  const parsed = assessRequestSchema.safeParse(payload);
  if (!parsed.success) {
    return NextResponse.json({ error: 'Invalid submission', issues: parsed.error.issues }, { status: 400 });
  }

  const { intake, answers } = parsed.data;
  const profile = score(loadRole(intake.role), loadScenarios(intake.role), answers);
  return NextResponse.json({ profile });
}
```

- [ ] **Step 5: Run to verify it passes**

Run: `npx vitest run tests/unit/assess-route.test.ts`
Expected: PASS, 3 tests.

- [ ] **Step 6: Commit**

```bash
git add src/app/api/assess src/lib/api/schemas.ts tests/unit/assess-route.test.ts
git commit -m "feat: add assess API route returning the profile"
```

---

## Task 9: Persistence layer

**Files:**
- Create: `supabase/migrations/0001_init.sql`, `src/lib/db/client.ts`, `src/lib/db/repository.ts`
- Test: `tests/unit/repository.test.ts`

**Interfaces:**
- Consumes: `Profile`, `Intake`, `Answers` from Task 2
- Produces:
  - `saveAssessment(input: { role, intake, answers, profile }): Promise<string>` returning the assessment id
  - `savePlan(input: { assessmentId, email, plan, consent }): Promise<string>` returning the plan id
  - `getPlan(id: string): Promise<StoredPlan | null>`
  - `interface StoredPlan { id: string; email: string; plan: PlanDocument; createdAt: string }`

The repository takes its Supabase client as an injectable parameter defaulting to the real one, so tests use a fake without network access.

- [ ] **Step 1: Write `supabase/migrations/0001_init.sql`**

```sql
create extension if not exists "pgcrypto";

create table assessments (
  id uuid primary key default gen_random_uuid(),
  role text not null,
  intake jsonb not null,
  answers jsonb not null,
  profile jsonb not null,
  created_at timestamptz not null default now()
);

create table leads (
  id uuid primary key default gen_random_uuid(),
  email text not null,
  assessment_id uuid not null references assessments(id) on delete cascade,
  plan jsonb not null,
  consent boolean not null default false,
  emailed_at timestamptz,
  created_at timestamptz not null default now()
);

create index leads_email_idx on leads (email);
create index leads_created_at_idx on leads (created_at desc);
```

- [ ] **Step 2: Write `src/lib/db/client.ts`**

```ts
import { createClient, type SupabaseClient } from '@supabase/supabase-js';

let cached: SupabaseClient | null = null;

export function getClient(): SupabaseClient {
  if (cached) return cached;
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL;
  const key = process.env.SUPABASE_SERVICE_ROLE_KEY;
  if (!url || !key) throw new Error('Supabase environment variables are not set');
  cached = createClient(url, key, { auth: { persistSession: false } });
  return cached;
}
```

- [ ] **Step 3: Write the failing repository test**

```ts
// tests/unit/repository.test.ts
import { describe, it, expect } from 'vitest';
import { saveAssessment, savePlan, getPlan } from '@/lib/db/repository';

function fakeClient(rows: Record<string, unknown[]>) {
  return {
    from(table: string) {
      return {
        insert(values: Record<string, unknown>) {
          const row = { id: `${table}-1`, created_at: '2026-08-15T00:00:00Z', ...values };
          rows[table] = [...(rows[table] ?? []), row];
          return {
            select: () => ({ single: async () => ({ data: row, error: null }) }),
          };
        },
        select() {
          return {
            eq: (_column: string, value: string) => ({
              maybeSingle: async () => ({
                data: (rows[table] ?? []).find((r) => (r as { id: string }).id === value) ?? null,
                error: null,
              }),
            }),
          };
        },
      };
    },
  } as never;
}

describe('repository', () => {
  it('saves an assessment and returns its id', async () => {
    const id = await saveAssessment(
      { role: 'educator', intake: {}, answers: {}, profile: {} } as never,
      fakeClient({}),
    );
    expect(id).toBe('assessments-1');
  });

  it('saves a plan and reads it back', async () => {
    const rows: Record<string, unknown[]> = {};
    const client = fakeClient(rows);
    const id = await savePlan(
      { assessmentId: 'assessments-1', email: 'a@b.com', plan: { summary: 'x' }, consent: true } as never,
      client,
    );
    const stored = await getPlan(id, client);
    expect(stored?.email).toBe('a@b.com');
  });

  it('returns null for an unknown plan id', async () => {
    expect(await getPlan('missing', fakeClient({}))).toBeNull();
  });
});
```

- [ ] **Step 4: Run to verify it fails**

Run: `npx vitest run tests/unit/repository.test.ts`
Expected: FAIL, cannot resolve `@/lib/db/repository`.

- [ ] **Step 5: Write `src/lib/db/repository.ts`**

```ts
import type { SupabaseClient } from '@supabase/supabase-js';
import { getClient } from '@/lib/db/client';
import type { Answers, Intake, Profile, RoleSlug } from '@/lib/domain/types';
import type { PlanDocument } from '@/lib/personalise/schema';

export interface StoredPlan {
  id: string;
  email: string;
  plan: PlanDocument;
  createdAt: string;
}

export async function saveAssessment(
  input: { role: RoleSlug; intake: Intake; answers: Answers; profile: Profile },
  client: SupabaseClient = getClient(),
): Promise<string> {
  const { data, error } = await client
    .from('assessments')
    .insert({
      role: input.role,
      intake: input.intake,
      answers: input.answers,
      profile: input.profile,
    })
    .select()
    .single();
  if (error) throw new Error(`Failed to save assessment: ${error.message}`);
  return (data as { id: string }).id;
}

export async function savePlan(
  input: { assessmentId: string; email: string; plan: PlanDocument; consent: boolean },
  client: SupabaseClient = getClient(),
): Promise<string> {
  const { data, error } = await client
    .from('leads')
    .insert({
      assessment_id: input.assessmentId,
      email: input.email,
      plan: input.plan,
      consent: input.consent,
    })
    .select()
    .single();
  if (error) throw new Error(`Failed to save plan: ${error.message}`);
  return (data as { id: string }).id;
}

export async function getPlan(
  id: string,
  client: SupabaseClient = getClient(),
): Promise<StoredPlan | null> {
  const { data, error } = await client.from('leads').select().eq('id', id).maybeSingle();
  if (error) throw new Error(`Failed to read plan: ${error.message}`);
  if (!data) return null;
  const row = data as { id: string; email: string; plan: PlanDocument; created_at: string };
  return { id: row.id, email: row.email, plan: row.plan, createdAt: row.created_at };
}
```

- [ ] **Step 6: Run to verify it passes**

Run: `npx vitest run tests/unit/repository.test.ts`
Expected: PASS, 3 tests. (`PlanDocument` is defined in Task 10; until then TypeScript reports an unresolved import while Vitest still runs. Complete Task 10 before running `npm run build`.)

- [ ] **Step 7: Commit**

```bash
git add supabase src/lib/db tests/unit/repository.test.ts
git commit -m "feat: add supabase schema and repository"
```

---

## Task 10: Personaliser with mandatory fallback

**Files:**
- Create: `src/lib/personalise/schema.ts`, `src/lib/personalise/prompt.ts`, `src/lib/personalise/personalise.ts`
- Test: `tests/unit/personalise.test.ts`

**Interfaces:**
- Consumes: `Profile`, `Intake`, `SelectedModule` from Task 2; `ContentModule` from Task 3
- Produces:
  - `interface PlanModule { moduleId, title, intro, steps, promptSeed, example, verify, pitfall, tools, personalised: boolean }`
  - `interface PlanDocument { role, profile, summary, modules: PlanModule[], personalised: boolean }`
  - `buildPlan(input: BuildPlanInput, deps?: { generate?: Generate }): Promise<PlanDocument>`
  - `type Generate = (prompt: string) => Promise<string>`

The critical behaviour: `steps`, `verify`, `pitfall`, `title` and `tools` always come from curated source. The model may only supply `intro`, `example`, `promptSeed` and `summary`. Any failure yields `personalised: false` and full curated content.

- [ ] **Step 1: Write `src/lib/personalise/schema.ts`**

```ts
import { z } from 'zod';
import type { Profile, RoleSlug } from '@/lib/domain/types';

export const modelOutputSchema = z.object({
  summary: z.string().min(1).max(1200),
  modules: z
    .array(
      z.object({
        moduleId: z.string().min(1),
        intro: z.string().min(1).max(2000),
        example: z.string().min(1).max(2000),
        promptSeed: z.string().min(1).max(4000),
      }),
    )
    .min(1)
    .max(3),
});

export type ModelOutput = z.infer<typeof modelOutputSchema>;

export interface PlanModule {
  moduleId: string;
  title: string;
  tools: string[];
  intro: string;
  steps: string;
  promptSeed: string;
  example: string;
  verify: string;
  pitfall: string;
  personalised: boolean;
}

export interface PlanDocument {
  role: RoleSlug;
  profile: Profile;
  summary: string;
  modules: PlanModule[];
  personalised: boolean;
}
```

- [ ] **Step 2: Write the failing personaliser test**

```ts
// tests/unit/personalise.test.ts
import { describe, it, expect } from 'vitest';
import { buildPlan } from '@/lib/personalise/personalise';
import type { ContentModule } from '@/lib/content/loader';
import type { Intake, Profile, SelectedModule } from '@/lib/domain/types';

const curated: ContentModule = {
  frontmatter: {
    id: 'lesson-planning-foundation',
    domainId: 'lesson-planning',
    band: 'foundation',
    targetRung: 2,
    title: 'Curated title',
    tools: ['Claude'],
  },
  body: [
    '## intro',
    'Curated intro.',
    '## steps',
    '1. Curated step.',
    '## promptSeed',
    'Curated prompt.',
    '## example',
    'Curated example.',
    '## verify',
    'Curated verify.',
    '## pitfall',
    'Curated pitfall.',
  ].join('\n\n'),
};

const profile: Profile = {
  role: 'educator',
  rungs: { 'lesson-planning': 1 },
  breadth: 0,
  depth: 1,
  shape: 'beginner',
  practiceQuality: 'ok',
};

const intake: Intake = {
  role: 'educator',
  coreDomains: ['lesson-planning'],
  tools: ['ChatGPT'],
  lastUse: 'A parent letter',
  wishOffPlate: 'Marking',
};

const selected: SelectedModule[] = [
  { moduleId: 'lesson-planning-foundation', domainId: 'lesson-planning', reason: 'gap' },
];

const input = { profile, intake, selected, modules: [curated] };

const validResponse = JSON.stringify({
  summary: 'Personalised summary.',
  modules: [
    {
      moduleId: 'lesson-planning-foundation',
      intro: 'Personalised intro.',
      example: 'Personalised example.',
      promptSeed: 'Personalised prompt.',
    },
  ],
});

describe('buildPlan', () => {
  it('uses model output for intro, example and promptSeed', async () => {
    const plan = await buildPlan(input, { generate: async () => validResponse });
    expect(plan.personalised).toBe(true);
    expect(plan.modules[0].intro).toBe('Personalised intro.');
    expect(plan.modules[0].example).toBe('Personalised example.');
    expect(plan.modules[0].promptSeed).toBe('Personalised prompt.');
  });

  it('never lets the model alter steps, verify, pitfall, title or tools', async () => {
    const plan = await buildPlan(input, { generate: async () => validResponse });
    expect(plan.modules[0].steps).toContain('Curated step.');
    expect(plan.modules[0].verify).toBe('Curated verify.');
    expect(plan.modules[0].pitfall).toBe('Curated pitfall.');
    expect(plan.modules[0].title).toBe('Curated title');
    expect(plan.modules[0].tools).toEqual(['Claude']);
  });

  it('falls back to curated content when the model throws', async () => {
    const plan = await buildPlan(input, {
      generate: async () => {
        throw new Error('upstream down');
      },
    });
    expect(plan.personalised).toBe(false);
    expect(plan.modules[0].intro).toBe('Curated intro.');
    expect(plan.modules[0].example).toBe('Curated example.');
    expect(plan.summary.length).toBeGreaterThan(0);
  });

  it('falls back when the model returns unparseable output', async () => {
    const plan = await buildPlan(input, { generate: async () => 'not json at all' });
    expect(plan.personalised).toBe(false);
    expect(plan.modules[0].intro).toBe('Curated intro.');
  });

  it('falls back when the model returns valid JSON of the wrong shape', async () => {
    const plan = await buildPlan(input, { generate: async () => JSON.stringify({ summary: 42 }) });
    expect(plan.personalised).toBe(false);
  });

  it('keeps curated content for a module the model omitted', async () => {
    const response = JSON.stringify({
      summary: 'Summary.',
      modules: [
        { moduleId: 'unknown-module', intro: 'x', example: 'y', promptSeed: 'z' },
      ],
    });
    const plan = await buildPlan(input, { generate: async () => response });
    expect(plan.modules[0].intro).toBe('Curated intro.');
  });

  it('always returns one plan module per selected module', async () => {
    const plan = await buildPlan(input, { generate: async () => validResponse });
    expect(plan.modules).toHaveLength(selected.length);
  });
});
```

- [ ] **Step 3: Run to verify it fails**

Run: `npx vitest run tests/unit/personalise.test.ts`
Expected: FAIL, cannot resolve `@/lib/personalise/personalise`.

- [ ] **Step 4: Write `src/lib/personalise/prompt.ts`**

```ts
import type { ContentModule } from '@/lib/content/loader';
import type { Intake, Profile } from '@/lib/domain/types';

export function buildPrompt(profile: Profile, intake: Intake, modules: ContentModule[]): string {
  const rungs = Object.entries(profile.rungs)
    .map(([domain, rung]) => `- ${domain}: rung ${rung}`)
    .join('\n');

  const bodies = modules
    .map((m) => `### Module ${m.frontmatter.id}\nTitle: ${m.frontmatter.title}\n\n${m.body}`)
    .join('\n\n');

  return `You are personalising a practical AI learning plan for one working professional.

Their role: ${intake.role}
Their current competence, by task domain:
${rungs}
Their overall shape: ${profile.shape}
Tools they already use: ${intake.tools.join(', ') || 'none stated'}
The last thing they used AI for at work: ${intake.lastUse || 'not stated'}
The task they most want off their plate: ${intake.wishOffPlate || 'not stated'}

Below are the curated modules selected for them.

${bodies}

Rewrite only three fields per module, so the plan speaks to this specific person:
- intro: why this module matters given their stated work. 3 to 4 sentences, second person.
- example: one worked scenario using their stated context rather than the generic one.
- promptSeed: the same prompt, adapted to their tools and their stated tasks. Keep the bracketed placeholders.

Also write a summary: 3 to 4 sentences tying the three modules to what they told you, naming what they are already good at before what they should learn next.

Rules you must not break:
- Do not change any module's steps, verification checks, or pitfall. They are not yours to edit.
- Do not invent facts about their workplace beyond what they stated.
- Do not use em dashes.
- Do not promise time savings you cannot substantiate.

Respond with JSON only, no prose before or after, matching exactly:
{"summary": string, "modules": [{"moduleId": string, "intro": string, "example": string, "promptSeed": string}]}`;
}
```

- [ ] **Step 5: Write `src/lib/personalise/personalise.ts`**

```ts
import Anthropic from '@anthropic-ai/sdk';
import type { ContentModule } from '@/lib/content/loader';
import type { Intake, Profile, SelectedModule } from '@/lib/domain/types';
import { buildPrompt } from '@/lib/personalise/prompt';
import { modelOutputSchema, type PlanDocument, type PlanModule } from '@/lib/personalise/schema';

export type Generate = (prompt: string) => Promise<string>;

export interface BuildPlanInput {
  profile: Profile;
  intake: Intake;
  selected: SelectedModule[];
  modules: ContentModule[];
}

const MODEL = 'claude-sonnet-5';
const TIMEOUT_MS = 30_000;

function section(body: string, name: string): string {
  const pattern = new RegExp(`^##\\s+${name}\\s*$([\\s\\S]*?)(?=^##\\s+|\\Z)`, 'im');
  const match = body.match(pattern);
  return match ? match[1].trim() : '';
}

async function callModel(prompt: string): Promise<string> {
  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY, timeout: TIMEOUT_MS });
  const message = await client.messages.create({
    model: MODEL,
    max_tokens: 4096,
    messages: [{ role: 'user', content: prompt }],
  });
  const block = message.content.find((b) => b.type === 'text');
  return block && block.type === 'text' ? block.text : '';
}

function fallbackSummary(profile: Profile): string {
  return `Based on your answers you are strongest at rung ${profile.depth} and you apply AI across ${profile.breadth} of your five task areas. The modules below are your next step in the areas where the gain is largest.`;
}

export async function buildPlan(
  input: BuildPlanInput,
  deps: { generate?: Generate } = {},
): Promise<PlanDocument> {
  const generate = deps.generate ?? callModel;

  const ordered = input.selected
    .map((s) => input.modules.find((m) => m.frontmatter.id === s.moduleId))
    .filter((m): m is ContentModule => Boolean(m));

  let output: ReturnType<typeof modelOutputSchema.parse> | null = null;
  try {
    const raw = await generate(buildPrompt(input.profile, input.intake, ordered));
    const parsed = modelOutputSchema.safeParse(JSON.parse(raw));
    if (parsed.success) output = parsed.data;
  } catch {
    output = null;
  }

  const modules: PlanModule[] = ordered.map((module) => {
    const override = output?.modules.find((m) => m.moduleId === module.frontmatter.id);
    return {
      moduleId: module.frontmatter.id,
      title: module.frontmatter.title,
      tools: module.frontmatter.tools,
      intro: override?.intro ?? section(module.body, 'intro'),
      steps: section(module.body, 'steps'),
      promptSeed: override?.promptSeed ?? section(module.body, 'promptSeed'),
      example: override?.example ?? section(module.body, 'example'),
      verify: section(module.body, 'verify'),
      pitfall: section(module.body, 'pitfall'),
      personalised: Boolean(override),
    };
  });

  return {
    role: input.profile.role,
    profile: input.profile,
    summary: output?.summary ?? fallbackSummary(input.profile),
    modules,
    personalised: modules.some((m) => m.personalised),
  };
}
```

- [ ] **Step 6: Run to verify it passes**

Run: `npx vitest run tests/unit/personalise.test.ts`
Expected: PASS, 7 tests.

- [ ] **Step 7: Commit**

```bash
git add src/lib/personalise tests/unit/personalise.test.ts
git commit -m "feat: add personaliser with mandatory curated fallback"
```

---

## Task 11: Mailer

**Files:**
- Create: `src/lib/email/mailer.ts`
- Test: `tests/unit/mailer.test.ts`

**Interfaces:**
- Consumes: `PlanDocument` from Task 10
- Produces: `sendPlanEmail(input: { to: string; planUrl: string; plan: PlanDocument }, deps?: { send?: SendFn }): Promise<boolean>`

Returns `true` on success, `false` on failure. It never throws. A failed email must not fail the request, because the plan page already exists.

- [ ] **Step 1: Write the failing mailer test**

```ts
// tests/unit/mailer.test.ts
import { describe, it, expect, vi } from 'vitest';
import { sendPlanEmail } from '@/lib/email/mailer';
import type { PlanDocument } from '@/lib/personalise/schema';

const plan = {
  role: 'educator',
  profile: { role: 'educator', rungs: {}, breadth: 1, depth: 2, shape: 'beginner', practiceQuality: 'ok' },
  summary: 'Your summary.',
  modules: [{ moduleId: 'm1', title: 'Module One', tools: [], intro: '', steps: '', promptSeed: '', example: '', verify: '', pitfall: '', personalised: true }],
  personalised: true,
} as PlanDocument;

describe('sendPlanEmail', () => {
  it('sends and reports success', async () => {
    const send = vi.fn(async () => undefined);
    const ok = await sendPlanEmail(
      { to: 'a@b.com', planUrl: 'http://localhost/plan/1', plan },
      { send },
    );
    expect(ok).toBe(true);
    expect(send).toHaveBeenCalledOnce();
  });

  it('includes the plan url and module titles in the body', async () => {
    let captured = '';
    await sendPlanEmail(
      { to: 'a@b.com', planUrl: 'http://localhost/plan/xyz', plan },
      { send: async (_to, _subject, html) => { captured = html; } },
    );
    expect(captured).toContain('http://localhost/plan/xyz');
    expect(captured).toContain('Module One');
  });

  it('returns false instead of throwing when sending fails', async () => {
    const ok = await sendPlanEmail(
      { to: 'a@b.com', planUrl: 'http://localhost/plan/1', plan },
      { send: async () => { throw new Error('provider down'); } },
    );
    expect(ok).toBe(false);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `npx vitest run tests/unit/mailer.test.ts`
Expected: FAIL, cannot resolve `@/lib/email/mailer`.

- [ ] **Step 3: Write `src/lib/email/mailer.ts`**

```ts
import { Resend } from 'resend';
import type { PlanDocument } from '@/lib/personalise/schema';

export type SendFn = (to: string, subject: string, html: string) => Promise<void>;

async function resendSend(to: string, subject: string, html: string): Promise<void> {
  const client = new Resend(process.env.RESEND_API_KEY);
  const { error } = await client.emails.send({
    from: process.env.PLAN_FROM_EMAIL ?? 'plans@assessmejo.com',
    to,
    subject,
    html,
  });
  if (error) throw new Error(error.message);
}

function renderHtml(planUrl: string, plan: PlanDocument): string {
  const items = plan.modules.map((m) => `<li>${m.title}</li>`).join('');
  return `<div style="font-family:system-ui,sans-serif;line-height:1.6">
  <h1>Your AI plan</h1>
  <p>${plan.summary}</p>
  <p>Your three next steps:</p>
  <ol>${items}</ol>
  <p><a href="${planUrl}">Open your full plan</a></p>
  <p style="color:#666;font-size:12px">You received this because you requested a plan from AssessMejo.</p>
</div>`;
}

export async function sendPlanEmail(
  input: { to: string; planUrl: string; plan: PlanDocument },
  deps: { send?: SendFn } = {},
): Promise<boolean> {
  const send = deps.send ?? resendSend;
  try {
    await send(input.to, 'Your personalised AI plan', renderHtml(input.planUrl, input.plan));
    return true;
  } catch (error) {
    console.error('Plan email failed', error);
    return false;
  }
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `npx vitest run tests/unit/mailer.test.ts`
Expected: PASS, 3 tests.

- [ ] **Step 5: Commit**

```bash
git add src/lib/email tests/unit/mailer.test.ts
git commit -m "feat: add failure-tolerant plan mailer"
```

---

## Task 12: Plan API route with rate limiting

**Files:**
- Create: `src/lib/rateLimit.ts`, `src/app/api/plan/route.ts`
- Test: `tests/unit/rate-limit.test.ts`, `tests/unit/plan-route.test.ts`

**Interfaces:**
- Consumes: `planRequestSchema` (Task 8), `score` (Task 4), `rankGaps` (Task 5), `selectModules` (Task 6), `buildPlan` (Task 10), `saveAssessment`/`savePlan` (Task 9), `sendPlanEmail` (Task 11)
- Produces:
  - `checkRateLimit(key: string, now?: number): boolean`
  - `POST /api/plan` returning `{ planId: string, emailed: boolean }`

Rate limit: 5 requests per IP per hour, in-memory sliding window. Sufficient for a single-instance v1 deployment; if the app scales to multiple instances this moves to Postgres.

- [ ] **Step 1: Write the failing rate limit test**

```ts
// tests/unit/rate-limit.test.ts
import { describe, it, expect } from 'vitest';
import { checkRateLimit, RATE_LIMIT, WINDOW_MS, resetRateLimit } from '@/lib/rateLimit';

describe('checkRateLimit', () => {
  it('allows up to the limit then blocks', () => {
    resetRateLimit();
    for (let i = 0; i < RATE_LIMIT; i += 1) {
      expect(checkRateLimit('1.1.1.1', 1000)).toBe(true);
    }
    expect(checkRateLimit('1.1.1.1', 1000)).toBe(false);
  });

  it('tracks keys independently', () => {
    resetRateLimit();
    for (let i = 0; i < RATE_LIMIT; i += 1) checkRateLimit('1.1.1.1', 1000);
    expect(checkRateLimit('2.2.2.2', 1000)).toBe(true);
  });

  it('allows again once the window has passed', () => {
    resetRateLimit();
    for (let i = 0; i < RATE_LIMIT; i += 1) checkRateLimit('1.1.1.1', 1000);
    expect(checkRateLimit('1.1.1.1', 1000 + WINDOW_MS + 1)).toBe(true);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `npx vitest run tests/unit/rate-limit.test.ts`
Expected: FAIL, cannot resolve `@/lib/rateLimit`.

- [ ] **Step 3: Write `src/lib/rateLimit.ts`**

```ts
export const RATE_LIMIT = 5;
export const WINDOW_MS = 60 * 60 * 1000;

const hits = new Map<string, number[]>();

export function resetRateLimit(): void {
  hits.clear();
}

export function checkRateLimit(key: string, now: number = Date.now()): boolean {
  const recent = (hits.get(key) ?? []).filter((t) => now - t < WINDOW_MS);
  if (recent.length >= RATE_LIMIT) {
    hits.set(key, recent);
    return false;
  }
  hits.set(key, [...recent, now]);
  return true;
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `npx vitest run tests/unit/rate-limit.test.ts`
Expected: PASS, 3 tests.

- [ ] **Step 5: Write the failing plan route test**

```ts
// tests/unit/plan-route.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { resetRateLimit, RATE_LIMIT } from '@/lib/rateLimit';

vi.mock('@/lib/db/repository', () => ({
  saveAssessment: vi.fn(async () => 'assessment-1'),
  savePlan: vi.fn(async () => 'plan-1'),
  getPlan: vi.fn(async () => null),
}));

vi.mock('@/lib/email/mailer', () => ({
  sendPlanEmail: vi.fn(async () => true),
}));

vi.mock('@/lib/personalise/personalise', async (importOriginal) => {
  const actual = await importOriginal<typeof import('@/lib/personalise/personalise')>();
  return {
    ...actual,
    buildPlan: vi.fn(async (input) =>
      actual.buildPlan(input, { generate: async () => { throw new Error('no network in tests'); } }),
    ),
  };
});

const { POST } = await import('@/app/api/plan/route');

function request(body: unknown, ip = '9.9.9.9'): Request {
  return new Request('http://localhost/api/plan', {
    method: 'POST',
    headers: { 'content-type': 'application/json', 'x-forwarded-for': ip },
    body: JSON.stringify(body),
  });
}

const validBody = {
  intake: {
    role: 'educator',
    coreDomains: ['lesson-planning'],
    tools: ['ChatGPT'],
    lastUse: 'A parent letter',
    wishOffPlate: 'Marking',
  },
  answers: { 'lesson-planning-1': 1 },
  email: 'teacher@example.com',
  consent: true,
};

beforeEach(() => resetRateLimit());

describe('POST /api/plan', () => {
  it('returns a plan id for a valid submission', async () => {
    const response = await POST(request(validBody));
    expect(response.status).toBe(200);
    expect((await response.json()).planId).toBe('plan-1');
  });

  it('rejects a submission without consent', async () => {
    const response = await POST(request({ ...validBody, consent: false }));
    expect(response.status).toBe(400);
  });

  it('rejects an invalid email', async () => {
    const response = await POST(request({ ...validBody, email: 'not-an-email' }));
    expect(response.status).toBe(400);
  });

  it('rate limits after the allowance is used', async () => {
    for (let i = 0; i < RATE_LIMIT; i += 1) await POST(request(validBody, '8.8.8.8'));
    const response = await POST(request(validBody, '8.8.8.8'));
    expect(response.status).toBe(429);
  });

  it('still succeeds when personalisation fails', async () => {
    const response = await POST(request(validBody));
    expect(response.status).toBe(200);
  });
});
```

- [ ] **Step 6: Run to verify it fails**

Run: `npx vitest run tests/unit/plan-route.test.ts`
Expected: FAIL, cannot resolve `@/app/api/plan/route`.

- [ ] **Step 7: Write `src/app/api/plan/route.ts`**

```ts
import { NextResponse } from 'next/server';
import { planRequestSchema } from '@/lib/api/schemas';
import { loadRole, loadScenarios, loadModules, loadSharedModules } from '@/lib/content/loader';
import { score } from '@/lib/domain/scorer';
import { rankGaps } from '@/lib/domain/ranker';
import { selectModules } from '@/lib/domain/selector';
import { buildPlan } from '@/lib/personalise/personalise';
import { saveAssessment, savePlan } from '@/lib/db/repository';
import { sendPlanEmail } from '@/lib/email/mailer';
import { checkRateLimit } from '@/lib/rateLimit';

function clientIp(request: Request): string {
  return request.headers.get('x-forwarded-for')?.split(',')[0].trim() ?? 'unknown';
}

export async function POST(request: Request) {
  if (!checkRateLimit(clientIp(request))) {
    return NextResponse.json({ error: 'Too many requests. Try again later.' }, { status: 429 });
  }

  let payload: unknown;
  try {
    payload = await request.json();
  } catch {
    return NextResponse.json({ error: 'Invalid JSON body' }, { status: 400 });
  }

  const parsed = planRequestSchema.safeParse(payload);
  if (!parsed.success) {
    return NextResponse.json({ error: 'Invalid submission', issues: parsed.error.issues }, { status: 400 });
  }

  const { intake, answers, email, consent } = parsed.data;

  const role = loadRole(intake.role);
  const profile = score(role, loadScenarios(intake.role), answers);
  const gaps = rankGaps(role, profile, intake);
  const roleModules = loadModules(intake.role);
  const sharedModules = loadSharedModules();
  const selected = selectModules(gaps, profile, roleModules, sharedModules);

  const plan = await buildPlan({
    profile,
    intake,
    selected,
    modules: [...roleModules, ...sharedModules],
  });

  const assessmentId = await saveAssessment({ role: intake.role, intake, answers, profile });
  const planId = await savePlan({ assessmentId, email, plan, consent });

  const origin = new URL(request.url).origin;
  const emailed = await sendPlanEmail({ to: email, planUrl: `${origin}/plan/${planId}`, plan });

  return NextResponse.json({ planId, emailed });
}
```

- [ ] **Step 8: Run to verify it passes**

Run: `npx vitest run tests/unit/plan-route.test.ts`
Expected: PASS, 5 tests.

- [ ] **Step 9: Commit**

```bash
git add src/lib/rateLimit.ts src/app/api/plan tests/unit/rate-limit.test.ts tests/unit/plan-route.test.ts
git commit -m "feat: add plan API route with rate limiting"
```

---

## Task 13: Assessment UI

**Files:**
- Create: `src/components/IntakeForm.tsx`, `src/components/ScenarioRunner.tsx`, `src/components/ProfileResult.tsx`, `src/components/EmailCapture.tsx`
- Create: `src/app/assess/[role]/page.tsx`, `src/app/page.tsx` (replace scaffold), `src/app/privacy/page.tsx`
- Test: covered by Task 15 end-to-end tests

**Interfaces:**
- Consumes: `loadRole`, `loadScenarios` (Task 3); `POST /api/assess` (Task 8); `POST /api/plan` (Task 12)
- Produces: the full client flow. Every interactive element carries a stable `data-testid` that Task 15 depends on:
  - `role-card-<slug>`, `intake-domain-<domainId>`, `intake-tools`, `intake-last-use`, `intake-wish`, `intake-submit`
  - `question-<questionId>`, `option-<questionId>-<index>`, `scenario-next`, `scenario-submit`
  - `profile-result`, `profile-shape`, `email-input`, `consent-checkbox`, `email-submit`

- [ ] **Step 1: Write the landing page**

`src/app/page.tsx` is a server component listing the three roles as links to `/assess/<slug>`. Only `educator` is enabled until Tasks 16 and 17 land; the other two render disabled with the label "Coming soon". Each card carries `data-testid={`role-card-${slug}`}`.

```tsx
import Link from 'next/link';
import { ROLE_SLUGS } from '@/lib/domain/types';

const LABELS: Record<string, string> = {
  educator: 'Educator',
  'public-sector': 'Government and public sector',
  finance: 'Finance',
};

const ENABLED = new Set(['educator']);

export default function Home() {
  return (
    <main className="mx-auto max-w-2xl px-6 py-16">
      <h1 className="text-3xl font-semibold">What should you learn about AI for your actual job?</h1>
      <p className="mt-4 text-gray-600">
        Twelve questions. You get a plan built around the work you already do, not a course catalogue.
      </p>
      <ul className="mt-10 space-y-3">
        {ROLE_SLUGS.map((slug) => (
          <li key={slug}>
            {ENABLED.has(slug) ? (
              <Link
                data-testid={`role-card-${slug}`}
                href={`/assess/${slug}`}
                className="block rounded border p-4 hover:bg-gray-50"
              >
                {LABELS[slug]}
              </Link>
            ) : (
              <span
                data-testid={`role-card-${slug}`}
                className="block rounded border p-4 text-gray-400"
              >
                {LABELS[slug]} (coming soon)
              </span>
            )}
          </li>
        ))}
      </ul>
      <p className="mt-10 text-sm text-gray-500">
        <Link href="/privacy">How we handle your data</Link>
      </p>
    </main>
  );
}
```

- [ ] **Step 2: Write `IntakeForm.tsx`**

Client component. Props: `domains: { id: string; label: string }[]`, `onSubmit: (intake: Omit<Intake, 'role'>) => void`. Renders a checkbox per domain (`data-testid={`intake-domain-${id}`}`, labelled "Which of these are core to your week?"), a free text input for tools (`intake-tools`, comma separated), two textareas (`intake-last-use`, `intake-wish`), and a submit button (`intake-submit`). Tools are split on commas and trimmed before submit. No validation beyond requiring at least one core domain, which disables the submit button until satisfied.

- [ ] **Step 3: Write `ScenarioRunner.tsx`**

Client component. Props: `questions: ScenarioQuestion[]`, `onComplete: (answers: Answers) => void`. Shows one question at a time with a progress indicator ("Question 4 of 12"). Each option is a radio input with `data-testid={`option-${questionId}-${index}`}`; the question wrapper carries `data-testid={`question-${questionId}`}`. Selecting an option enables `scenario-next`, which advances. On the final question the button is `scenario-submit` and calls `onComplete`. Answers are held in local state and never persisted mid-flow, per the spec's "user abandons mid assessment leaves no orphan records".

**Option order must be shuffled per question using a seed derived from the question id**, so options do not appear in ascending rung order. Use a small deterministic shuffle so the displayed order is stable across renders. The submitted value is the index into the original `options` array, never the display position.

- [ ] **Step 4: Write `ProfileResult.tsx`**

Client component. Props: `profile: Profile`, `domains: { id: string; label: string }[]`. Renders inside `data-testid="profile-result"`: a headline naming the shape (`data-testid="profile-shape"`), a five row breakdown showing each domain's rung with its ladder name, and the breadth and depth figures. This is the free result shown before any email is requested.

- [ ] **Step 5: Write `EmailCapture.tsx`**

Client component. Props: `onSubmit: (email: string, consent: boolean) => Promise<void>`. Renders `email-input`, `consent-checkbox` with the label "Email me my plan and occasional practical AI tips. I can unsubscribe any time.", and `email-submit`, disabled until both a syntactically valid email and a ticked consent box are present. Shows a pending state while the request is in flight, and an inline error if the response is not 200.

- [ ] **Step 6: Write `src/app/assess/[role]/page.tsx`**

Server component that loads the role and scenarios, returns `notFound()` for an unknown or not-yet-enabled slug, and passes the data to a client wrapper that sequences: intake, then scenarios, then `POST /api/assess`, then `ProfileResult`, then `EmailCapture`, then `router.push('/plan/' + planId)` on success.

- [ ] **Step 7: Write `src/app/privacy/page.tsx`**

Static server component. States what is stored (email, role, answers, resulting plan), why (to send the plan and occasional practical AI tips), that it is never sold, and an email address for deletion requests.

- [ ] **Step 8: Verify manually**

Run: `npm run dev`, then walk `/` to `/assess/educator` through to the profile result.
Expected: twelve questions, a profile screen with five domain rows, and an email form that is disabled until consent is ticked.

- [ ] **Step 9: Commit**

```bash
git add src/app src/components
git commit -m "feat: add assessment UI flow"
```

---

## Task 14: Plan page

**Files:**
- Create: `src/app/plan/[id]/page.tsx`, `src/components/PlanView.tsx`, `src/components/ModuleCard.tsx`
- Test: covered by Task 15 end-to-end tests

**Interfaces:**
- Consumes: `getPlan` (Task 9), `PlanDocument`, `PlanModule` (Task 10)
- Produces: `/plan/<id>`, a permanent server-rendered page requiring no login

- [ ] **Step 1: Write `ModuleCard.tsx`**

Server component. Props: `module: PlanModule`, `index: number`. Renders the title as a heading, the intro, the tools as a list, the numbered steps, the prompt in a `<pre>` block with `data-testid={`prompt-${module.moduleId}`}`, the worked example, the verify checks under the heading "Check it actually worked", and the pitfall under "Where this usually goes wrong". Wrapper carries `data-testid={`module-${module.moduleId}`}`.

- [ ] **Step 2: Write `PlanView.tsx`**

Server component. Props: `plan: PlanDocument`. Renders the summary, then one `ModuleCard` per module, inside `data-testid="plan-view"`. Adds a print stylesheet class so the browser's print-to-PDF produces a clean document.

- [ ] **Step 3: Write `src/app/plan/[id]/page.tsx`**

```tsx
import { notFound } from 'next/navigation';
import { getPlan } from '@/lib/db/repository';
import PlanView from '@/components/PlanView';

export const dynamic = 'force-dynamic';

export default async function PlanPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const stored = await getPlan(id);
  if (!stored) notFound();
  return <PlanView plan={stored.plan} />;
}
```

- [ ] **Step 4: Verify manually**

Run: `npm run dev`, complete an assessment, and confirm the redirect lands on a plan page showing three modules with verbatim curated steps.
Expected: three module cards, each with a copyable prompt block.

- [ ] **Step 5: Commit**

```bash
git add src/app/plan src/components/PlanView.tsx src/components/ModuleCard.tsx
git commit -m "feat: add plan page"
```

---

## Task 15: End-to-end tests

**Files:**
- Create: `tests/e2e/assessment.spec.ts`, `tests/e2e/fallback.spec.ts`

**Interfaces:**
- Consumes: every `data-testid` listed in Task 13 and Task 14
- Produces: the regression net for the whole flow

- [ ] **Step 1: Write the happy path spec**

```ts
// tests/e2e/assessment.spec.ts
import { test, expect } from '@playwright/test';

test('educator completes an assessment and reaches a plan', async ({ page }) => {
  await page.goto('/');
  await page.getByTestId('role-card-educator').click();

  await page.getByTestId('intake-domain-lesson-planning').check();
  await page.getByTestId('intake-tools').fill('ChatGPT');
  await page.getByTestId('intake-last-use').fill('Drafted a parent letter');
  await page.getByTestId('intake-wish').fill('Marking scripts');
  await page.getByTestId('intake-submit').click();

  for (let i = 0; i < 12; i += 1) {
    await page.locator('input[type="radio"]').first().check();
    const next = page.getByTestId('scenario-next');
    if (await next.isVisible()) {
      await next.click();
    } else {
      await page.getByTestId('scenario-submit').click();
    }
  }

  await expect(page.getByTestId('profile-result')).toBeVisible();
  await expect(page.getByTestId('profile-shape')).not.toBeEmpty();

  await expect(page.getByTestId('email-submit')).toBeDisabled();
  await page.getByTestId('email-input').fill('teacher@example.com');
  await page.getByTestId('consent-checkbox').check();
  await page.getByTestId('email-submit').click();

  await expect(page).toHaveURL(/\/plan\//);
  await expect(page.getByTestId('plan-view')).toBeVisible();
  await expect(page.locator('[data-testid^="module-"]')).toHaveCount(3);
});

test('the profile is shown before any email is requested', async ({ page }) => {
  await page.goto('/assess/educator');
  await page.getByTestId('intake-domain-lesson-planning').check();
  await page.getByTestId('intake-submit').click();

  for (let i = 0; i < 12; i += 1) {
    await page.locator('input[type="radio"]').first().check();
    const next = page.getByTestId('scenario-next');
    if (await next.isVisible()) await next.click();
    else await page.getByTestId('scenario-submit').click();
  }

  await expect(page.getByTestId('profile-result')).toBeVisible();
});
```

- [ ] **Step 2: Write the fallback spec**

```ts
// tests/e2e/fallback.spec.ts
import { test, expect } from '@playwright/test';

test('a plan is still delivered when personalisation fails', async ({ page }) => {
  await page.route('**/api/plan', async (route) => {
    // Force the personalisation path to fail upstream by stripping the API key
    // for this request. The route handler must still return 200 with a plan id.
    await route.continue({ headers: { ...route.request().headers(), 'x-force-personalise-failure': '1' } });
  });

  await page.goto('/assess/educator');
  await page.getByTestId('intake-domain-lesson-planning').check();
  await page.getByTestId('intake-submit').click();

  for (let i = 0; i < 12; i += 1) {
    await page.locator('input[type="radio"]').first().check();
    const next = page.getByTestId('scenario-next');
    if (await next.isVisible()) await next.click();
    else await page.getByTestId('scenario-submit').click();
  }

  await page.getByTestId('email-input').fill('teacher@example.com');
  await page.getByTestId('consent-checkbox').check();
  await page.getByTestId('email-submit').click();

  await expect(page).toHaveURL(/\/plan\//);
  await expect(page.locator('[data-testid^="module-"]')).toHaveCount(3);
});
```

- [ ] **Step 3: Honour the failure header in the plan route**

Modify `src/app/api/plan/route.ts` so the `buildPlan` call becomes:

```ts
const forceFailure = request.headers.get('x-force-personalise-failure') === '1';
const plan = await buildPlan(
  { profile, intake, selected, modules: [...roleModules, ...sharedModules] },
  forceFailure
    ? { generate: async () => { throw new Error('forced personalisation failure'); } }
    : {},
);
```

This is a test seam, not a feature. It only takes effect when the header is present, and the header is never set by the app itself.

- [ ] **Step 4: Run the end-to-end suite**

Run: `npm run e2e`
Expected: PASS, 3 tests.

- [ ] **Step 5: Commit**

```bash
git add tests/e2e src/app/api/plan/route.ts
git commit -m "test: add end-to-end assessment and fallback specs"
```

---

## Task 16: Public sector content

**Files:**
- Create: `content/roles/public-sector/role.json`, `content/roles/public-sector/scenarios.json`, `content/roles/public-sector/modules/*.mdx` (10 files)
- Modify: `tests/unit/content-integrity.test.ts` (add `'public-sector'` to `ROLES`)
- Modify: `src/app/page.tsx` (add `'public-sector'` to `ENABLED`)

**Interfaces:**
- Consumes: the schemas and loaders from Tasks 2 and 3, unchanged
- Produces: a second fully playable role. No code changes beyond the two one-line edits above.

- [ ] **Step 1: Write `content/roles/public-sector/role.json`**

```json
{
  "slug": "public-sector",
  "title": "Government and public sector",
  "domains": [
    { "id": "report-drafting", "label": "Report and policy drafting" },
    { "id": "stakeholder-comms", "label": "Citizen and stakeholder communication" },
    { "id": "planning-analysis", "label": "Data analysis for planning" },
    { "id": "procurement-docs", "label": "Procurement and documentation" },
    { "id": "process-automation", "label": "Internal process automation" }
  ]
}
```

- [ ] **Step 2: Author the twelve scenario questions**

Use the drafting prompt from Task 3 Step 5, substituting the public sector domain labels, and swapping "a teacher" for "a public sector officer" and "Nigerian secondary or tertiary educator" for "Nigerian civil servant or public sector professional". The two cross-cutting questions are identical in structure to the educator ones but written in public sector language: verification of AI output before it enters an official document, and what would be pasted into a public tool given that much of this data is citizen data.

Apply the same four point review checklist from Task 3.

- [ ] **Step 3: Author the ten modules**

Use the module drafting prompt from Task 7 Step 4, substituting role and domain. Same file naming convention (`<domainId>-<band>.mdx`), same required table shape: one `foundation` at `targetRung: 2` and one `advanced` at `targetRung: 3` per domain.

Apply the same four point review checklist from Task 7.

- [ ] **Step 4: Enable the role in the integrity tests**

Change the `ROLES` constant in `tests/unit/content-integrity.test.ts`:

```ts
const ROLES: RoleSlug[] = ['educator', 'public-sector'];
```

- [ ] **Step 5: Enable the role on the landing page**

Change the `ENABLED` constant in `src/app/page.tsx`:

```ts
const ENABLED = new Set(['educator', 'public-sector']);
```

- [ ] **Step 6: Run the suite**

Run: `npm test`
Expected: PASS, integrity tests now covering two roles.

- [ ] **Step 7: Commit**

```bash
git add content/roles/public-sector tests/unit/content-integrity.test.ts src/app/page.tsx
git commit -m "content: add public sector role"
```

---

## Task 17: Finance content and deployment

**Files:**
- Create: `content/roles/finance/role.json`, `content/roles/finance/scenarios.json`, `content/roles/finance/modules/*.mdx` (10 files)
- Modify: `tests/unit/content-integrity.test.ts`, `src/app/page.tsx`
- Create: `README.md`, `.github/workflows/ci.yml`

**Interfaces:**
- Consumes: everything above
- Produces: a deployable v1 covering all three roles

- [ ] **Step 1: Write `content/roles/finance/role.json`**

```json
{
  "slug": "finance",
  "title": "Finance",
  "domains": [
    { "id": "financial-modelling", "label": "Financial modelling" },
    { "id": "variance-analysis", "label": "Variance and analysis" },
    { "id": "reporting-board-packs", "label": "Reporting and board packs" },
    { "id": "forecasting", "label": "Forecasting" },
    { "id": "reconciliation-audit", "label": "Reconciliation and audit prep" }
  ]
}
```

- [ ] **Step 2: Author the twelve scenario questions**

Same process as Task 16 Step 2, in finance language. The cross-cutting questions cover verification of AI output before it reaches a number someone will act on, and what would be pasted into a public tool given that much of this data is confidential financial data.

- [ ] **Step 3: Author the ten modules**

Same process as Task 16 Step 3.

- [ ] **Step 4: Enable the role**

```ts
// tests/unit/content-integrity.test.ts
const ROLES: RoleSlug[] = ['educator', 'public-sector', 'finance'];
```

```ts
// src/app/page.tsx
const ENABLED = new Set(['educator', 'public-sector', 'finance']);
```

- [ ] **Step 5: Write `.github/workflows/ci.yml`**

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
```

Content integrity tests run here, so malformed content fails CI rather than a user's request.

- [ ] **Step 6: Write `README.md`**

Cover: what AssessMejo is in two sentences, the local setup (`npm install`, copy `.env.example` to `.env.local`, fill four keys, `npm run dev`), how to run tests, where content lives, and how to add a module (author the mdx, run `npm test`, open a PR). State plainly that merging a content PR is the editorial approval step.

- [ ] **Step 7: Apply the database migration**

Run `supabase/migrations/0001_init.sql` against the Supabase project via the SQL editor.
Expected: `assessments` and `leads` tables exist.

- [ ] **Step 8: Deploy**

Connect the repo to Vercel. Set `ANTHROPIC_API_KEY`, `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `RESEND_API_KEY`, `PLAN_FROM_EMAIL` as production environment variables. Verify the sending domain in Resend.

- [ ] **Step 9: Verify in production**

Complete one assessment per role on the deployed URL. Confirm the plan page renders, the email arrives, and the `leads` table has three rows with `consent = true`.

- [ ] **Step 10: Commit**

```bash
git add content/roles/finance tests/unit/content-integrity.test.ts src/app/page.tsx README.md .github
git commit -m "content: add finance role and ship v1"
```

---

## Self-Review Notes

**Spec coverage.** Every spec section maps to a task: competence model to Tasks 2 and 4; task maps to Tasks 3, 16, 17; assessment mechanics to Tasks 3 and 4; gap ranking to Task 5; content model to Tasks 2, 3, 6, 7; personalisation and fallback to Task 10; architecture and flow to Tasks 8, 12, 13, 14; data model to Task 9; error handling to Tasks 8, 10, 11, 12; testing to Tasks 4 to 7, 15; content pipeline to Tasks 7, 16, 17; privacy to Task 13 Step 7; out of scope items appear nowhere, as intended.

**Two decisions this plan makes that the spec left open.**

1. The spec says the guardrail replaces the third slot but there are two shared modules. This plan pins the substitution to `verify-before-you-send` and reserves `what-never-leaves-your-control` for v2, because v1 collapses both cross-cutting questions into a single `at-risk` flag and cannot distinguish which failure occurred.
2. Scenario options are shuffled per question with a stable seed (Task 13 Step 3). The spec says options map to rungs; presenting them in ascending rung order would let a user read the ladder off the screen and answer aspirationally.

**Known limitation.** The rate limiter is in-memory (Task 12), so it resets on deploy and does not coordinate across instances. Acceptable for a single-instance v1 whose only exposure is API spend, and flagged in the README as the first thing to move to Postgres if traffic warrants it.
