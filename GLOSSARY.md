# Harness Playwright Migration

Automated end-to-end migration of an existing UI test suite from Selenium to Playwright through a verifiable, agent-driven dual-loop workflow.

## Language

**Legacy Test Suite**:
The existing Selenium-based automated UI test repository being migrated, structured into BDD, business model, and common utility layers.
_Avoid_: Old project, source repo, Selenium project

**Target Test Suite**:
The newly built Playwright-based automated UI test repository that preserves the business intent of the **Legacy Test Suite**.
_Avoid_: New project, migration project, Playwright project

**Migration Harness**:
The automated orchestration, agent execution, verification, and monitoring system that drives the conversion from the **Legacy Test Suite** to the **Target Test Suite**.
_Avoid_: Migration script, migration tool, migration project

**Outer Loop**:
The macro-level workflow of the **Migration Harness** that plans work, dispatches migration units, triggers independent verification, handles retries or human escalation, and tracks overall progress.
_Avoid_: Main flow, parent loop

**Inner Loop**:
The micro-level, self-contained execution cycle in which a single agent session converts, runs, inspects failures, and repairs one migration unit within a bounded budget.
_Avoid_: Sub-loop, child loop, ReAct step

**Foundation**:
The minimal shared infrastructure of the **Target Test Suite**—such as environment configuration, authentication setup, and test data helpers—established before any **Migration Slice** begins.
_Avoid_: Base layer, common setup

**Migration Slice**:
A single vertically scoped unit of work—corresponding to one feature file—that is converted and verified end-to-end inside an **Inner Loop**.
_Avoid_: Task, ticket, chunk

**Pathfinder Slice**:
An early, high-centrality **Migration Slice** executed sequentially right after the **Foundation** to establish shared UI components and conventions before parallel migration waves begin.
_Avoid_: Pilot feature, sample case

**Verification Gate**:
The three-stage acceptance funnel—deterministic static analysis, real-browser baseline execution, and independent semantic audit—that every **Migration Slice** must pass before the **Outer Loop** marks it complete.
_Avoid_: QA check, test check, acceptance step

**Planner Agent**:
The upfront analysis role that scans the **Legacy Test Suite**, triages shared utilities, maps feature dependencies, and orders **Pathfinder Slices** and parallel migration waves.
_Avoid_: Orchestrator, manager agent

**Dev Agent**:
The read-write coding role that executes a single **Inner Loop** to convert, run, and self-repair one **Migration Slice** within a bounded budget.
_Avoid_: Coder, migration agent

**Verifier Agent**:
The isolated, read-only audit role invoked by the **Outer Loop** inside the **Verification Gate** to verify semantic and assertion equivalence between legacy and migrated code without seeing **Dev Agent** reasoning.
_Avoid_: Reviewer, QA agent, judge
