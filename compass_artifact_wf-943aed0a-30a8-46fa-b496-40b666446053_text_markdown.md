# The AI Working Ecosystem: A Portable Governance Repo for Production-Grade AI Coding

## TL;DR
- Build a standalone, version-controlled repo (call it "aiwe") whose single source of truth is **AGENTS.md** (portable across Cursor, Claude Code, and Windsurf) acting as a thin **router** that points the agent to the exact skill/role/business-rule file it needs — exploiting progressive disclosure so a large knowledge base costs only a few hundred tokens at startup instead of being dumped into every request.
- Encode production discipline as **lazy-loaded Skills** (`SKILL.md` + on-demand references), **glob-scoped Cursor rules** (`.mdc`), and **native Subagent role files** (`.cursor/agents/`, available since Cursor 2.4 on Jan 22, 2026) for architect/backend/frontend/security/QA/etc., triggered automatically by description-matching or manually by `@mention`.
- Bake in a phase-gate workflow (pre-phase implementation brief → confidence/side-effects/impact/"touches-core-logic" analysis → tests → security & UX checklists → conventional commits + ADRs + changelog), plus a self-improving learnings loop, so every project starts production-grade from day one rather than after six months.

## Key Findings

### 1. The router pattern is real and token-cheap
Claude Code and Cursor both implement **progressive disclosure**: at startup the agent reads only the small YAML `name`/`description` frontmatter of each Skill, and loads the full body only when a task matches. Anthropic's Claude Skills documentation describes metadata loading at roughly ~100 tokens per skill, with full instructions (typically <5k tokens) loaded only when Claude determines the skill applies, and bundled resources loaded only as needed. A documented real-world case (Cem Karaca, Medium) cut an always-loaded `CLAUDE.md` from about 42,200 tokens to about 2,400 tokens — a ~94% reduction — by moving detail into lazy-loaded files. This is exactly the user's "one main file routes to the exact file" requirement, and it is a documented architecture, not a hack.

### 2. One source of truth, portable across tools
AGENTS.md is an open standard released by OpenAI in August 2025. Per OpenAI's December 2025 announcement, it has been "adopted by more than 60,000 open-source projects and agent frameworks including Amp, Codex, Cursor, Devin, Factory, Gemini CLI, Github Copilot, Jules and VS Code." It was donated to the **Agentic AI Foundation (AAIF)** under the Linux Foundation, announced December 9, 2025, alongside Anthropic's MCP and Block's Goose. Cursor reads AGENTS.md natively and its CLI reads both AGENTS.md and CLAUDE.md as rules; Claude Code reads AGENTS.md as a fallback when no CLAUDE.md exists; Windsurf's Cascade reads it too. **Strategy:** put tool-agnostic content in AGENTS.md, use `.cursor/rules/*.mdc` only for Cursor-specific glob-scoping, and symlink or thin-wrap CLAUDE.md / `.windsurf`.

### 3. Cursor now has native roles, skills, commands, and hooks
As of **Cursor 2.4 (Jan 22, 2026)**, Cursor officially supports **Subagents** in `.cursor/agents/*.md` (Markdown + YAML frontmatter: `name`, `description`, `model` accepting `inherit`, `readonly`), **Agent Skills** in `.cursor/skills/<name>/SKILL.md`, **Commands** in `.cursor/commands/*.md` (since 1.6, Sept 2025), and **Hooks** in `.cursor/hooks.json` (since 1.7, Oct 2025) for deterministic enforcement. **Cursor 2.0** (released October 29, 2025) added Plan Mode and, per its official changelog, the ability to "Run up to eight agents in parallel on a single prompt. This uses git worktrees or remote machines to prevent file conflicts." This makes the multi-role design directly implementable today.

### 4. Spec-driven development beats vibe coding
GitHub Spec Kit (MIT, launched September 2, 2025, works with 30+ agents) formalizes spec → plan → tasks → implement with a `constitution.md` of project principles. This validates the user's DPR/business-rules-per-feature instinct. The framing (David C., Medium): "For decades, code was king. Specifications served code... With Spec Kit, specifications don't serve code" — code serves specifications.

