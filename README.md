# MCP Tool Manager

Tool & MCP manager for Spec-444 §3: syncs `tool_bindings`/`mcp_servers` from a bootstrap YAML, lists servers/tools, tracks auth scopes and health; exposes tools to agents.\n\nRun: `python src/mcp_manager.py --port 8092`

Spec repos: agent-profile-management (Spec-443) · agent-bootstrap-management (Spec-444) · agent-discovery-card (Spec-445) · docs: agent-standard-docs · conformance: agent-conformance
License: Apache-2.0

## Trust model alignment

Trust in Agentic Operations is a contextual, time-bounded, evidence-dependent and revocable decision — not a permanent property of an agent. This service implements the **Capability and Policy** aspect of the [Agentic Operations Trust Model](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md): tool/MCP bindings and authorization scopes express bounded, resource-specific *potential* authority — never broad standing privilege. A binding states what the agent could invoke; contextual policy evaluation decides what it may invoke now. Binding invariant: **Least Authority**.

Org-level definition: the [trust model section of the organization profile](https://github.com/Agentic-Operation#the-agentic-operations-trust-model) · [AO-TM-001](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md).
