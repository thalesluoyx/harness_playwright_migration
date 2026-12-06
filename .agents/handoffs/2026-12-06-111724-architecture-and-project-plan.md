# Handoff: Architecture Design, Clear Choices & Dual-Track Project Plan

## Session Metadata
- Created: 2026-12-06 11:17:24
- Project: C:\Work\openclaw_projects\harness_playwright_migration
- Branch: main
- Commit: `ef22b10`
- Session duration: ~1h 57m wall-clock (`09:17` – `11:15`, 2026-12-06)
  - Clear Choices grilling + Domain Modeling (GLOSSARY & 7 ADRs) + initial Architecture & Project Plan: `09:17` – `10:30` (~73 min)
  - Architecture SVG decomposition & 5 diagrams (`docs/diagrams/01`–`05.svg`): `10:38` – `10:43` (~5 min)
  - Dual-track Phase 0–3 Project Plan refinement: `10:55` – `11:15` (~20 min)

### Recent Commits (for context)
  - `ef22b10` chore(handoff): architecture-and-project-plan - complete clear choices, SVG architecture, ADRs, and dual-track project plan

## Handoff Chain

- **Continues from**: None (fresh start)
- **Supersedes**: None

> This is the first handoff for this task.

## Current State Summary

Completed the full architectural grilling, domain modeling, ADR recording, visual architecture diagramming, and dual-developer parallel project planning for the **Migration Harness** (automated Selenium-to-Playwright migration system). Starting from `docs/requirement.md`, we resolved 10 core design decisions (documented in `docs/clear-choices.md`), established a shared bounded-context vocabulary in `GLOSSARY.md`, recorded 7 architectural decision records (`docs/adr/0001` through `0007`), created 5 crisp native SVG architecture diagrams (`docs/diagrams/01` through `05`) embedded in `docs/architecture.md`, and finalized a Phase 0–Phase 3 dual-track execution plan (`docs/project-plan.md`) tailored for 2 AI-assisted developers. No implementation code has been written yet; the repository is ready to begin Phase 0 Contract-First alignment.

## Codebase Understanding

## Architecture Overview

The system separates **Migration Harness** (Camunda 8 + TypeScript orchestration), **Legacy Test Suite** (Java + Cucumber + Selenium, 37 features / 75 scenarios), and **Target Test Suite** (TypeScript + `@playwright/test` + `playwright-bdd`).

1. **Dual-Loop Orchestration**: Camunda 8 (Zeebe + Operate) orchestrates **only the Outer Loop** (macro milestones, wave dispatch, authoritative Verification Gate, retry loop, and User Task human fallback). Each **Inner Loop** runs inside a single continuous `Dev Inner-Loop Worker` session (bounded 6–8 rounds) with trimmed DOM/Trace summaries; cross-slice and outer-loop retries force a fresh empty session to prevent Context Rot.
2. **Three-Tier Verification Gate Funnel (Outer Loop)**:
   - **Gate 1 (White-box A)**: Deterministic scripts / TS AST / ESLint (`.feature` diff lock, no `waitForTimeout`, no absolute XPath, no `test.skip`, no raw locators in `steps/`, `bddgen` + `tsc`).
   - **Gate 2 (Black-box)**: Real-browser multi-run (2–3 consecutive passes) compared against Legacy Selenium golden baseline (`baseline.json`), preserving Playwright Traces.
   - **Gate 3 (White-box B)**: Isolated, read-only `Verifier Agent` auditing semantic and assertion equivalence.
3. **Four-Layer Physical Isolation (Dev vs Verifier)**: Separate Camunda Job Workers (`agent.dev.migrate` vs `agent.verifier.audit`), zero shared conversation memory (Verifier only receives legacy Java source, Target TS diff, White-box A report, and Black-box/Trace summary), runtime read-only permissions for Verifier, and optional heterogeneous model/temperature config.
4. **Target Test Suite Four-Layer Architecture**: `features/*.feature` (immutable contract) → `steps/*.steps.ts` (thin bindings) → `pages/*.page.ts` & `components/*.component.ts` (semantic locators) → `fixtures/*.fixture.ts` & `support/` (`test.extend` DI), with VS Code `cucumber.glue` configuration for end-to-end IDE click-through navigation.

