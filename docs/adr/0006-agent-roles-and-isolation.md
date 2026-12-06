# Separate Planner, Dev, and Verifier Agents with Four-Layer Hard Isolation

We decided to split agent responsibilities into three distinct roles—Planner, Dev, and Verifier—and enforce hard architectural isolation between Dev and Verifier rather than relying on prompt instructions. The Outer Loop invokes Dev and Verifier as separate Camunda 8 Job Workers with fresh sessions, zero shared conversation memory (Verifier receives only objective artifacts: legacy source, migrated diff, static gate output, and Playwright Trace summary), read-only runtime permissions for Verifier, and optional heterogeneous model/temperature configuration.

## Considered Options

- **Single self-reviewing agent**: Simpler to wire, but vulnerable to confirmation bias and context contamination where the agent rationalizes its own shortcuts or weakened assertions.
- **Prompt-only role switching inside one session**: Still leaks Dev's reasoning history into the verification step.

## Consequences

- Authoritative Verification Gate checks (static AST gate, multi-run black-box baseline execution, and Verifier semantic audit) live exclusively in the Outer Loop; Dev may run static checks and single-run tests inside the Inner Loop only as shift-left self-checks.
- Structured rejection payloads from Verifier are passed back through Camunda variables to start a fresh Dev retry or escalate to human review once retries are exhausted.