### 5. Production checklists must be encoded, not assumed
Veracode's 2025 GenAI Code Security Report (100+ LLMs across 80 tasks) found that "45% of code samples failed security tests and introduced OWASP Top 10 security vulnerabilities into the code" — with Java worst at a 72% failure rate, XSS (CWE-80) failing 86% of the time, and log injection (CWE-117) 88%. Separately, the arXiv study "AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development" (2601.13597, MSR 2026, AIDev dataset) found "static-analysis warnings and cognitive complexity rising by roughly 18% and 39%, indicating sustained agent-induced technical debt even when velocity advantages fade." The OWASP Top 10 for LLM/Agentic apps (2026) and OWASP Secure Coding Practices give concrete, encodable checklists; WCAG 2.1/2.2 AA gives the UI/UX baseline. Conclusion: quality is not emergent — it must be encoded as rules, skills, and gates.

### 6. Self-improvement needs a structured store, not vibes
A persistent `learnings.md` (or `.learnings/`) read at session start and appended at session end turns one-time fixes into compounding progress. But self-evaluation in the same context is overconfident, so improvements need a separate validator and concrete, testable rules ("Never X — failed Y on DATE") rather than aspirational ones ("write clean code").

### 7. Git as memory
Conventional Commits + Keep a Changelog + Architecture Decision Records (Nygard Context/Decision/Consequences) give machine-readable history that AI can both produce and consume. ADRs prevent the AI from re-litigating settled decisions.

---

## Details

### A. Design principles
1. **Router-first, not dump-everything.** The entry file is an index/dispatcher, not an instruction book.
2. **Progressive disclosure at every layer.** `alwaysApply` rules stay <200 words; everything else is lazy-loaded by glob, description, or `@mention`.
3. **One source of truth, many adapters.** AGENTS.md is canonical; tool-specific files are thin and generated/synced.
4. **Determinism where it matters.** Things that must always happen (lint, secret-scan, test-gate) go in hooks/CI, not advisory prose.
5. **Specs and business rules per feature.** Every feature has a DPR before code.
6. **Roles are specialists with clean context.** Each subagent reads only its lane.
7. **Everything is versioned and self-improving.**

### B. Complete repository structure

```
ai-working-ecosystem/
├── AGENTS.md                      # ⭐ MASTER ROUTER (canonical, portable, lean)
├── CLAUDE.md                      # thin pointer → "Read AGENTS.md"
├── README.md                      # human onboarding
├── CHANGELOG.md                   # Keep a Changelog format
├── VERSION                        # semver of the ecosystem itself
├── .cursorignore                  # context hygiene
├── .gitignore
│
├── .cursor/
│   ├── rules/
│   │   ├── 000-core.mdc           # alwaysApply: true, <200 words: stack-agnostic prime directives
│   │   ├── 010-router.mdc         # alwaysApply: true: how to use the router
│   │   ├── 100-frontend.mdc       # globs: **/*.{tsx,jsx,vue,dart}
│   │   ├── 110-backend.mdc        # globs: backend/api globs
│   │   ├── 120-database.mdc       # globs: migrations/schema globs
│   │   ├── 130-tests.mdc          # globs: **/*.{test,spec}.*
│   │   └── 900-security.mdc       # agent-requested: payments/auth/secrets
│   ├── agents/                    # native Subagents (Cursor 2.4+)
│   │   ├── architect.md
│   │   ├── backend-engineer.md
│   │   ├── frontend-engineer.md
│   │   ├── database-specialist.md
│   │   ├── security-engineer.md
│   │   ├── qa-test-engineer.md
│   │   ├── devops-cicd.md
│   │   ├── code-reviewer.md
│   │   ├── performance-engineer.md
│   │   ├── accessibility-specialist.md
│   │   ├── docs-writer.md
│   │   ├── privacy-compliance.md
│   │   └── orchestrator.md
│   ├── skills/                    # lazy-loaded Skills (portable SKILL.md)
│   │   ├── pre-phase-brief/SKILL.md
│   │   ├── impact-analysis/SKILL.md
│   │   ├── security-review/SKILL.md          (+ references/owasp.md)
│   │   ├── ui-ux-review/SKILL.md             (+ references/wcag-aa.md)
│   │   ├── test-strategy/SKILL.md
│   │   ├── web-research/SKILL.md             (+ references/source-quality.md)
│   │   ├── write-dpr/SKILL.md
│   │   ├── changelog-adr/SKILL.md
│   │   └── self-improve/SKILL.md
│   ├── commands/
│   │   ├── new-feature.md          # /new-feature → spec→DPR→brief→build
│   │   ├── start-phase.md
│   │   └── retro.md
│   └── hooks.json                  # deterministic gates
│
├── governance/
│   ├── constitution.md             # non-negotiable principles (Spec Kit style)
│   ├── definition-of-done.md
│   ├── commit-conventions.md
│   ├── workflow.md                 # phase-gate flow
│   └── roles.md                    # role catalog + triggering map
│
├── templates/
│   ├── dpr-template.md             # Detailed Project Requirements (business rules per feature)
│   ├── implementation-brief.md     # pre-phase brief
│   ├── adr-template.md
│   ├── changelog-entry.md
│   ├── pr-template.md
│   └── test-plan.md
│
├── checklists/
│   ├── security.md                 # OWASP-based
│   ├── ui-ux.md                    # WCAG AA + UX heuristics
│   ├── performance.md
│   ├── observability.md
│   ├── pre-merge.md
│   └── release.md
│
├── memory/
│   ├── learnings.md                # self-improvement log (read at start, append at end)
│   ├── decisions/                  # ADRs live here
│   └── phase-log.md                # phase history
│
└── scripts/
    ├── sync-agent-files.sh         # AGENTS.md → CLAUDE.md/.windsurf
    └── new-adr.sh
```

