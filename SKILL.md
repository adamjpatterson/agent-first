---
name: agent-first
description: Design and review applications so agents can discover capabilities, operate workflows, inspect results, and recover through programmatic interfaces. Use when creating an application, adding or improving a CLI or API, separating application behavior from a GUI, or investigating whether an agent can use the software effectively.
license: MIT
metadata:
  version: "0.1.1"
---

# Agent-first application design

Treat an agent as a user of the application. Make the requested workflows usable
through documented programmatic interfaces, and build human interfaces on the
same application behavior.

A useful acceptance question is: can an agent complete a representative workflow,
understand what happened, and recover from an interruption using the public
interface and its documentation?

## Start with a workflow

Identify the user's intended outcome, the relevant objects and states, and the
operations needed to reach it. For an existing application, inspect its interfaces
and follow one real workflow before proposing a redesign. Distinguish missing
capabilities from capabilities that are merely difficult to discover or use.

Choose the smallest suitable programmatic interface. A library API or CLI may be
enough; a service may need HTTP, messaging, or streaming. Add interfaces where
they serve a workflow. Preserve the user's product, deployment choices, and scope.

## Expose application capabilities

Describe operations in terms of the application: initialize an instance, start a
run, inspect an outcome. A GUI button presents one of these capabilities. Give
programmatic callers access to the operation, its inputs, prerequisites, and
outcome without requiring them to reproduce clicks or infer visual state.

Use one application-level implementation for consequential validation and state
transitions. CLI commands, API handlers, and GUI controls should call it. A disabled
button can explain availability, but the application must check prerequisites
again when the operation is invoked. Return a useful reason when it cannot proceed.

Keep interface-specific tasks appropriate to their readers. A GUI can arrange
panels while a CLI filters events; both should expose the application information
needed for their supported workflows. Prefer a narrow correction to a wholesale
rewrite when adapting existing software.

## Make interaction predictable

- Provide discoverable operations and documented inputs, defaults, results, and
  errors. Help and schemas should describe the interface that actually exists.
- Give resources and operations stable identifiers. Return identifiers directly
  so callers can refer to results without parsing labels or filenames.
- Separate queries from mutations. Reading status or records should not start
  work, repair inputs, or require credentials for an unrelated external service.
- Provide structured results. For a CLI, support JSON results, JSON Lines for
  event streams, meaningful exit codes, and diagnostics separate from data.
  Keep machine-readable output free of terminal prompts and decorative prose.
- Let unattended calls complete or report that input is unavailable. If a task
  requires conversation, offer an explicit interaction channel with request IDs,
  delivery semantics, and defined timeout behavior.
- State what an acknowledgement establishes: accepted, queued, running, paused,
  completed, or failed. Acceptance of a long-running operation is not completion.
- Define retry behavior where effects matter. On an uncertain mutation outcome,
  let callers query its identity and status; make repetition safe where practical.
  Distinguish resuming existing work from starting new work.

When selection or state can change between inspection and invocation, bind the
operation to the resource and revision the caller actually inspected. A GUI's
current selection is not enough for another client or a delayed request. Use
explicit resource IDs and a revision or digest where stale state matters; reject
a mismatch with a way to read current state rather than silently applying it to
another resource. Let the application manage bookkeeping that a caller need not
copy, while retaining the conflict checks at the execution boundary.

## Make outcomes inspectable

Expose enough current state and execution evidence to explain what happened.
For long-running work, define what happens when the initiating client disconnects.
When work continues, make its status and results retrievable from a fresh client.
Correlate requests, operations, events, and results with IDs.
Distinguish a live status observation from the last status saved in a record.

Support useful filtering or pagination as evidence grows. Expose actual request
and result data where needed for diagnosis, with credentials and other protected
information excluded. Give callers a documented recovery path for failure,
partial completion, cancellation, or interruption as applicable to the task.

Make evidence limits visible. If a query returns only recent events, a truncated
result, or a summary, explain that scope and provide a way to retrieve the detail
needed for the workflow. Do not let a caller mistake an empty filtered view for
proof that nothing happened. Keep complete diagnostic records separate from the
state the application intentionally supplies to its model or worker.

Keep authorization and ownership checks in the application boundary shared by
all interfaces. An agent-facing interface uses the same permission model as
other callers; adding one does not authorize new external effects.

## Use the application while developing it

Exercise a representative workflow through its documented interface in a
controlled instance. Start from documented setup, perform the operation, inspect
its result, and try a relevant failure or recovery path. Use the interface as a
caller would, rather than silently editing internal storage to make it work.
Inspect implementation details when diagnosing a problem, and verify the fix
through the public interface again.

Separate exploratory use from regression tests. Explore to discover missing
operations, confusing state, or insufficient evidence; add focused tests for
consequential behavior and demonstrated defects. Use fixtures or controlled
substitutes for costly or external effects, and report that substitution.

When a GUI is part of the task, check its presentation and interaction in a
browser as well. Programmatic usability does not establish visual usability.

For concrete examples, read [references/examples.md](references/examples.md)
when choosing interface boundaries or planning an exploratory walkthrough.

## Finish with evidence

Summarize the capabilities exposed, the workflow actually exercised, and any
remaining obstacle to use. Distinguish verified behavior from proposed behavior.
Leave the application with a documented way for its next caller to continue.
