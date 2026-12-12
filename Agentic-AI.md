# Agentic AI in Spin the Web

The current implementation includes an optional Studio assistant (backed by
local/remote Ollama or the Gemini Interactions API), a read-only `ai_agent`
role, and the `stw.agent.v1` structured render contract for HTTP Basic Auth
agent blueprints and peer portal discovery.

## The `ai_agent` role

`ai_agent` is an exclusive predefined role for accounts used by AI agents. It
cannot be combined with other roles, does not imply `user`, and is independent
of `ALLOW_AI`. Only LeadDeveloper or root can assign it. Through the WBOL API,
an agent can read, but not change, the structure, names, slugs, and JSON
metadata of elements whose `ai_agent` visibility is true. Over HTTP Basic Auth
on portal routes, an `ai_agent` session receives a zero-live-data `stw.agent.v1`
JSON blueprint of RBV-visible structure, governance metadata, WBLL scaffolding,
and inferred connector schemas. Grant that visibility only where agents should
have access.

## Current use: the Studio Assistant

The optional Spin the Web Assistant helps developers inspect and propose
changes to a running Webbase. It supports a local or configured Ollama host
and, when `GEMINI_API_KEY` is configured and cloud use is permitted by
governance/policy settings (`STW_ASSISTANT_CLOUD_OK`, `STW_ASSISTANT_MAX_CLOUD_PRIVACY`),
the Gemini Interactions API v1. The assistant service itself has no direct access
to Webbase files and cannot apply changes.

A developer selects an element and explicitly consents to sharing its context
before asking a question or requesting an edit. The model can propose updates
to an existing element (including `name`, `slug`, `metadata`, `query`,
`layout`, `params`, `cssClass`, or `targetUuid`) as well as multi-element
`creates` (`Area`, `Page`, `Content`) under an existing parent. Webspinner
validates the proposal, checks that the source has not changed, and shows the
proposed changes for review. Only the developer's explicit **Apply proposal**
action applies them.

The assistant does not execute generated queries. However, an applied query or
layout can run later as part of normal portal rendering, so generated changes
still need careful review. The feature is optional and requires both developer
access and `ALLOW_AI=true`. See the [Assistant setup guide](https://github.com/spintheweb/assistant).

Webspinner reports each review decision back to the assistant service:
**Apply proposal** records the proposal as accepted, and a new exchange that
supersedes a pending proposal records it as rejected. The service keeps this
interaction log locally for curating assistant training material; failures to
report feedback never affect the editing flow.

## The architectural direction

WBOL gives portals a structured, machine-readable model of their areas, pages,
content, metadata, and connections to services. That structure can provide
agents with better grounding than rendered HTML alone. A future agent access
mode could connect the human-facing result with the WBOL elements and metadata
that produced it, along with relevant context such as language, request
parameters, and applicable access rules.

This structured render contract (`stw.agent.v1`, now implemented for `ai_agent`
HTTP Basic Auth requests and peer blueprints under `/wbol/agent-peers`) helps
an agent explain and ground its work, rather than reason from a flattened page
alone, without bypassing authorization or disclosing live data or secrets.

The longer-term direction includes contextual copilots, natural-language
requests mapped to defined actions, retrieval and reasoning grounded in portal
content, and eventual communication between portals. Agents should collaborate
with users and developers; WBOL and WBLL remain the foundation rather than
being replaced by a model. These ideas are exploratory, not a delivery
commitment.

## Principles for using AI

- **Keep authority in the runtime.** A model's response is not authorization.
  Webspinner must enforce the user's roles and permissions for every read or
  action; prompts and model instructions are not a security boundary.
- **Minimize and disclose context.** Share only information needed for a task,
  make sharing explicit, and do not send confidential portal data to an
  unapproved model or service.
- **Use bounded, reviewable actions.** Prefer structured proposals and
  allowlisted operations over unrestricted access to files, connectors,
  queries, or commands. Validate proposals before applying them and make
  consequential changes reviewable.
- **Treat generated artifacts as untrusted.** Review and test AI-produced code,
  WBOL, WBLL, and queries. A syntactically valid proposal can still be wrong,
  unsafe, or inconsistent with the business process.
- **Preserve human responsibility.** AI can assist with exploration, drafting,
  and routine work, but project contributors remain responsible for decisions,
  changes, and their effects.

These principles apply both to the current Studio Assistant and to future
agentic features. Any broader agent access should be introduced with explicit
capabilities, authorization, privacy controls, and auditable behavior.