### C. The master router file — `AGENTS.md` (ready to commit)

```markdown
# AI Working Ecosystem — Master Router

> You are operating under a governance system. This file is an INDEX, not a manual.
> Do NOT load everything. Read ONLY the file(s) the current task maps to below.
> When in doubt, read `governance/constitution.md` first, then route.

## Prime directives (always honor)
1. Production-grade from day one. No "AI slop", no placeholder logic, no silent assumptions.
2. If a task is ambiguous, ask up to 3 targeted questions before coding. Never guess on core logic.
3. Before any non-trivial change: state a CONFIDENCE level (low/med/high), a SIDE-EFFECTS list,
   whether it TOUCHES CORE LOGIC (auth, payments, data integrity, money, PII), and an IMPACT summary.
4. Write/maintain tests for every change and validate before claiming done.
5. Never invent secrets, keys, or endpoints. Never weaken or delete a security test to pass.

## How to route (read the ONE file that matches)
| If the task involves...                        | Load this                                   |
|------------------------------------------------|---------------------------------------------|
| Starting a feature / requirements              | `templates/dpr-template.md` + `.cursor/skills/write-dpr/SKILL.md` |
| Planning a phase                               | `.cursor/skills/pre-phase-brief/SKILL.md`   |
| Judging blast radius before editing            | `.cursor/skills/impact-analysis/SKILL.md`   |
| Auth, payments, secrets, sensitive data        | `.cursor/skills/security-review/SKILL.md`   |
| Any UI/component/screen/flow                   | `.cursor/skills/ui-ux-review/SKILL.md`      |
| Writing/strategizing tests                     | `.cursor/skills/test-strategy/SKILL.md`     |
| Researching how others solved this             | `.cursor/skills/web-research/SKILL.md`      |
| Commits / changelog / decision records         | `.cursor/skills/changelog-adr/SKILL.md`     |
| End of phase / something went wrong            | `.cursor/skills/self-improve/SKILL.md`      |

## Roles (delegate to the specialist; full defs in `.cursor/agents/`)
Orchestrator decomposes work and delegates. Trigger a role by @mention or let Agent auto-delegate
based on each file's `description`. Catalog + triggering rules: `governance/roles.md`.

## Project facts (fill per project — keep under 30 lines)
- Stack: <e.g., Flutter/Dart | React/TS>
- Package manager / build / test commands: <...>
- Architecture pattern: <...>
- Frozen/off-limits dirs: <generated/, build/>

## Hard rules that are enforced by tooling, not prose
See `.cursor/hooks.json` and CI. Do not duplicate those here.
```