## Critical Files

| File | Purpose | Relevance |
|------|---------|-----------|
| `docs/requirement.md` | Original problem statement and dual-loop background | Source requirements |
| `GLOSSARY.md` | Canonical domain vocabulary (9 terms) | Prevents term drift across docs & code |
| `docs/clear-choices.md` | Summary of all 10 settled design decisions (C1–C10) and non-goals | Single source of truth for choices |
| `docs/architecture.md` | System architecture guide embedding 5 SVG diagrams | Core technical blueprint |
| `docs/project-plan.md` | Phase 0–Phase 3 dual-track plan for Dev A & Dev B | Execution roadmap |
| `docs/adr/0001-target-suite-playwright-bdd.md` | Target stack: TS + `@playwright/test` + `playwright-bdd` | Hard-to-reverse stack decision |
| `docs/adr/0002-harness-camunda8-typescript.md` | Harness stack: Camunda 8 + TypeScript (Node.js) | Orchestration language decision |
| `docs/adr/0003-camunda-outer-loop-only.md` | Camunda restricted to Outer Loop only | Dual-loop boundary decision |
| `docs/adr/0004-vertical-slice-and-common-utility-strategy.md` | Feature-level vertical slices + 4-stage common utility triage | Decomposition strategy |
| `docs/adr/0005-three-tier-verification-gate.md` | Three-tier funnel Verification Gate | Quality & anti-cheating gate |
| `docs/adr/0006-agent-roles-and-isolation.md` | Planner / Dev / Verifier roles & 4-layer isolation | Context isolation guarantee |
| `docs/adr/0007-target-suite-four-layer-architecture.md` | 4-layer Target Test Suite & VS Code click-through | Target codebase structure |
| `docs/diagrams/01-system-context.svg` | Macro 3-layer system context diagram | Visual reference |
| `docs/diagrams/02-outer-loop.svg` | Camunda 8 Outer Loop state machine diagram | BPMN modeling reference |
| `docs/diagrams/03-inner-loop.svg` | Dev Agent single-session ReAct loop & guardrails | Inner-loop worker reference |
| `docs/diagrams/04-verification-isolation.svg` | Verification funnel & Dev/Verifier physical isolation | Gate & isolation reference |
| `docs/diagrams/05-target-suite-layers.svg` | 4-layer Target Test Suite & VS Code navigation | Target repo blueprint |
| `.gitignore` | Ignores Node build outputs, env files, Playwright reports | Repo hygiene |

### Key Patterns Discovered

- **No Line-by-Line Transpilation**: Legacy Java `common utility` wrappers (`waitForVisible`, `retryClick`, `scrollIntoView`, `WebDriver` management) must be dropped rather than ported to Playwright.
- **Four-Stage Common Utility Extraction**: Triage upfront (Drop / Foundation / On-Demand) → Establish shared UI components sequentially via 3–5 **Pathfinder Slices** → Lock shared layers read-only during Phase 2 parallel waves → Run a lightweight Consolidation Pass in Phase 3.
- **Dual-Developer Clean Split**: Keeping AI prompts, Target Suite conventions, and White-box A AST rules under a single owner (**Dev B**) prevents conceptual fragmentation, while **Dev A** owns the Camunda 8 workflow shell, Camunda-driven local Selenium baseline capture, Gate 2 black-box comparison runner, and lightweight Migration Dashboard.

## Work Completed

### Tasks Finished

