# ADR-0004: Resume workflows through trusted pending responses

- Status: Accepted (2026-08-26)

## Context

A workflow can wait durably at an Input Gate for the user's choice, and users answer in natural language as often as with an ordinal. An answer that reaches the ordinary Codex turn has neither the structured candidates nor the authority to resume the run. Giving the main model the underlying Signal tool would expose trusted fields and open a second path to state and side effects.

## Options

1. **The Engine stays the source of truth, a restricted Turn Router interprets the message, and a trusted Workflow Response Bridge builds and submits the Signal**
2. Offer ordinary Codex a `workflow_signal` tool that takes the account, target, run, revision and candidate identifiers — rejected: the model would handle trusted fields it must not be able to forge, and the tool contract of an existing thread is hard to update.
3. Adopt the OpenAI Agents SDK's RunState and human-in-the-loop as the resume runtime — rejected: it would be a second source of truth beside the Workflow Engine and would require moving the current App Server sessions.
4. Only extend the regular expressions and ordinal rules — rejected: they cannot reliably cover semantic choices such as "the group photo" or "not the ID photo", and ordinary conversation would still lack the structured context.

## Decision

We adopt **option 1**. The Workflow Engine is the only source of truth for Pending Requests, their revisions and resumption.

- **Interpretation**: the host projects redacted candidates for the current account and target. A deterministic fast path or the Turn Router returns only `respond(requestRef, choiceRefs[])`, `cancel(requestRef)`, `new_goal(goal)`, `clarify` or `ordinary_message`; the host keeps no list of cancel words, and `goal` is open natural language, not an intent enum.
- **Choosing**: for one, several or all candidates alike, the Turn Router lists the chosen `choiceRefs`. The host accepts only references it showed for that request, and takes the candidate values from the Engine.
- **Rebinding**: the Bridge reads the Engine again and rebinds each choice by stable resource identity, then submits the Signal with the current revision and values. Differences without meaning (field order, expiry, temporary handles, search rank) do not invalidate a choice.
- **Changed candidates**: a choice of one or some is unaffected by changes to the others. A choice of every candidate shown needs a new confirmation when the set has changed.
- **No side effect** happens when a chosen resource is gone or changed, or the request has expired, ended or been replaced. The host says what changed in plain language and shows the choices still valid, without internal terms such as revision.
- **New goal**: the account and target's old Pending Request is first marked `superseded`, then the message goes to the main Codex turn.
- **Presentation**: a prompt becomes the latest one shown only once the channel has accepted it. A bare ordinal refers to that prompt, and a repeated identical request shows it again instead of starting a run.
- Ordinary Codex may read a projection of the pending choice but never gets a Signal tool.

## Consequences

- Positive: natural-language choices and bare ordinals share one resume and idempotency boundary, and the model cannot forge an account, target, revision, path or effect identifier.
- Positive: an account and target keep at most one pending choice, and an independent new request is recognized without keywords or a business enum.
- Positive: only changes that affect the chosen resources or a choice of everything interrupt the user, who then gets an updated list to choose from.
- Positive: cancelling in natural language is a durable final state, not an empty choice or a deleted record.
- Negative: every turn that may answer a pending request costs a bounded projection and, when needed, one restricted model call, and the wording for ambiguous and expired cases must be maintained.
- Negative: the host cannot tell a wrong choice among the candidates shown from a right one. If the Turn Router leaves a candidate out when the user asked for all of them, the smaller set is submitted without an error.
- Neutral: an ambiguous message keeps the old request pending and asks, rather than guessing.
- Neutral: short references and bare ordinals remain a fast path through the same Bridge.

## Sources

- [Workflow runs](../specs/workflow-runs.md)
- `~/research/agent-workflow-signals/best-practices.md`
- ADR-0001 and ADR-0008
