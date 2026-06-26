# **Unified AI Governance and Workspace Standard: A Decoupled, Token-Optimized Multi-Agent Architecture for Cursor AI**

The proliferation of generative artificial intelligence inside integrated development environments (IDEs) has fundamentally altered the economics and mechanics of software construction1. Yet, without formal structural guardrails, developer interaction with large language models (LLMs) frequently degrades into "vibe coding"2—a state characterized by fragmented codebases, accidental architectural drift, and runaway token consumption1. The root of this instability lies in a clear architectural mismatch: LLMs are statistical sequence-prediction engines, not deterministic policy enforcers6. Consequently, they prioritize continuity and compliance with immediate prompt context over static repository guidelines6.  
To bridge this operational gap, this report presents a comprehensive framework for a decoupled, version-controlled AI governance system designed for Cursor AI and extensible to other modern agentic environments7. This workspace standard shifts the AI from a conversational autocomplete tool to a highly disciplined, context-aware co-pilot9. By implementing structured, path-scoped rules and formal validation gates, organizations can enforce architectural integrity, control financial overhead, and prevent the creep of AI code slop5.

## **The AI Governance Maturity Framework**

Repository-level governance exists on a spectrum of control, complexity, and resource efficiency4. The structural transition from unmanaged prompting to automated, multi-agent pipelines is codified below:

| Maturity Level | Governance Approach | Context Mechanism | Token Overhead Profile | Typical Accept Rate | Security & Defect Risk |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Level 1: Conversational** \[cite: 4\] | Unstructured, manual prompting4. | Zero persistent context; instructions are re-typed per session4. | Low per-turn, but high cumulative waste due to frequent, repetitive rewrites1. | 15% – 30% | Extreme; prone to credential leaks, visual regressions, and logic errors2. |
| **Level 2: Documented** \[cite: 4\] | Architecture docs provided as loose files4. | Manual @-file referencing of human-readable specifications4. | High; forces the model to digest long prose containing irrelevant details1. | 30% – 50% | High; rules are treated as advisory text and frequently ignored6. |
| **Level 3: Operational** \[cite: 4\] | Root-level instruction files4. | Centralized, always-on documents (.cursorrules or AGENTS.md)7. | Bloated; forces constant loading of full guidelines into every session7. | 50% – 75%19 | Moderate; basic conventions are met, but edge cases bypass boundaries6. |
| **Level 4: Capability-Scoped** \[cite: 4\] | Decoupled, targeted rule and skill configurations4. | Path-scoped .mdc files combined with automated local verification tools8. | Optimized; loads rules dynamically based on active directory contexts7. | 85% – 95%+19 | Minimal; validated by strict TDD gates, linters, and security scanners20. |

The systematic advancement to Level 4 capability-scoped governance requires decoupling behavioral parameters (how the AI thinks) from domain knowledge (how the project is constructed)23. This division of responsibility ensures that the model is only exposed to instructions relevant to its active workspace directory, conserving the context window and keeping the model's focus sharp7.

## **Unified Decoupled Architecture and Instruction Integration**

A resilient AI governance workspace must remain compatible across multiple developer tools8. Rather than relying on IDE-specific rules that lock developers into a single platform, this standard enforces a tri-layer file configuration8. This layout maps responsibilities across Cursor-native Markdown Components (.mdc), cross-IDE standard templates (AGENTS.md), and CLI-focused environment guides (CLAUDE.md)8.

project-root/  
├── .cursor/  
│   └── rules/  
│       ├── 000-core-philosophy.mdc   \# Technology stack version-pinning (alwaysApply: true)  
│       ├── 100-api-backend.mdc       \# Backend logic & service layers (glob-scoped)  
│       └── 200-ui-components.mdc     \# Design tokens and interface elements (glob-scoped)  
├── .github/  
│   └── copilot-instructions.md       \# Mirror mappings for GitHub Copilot environments  
├── skills/  
│   ├── auth-verification.sh          \# Reusable shell skill executing authorization checks  
│   └── db-integrity-audit.js         \# JavaScript compiler checking schemas for N+1 loops  
├── AGENTS.md                         \# Bounded context delegations for autonomous agents  
└── CLAUDE.md                         \# Command mappings and terminal shortcuts for CLI sessions

To prevent competing instructions from causing AI behavior loops, the workspace resolves precedence through a predictable hierarchy7:

| Config Layer | Standard Path | Activation Trigger | Core Governance Domain | Overriding Power |
| :---- | :---- | :---- | :---- | :---- |
| **Global User Settings** \[cite: 13, 18\] | \~/.cursor/rules-library \[cite: 24\] | Universal across all open workspace instances13. | Cognitive profile, response language, and formatting preferences18. | Lowest priority; overridden by any project-level configurations18. |
| **Project-Wide Core** \[cite: 7, 13\] | .cursor/rules/000-core.mdc \[cite: 23\] | Set to alwaysApply: true inside the frontmatter block7. | System architecture layout, version numbers, and global security boundaries7. | Overrides user settings; applies universally within the repository18. |
| **Auto-Attached Scopes** \[cite: 7, 18\] | .cursor/rules/\*-auto.mdc \[cite: 27\] | Dynamic glob pattern matches on the active file7. | Specific folder conventions, design patterns, and testing frameworks7. | Overrides project core guidelines for files within the matched glob18. |
| **Manual / Agent-Requested** \[cite: 7, 18\] | .cursor/rules/\*-agent.mdc | Semantic search matching or manual developer @ invocation7. | Specialized checklists, release runs, and third-party integrations7. | Highest localized priority; targeted directly at the immediate task18. |

### **Integrating Personalized Instructions and Dynamic Skills**

Operational gaps often occur when static rules fail to account for dynamic project state or local machine configurations6. This system bridges that gap by separating **Instructions** (which define structural rules) from **Skills** (which provide execution tools)20.

1. **Instruction Codification:** Static, long-term rules are saved in the .cursor/rules/ directory7. Instead of writing long essays, instructions reference external template files or schemas using @path annotations9. This keeps rule files compact, highly cacheable, and easy to maintain12.  
2. **Dynamic Skill Attachment:** Skills represent executable shell scripts, automated test run configurations, or custom MCP adapters stored in the /skills subdirectory4. For instance, a database validation skill can be triggered via terminal hooks32.  
3. **Cross-Tool Porting:** Because the core rules are written in standard Markdown within the .mdc containers, they can be ported to other environments (such as Claude Code or GitHub Copilot) by symlinking or copying the contents directly to .github/copilot-instructions.md or CLAUDE.md8. This ensures consistent AI behavior across the entire team, regardless of their chosen IDE19.

## **Token-Optimized Routing and Cache Management Engine**

Every interaction with an AI agent in Composer or Chat mode triggers context assembly, where the IDE gathers system prompts, active workspace files, tool definitions, and chat history1. In unmanaged sessions, this context payload can quickly balloon to 15,000–50,000 tokens per request1. This bloat degrades model reasoning, increases latency, and leads to costly overages1.  
To optimize token usage, this standard enforces strict context budgeting30. Let the token cost of a single developer-model interaction turn ![][image1] be defined as:  
![][image2]  
where ![][image3] represents input tokens, ![][image4] represents output tokens, and ![][image5] are the financial multipliers associated with the active model31. Input tokens are further optimized by the provider's prompt caching mechanics30:  
![][image6]  
where ![][image7] represents the reduced cost of reading from cache (typically 10% to 25% of the base input rate)30. To maximize this discount, the workspace standard forces a strict, cache-friendly prompt ordering30.