- [x] Conducted structured design interview with user covering 10 foundational questions (`docs/requirement.md`)
- [x] Created `GLOSSARY.md` with 9 canonical domain terms
- [x] Created 7 Architecture Decision Records (`docs/adr/0001` through `0007`)
- [x] Created `docs/clear-choices.md` summarizing all 10 decisions and explicit non-goals
- [x] Designed 5 custom XML-validated SVG architecture diagrams (`docs/diagrams/01` through `05`) and updated `docs/architecture.md`
- [x] Created Phase 0–Phase 3 dual-track parallel project plan (`docs/project-plan.md`) tailored for Dev A and Dev B, omitting `RemoteAgentRunner` implementation (interface only) and omitting week estimates
- [x] Initialized git repository on `main`, configured `.gitignore`, and linked GitHub origin

## Files Modified

| File | Changes | Rationale |
|------|---------|-----------|
| `GLOSSARY.md` | Created domain glossary | Standardize bounded-context language |
| `docs/clear-choices.md` | Created C1–C10 decision summary | Consolidate settled design choices |
| `docs/architecture.md` | Created and updated to embed 5 SVGs | Provide clear visual & structural architecture |
| `docs/project-plan.md` | Created and refined dual-track Phase 0–3 plan | Align Dev A & Dev B parallel execution |
| `docs/adr/0001`–`0007` | Created 7 ADRs | Record trade-offs for hard-to-reverse decisions |
| `docs/diagrams/01`–`05.svg` | Created 5 custom SVG diagrams | Replace complex Mermaid charts with crisp visuals |
| `.gitignore` | Created repo ignore rules | Prevent committing local Node/Playwright artifacts |

## Decisions Made

| Decision | Options Considered | Rationale |
|----------|-------------------|-----------|
| Target Test Suite: TS + `@playwright/test` + `playwright-bdd` | Java+Playwright, TS+`@cucumber/cucumber` | Preserves standard `.feature` syntax & VS Code navigation while keeping native Playwright Trace & Fixtures for AI repair (`ADR-0001`) |
| Harness: Camunda 8 + TypeScript (Node.js) | Java Spring Boot, Python | Zeebe External Workers are language-agnostic; TS shares tooling with Target Suite AST checks and Dashboard (`ADR-0002`) |
| Camunda drives Outer Loop only | Modeling Inner Loop inside BPMN | Preserves Dev Agent single-session working memory and avoids state/payload explosion (`ADR-0003`) |
| Vertical Feature Slices + 4-stage Common triage | Bottom-up layer migration, post-hoc extraction | Enables immediate real-browser E2E validation per slice while preventing Selenium anti-patterns and parallel merge conflicts (`ADR-0004`) |
| Three-tier Verification Gate (White-box A → Black-box → White-box B) | Black-box only, LLM-only review | Static AST stops anti-patterns cheaply; isolated Verifier catches weakened assertions (`ADR-0005`, `ADR-0006`) |
| Four-layer Target Suite (`features` → `steps` → `pages`/`components` → `fixtures`) | 2-layer steps with raw locators, Screenplay | Keeps steps thin and clean with native IDE jump-to-definition (`ADR-0007`) |
| `AgentRunner` interface only (`LocalAgentRunner` in scope) | Implementing `RemoteAgentRunner` in initial plan | Keeps local/cloud boundary clean without overbuilding before local Harness proves value |
| Dev A vs Dev B split | Splitting AI prompt author from AST gate author | Keeps AI prompts, Playwright patterns, and static rules unified under Dev B; Dev A drives Camunda shell, baseline, black-box compare, and Dashboard |

## Pending Work

## Immediate Next Steps

1. **Define Phase 0 Day-1 Contracts (Shared TypeScript Types)**: Create the shared contract package specifying Camunda 8 Job Types (`baseline.selenium.capture`, `agent.planner.plan`, `agent.dev.migrate`, `gate.whitebox.static`, `gate.blackbox.compare`, `agent.verifier.audit`), `baseline.json` schema, and Dashboard event schema.
2. **Dev A — Camunda 8 & Baseline Capture Platform**: Spin up local Docker Compose Camunda 8 (Zeebe + Operate), deploy Outer Loop BPMN skeleton with Mock Workers, stabilize the local Java Selenium environment, and run Camunda-driven baseline capture across all 37 features / 75 scenarios.
3. **Dev B — Target Suite Foundation & Harness Core**: Scaffold Target Test Suite (`playwright-bdd`, VS Code `cucumber.glue` config, auth `storageState` & data fixtures), implement `LocalAgentRunner`, build Planner utility triage + wave ordering, and implement Gate 1 White-box A static AST/ESLint rules.

