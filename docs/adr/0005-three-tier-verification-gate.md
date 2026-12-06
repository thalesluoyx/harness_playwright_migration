# Enforce a Three-Tier Funnel Verification Gate for Every Migration Slice

We decided to validate every completed Migration Slice through a strict three-tier funnel: (1) deterministic white-box static checks via AST/diff/compiler rules, (2) black-box real-browser execution with multi-run anti-flake verification against the Legacy Test Suite baseline, and (3) independent white-box semantic auditing by an isolated Verifier agent. Black-box pass results alone cannot detect AI reward hacking such as weakened assertions, hardcoded waits, or silently dropped business checks hidden in legacy business models.

## Considered Options

- **Black-box execution only**: Fast and simple, but allows passing tests that silently drop assertions or introduce brittle Selenium-style waits.
- **LLM review only (no static AST gate)**: Wastes tokens on mechanical rule checks and risks LLM oversight on deterministic anti-patterns like `waitForTimeout` or `.feature` edits.

## Consequences

- Running the deterministic static gate first rejects non-compliant code in seconds without consuming browser runtime or verifier LLM tokens.
- The Harness must maintain a baseline capture mechanism for Legacy Test Suite runs so black-box equivalence can be checked objectively.
- Verifier failures return structured defect lists back to the Outer Loop to drive targeted Dev retries or human escalation.