┌────────────────────────────────────────────────────────┐  
│ 1\. Core IDE System Prompt (Static)                      │  
├────────────────────────────────────────────────────────┤  
│ 2\. Tool & MCP JSON Schemas (Static)                    │  
├────────────────────────────────────────────────────────┤  
│ 3\. Core Workspace Rules (alwaysApply: true) (Static)   │  
├────────────────────────────────────────────────────────┤  
│ 4\. Auto-Attached Path Rules (Scoped Static)            │  
├────────────────────────────────────────────────────────┤  
│ 5\. Active Target Files & Code Diffs (Dynamic)          │  
├────────────────────────────────────────────────────────┤  
│ 6\. Conversation Context & Developer Message (Dynamic)  │  
└────────────────────────────────────────────────────────┘

By pushing dynamic elements (like active file diffs and user chat history) to the bottom of the prompt sequence, the static prefix remains intact30. This allows the model to read the system instructions, schemas, and workspace rules from cache on subsequent turns, avoiding full-price reprocessing fees30.  
The distribution of the context budget across a typical 30,000-token turn is balanced as follows:

| Context Component | Targeted Token Share | Core Optimization Lever | Token Savings Realized |
| :---- | :---- | :---- | :---- |
| **System & IDE Prompts** | 5% – 10%30 | Hardcoded by the editor platform31; cannot be directly modified31. | Baseline constant; no direct optimization31. |
| **Tool & MCP Schemas** \[cite: 30\] | 10% – 15%30 | Disable idle MCP adapters30. Rely on local CLI utilities instead of full tool schemas35. | **80% reduction** in constant tool overhead35. |
| **Workspace Rules** \[cite: 7\] | 5% – 10%30 | Split rules into focused .mdc files, limiting global rules to \< 30 lines7. | Saves up to **15,000 tokens** on unrelated tasks7. |
| **Target Files** \[cite: 30\] | 40% – 60%30 | Enforce single-responsibility modules kept under 150 lines1. | Reduces file context reading costs by **70%**1. |
| **History & Messages** \[cite: 30\] | 15% – 20%30 | Auto-compact and restart chat sessions at natural checkpoints11. | Prevents infinite linear growth of session history30. |

To maintain this balance automatically, the system runs an automated pre-commit hook that measures the line count of the .cursor/rules directory. If any single rule file exceeds 150 lines, the pre-commit script aborts the commit, keeping rules dense and preventing context bloat30.

## **Deterministic Multi-Agent DevSecOps Pipeline**

When multiple autonomous agents operate in parallel on a single repository, they can easily duplicate work, overwrite files, or introduce merge conflicts37. This system organizes development tasks into a multi-agent assembly pipeline37. Each agent operates within a bounded context, and tasks transition through deterministic states verified by automated quality gates20:

  \[Architect\] ──( plan.md )──\> \[Supervisor\] ──( git worktree )──\> \[Specialists\]  
                                                                        │  
  \[Verifier\] \<──( PR Merge )── \[Security\] \<──( Linter/Tests )─── \[ TDD Loop \]

### **Git Worktree Isolation Topology**

To prevent agents from stepping on each other's files, the orchestrator segregates parallel agent executions into physical Git worktrees on the filesystem37:

Bash  
\# Add an isolated worktree for a specific task  
git worktree add ../isolated-workspaces/dev-TASK-0102-auth dev-TASK-0102-auth

\# Change directory into the isolated environment  
cd ../isolated-workspaces/dev-TASK-0102-auth

This ensures that each agent has a dedicated physical directory, separating local lockfiles, environment variables, and build artifacts37. If multiple agents run local test servers simultaneously, the supervisor assigns a unique loopback IP address (e.g., binding to 127.0.0.2, 127.0.0.3) to each worktree instance, preventing port collisions and network interference37.  
The lifecycle of each agent execution in this system is driven by a deterministic state transition machine:

| Agent Role | Execution Context Boundary | Upstream Lifecycle Triggers | Isolated Directory Target | Verification Gate |
| :---- | :---- | :---- | :---- | :---- |
| **Architect** | Global System Specifications | Initialization command from user37. | Root Directory Only (/) | Generates a declarative, reviewable plan.md30. |
| **Supervisor** | State Management, Task Allocations37. | Approval of plan.md file37. | Workspace Root (/) | Matches completed code changes with criteria defined in plan.md37. |
| **Frontend** | React, Tailwind UI7. | Supervisor task scheduling token37. | /src/frontend/\*\*/\* \[cite: 10\] | Running lints and unit-testing React component structures8. |
| **Backend** | API Routing, Services, Logic22. | Supervisor task scheduling token37. | /src/backend/\*\*/\* \[cite: 10\] | Enforcing API contract compliance and handling error exceptions22. |
| **Database** | Migration Plans, Indices, SQL22. | Schema mutation trigger in plan37. | /db/migrations/\*\*/\* | Executing migration up and down dry-runs25. |
| **Security** | Secrets scanning, code auditing43. | Branch merge requests43. | Comprehensive codebase scan | Running Static Application Security Testing (SAST) engines43. |
| **Verifier** | System Integration Testing39. | Post-implementation status code39. | Isolated Test Directory | Automated integration and regression test completion20. |

### **Test-Driven Development (TDD) Gate Protocol**

To ensure code correctness, the supervisor enforces a strict TDD loop within each active worktree20:

1. **Test Spec Generation:** The specialist agent generates targeted integration and unit tests (e.g., using Vitest or Pytest) derived from the requirements in plan.md20. No application code may be written during this step20.  
2. **Verify Failure:** The agent runs the test suite and programmatically reports the failing test assertions back to its execution stream20.  
3. **Source Implementation:** The agent writes the minimum necessary application code to satisfy the failing assertions20.  
4. **Verify Success:** The test suite is re-run20. The test files themselves remain read-only during this phase to prevent the agent from bypassing failing tests20.  
5. **Linter and Type Validation:** Once the tests are green, the agent runs static analysis tools (e.g., ESLint, TypeScript compiler)20. The code cannot be merged until all checks pass with zero warnings20.

## **Production-Grade Domain Constraints**

AI-generated code often introduces subtle security flaws, incorrect database patterns, and inconsistent styling because it lacks deep domain context5. To prevent these errors, the workspace standard enforces strict, automated rules across critical production domains22.

| Engineering Domain | Architectural Standard | Critical Failure Mode | Enforcement & Verification Mechanism |
| :---- | :---- | :---- | :---- |
| **Authentication & RBAC** \[cite: 41, 45\] | Token-based sessions with middleware checks45. | Hardcoded placeholders15, raw JWT secrets45, and missing permission validations46. | AST scanner verifies that all files matching src/api/\*\*/\*.ts run authorization middleware before querying database layers22. |
| **Payments Integration** \[cite: 41\] | Atomic, transactionally-guarded steps41. | Partial state transitions41, double-billing, and missing feature flags32. | Pre-commit compiler checks that payment modules are wrapped in feature flags32 and database write blocks are wrapped in ACID-compliant transactions22. |
| **Database Migrations** \[cite: 18, 42\] | Declarative, version-controlled migrations28. | Unchecked schema updates, raw SQL injections42, and N+1 query loops22. | CI pipeline runs migration dry-runs (testing both up and down paths)25 and scans queries for performance regressions22. |
| **System Telemetry** \[cite: 41\] | Structured JSON logging with tracing headers17. | Raw string console logs47 and uncaught exceptions that leak internal traces22. | Linter fails the build if console.log is used47, enforcing structured JSON loggers like Pino or slog17. |
| **State Sync & Boundaries** \[cite: 22, 27\] | Explicit error boundaries with isolated fallback UI22. | Silent try-catch blocks that absorb system crashes5 and cascade failures22. | Compiler checks that async endpoints are wrapped in error boundaries27 and system errors are sent to Sentry22. |
| **UI/UX Design Tokens** \[cite: 49\] | Utility classes limited to CSS design token mappings49. | Off-palette hex values49, custom styling rules7, and broken spacing units. | Tailwind-lint blocks inline CSS properties7 and verifies that padding/margin classes map to the 4px base spacing scale49. |

