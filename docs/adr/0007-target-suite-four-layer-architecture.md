# Structure the Target Test Suite in Four Layers for IDE Traceability and Maintainability

We decided to organize the Target Test Suite into four strict layers: (1) immutable Gherkin `features/*.feature` contracts, (2) thin `steps/*.steps.ts` bindings using `playwright-bdd` with zero raw locators, (3) `pages/*.page.ts` and `components/*.component.ts` encapsulating semantic locators (`getByRole`, `getByLabel`, `getByTestId`) and domain actions, and (4) `fixtures/*.fixture.ts` / `support/` providing Playwright `test.extend` dependency injection for auth state, config, and test data. This preserves tester-friendly BDD authoring with full VS Code click-through traceability (`.feature` → Step → Page Object) while enforcing idiomatic Playwright patterns.

## Considered Options

- **Direct locators inside Step Definitions (2-layer)**: Fewer files initially, but duplicates selectors across scenarios, mixes business intent with DOM details, and degrades maintainability across 37 features.
- **Screenplay pattern**: Strong abstraction for very large suites, but adds steep conceptual overhead for testers and AI agents compared to standard Page Objects + Playwright Fixtures.

## Consequences

- The static white-box gate enforces the "thin steps" boundary by forbidding raw `page.locator` / `page.getBy*` calls directly inside `steps/*.steps.ts`.
- Repository-level VS Code settings (`.vscode/settings.json` for `cucumber.glue` and `cucumber.features`) are committed as part of the Foundation so IDE jump-to-definition works out of the box.