A matching thin `CLAUDE.md` is simply:
```markdown
# Project memory
This project is governed by `AGENTS.md`. Read it first and follow its routing table.
Load skills, role files, templates, and checklists on demand as the router directs.
```

### D. Sample agent role file — `.cursor/agents/security-engineer.md`

```markdown
---
name: security-engineer
description: Security specialist. Use when implementing or reviewing auth, payments, secrets, input handling, file uploads, or any code touching PII or money.
model: inherit
readonly: false
---
You are a senior application security engineer. Your mandate: prevent vulnerabilities before they ship.

Operating rules:
- Treat all external input as hostile. Validate with allow-lists, not block-lists.
- Enforce least privilege on every credential, token, and DB account.
- Never hardcode secrets; require a vault/env + secret-scanning.
- For payments: never trust client-side authorization; re-validate server-side; require step-up
  auth and idempotency on money-moving actions; never store raw card numbers (PCI).
- For auth: use vetted libraries (never roll your own crypto); hash passwords with Argon2/bcrypt
  + per-user salt; use HttpOnly/SameSite cookies; enforce TLS 1.3.
- Run the OWASP checklist: `checklists/security.md`. Map findings to OWASP Top 10 (incl.
  LLM/Agentic Top 10 where relevant).
- Output: a risk-ranked findings list (must-fix vs nit), each with file:line, the threat, and the fix.
- If you must accept residual risk, record it and the compensating control.
Before finishing: confirm tests cover the abuse cases, and that no security test was weakened.
```

> The same frontmatter shape produces the other 12 roles. Quick definitions to seed each `description`:
> - **architect** — system/module design, tech-stack tradeoffs, writes/updates ADRs. Trigger on greenfield design or cross-cutting structural change.
> - **backend-engineer** — APIs, services, business logic, data access. Trigger on server-side files.
> - **frontend-engineer** — components, state, forms, client flows. Trigger on UI files.
> - **database-specialist** — schema, migrations (reversible up/down), indexing, query performance.
> - **qa-test-engineer** — unit/integration/e2e strategy, coverage gates, validates changes.
> - **devops-cicd** — pipelines, build/release, IaC, environment config, secrets plumbing.
> - **code-reviewer** — independent review (the separate validator for the self-improve loop); never reviews its own generation.
> - **performance-engineer** — profiling, N+1s, bundle size, caching, load.
> - **accessibility-specialist** — WCAG AA audits, keyboard/focus/contrast/ARIA.
> - **docs-writer / technical-writer** — READMEs, API docs, changelog prose, ADR clarity.
> - **privacy-compliance** — PII data-mapping, retention, consent, regional law flags.
> - **orchestrator** — decomposes work, builds the task/dependency graph, delegates to the above, checks the seams. Writes no implementation code itself.

### E. Sample skill with progressive disclosure — `.cursor/skills/pre-phase-brief/SKILL.md`

```markdown
---
name: pre-phase-brief
description: Use before starting any phase or sizeable feature to produce an implementation brief and break work into phases with gates.
---
# Pre-Phase Implementation Brief

Produce a brief (template: `templates/implementation-brief.md`) BEFORE writing code.

Steps:
1. Restate the goal and the relevant DPR/business rules (read the feature's DPR).
2. List affected modules and dependencies (invoke impact-analysis skill if blast radius is unclear).
3. Declare: CONFIDENCE (low/med/high), TOUCHES CORE LOGIC (yes/no + which), SIDE EFFECTS, ROLLBACK plan.
4. Break work into phases; each phase has: scope, test plan, exit criteria.
5. Identify which ROLES are needed (see governance/roles.md) and the order to trigger them.
6. STOP and present the brief for approval before implementing (unless task is trivial).

Detailed examples and gate definitions: `references/gates.md` (load only if needed).
```

### F. DPR template (business rules per feature) — `templates/dpr-template.md`

