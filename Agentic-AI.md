# Agentic AI in Spin the Web

The current implementation is an optional local Studio assistant and a
read-only `ai_agent` role. Broader agent access to structured portals is
exploratory and is not implemented.

## The `ai_agent` role

`ai_agent` is a predefined role for accounts used by AI agents. It implies
`user` and is independent of `ALLOW_AI`. Only LeadDeveloper or root can assign
it. Through the WBOL API, an agent can read, but not change, the structure,
names, slugs, and JSON metadata of elements whose `ai_agent` visibility is
true. Grant that visibility only where agents should have access.

## Current use: the Studio Assistant

The optional Spin the Web Assistant helps developers inspect and propose
changes to a running Webbase. It uses a local Ollama model.
For this integration, inference is local and Ollama's cloud features must be
disabled. The assistant service itself has no access to Webbase files and
cannot apply changes.

A developer selects an element and explicitly consents to sharing its context
before asking a question or requesting an edit. The model can propose a limited
set of changes to that existing element: its name, slug or JSON metadata,
or a content's query or localized layout. Webspinner validates
the proposal, checks that the source has not changed, and shows the proposed
changes for review. Only the developer's explicit **Apply proposal** action
applies them.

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

This structured render contract would help an agent explain and ground its
work, rather than reason from a flattened page alone. It must not bypass
authorization or disclose information the requesting user cannot access. A
general-purpose agent access mode and render contract are not currently
implemented.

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
