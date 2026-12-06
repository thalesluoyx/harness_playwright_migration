# Use TypeScript, @playwright/test, and playwright-bdd for the Target Test Suite

The Legacy Test Suite is written in Java with Cucumber/Selenium (37 features, 75 scenarios). We decided to build the Target Test Suite in TypeScript with `@playwright/test` and `playwright-bdd` so testers keep standard Gherkin `.feature` authoring and IDE step-to-code navigation while the Migration Harness gains native Playwright Traces, Fixtures, and structured failure artifacts for automated AI self-repair.

## Considered Options

- **Java + Cucumber + Playwright binding**: Avoids cross-language translation from the Java legacy codebase, but forfeits `@playwright/test` native runner capabilities (Fixtures, UI Mode, first-class Trace tooling) and sits outside Playwright's primary TypeScript ecosystem.
- **TypeScript + `@cucumber/cucumber` + `playwright` (library mode)**: Preserves the familiar Cucumber runner and hooks, but bypasses `@playwright/test` Runner, losing built-in Trace capture, fixtures, and VS Code Playwright debugging needed for reliable AI self-repair.

## Consequences

- Testers continue authoring standard Gherkin `.feature` files with VS Code Cucumber plugin navigation to TypeScript step definitions and lower layers.
- Cross-language migration (Java → TypeScript) is required, which naturally discourages brittle line-by-line transpilation and encourages idiomatic Playwright design.