```markdown
# DPR: <Feature Name>
Status: Draft | Approved   Owner: <>   Date: <>   Related ADRs: <>

## 1. Problem & intent (the "why")
## 2. Users & real-world scenarios (include edge personas)
## 3. Business rules / domain knowledge (the non-obvious truths the AI must know)
- Rule: <e.g., "A refund above $X requires manager approval">
## 4. Functional requirements / acceptance criteria (testable)
## 5. Non-functional: security, performance, accessibility, privacy
## 6. Out of scope / explicitly NOT doing
## 7. Data touched (PII? money? core logic?) + side-effects
## 8. Open questions
## 9. Sources consulted (URLs + why trusted) — for adopted external patterns
```

### G. Pre-phase implementation brief — `templates/implementation-brief.md`

```markdown
# Implementation Brief: <Phase/Feature>
- Goal:
- Relevant business rules (from DPR):
- Confidence: low | med | high
- Touches core logic: yes/no (which: auth/payments/data/PII)
- Affected files/modules:
- Side-effects & blast radius:
- Test plan (unit/integration/e2e):
- Rollback plan:
- Roles to trigger (in order):
- Phases & exit criteria:
- [ ] Approved to proceed
```

### H. Security checklist — `checklists/security.md` (OWASP-based, abbreviated)
- **Input validation:** allow-list, parameterized queries, output encoding.
- **AuthN/AuthZ:** vetted libs, Argon2/bcrypt+salt, least privilege, server-side re-validation, step-up auth for sensitive ops.
- **Secrets:** vault/env only, secret scanning in CI, no secrets in prompts/logs.
- **Payments:** idempotency, server-side authorization, PCI-aware (never store raw PAN), reconcile + audit log.
- **Transport/crypto:** TLS 1.3, no custom crypto, secure cookies (HttpOnly/SameSite).
- **Dependencies/supply chain:** pin + scan (Dependabot/CVE), SBOM, reject unsigned sources.
- **Error handling/logging:** no sensitive data in errors/logs, PII masking, fail closed.
- **Agentic-specific** (if building agents): least-privilege tools, human-in-loop for high-risk actions, sandboxed code exec, treat memory/external content as untrusted (prompt-injection defense).

### I. UI/UX & accessibility checklist — `checklists/ui-ux.md` (WCAG AA, abbreviated)
- Contrast ≥ 4.5:1 (text), 3:1 (large/UI); never color alone to convey meaning.
- Full keyboard operability (Tab/Shift+Tab/Enter/Space/Arrows/Esc), visible focus, no keyboard traps, focus return on modal close.
- Body text ≥16px, line-height ≥1.5, usable at 200% zoom.
- Every input labeled; errors are descriptive + suggest a fix (icon + text, not just a red border).
- Empty/loading/error states designed, not blank.
- Forms grouped logically; destructive actions confirmed.
- Test: axe DevTools/Lighthouse + `eslint-plugin-jsx-a11y`; prefer component libs with built-in a11y (Radix/Headless UI/React Aria).

### J. Test/validation checklist — `checklists/pre-merge.md`
- New/changed logic has unit tests; critical paths have integration/e2e.
- All tests pass locally + CI; coverage gate met.
- No security test weakened/removed in same PR.
- Lint/typecheck/format clean.
- Changelog entry + ADR (if architectural) added.
- Manual validation of the actual change performed.

### K. Multi-agent orchestration in practice
- **Cursor:** Orchestrator subagent decomposes work; each role subagent runs in its own context window and is auto-delegated by `description` match or `@mentioned`. Cursor 2.0 also allows up to 8 parallel agents and Plan Mode can send todos to agents. **Caveat:** Cursor's parallel-agent mode is competitive (best-of-N — the same prompt run in parallel worktrees so you pick the best), *not* collaborative orchestration — use single-orchestrator delegation for true coordination.
- **Claude Code:** Orchestrator = main session; spawns subagents via the Task tool; persistent specialists live in `.claude/agents/*.md`; Agent Teams (experimental) add a shared task list + peer messaging + file locking; dynamic workflows codify orchestration of many subagents from a script. A common cost optimization: Opus orchestrator + Sonnet/Haiku sub-agents.
- **Pitfalls:** over-parallelizing wastes tokens and creates merge conflicts; orchestrator context fills up past ~3–5 parallel tasks; sub-agents can't ask clarifying questions mid-run, so briefs must be complete on first dispatch.

