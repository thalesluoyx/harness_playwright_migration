# Migrate via Feature-Level Vertical Slices with Triage-Driven Common Utility Extraction

We decided to decompose the 37 legacy features into feature-level vertical Migration Slices (keeping existing `.feature` files as an immutable business contract) and handle the legacy `common utility` layer through a four-stage strategy: upfront triage (drop Selenium-specific wrappers, move global infra to Foundation), sequential Pathfinder Slices (3–5 core features) to incrementally establish shared UI/domain components, parallel wave execution with read-only shared layers to prevent merge conflicts, and a final lightweight deduplication pass followed by full regression.

## Considered Options

- **Bottom-up layer-by-layer migration**: Migrating all `common utility` and `biz model` code before features lacks real browser verification for the first two layers and risks porting Selenium's synchronous wait/driver abstractions directly into Playwright.
- **Fully isolated slices with post-hoc common extraction**: Enables immediate full parallelism, but causes heavy duplication and style drift across 37 slices and forces disruptive refactoring across all call sites at the end.

## Consequences

- The Planner must classify legacy `common utility` methods into Drop, Foundation, and On-Demand before slice execution begins.
- A shared component index must be maintained and injected into Dev Agent context so later slices reuse established components rather than reinventing them.
- Parallel slices may not edit shared modules directly; any new local helper is consolidated during the final pass.
