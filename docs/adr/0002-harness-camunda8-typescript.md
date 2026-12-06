# Build the Migration Harness in TypeScript (Node.js) on Camunda 8

We decided to implement the Migration Harness in TypeScript (Node.js) driven by Camunda 8 (Zeebe) External Job Workers. Because Camunda 8 decouples workflow orchestration from worker implementation and the future Group AI Platform exposes standard HTTP/REST APIs, TypeScript gives us a single-language stack shared with the Target Test Suite, Playwright Trace/AST inspection tooling, and the monitoring Dashboard without any platform lock-in penalty.

## Considered Options

- **Java (Spring Boot + Camunda)**: Matches the Legacy Test Suite language, but adds heavier boilerplate for external workers and splits the toolchain from TypeScript Playwright AST analysis and the frontend Dashboard.
- **Python**: Strong AI ecosystem, but unnecessary given the Group AI Platform exposes standard HTTP/REST APIs and would introduce a second language alongside TypeScript.

## Consequences

- Harness workers connect to Camunda 8 via `@camunda8/sdk`, supporting local Docker Compose execution first and remote Camunda 8 clusters later with minimal code changes.
- Static white-box quality gates can directly inspect Target Test Suite TypeScript code using the TypeScript Compiler API / ESLint in the same runtime.