### Blockers/Open Questions

- [ ] No blockers yet; Phase 0 execution starts once the Legacy Java Selenium repository path and local test environment details are wired in.

### Deferred Items

- `RemoteAgentRunner` implementation (HTTP/REST adapter for Group AI Platform or cloud OpenCode) and remote Camunda 8 cluster rollout are deferred beyond Phase 3; only the `AgentRunner` interface boundary is kept in scope.

## Context for Resuming Agent

## Important Context

- **Scale & Baseline Premise**: The Legacy Test Suite is written in Java + Cucumber + Selenium with **37 `.feature` files and 75 scenarios** (~2 scenarios per feature). It runs stably against the test environment with repeatable, isolated test data per scenario, enabling automated `baseline.json` capture and objective black-box equivalence checking.
- **Monitoring & Human-in-the-Loop Philosophy**: Camunda Operate is used strictly for low-level workflow/step ops. The custom lightweight Migration Dashboard aggregates overall progress (37 features / 75 cases), slice states, and failure diagnostics. Camunda User Task human fallback is triggered only when the Harness gets stuck (used mainly during early Pathfinder tuning; expected to approach zero as rules/prompts stabilize).
- **Documentation Integrity**: Keep `GLOSSARY.md` terms consistent (`Legacy Test Suite`, `Target Test Suite`, `Migration Harness`, `Outer Loop`, `Inner Loop`, `Foundation`, `Migration Slice`, `Pathfinder Slice`, `Verification Gate`, `Planner Agent`, `Dev Agent`, `Verifier Agent`).

## Assumptions Made

- Legacy Java Selenium scenarios can execute deterministically without inter-test data pollution when orchestrated sequentially or in isolated groups by Camunda.
- Developers will use VS Code with the official Cucumber extension configured with `cucumber.glue` for `.feature` → Step → Page Object navigation.

## Potential Gotchas

- **Windows Git TLS Backend**: On this host, default `schannel` fails against GitHub with `SEC_E_UNTRUSTED_ROOT`. Local repo config has `http.sslBackend = openssl` set; keep using `openssl` for GitHub operations.
- **Parallel Wave Shared-Layer Lock**: During Phase 2 parallel slice waves, Gate 1 (White-box A) must forbid edits to shared `pages/`, `components/`, and `fixtures/` to prevent git conflicts and regressions on already verified slices.
- **Strict Verifier Isolation**: Never pass `Dev Agent` reasoning logs or self-reported summaries into `Verifier Agent`; feed only the 4 objective artifacts (legacy Java source, TS diff, White-box A output, Black-box/Trace summary).

## Environment State

### Tools/Services Used

- Git (configured with `http.sslBackend = openssl` on `main` tracking `https://github.com/thalesluoyx/harness_playwright_migration.git`)
- Python 3.11.15 (used for `session-handoff` scaffold & validation scripts)
- Local PowerShell `[xml]` check used to validate all 5 SVG diagrams in `docs/diagrams/`

### Active Processes

- None (documentation & architecture design phase only; Docker Camunda 8 will be started in Phase 0).

### Environment Variables

- None required yet (future Phase 0/1 local runs will define Camunda Zeebe endpoint, AUT test credentials, and local agent CLI paths via `.env`, ignored by `.gitignore`).

## Related Resources

- [GLOSSARY.md](../../GLOSSARY.md)
- [docs/requirement.md](../../docs/requirement.md)
- [docs/clear-choices.md](../../docs/clear-choices.md)
- [docs/architecture.md](../../docs/architecture.md)
- [docs/project-plan.md](../../docs/project-plan.md)

---

**Security Reminder**: Before finalizing, run `validate_handoff.py` to check for accidental secret exposure.