## **Anti-Slop Heuristics and Documentation Search Protocols**

The rapid generation of code by modern LLMs often leads to "AI code slop"5: the accumulation of bloated abstractions5, silent try-catch blocks that absorb system errors5, duplicate helper functions46, and placeholder comments (e.g., // TODO: rest of implementation...)11. This workspace standard establishes programmatic heuristics and search boundaries to keep the developer in control11.

### **Anti-Slop Code Generation Directives**

To keep AI-generated code clean, predictable, and aligned with your project conventions, the system enforces strict writing heuristics5:

* **No Placeholders:** The model must output complete, ready-to-run code files11. Writing placeholder comments (e.g., // rest of logic here...) is strictly prohibited and treated as an execution failure11.  
* **The Single-File Change Policy:** The AI should only edit files that are directly related to the active task11. It must not make speculative refactors or cleanups in unrelated files11.  
* **Be Assertive, Not Suggestive:** System prompts must use direct, imperative language (e.g., "Use early returns for error validation," "Never use the any keyword")19.  
* **Unified Diffs Only:** The model must output code changes as clean unified diffs rather than re-writing entire files30. This minimizes network latency, improves review speed, and conserves context space30.

### **Authoritative Documentation Search Boundaries**

To prevent the model from relying on outdated training data or hallucinating API implementations, the workspace standard enforces strict search boundaries15:

* **Domain-Restricted Queries:** External web searches (e.g., via Brave Search or Perplexity) must be appended with domain constraints to filter out low-quality AI-generated blog posts53: site:github.com/releases OR site:docs.unleash.io OR site:npmjs.com/package  
* **Local Documentation Mapping:** Third-party integrations (such as Stripe or Supabase) must have their official docs registered directly under Cursor Settings \-\> Indexing33. The agent is instructed to query these indexed resources locally using the @Docs reference rather than initiating external web searches33.  
* **CLI-First Strategy:** The agent is instructed to use the local GitHub CLI (gh) for remote repository interactions35. This avoids loading heavy, unmanaged GitHub MCP servers that pollute the context window with redundant schemas35.

## **Complete Workspace Bootstrap Prompt and Blueprint**

This complete workspace bootstrapper is designed to set up a clean, version-controlled project environment with all the rules, configurations, and governance scripts defined in this report7.

### **Decoupled AI Governance System Bootstrap Prompt**

To generate this entire system, copy the markdown block below and paste it directly into a clean Cursor Composer session or a terminal-bound agent tool7.

# **Decoupled AI Governance System Bootstrapper**

# **Target Environment: Cursor AI, Claude Code, Cline, and Roo Workspaces**

Execute the sequential steps below to generate the version-controlled governance standard:

## **Step 1: Create the directory hierarchy**

Run the shell commands below to create the necessary workspace structures:bash  
mkdir \-p .cursor/rules .github scripts src/auth db/migrations skills

\#\# Step 2: Write rule configurations and scripts  
Generate the workspace files with the exact parameters and content below:

\#\#\# \[1/8\] File: .cursor/rules/000-core-philosophy.mdc  
\`\`\`yaml  
\---  
description: "Core Project Philosophy: Technical Stack, Global Code Boundaries, and Prompt Caching Optimization Strategy."  
globs: \["\*\*/\*"\]  
alwaysApply: true  
\---  
\# Core Project Specification & Philosophy

\#\# Core Stack Specifications  
\- Frontend Framework: React 19 (Server Components default, "use client" only for dynamic interactions)  
\- Styles Engine: Tailwind CSS v4 (No custom CSS classes, strictly use class names mapping to CSS design variables)  
\- Language Standard: TypeScript Strict Mode (NullChecks: true, UnusedLocals: true, No Implicit Any)  
\- DB Schema Engine: PostgreSQL managed via Drizzle ORM (declarative version-controlled files, no direct SQL CLI mutations)  
\- Core Runtime Environment: Node.js v22 (LTS) with package management driven by pnpm

\#\# Cognitive Rules for the Code Generator  
\- Start with a Plan: Always construct a mental proposal (plan.md) and wait for verification before touching code files.  
\- Complete Implementations: No placeholder comments (e.g., '// TODO: implement later', '// ...'). Output complete, ready-to-run blocks.  
\- Modular Layouts: Keep codebase files under 150 lines. Split logic into small, testable single-responsibility helper modules.  
\- Strict Anti-Patterns: No default exports (except pages/layouts). No class structures (prefer functional programming).

\#\# Prompt Caching Sequence Guide  
\- Place static references and system context at the top of your prompt sequence to maintain maximum cache reuse.  
\- Keep dynamic contexts (e.g., active task edits, active dialogue history) at the end of the query payload.

### **\[2/8\] File: .cursor/rules/100-security-rbac.mdc**

YAML  
\---  
description: "Zero Trust Security Blueprint: Rule execution boundary for authentication, secret quarantine, cryptography, and RBAC."  
globs: \["\*\*/src/auth/\*\*/\*", "\*\*/routes/\*\*/\*"\]  
alwaysApply: false  
\---  
\# Security Domain Regulations

\#\# RBAC Verification Patterns  
\- Explicit Verification: Every endpoint must validate user identities and permissions at the service layer prior to database querying.  
\- Least Privilege: Database access must be isolated using query-scoping parameters targeting the caller's specific client or workspace tenant.

\#\# Cryptography and Storage Standards  
\- Hash Passwords using Argon2id with unique, salt variables. MD5 and legacy SHA algorithms are banned.  
\- Use short-lived, encrypted session cookies with HttpOnly, Secure, SameSite=Strict settings.

\#\# Secrets and Key Quarantine  
\- Never generate hardcoded keys, passwords, or configuration variables inside source modules.  
\- Pull configuration values exclusively from validated environmental variable schemas (Zod/Pydantic configurations).  
\- Prevent Logging Leakage: Filter out security tokens, credit card structures, passwords, and PII from log objects.

### **\[3/8\] File: .cursor/rules/200-db-evolution.mdc**

YAML  
\---  
description: "Schema Evolutionary Control: Rules governing database transactional operations, N+1 query prevention, and migration paths."  
globs: \["\*\*/db/migrations/\*\*/\*", "\*\*/src/backend/repositories/\*\*/\*"\]  
alwaysApply: false  
\---  
\# Database Schema & Query Regulations

\#\# Architectural Isolation  
\- Access to databases must route through repository files. Do not query database targets directly inside routers or controllers.  
\- Schema changes must be written inside version-controlled, timestamped migration documents. No raw CLI SQL executions are allowed.  
\- All migrations must include both an automated 'up' sequence and a verified reversible 'down' sequence.

\#\# Performance Constraints  
\- Query Execution Limits: All relational fetches must resolve using explicit, eagerly loaded SQL joins (JOIN FETCH) to maintain O(1) calls.  
\- Programmatically block loops that make separate queries inside iterator functions (N+1 anti-pattern).  
\- Construct database indexes on primary foreign key columns, WHERE search variables, and ORDER arrays.

### **\[4/8\] File: .cursor/rules/300-state-telemetry.mdc**

YAML  
\---  
description: "State Synchronization, Observability, and Telemetry: Structured logging, health check hooks, and exception boundaries."  
globs: \["\*\*/src/\*\*/\*"\]  
alwaysApply: false  
\---  
\# Telemetry, Synchronization, & Boundary Constraints

\#\# Logging Controls  
\- Block standard output methods (e.g., 'console.log', 'print()').  
\- Format all statements as structured, serialized JSON strings using Pino or Winston logging utilities.

\#\# Observability Checklist  
\- Standard Endpoint: Every decoupled service must export a standardized, unauthenticated '/health' endpoint.  
\- Health Check Criteria: Return HTTP status code 200 ONLY if physical connections to database resources and Redis blocks are active.  
\- Sentry and Boundary Systems: Wrap React routes in global ErrorBoundary systems. Log stack traces to Sentry and return an obscure trace token to the UI.

### **\[5/8\] File: .cursor/rules/400-ui-design-tokens.mdc**

YAML  
\---  
description: "UI/UX Layout Constraints: Typography rules, color palettes, spacing systems, and design tokens."  
globs: \["\*\*/\*.tsx", "\*\*/\*.css", "\*\*/components/\*\*/\*"\]  
alwaysApply: false  
\---  
\# Visual Design System Regulations

\#\# Style & Component Guidelines  
\- The design system relies on a warm, professional warm-neutral editorial identity. Do not introduce unauthorized palettes.  
\- Typography Scales: Primary Body is 'DM Sans' (16px, line-height 1.6). Monospace code blocks must use 'Fira Code'.  
\- Color Schemes:  
  \- Canvas Background: \#F5F0E8  
  \- Card/Surface Panels: \#FFFDF8  
  \- Contrast Core Text: \#1A1714  
  \- Primary CTA Color: \#B84A2F  
  \- Border Lines: \#E0D9D0  
\- Spacing Rules: Strictly use spacing classes matching a 4px base multiplier (4px, 8px, 12px, 16px, 24px, 32px).  
\- Avoid inline styles. Prefer utilizing pre-configured utility patterns (Tailwind) matching the layout values above.

### **\[6/8\] File: CLAUDE.md**

Markdown  
\# CLAUDE.md \- Unified Workspace Execution Pipeline

\#\# CLI Command Standards  
\- Complete Build: \`pnpm run build\`  
\- Format Verification: \`pnpm run lint\`  
\- Test Spec Executions: \`pnpm run test\`  
\- Database Migrations: \`pnpm run db:migrate\`

\#\# Behavior Pipeline for the CLI  
1\. Always analyze plan.md and run local tests prior to executing code modifications.  
2\. If tests fail, iterate on source code changes inside targeted directories without editing test specs.  
3\. Keep the runtime clean: verify that every execution leaves lockfiles and environments in a healthy state.

### **\[7/8\] File: AGENTS.md**

Markdown  
\# AGENTS.md \- Multi-Agent Operational Matrix

\#\# Agent Directory Assignments & Boundaries  
\- Architect (Planner): Boundary Target \`/\` \-\> Generates plan.md specifications.  
\- Supervisor (DevOps Orchestrator): Boundary Target \`/\` \-\> Validates Git worktree merges and tracks tasks.  
\- Frontend Designer: Boundary Target \`/src/frontend/\` \-\> Enforces design system tokens and component rules.  
\- Backend Developer: Boundary Target \`/src/backend/\` \-\> Handles APIs, transactions, and functional code structures.  
\- Database Specialist: Boundary Target \`/db/migrations/\` \-\> Handles SQL, migrations, and join operations.  
\- Security Auditor: Boundary Target \`ALL\` \-\> Scans for secrets, vulnerabilities, and credential leakage.

\#\# Isolated Worktree Rules  
\- Worktree Branch Naming Schema: \`dev-TASK-{milestone\_id}-{short\_description}\`  
\- Parallel Testing Port Binding Rules:  
  \- Worktree Instance 1 \-\> Port 127.0.0.1:3000  
  \- Worktree Instance 2 \-\> Port 127.0.0.2:3000  
  \- Worktree Instance 3 \-\> Port 127.0.0.3:3000

\#\# Verification Loop Policy  
1\. Before starting a task, the Supervisor must allocate a fresh worktree directory and branch.  
2\. The Frontend, Backend, or DB specialist agent writes the test specs first.  
3\. Run the tests to confirm failure.  
4\. Implement source changes, verify success, run static analysis and linters, then initiate PR review.

### **\[8/8\] File: scripts/lint-context-rules.js**

JavaScript  
const fs \= require('fs');  
const path \= require('path');

const TARGET\_DIR \= path.join(\_\_dirname, '../.cursor/rules');  
const MAX\_LINE\_LIMIT \= 150;

if (\!fs.existsSync(TARGET\_DIR)) {  
  console.log('No rule folder identified. Skipping analysis.');  
  process.exit(0);  
}

const ruleFiles \= fs.readdirSync(TARGET\_DIR).filter(file \=\> file.endsWith('.mdc'));  
let failureCount \= 0;

ruleFiles.forEach(file \=\> {  
  const filepath \= path.join(TARGET\_DIR, file);  
  const fileContent \= fs.readFileSync(filepath, 'utf8');  
  const lineCount \= fileContent.split('\\n').length;

  if (lineCount \> MAX\_LINE\_LIMIT) {  
    console.error(\`Rule Check Failure: File '${file}' has ${lineCount} lines (limit: ${MAX\_LINE\_LIMIT}).\`);  
    failureCount++;  
  }  
});

if (failureCount \> 0) {  
  console.error(\`Governance failure: ${failureCount} rules violated the context limit policy. Shorten code descriptions.\`);  
  process.exit(1);  
} else {  
  console.log('Context rules checks complete. All rules are compact and cache-optimized.');  
  process.exit(0);  
}

Verify the files and let me know when Step 2 is fully compiled and configured in the directory.

#### **Works cited**

1. Cursor Token Costs: Optimize and Save — vexp Blog, [https://vexp.dev/blog/cursor-ai-token-costs-how-to-optimize-context-and-save-money](https://vexp.dev/blog/cursor-ai-token-costs-how-to-optimize-context-and-save-money)  
2. Cursor Security: Risks, Privacy & Best Practices \- Truefoundry, [https://www.truefoundry.com/blog/cursor-security](https://www.truefoundry.com/blog/cursor-security)  
3. Context Engineering Best Practices for AI-Powered Dev Teams (2026) \- Packmind, [https://packmind.com/context-engineering-ai-coding/context-engineering-best-practices/](https://packmind.com/context-engineering-ai-coding/context-engineering-best-practices/)  
4. Invest in Cursor Rules: A Four-Level Maturity Framework \- Guides, [https://forum.cursor.com/t/invest-in-cursor-rules-a-four-level-maturity-framework/148569](https://forum.cursor.com/t/invest-in-cursor-rules-a-four-level-maturity-framework/148569)  
5. How to Avoid AI Code Slop \- Aviator, [https://www.aviator.co/blog/how-to-avoid-ai-code-slop/](https://www.aviator.co/blog/how-to-avoid-ai-code-slop/)  
6. What to Do When Cursor Doesn't Follow the Rules \- Knostic, [https://www.knostic.ai/blog/cursor-does-not-follow-rules](https://www.knostic.ai/blog/cursor-does-not-follow-rules)  
7. Cursor Rules: Complete .mdc Guide & 15 Templates (2026) \- Vibe Coding Academy, [https://www.vibecodingacademy.ai/blog/cursor-rules-complete-guide](https://www.vibecodingacademy.ai/blog/cursor-rules-complete-guide)  
8. Best way to integrate Cursor into an existing VS Code repo with Claude Code \+ Codex-style multi-agent workflow and automation?, [https://forum.cursor.com/t/best-way-to-integrate-cursor-into-an-existing-vs-code-repo-with-claude-code-codex-style-multi-agent-workflow-and-automation/164065](https://forum.cursor.com/t/best-way-to-integrate-cursor-into-an-existing-vs-code-repo-with-claude-code-codex-style-multi-agent-workflow-and-automation/164065)  
9. Mastering Cursor Rules: A Developer's Guide to Smart AI Integration \- DEV Community, [https://dev.to/dpaluy/mastering-cursor-rules-a-developers-guide-to-smart-ai-integration-1k65](https://dev.to/dpaluy/mastering-cursor-rules-a-developers-guide-to-smart-ai-integration-1k65)  
10. Mastering .mdc Files in Cursor: Best Practices | by Venkat \- Medium, [https://medium.com/@ror.venkat/mastering-mdc-files-in-cursor-best-practices-f535e670f651](https://medium.com/@ror.venkat/mastering-mdc-files-in-cursor-best-practices-f535e670f651)  
11. Stop the Slop: An Internal Guide for Devs, [https://stoptheslop.dev/blog/stop-the-slop-an-internal-guide-for-devs](https://stoptheslop.dev/blog/stop-the-slop-an-internal-guide-for-devs)  
12. Cursor Rules: Pay More Upfront, Iterate Less Later \- DEV Community, [https://dev.to/aman\_kumar\_bdd40f1b711c15/cursor-rules-pay-more-upfront-iterate-less-later-od9](https://dev.to/aman_kumar_bdd40f1b711c15/cursor-rules-pay-more-upfront-iterate-less-later-od9)  
13. Cursor Rules: How to Keep AI Aligned With Your Codebase | DataCamp, [https://www.datacamp.com/tutorial/cursor-rules](https://www.datacamp.com/tutorial/cursor-rules)  
14. My Cursor AI Workflow That Actually Works in Production | N's Blog \- Namanyay Goel, [https://nmn.gl/blog/cursor-guide](https://nmn.gl/blog/cursor-guide)  
15. Cursor Security: How to Secure AI-Generated Code in 2026 | Blog | Endor Labs, [https://www.endorlabs.com/learn/cursor-security](https://www.endorlabs.com/learn/cursor-security)  
16. Cursor for Spec-Driven Development: Features & Gaps | Augment Code, [https://www.augmentcode.com/guides/cursor-spec-driven-development](https://www.augmentcode.com/guides/cursor-spec-driven-development)  
17. How to Orchestrate Cursor AI: AGENTS.md, Rules, and Autonomous Agent workflows, [https://medium.com/@gopi30k/how-i-made-cursor-autonomous-agents-md-and-the-art-of-ai-instruction-e8bdd7562442](https://medium.com/@gopi30k/how-i-made-cursor-autonomous-agents-md-and-the-art-of-ai-instruction-e8bdd7562442)  
18. Cursor Rules: Write .cursor/rules That Work (2026) | TECHSY, [https://techsy.io/en/blog/cursor-rules-guide](https://techsy.io/en/blog/cursor-rules-guide)  
19. The Best Cursor Rules for Every Framework in 2026 (With Examples) \- DEV Community, [https://dev.to/deadbyapril/the-best-cursor-rules-for-every-framework-in-2026-20-examples-29ag](https://dev.to/deadbyapril/the-best-cursor-rules-for-every-framework-in-2026-20-examples-29ag)  
20. Best practices for coding with agents \- Cursor, [https://cursor.com/blog/agent-best-practices](https://cursor.com/blog/agent-best-practices)  
21. What are Cursor Rules? \- WorkOS, [https://workos.com/blog/what-are-cursor-rules](https://workos.com/blog/what-are-cursor-rules)  
22. Level Up Your Coding: Essential Cursor AI Rules You Can Use \- DEV Community, [https://dev.to/junaaid96/custom-cursor-rule-438j](https://dev.to/junaaid96/custom-cursor-rule-438j)  
23. ai-efficiency-handbooks/handbook\_1\_ultimate\_cursor\_rules.md at main \- GitHub, [https://github.com/Abhisheksinha1506/ai-efficiency-handbooks/blob/main/handbook\_1\_ultimate\_cursor\_rules.md](https://github.com/Abhisheksinha1506/ai-efficiency-handbooks/blob/main/handbook_1_ultimate_cursor_rules.md)  
24. Global .cursor/rules directory \- Feature Requests \- Cursor \- Community Forum, [https://forum.cursor.com/t/global-cursor-rules-directory/50049](https://forum.cursor.com/t/global-cursor-rules-directory/50049)  
25. Cursor Rules Guide \- AI Configuration \- Design.dev, [https://design.dev/guides/cursor-rules/](https://design.dev/guides/cursor-rules/)  
26. awesome-cursor-rules-mdc/cursor-rules-reference.md at main \- GitHub, [https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/cursor-rules-reference.md](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/cursor-rules-reference.md)  
27. Creating Angular Guardrails: A Guide to Custom Cursor Rules for Better Code, [https://2022.ng-conf.org/creating-angular-guardrails-a-guide-to-custom-cursor-rules-for-better-code/](https://2022.ng-conf.org/creating-angular-guardrails-a-guide-to-custom-cursor-rules-for-better-code/)  
28. Cursor Rules Guide \- John Plummer .com, [https://www.johnplummer.com/blog/Cursor+Rules+Guide](https://www.johnplummer.com/blog/Cursor+Rules+Guide)  
29. Mastering Cursor Rules \- NSTech Learning Path, [https://ai-learningpath.nstech.com.br/pages/cursor/cursor\_custom\_instructions.html](https://ai-learningpath.nstech.com.br/pages/cursor/cursor_custom_instructions.html)  
30. Context Is a Budget — Reducing Token Usage in AI-Assisted Development \- Foojay.io, [https://foojay.io/today/context-is-a-budget-eight-levers-and-three-workflow-patterns/](https://foojay.io/today/context-is-a-budget-eight-levers-and-three-workflow-patterns/)  
31. $580 of Cursor in one month: understanding and controlling your token usage \- data champ, [https://www.datachamp.fr/en/posts/cursor-tokens-audit/](https://www.datachamp.fr/en/posts/cursor-tokens-audit/)  
32. Integrate Unleash with Cursor, [https://docs.getunleash.io/integrate/cursor](https://docs.getunleash.io/integrate/cursor)  
33. Cursor 2026: Composer, Agent Mode, MCP & Background Agent \- DeployHQ, [https://www.deployhq.com/guides/cursor](https://www.deployhq.com/guides/cursor)  
34. What Happened to Cursor Pricing? 2026 Guide & 5 Cost Cutting Tips \- Finout, [https://www.finout.io/blog/what-happened-to-cursor-pricing-2026-guide-5-cost-cutting-tips](https://www.finout.io/blog/what-happened-to-cursor-pricing-2026-guide-5-cost-cutting-tips)  
35. Github CLI \+ a short rule, is better than the Github MCP : r/cursor \- Reddit, [https://www.reddit.com/r/cursor/comments/1nbvssy/github\_cli\_a\_short\_rule\_is\_better\_than\_the\_github/](https://www.reddit.com/r/cursor/comments/1nbvssy/github_cli_a_short_rule_is_better_than_the_github/)  
36. How Do You Stop Claude From Turning Your Codebase Into AI Slop? \- Reddit, [https://www.reddit.com/r/PromptEngineering/comments/1ssg9aa/how\_do\_you\_stop\_claude\_from\_turning\_your\_codebase/](https://www.reddit.com/r/PromptEngineering/comments/1ssg9aa/how_do_you_stop_claude_from_turning_your_codebase/)  
37. Stop babysitting your agents. I built an orchestration layer that manages \~6 Cursor agents like a real engineering org| But actually need help\!\!\! \- Reddit, [https://www.reddit.com/r/cursor/comments/1s0byer/stop\_babysitting\_your\_agents\_i\_built\_an/](https://www.reddit.com/r/cursor/comments/1s0byer/stop_babysitting_your_agents_i_built_an/)  
38. I Built an Orchestration Layer to Manage Multiple Cursor Agents \- DEV Community, [https://dev.to/\_e0368f0daab8aa68fd6e1d/i-built-an-orchestration-layer-to-manage-multiple-cursor-agents-3iab](https://dev.to/_e0368f0daab8aa68fd6e1d/i-built-an-orchestration-layer-to-manage-multiple-cursor-agents-3iab)  
39. Cursor /orchestrate: How Multi-Agent AI Coding Actually Works | Axentia, [https://axentia.in/blog/cursor-orchestrate-how-multi-agent-ai-coding-actually-works](https://axentia.in/blog/cursor-orchestrate-how-multi-agent-ai-coding-actually-works)  
40. I spent way too long figuring out Cursor rules. Here's what actually worked for me \- Reddit, [https://www.reddit.com/r/cursor/comments/1r6bfdh/i\_spent\_way\_too\_long\_figuring\_out\_cursor\_rules/](https://www.reddit.com/r/cursor/comments/1r6bfdh/i_spent_way_too_long_figuring_out_cursor_rules/)  
41. Cursor Rules Template: Local Services Marketplace (Providers, Quotes, Bookings, Payments) \- Suhas Bhairav, [https://suhasbhairav.com/ai-skills/cursor-rules-templates/local-services-marketplace-cursor-rules-template](https://suhasbhairav.com/ai-skills/cursor-rules-templates/local-services-marketplace-cursor-rules-template)  
42. Cursor Rules Template: Construction Project Management Stack \- Suhas Bhairav, [https://suhasbhairav.com/ai-skills/cursor-rules-templates/construction-project-management-cursor-rules-template](https://suhasbhairav.com/ai-skills/cursor-rules-templates/construction-project-management-cursor-rules-template)  
43. Cursor Security: Risks, Native Controls, and Best Practices \- Checkmarx, [https://checkmarx.com/learn/ai-security/cursor-security-risks-practices-4-critical-security-controls/](https://checkmarx.com/learn/ai-security/cursor-security-risks-practices-4-critical-security-controls/)  
44. All you need is TDD. : r/cursor \- Reddit, [https://www.reddit.com/r/cursor/comments/1iq6pc7/all\_you\_need\_is\_tdd/](https://www.reddit.com/r/cursor/comments/1iq6pc7/all_you_need_is_tdd/)  
45. Secure Vibe Coding: Level Up with Cursor Rules and the RAILGUARD Framework, [https://cloudsecurityalliance.org/blog/2025/05/06/secure-vibe-coding-level-up-with-cursor-rules-and-the-r-a-i-l-g-u-a-r-d-framework](https://cloudsecurityalliance.org/blog/2025/05/06/secure-vibe-coding-level-up-with-cursor-rules-and-the-r-a-i-l-g-u-a-r-d-framework)  
46. 3 Cursor Agents You NEED Today \- Matt Pua \- Medium, [https://matthewpua.medium.com/3-must-have-agents-for-cursor-8d15556ab50f](https://matthewpua.medium.com/3-must-have-agents-for-cursor-8d15556ab50f)  
47. Cursor Rules Guide \- Best Practices for Multiple Frameworks | cursorrules, [https://cursorrules.org/article](https://cursorrules.org/article)  
48. Cursor AI Assistant Rules Template \- GitHub, [https://github.com/smeubank/cursor-template](https://github.com/smeubank/cursor-template)  
49. How to Avoid AI Slop When Using Claude Design (The Design System Approach), [https://www.mindstudio.ai/blog/claude-design-avoid-ai-slop-design-system](https://www.mindstudio.ai/blog/claude-design-avoid-ai-slop-design-system)  
50. One Simple Trick to Avoid AI Slop While Getting Better at Coding | by Klemen Tomse, [https://medium.com/howailearn/one-simple-trick-to-avoid-ai-slop-while-getting-better-at-coding-4da0f78fd2a0](https://medium.com/howailearn/one-simple-trick-to-avoid-ai-slop-while-getting-better-at-coding-4da0f78fd2a0)  
51. Top Cursor Rules for Coding Agents \- PromptHub, [https://www.prompthub.us/blog/top-cursor-rules-for-coding-agents](https://www.prompthub.us/blog/top-cursor-rules-for-coding-agents)  
52. Cursor Rules in Action: How Our Engineers Use It at Atlan, [https://blog.atlan.com/engineering/cursor-rules/](https://blog.atlan.com/engineering/cursor-rules/)  
53. sanjeed5/awesome-cursor-rules-mdc \- GitHub, [https://github.com/sanjeed5/awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc)  
54. Mastering Cursor IDE: 10 Best Practices (Building a Daily Task Manager App) \- Medium, [https://medium.com/@roberto.g.infante/mastering-cursor-ide-10-best-practices-building-a-daily-task-manager-app-0b26524411c1](https://medium.com/@roberto.g.infante/mastering-cursor-ide-10-best-practices-building-a-daily-task-manager-app-0b26524411c1)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAcAAAAcCAYAAACtQ6WLAAAAkElEQVR4XmNgGOQgCYh3A7EwugQHEG+FYhAbBeCVlAHiJ0DciizIA8SSQBwKxL+BOAKIxYGYFSQZD8SzgPg+EP8E4qVAPAmIlUGSIEC6fTDgAsS/oDQGqALi50CshC4Bs28PEHMzQFzZxQCxikEEiK8yIOwLAuICIGYEcUBEIxDfAeKVUDbYj8hAAIpHATIAAP3zGM9f3v8PAAAAAElFTkSuQmCC>

[image2]: <data:image/png;base64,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>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADEAAAAaCAYAAAAe97TpAAACv0lEQVR4Xu2XS6hNURjH//KIECIS5TFQMqCEFJEQAwZixEx5lPLqppS6hYGJIgZKeWVAyIQw4MrAgIyIkjwmBmIgTBT+/761zl33O2vvs8/upFv3/urXvedbZ7fX4/vWWgcYZOAynI7zwQxj6Egf7A+o8+foYt+QYQa9Ef5WYhV9Rz9VdLU91hbD6Fm6yzeUsJzeRoWVG0LP0Gt0ZvgsztM/dF34PJSuoB/oohBrhzW0B/kO6Z3H6UX0TaHYt0NJLMsUep1OTmIT6DNYh6clceXpFTo9iVVhFL1H9/iGwCT6ip72DWQpfU1n+YYUpcZ+F5tPv8NyUmkQ0eD0orFJrAoL6Vs61zcEtLK/6FbfgN4JzbU12ELnuJge+IvmZZxId6A35aqykz5B8+DH06m0CzZpK2EZodRNUWpfRZvv1UO/6TLfUJNLwZQR9AC9QL8E9f8J2GSlaDJzk1BIUT3URXXUAyvcHGX1ENlAP8JWrRLK359orgehneUYXeDiZcRB+NSMlNVDRIP4TGf7hiKK6kFoV3oIO1eq0moQqpevKC56oUGoZrThtESFo7zsZD2UDULvU8EqfZXGRbSVTq3qYTvsBNW2rENJu8otupmeovfpksa3DaWkUlObhSfWQ2xTQZ+EDTxF2aEbhc60lpTVg4gzp5kR2i0e0+7Qtp4+oKNDe0RFewfNFzqlkFJJndTz++imPt8wDiP/fAOdES/oN1gtRH/ATkoNLEVbZRxETJX4Wd/VSvmZ3EhfwmY+RSf5ZfocNnG70XwWxJXMpWNt6gxCV4Y3yNeZOq008s9E9KwmU9ePjlFnEOroUdhlzs90K7bBLqf6HdIRVNjv6VPYb4IjsBpSHSiXb8LSUHGfv9qeH9F5Ll6GVuguqv3++G+oM7ox567jHq1YNz0Y/u9X6KDc64MZ1qLeZXOQQQY8/wA/qoguK1T03wAAAABJRU5ErkJggg==>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADkAAAAaCAYAAAANIPQdAAADC0lEQVR4Xu2XW6gNYRTH/3LJNRwiUa4pzoMknohEUbwopSgl8SByKOKJB4UiubxISUJEyOUB5TxJKUmhXHJIvHkQ5VL4/635+Paamb3HPrPLyf7Xr5lZa/bMrO9ba33fBppqqlHqTgaTbt7h1JMM9MauIH34LrLEOzKkew+g2L2/NJe8IK8LMs9+Vro2k/2oPYtBQ8h1MsM7vPTAw+QsGZNcS8fId7IguVYazSYdZHpiK1Ot5B4Z6x2JVpGbsMBi6ftukP7OXqHh5BwZFtlUE3phBxkZ2fWgk2RUZCtDYaBF1iz2JtcSdB5LdXmHLHP2Cin12pxtCvlAzpMekV3BHyQDIlsZ0kA+RX4ZaFDfwOo1S7L7b63QUjLR2ZaTH2SrsytV1iB7tDsjBaee4DNEmTMC9o3fYLOlzFPTibWQvEL691WletRDZ3pHg6TBbEe6rlaSo+Ql+UJOwTJpfHwTNQ0204V7RV49NlInkJ9u1eoxSLOtmVzsHXnSqHxC/ksbIQUpslSrHqUQpMqskPLqsbNS3WkAs1QtSP3ua3LMUwhyk3dkSQ3lOMqvRz1XM1FPkNvJOzLOOyL9VboWqcfJsO2U1rQNpA9sE6Hrq7D1Vt1Om4vViX8P+Uwukt1kECqlAbhF+jl7qMfgU1fdi3QX1QC8hb23pmrV41TYNirsOlaQI7B71dkewkZVM6fAQsqra15C/kyuJY/IUGfXteyhHrVP3Yj0EqZ3awma5Oy/pTXyPnkPq8XAR/IElR+ml8VpJd9j2Ejq/AEsSEkBFg1S9mdIf6SC2UmewzJD536NlNRH2pFeguqS1k8fZPi4okEqnVsSe5C2ZneR3x2V3j7Fg5RFZ8gOZ69bSpcrsDqT4s1xHGRoYFlBzkmOXkp9lUJ4dlFNgA2QjqVIqbIN1mS0vbuAPymmQE6T9WQduQ3riotgQe8jh2BtPiutZFPjmu8dVRTSeUtyXqoUbN6/ctnl7wv7exZLG3tvizWaXE6ORTQL1iTzvuWflTJDs9PLO5y0xKkRdrkAm2rqf9dPXqSUx5XzSXgAAAAASUVORK5CYII=>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAH8AAAAaCAYAAACehIP6AAAFBklEQVR4Xu2aWYgcVRSGj7jginHBBRVawQcfxEjwxQUSMWDAXXFDg6hoIAm4PLig2Cqiggm4gRsaFXdBRUWNov0gCBpExe1BYR4igqKCaFCDy//l3EPdqq6xp2d6mKlO/fBT1XXuVJ17zj1L3RqzFi1atGjRosXWiKPF78V/E78Q9y6NKGOp+Lf5WI7viHuVRsxf7CA+aoX+8PLSiDJ2El+1YuzP4oWlEWOCu8TvxI3igRVZACc/I/4qvihuVxY3BoeJn4t/itdXZDnOET8VN4vHVmRjg13FJ8W7xd/FRWXxFmwjrhCvE/8RryqLG4VTxPvEb8XHK7JAR7xJXG8+bt+SdIxwiPiweLZ5eju5LN6CI82df601PxK64uliL5HFn4OMdo14jDhhzc5yA0EkENFHiZusP6qpfV3xAPF1a3YkRJY7SHzK6udygnnK59j0LDcQXfOJUgt/Em8rSQtD4PwJa3YkRJbbUbzHvNnlWoC+pmu+4In+pme5/0VEAk0eEUAkEBHUeNAxNwLOHodIiCwHmAeZjowHoq+hxLE4mp7lBiKPBBZCL5HzqH0dH9oXCRhruXhxOm8CuuaLGNDb5D1O9DXMZRyy3EDkkcCk8zoYtQ/URQJGWWNeJmbT+dx7pfU3ZsMiz3Ig73Gir4k9i1FmuVHpH0C3ujeyodG1IhIAjqTuLxbvNDcKwGAbbW4igcX2gM3ceHmWi9/UfGo/2Su3A+//o6r3o9IfsJDw0YydjzJs2uQNT9RBnEwaDNRFwkLz9+Tb0+9LxJfNS0FXfFs8LZOxG8jfky1eSzImE/dZJ+6SxnIfnolu74o/io8lWRXbivtY4dTJQJa7NfsdPc7H4o1WLOq6LAfQ9TjxfvFB86zIs4fVv2O+GF4QV4vPm++x7Jdk7EFgH+a0THxOvNQ8EAnIP8SXxDvEBTZN8B7LQ3bLrkUdpBTkqZzVVhcJZ1ixURJl42lxe/EI8UNzA/IbhW8wNxgT3WDuEMB9euYLMsZGLWaVY8zJIgeDojMLebKshOHWmT8nED0OTu5k1yMjVLMcuj5hrh9zvVm8OsmG1X+J+Jl4qPm9VolvpTGUI2T7JxkOp98CyLnXtCOf1fuLFXvWf1kRUdyUXa2ofWvF39K4GPumuGeSM8FwPuA8FEX5XjqGLN9AYkGFgbnes8JA+dg64+VgHNGAE+NZAaKYOh/6ww+s+H5BNF6Qzg8Xv8zGwR/E88x1RNeYG+C5H4l7pPOeTV3/6jUW3DfmwYXsEyvmwjNH5vxRYibOZxylgFQ5VeMRKXXRjZPvtdl7LUNHdK06Pz6EDat/1fnYaMI8zU/V+ZSFCMI5wbDOj7QbqTHG5saDnNcZj1exugxwsPnHqbqFMSqgK/WYVAxWiY9Yf+aaiv5cy0vuEnOHs/OYO59nkZ3qnL84HecEC81LBPWRT6OQ8w3i+eZNER+KOC4wd/4b5iXmIfPOm4gCvE28Il4kXil+JX5t/gxWOE0T3xXOTeNz0EPg+KVVwYiBrrwZ3CJeIT5r3ruAYfXHaaR5St9l4vvi8UmGg+mbVpu/Ir5nbteTzBfDGvMsR/NcFwjzEpEKIzqqYGLUT5yJoSPCANciSqogQk612d1ryBEbYlUMo39kg93N+yvkVSAjQ+5s/XLuVb02b4GiRApfDlv4P9GQBVksYw9S2lnmaS/fV9gaQaY609weJ9rg/YkWLVq0aNFiOvgPulso0thtn78AAAAASUVORK5CYII=>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmwAAAAxCAYAAABnGvUlAAAFnUlEQVR4Xu3dW6h22xgH8Ee2nEm0HS++JOeizXYlh3IWF1yQQySHG4W9lb1JbeRCUpvtnHIKEUU7Ei5WXFAkKYccColSuKFIDuPfmLN3rLHWu/b7rcO3Pu3fr56+Occ711pjzrXq/ffMd8yvCgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgMvU3eeBxbZxAAAusffMA4sbWz1vHuSyc89WT2t1odVtln0A4DLys1ZPXLb/2+r9y/b9Wr152d7mjq2+Mo29ova/4T+j1V2G/ZN6ZKsXLNuPavX16vNIN+8z1QPHefpaq3cv23du9ddl+3atftnqAcv+5SDz+1ur2w5jL2n1nWEfADhn96pNmMqb9x9bPXDzcl09bB/m463eN439ftqPL84Dx3SHVh8Y9j/W6vHD/qXo5j1mHpg8d9h+Zqt3DvvpRJ53oFyl+/mfebD638OluI4AwI4ePmwnqO3V/m7YlcP2YX5Smzf3fN19W/2r1b2rd5RWvx22TyJdv5ct2/do9f1W99+8XA8bts/KUYHtitrfXUxYGwPc84ft8/bP6r/vWX6Pl+I6AgDHMIeLXcwduXTAvjrsr7YFtt8dUT9o9aDNoQe8uPot3FnmcJaOCmyjXJdcn9O8HXxaEnL/XIIZAPzf2av94Suum/ZnCWLpqq3y+azxFuBqW2A7idyOTTdv9Ibqt0mfNI1vk8/v7c2DkwTAnONaT5/2t93iTPg9LFDu4k6tPlW7hcMbWr1pHlw8ttWv58Hq3zfdyXQpj5J5/LvVc6ovShi7pgDAOThOuJgDWxYpzKEvtgW2MfjMNd9Wnf29Dn427st1cR2tBJd8zcXYJUTFXvUO23HlPHb9WdsCWxZjPGEerMNvf0c6mh+exvaqB7azksC763kCwK1a3rgPCxc3V39DzerLhKesykyQWv2h1VOW7SxgyGfa4vW1v/N0WJfnJPK9010bFxzEGtieXH3xwxeqL1LIysfUTa0+WL2zdE31oJDbr5H9XewaLhKA527jt6t/xu0X1YNRuoGvrb4Y4RHVA9NDWj2u+nncUH3hwjeqd+zSdcsx92n1jurXIb+XbYHtKFm9+ulh/261+Txivue6EveH1QNbFqBkTuvPyrVPIMx1TRfyLdVXyOb8Mpbrnu+Xr8n3W0Pfuigl5x4XE0wB4FYpb7QJXQkXqbyZXju8vnafPrn8u3a/VnutXrNsJzy8rdXn62BnbG/aP4m3V79Nt845wWB9LMUa2MbO2a+qh4xUAsVvWr2uekDJcT9ajts19NxSuEg4zaMy1vl9b3htDnB5FMm7ql/fBMYsWljlPBJy1nNJNzHBOWHoqa1+vDl057mPEsBybd7b6hOtvjm8lmC+dkr3ajOPzOmF1efx7Om4WP9OcuxPq3/d2sVbA9t8vQU2ADihWwps6fasb8Db5JijFg+cpsMCW0JaQkYCZULGS1vdtXroOE5gG8//YmUu6Uqlm5afm5+fxRO5vgk0a/fywXUwsKUT97nl9YdWf/5c5Lx2nfuuMo+1e5lnso2B7VXLeAJfVhHnOXuRZ/ndXP38Mpau4BrY1nOJ+Xqvvy+hDQCO4UKrv1QPCrld+qJWH1lqlI7cePtztHbdtr1+mi5Un2/m96VWf1rGEhbTPcrn69KZSqhINyu38HLcP6qf28+r3348S+mmfbT6XD5UfeFEbm3mtuPtq9/CzWNLEpjeWj30ZI7p2OU2bp5598rqHcxHt3p19eCTuZ+2b1UPk7mm32312epzemP1AHzjcFzmcVWr66s/eDlzzgrULEJ5efXFIJnjs+rg9c7fxk216cQBAGckoeMwuQXo/xMFAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAYLv/ATle1z5Nu06MAAAAAElFTkSuQmCC>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEUAAAAaCAYAAADhVZELAAADFUlEQVR4Xu2YWahOURTHl1BmoQxFPsMLMiclcskDDyK8IWXOTMmsG3nwoCjDi7koD6bMUi6KByUpEg8oUR6FQuH/a+3jnG/fmXvr3u/7/vXrO2ftc84+e5211177MyuppJIaSR1EmZgjBomWwd5e9A7HRaPB4pH4Is6JDeK0uC2GiBtiyt+rC1ytxXbxQ2wWbfObbYL4LN5bkUQKDjkiforZUVuiNuJagOOC13LxW2wRLaK2rE6JrbGxEDVQfBCvRZ+oLdZRK5J8Um4eJXsie1XqbD7VClosuxXilxVJBNRFvcQ78VH0j9rqqnLxXWwK56xM+8Jvs1TiFOC4JpGMx8XGIBJw4pTh4oF5wdcUNEZMio01qYt4bLU7pZs4LrrHDUFZpzQ1rRLTY2NtItTJKVPjhiCWaKrabP1Csl0mrppPn7vmTqF+2SguiKHhuoXmSfyY2GGuTmKXeaV8WQwLdqrp/eKgWGNeQObCOX3xUaaZV9qLLb8/tiMHxC0xVrQSK8RX82qctpzVUX3FK3Ff9IzaeKmdYr2l9Qu/uy2taRj4RUsjpaP5AEYHDofriEqcyzNxxDzzQXHvNjFSXDePSkT7IfPBMQWemUczz9pr+f3dM/84tOE0nMAeDRHF9Y4UlBMPxTdxUiww9yy5YbLlF3Q9zF9wfMaWnT6saJfMHdJPvDVf4daaRwg557lVTuxEE89JxP0vzK/j+KmlU5y+sv1VWDpwrqV/7OifnYIYeE7MDAywdGecFS/GC9J5ouqcwlemIGSq4WAihGSNU+PVicIwdgoFJQm7IZzS1arPif8twv+mmBvOceYZq9opMD/YCXOuI9c8sTSH8byJYpa4Es4R7UwDnpd1Cv2dsPo7BXtZsDWKRog7Yqn5y70RL8UM873RJ3He/GUY6CLzfELuSHJEcj/5YZR5biJPkVSxc3+yrDPAs2K1WGme2KmtcCTJO0mmnHMff3tgJ2ctMU/E66xydDa4+GIkT6YYSS2bdxLRhp1BxTvr7P1Z4Ry2E1Up2Wa0s8r31STer+C3JyWVVFJJzUJ/AGjjkkLMzzwwAAAAAElFTkSuQmCC>