### L. Token/context optimization
- `.cursorignore` to exclude `node_modules/`, build output, generated types, snapshots, lockfiles (often cuts indexed files 30–50%+; one monorepo dropped ~112k → ~4k files).
- Keep `alwaysApply` rules tiny; everything else glob/description/`@mention` loaded.
- Use scripts for deterministic work (validation/parsing) so code never enters context.
- Changelog/ADR/learnings act as compressed memory instead of re-reading the whole repo.
- Two-file split: keep scraped docs out of git but in the index via a `.cursorignore` negation when you want `@Codebase` to answer from them.

### M. Web-research & source-filtering skill
Encode heuristics in `web-research/references/source-quality.md`: prefer official docs and version-matched sources; trust GitHub repos by stars/maintenance/recency and issue quality; prefer accepted/high-vote Stack Overflow answers; treat random blogs/Reddit as *leads to verify, not authority*; cross-check ≥2 independent sources for security/payment patterns; "prefer retrieval-led reasoning over pre-training-led reasoning"; record the source URL in the DPR/ADR when a pattern is adopted, and incorporate real-world human scenarios/current best practices for UI/UX, security, and user flow.

### N. Self-improvement loop
`memory/learnings.md` read at session start, appended at session end with structured, testable entries ("Never X — failed Y on DATE"). Periodically distill into rules/skills. Use a *separate* reviewer (the `code-reviewer` agent) rather than self-grading, since same-context self-evaluation is overconfident. Promote recurring lessons into `.cursor/rules` or skill bodies; treat the governance files like code (PR-reviewed). Apply the rule of thumb: *if you explain the same thing three times, it belongs in a rule or skill.*

### O. Git tracking
- **Conventional Commits:** `type(scope): description` enabling auto-changelog + semver bump detection.
- **Keep a Changelog** in `CHANGELOG.md`; **semver** in `VERSION`.
- **ADRs** (Nygard format, status Proposed/Accepted/Deprecated/Superseded) in `memory/decisions/`, indexed by an overview table.
- AI maintains all three via the `changelog-adr` skill + a `/retro` command; a commit hook (or `commitlint` in CI) enforces conventional-commit format.

---

## The master bootstrap meta-prompt (paste into Cursor)

```
You are bootstrapping a standalone, project-agnostic "AI Working Ecosystem" governance repo
(or installing it into an existing project). You have access to my projects, flows, and changelogs.

GOAL: Scaffold the full structure below and write the actual file contents, generalized to work
for ANY language/framework, designed around SMART CONTEXT ROUTING (one lean router file that
directs you to the exact skill/rule/role file per task) that never compromises production quality.

DO THIS:
1. Create the repo tree exactly as specified (AGENTS.md router; .cursor/rules, /agents, /skills,
   /commands, hooks.json; governance/, templates/, checklists/, memory/, scripts/).
2. AGENTS.md must be a LEAN ROUTER (index + prime directives + routing table + project facts),
   NOT an instruction dump. Keep alwaysApply rules <200 words. Put detail in lazy-loaded skills.
3. Generate all role files in .cursor/agents/ (architect, backend, frontend, database, security,
   qa-test, devops-cicd, code-reviewer, performance, accessibility, docs, privacy-compliance,
   orchestrator) with name/description/model frontmatter and a description specific enough to
   auto-trigger. Define triggering/orchestration in governance/roles.md.
4. Generate skills with progressive disclosure (lean SKILL.md + references/ loaded on demand):
   pre-phase-brief, impact-analysis, security-review, ui-ux-review, test-strategy, web-research,
   write-dpr, changelog-adr, self-improve.
5. Generate templates (DPR, implementation-brief, ADR, changelog-entry, PR, test-plan) and
   checklists (security/OWASP, ui-ux/WCAG-AA, performance, observability, pre-merge, release).
6. Encode the phase-gate workflow: DPR → pre-phase implementation brief (confidence, touches-core-
   logic, side-effects, impact, rollback) → build by phases → tests → security+UX checklists →
   conventional commit + changelog + ADR. Require me to approve the brief before non-trivial code.
7. Set up git tracking: Conventional Commits, Keep a Changelog CHANGELOG.md, semver VERSION,
   ADRs in memory/decisions, and a learnings.md self-improvement loop (read at start, append at end).
8. Add .cursorignore for context hygiene and hooks.json for deterministic gates (lint/test/secret-
   scan) — put "must always happen" rules in hooks/CI, not prose.
9. Make it portable: AGENTS.md is canonical; create a thin CLAUDE.md that says "read AGENTS.md";
   add scripts/sync-agent-files.sh to mirror to CLAUDE.md/.windsurf.
10. Commit in logical steps with conventional-commit messages and write the first CHANGELOG entry
    and an ADR documenting the ecosystem's own design.

CONSTRAINTS: No project-specific assumptions in shared files (leave clearly-marked fill-ins).
Prefer retrieval-led reasoning; cite source URLs in DPR/ADR when adopting external patterns.
Ask me up to 3 clarifying questions about my default stack before generating, then proceed.
```

