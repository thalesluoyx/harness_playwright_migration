# Limit Camunda 8 Orchestration to the Outer Loop

We decided to model only the Outer Loop in Camunda 8 BPMN and execute each Inner Loop inside a single External Job Worker hosting one continuous agent session. This preserves short-term working memory across edit–run–inspect–fix cycles, leverages the native tool-calling autonomy of local and cloud coding agents (such as OpenCode), and avoids serializing large DOM/conversation payloads into Zeebe process variables.

## Considered Options

- **Model both Outer and Inner Loops in BPMN**: Explicit BPMN nodes for each edit/test/retry iteration give fine-grained workflow visibility, but cause process state explosion, force expensive context serialization across workers, and strip coding agents of their native ReAct autonomy.

## Consequences

- Long-running Inner Loop workers must configure appropriate Zeebe job lock timeouts and bounded iteration/token budgets.
- Real-time Inner Loop visibility for the Dashboard is provided by structured progress events emitted by the worker rather than Camunda BPMN state transitions.
- Context isolation between development and verification is enforced naturally at the Outer Loop boundary by dispatching separate Job Workers for Dev and Verifier agents.
