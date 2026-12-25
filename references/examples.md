# Application examples

Use these examples when an interface boundary or an exploratory walkthrough needs
clarification. Adapt the approach to the application's own objects and operations.

## A button represents an operation

Consider a document-export application with an **Export** button. Its underlying
operation might accept a document ID, output format, and destination. An agent
needs those inputs and the outcome, rather than the button's position or label.

The application could provide this status representation:

```json
{
  "document_id": "doc-42",
  "state": "draft",
  "operations": {
    "export": {
      "available": false,
      "reason": {
        "code": "document_not_validated",
        "message": "Validate the document before exporting it."
      }
    }
  }
}
```

This is one possible design, not a required schema. A documented status command
and a validation error may be sufficient for a small application. Capability
metadata becomes useful when callers need to choose among operations dynamically.

The GUI can use the same application decision to disable Export and explain why.
After validation, both a GUI click and a programmatic request invoke the same
export behavior. The application rechecks readiness on invocation because the
document may have changed since the caller inspected it.

A synchronous export can return the result directly. A long export can return an
operation ID, current status, and a way to retrieve the outcome. If the acknowledgement
is lost, a caller-supplied idempotency key or lookup by a client correlation ID
can help determine whether work already exists before submitting again. A
server-generated operation ID helps only after the caller receives it. Choose a
mechanism that fits the cost and consequences of duplicate exports.

This does not require an HTTP resource for every widget. A sorting control may
change only the presentation; it needs no domain operation. The boundary follows
application behavior and information needed by callers.

## Bootstrap Graph: different interfaces, shared behavior

[Bootstrap Graph](https://github.com/adamjpatterson/bootstrap-graph) runs a model
from a mutable Process graph. Its interfaces serve different workflows:

| Interface | Workflow |
| --- | --- |
| Direct CLI | Prepare an instance and run unattended work |
| Inspection commands | Read the saved graph, list runs, summarize outcomes, and filter events |
| HTTP/SSE API | Control a running Host and exchange messages without a browser |
| GUI | Explore graphs and manage instances through visual controls and conversation |

The GUI invokes the same Host entry point with an interaction channel. Direct CLI
runs return `unavailable` when the model requests human input. The GUI and API can
accept an answer through that channel. This keeps terminal output suitable for
pipelines while retaining conversation where it belongs.

A typical inspection sequence is:

```bash
set -o pipefail
bootstrap-graph runs --home .bootstrap --json | jq '.[] | {name, status, resumable}'
bootstrap-graph summary --home .bootstrap --json | jq '{api_attempts, failed_tools, last_outcome}'
bootstrap-graph events --home .bootstrap --event tool_result --json | jq 'select(.result.ok == false)'
```

These are application-specific examples; the skill does not depend on Bootstrap
Graph or `jq`. Its [Operator reference](https://github.com/adamjpatterson/bootstrap-graph/blob/main/docs/reference.md)
and [Host API reference](https://github.com/adamjpatterson/bootstrap-graph/blob/main/docs/api.md)
define the actual commands and routes.

Several details matter more than merely returning JSON:

- A queued message receives an ID; queuing does not start an idle instance.
- Starting a fresh cycle and resuming a paused conversation are distinct actions.
- A saved status does not prove that a process is still running.
- CLI inspection and execution resolve the same configured records directory.
- Tool filters follow recorded IDs instead of guessing which events are related
  from their position in a log.

These are examples of interface semantics that let a caller act and investigate.

## Bind work to inspected state and describe evidence limits

In a shared control panel, client A can inspect one instance while client B
selects another. A delayed action from A should carry the instance identity it
was intended for. Configuration saves can also carry the digest from the read
that produced the edit. A mismatch is a reason to refresh or resolve a conflict,
rather than apply an edit to whatever happens to be selected now.

Bootstrap Graph's Host API documents an instance header for this purpose and a
configuration digest for saves. Its event endpoint returns a bounded recent view;
the inspection CLI can read the saved journal in more detail. An agent reviewing
a long run needs to know which view it has before claiming it checked every event.

Model-controlled graph edits illustrate another boundary. The Host already knows
which revision it supplied for a request, so it can bind the edit to that revision
without asking the model to copy a long revision ID. The worker still checks for
conflicts. Removing redundant caller bookkeeping does not require removing the
underlying integrity check.

These distinctions also help experiments: a model's retained working state and
the Host's diagnostic history serve different purposes. Keep their access and
inclusion rules explicit so an investigation can identify the information the
model actually received.

## Explore a workflow before declaring it usable

For an application that submits background jobs, an exploratory session could be:

1. Read the setup and command help. Create a temporary workspace using the public
   initialization operation, and inspect what was created.
2. Submit a small job. Capture its ID from the response and use it to observe
   completion and retrieve the output.
3. Submit one invalid request. Check that the error identifies the problem and
   that no unintended job or output was created.
4. For a resumable workflow, interrupt a controlled job and use its documented
   status and recovery operations. Check whether work continued, paused, or failed,
   and whether recovery duplicated an effect.
5. Retrieve the result from a fresh client. Check what remains available after
   the original connection is gone.

Choose steps relevant to the product. A synchronous converter may need no job
registry or resume operation. A payment operation requires a different test
setup and authorization from a local file conversion.

During this walkthrough, record where you had to guess: an undocumented default,
an acknowledgement mistaken for completion, a resource ID missing from the result,
or an error that left you unable to choose a next step. Correct those obstacles
at the application interface. Preserve meaningful failures as regression cases.