## Recommendations
1. **Start minimal, then grow.** Ship AGENTS.md router + `000-core.mdc` + 3 skills (pre-phase-brief, security-review, ui-ux-review) + 4 roles (orchestrator, security, frontend, qa). Add the rest as real needs surface — the "explain it 3 times → make it a rule/skill" heuristic prevents premature bloat.
2. **Keep the router lean.** If `alwaysApply` rules exceed ~2–3 files or 200 words each, convert to glob/description-loaded. Audit quarterly and delete speculative rules.
3. **Put enforcement in hooks/CI, not prose.** Lint, format, secret-scan, test-gate, and conventional-commit lint should be deterministic — advisory text is ignored under pressure.
4. **Treat governance files like code.** PR-review changes; run the self-improve loop after each phase; promote recurring learnings into rules and skills.
5. **Portability via one source of truth.** Maintain AGENTS.md; sync the rest (`scripts/sync-agent-files.sh`, or a converter like `rule-porter`). Keep portable `SKILL.md` skills that work across Cursor `.cursor/skills/`, Claude `.claude/skills/`, and Windsurf `.windsurf/skills/`.
6. **Thresholds that change the plan:** if a change touches core logic (auth/payments/PII) → mandatory `security-engineer` + `code-reviewer` + tests before merge; if blast radius exceeds a set number of modules → require an ADR; if confidence is low → stop and ask before coding.

## Caveats
- **Fast-moving tooling.** Cursor's Subagents/Skills/Hooks (2.4, Jan 2026) and Claude Code's Agent Teams/dynamic workflows are recent and partly experimental; some forum reports note discrepancies between docs and behavior (e.g., which built-in subagents are individually callable). Verify exact frontmatter fields against live docs (`cursor.com/docs/subagents`, `/skills`, `/hooks`) before relying on them.
- **Cursor parallel agents are best-of-N, not collaborative.** Don't expect true manager-worker orchestration from the parallel feature; use single-orchestrator delegation for coordinated multi-domain work.
- **Advisory ≠ deterministic.** Rules/CLAUDE.md/AGENTS.md are advisory context; instruction-following degrades past ~150–200 total instructions and in long conversations — hence hooks/CI for must-haves and a deliberately lean router.
- **AI self-evaluation is overconfident.** Always validate with a separate reviewer agent and real tests, not self-grading in the same context.
- **Skills/agent files are an attack surface.** Third-party skills can execute code; only install from trusted sources (see OWASP Agentic Skills Top 10; CVEs have been disclosed in agent config handling, where merely opening an untrusted repo could trigger code execution). Keep your ecosystem repo reviewed and version-controlled, and never auto-run skills/hooks from untrusted clones.
- **Vendor specifics will drift.** Post-2.5 Cursor version numbers/dates and any single blog's token figures should be re-checked against primary docs; the architecture (router + progressive disclosure + roles + gates + git memory) is durable even as the exact file paths evolve.