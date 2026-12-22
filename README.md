# Agent First

An agent skill for designing software that agents can use directly.

An agent should be able to discover what an application can do, perform a task,
inspect the outcome, and recover when something goes wrong. Agent First helps you
build those capabilities into the application, then connect a GUI to the same
underlying behavior.

That also lets a development agent use the application while building it. It can
try a workflow, encounter a problem, inspect what happened, and verify a fix
through the application's own interfaces.

## What this looks like

Imagine an **Export** button. A person sees the button and clicks it. An agent
needs access to the export operation: what it accepts, whether the document is
ready, and how to retrieve the result.

Both interfaces should use the same export behavior. The GUI presents it to a
person; a CLI or API makes it available to an agent.

| What the caller needs | A human interface | An agent interface |
| --- | --- | --- |
| Discover an operation | A button or menu | Command help, an API description, or capability metadata |
| Understand availability | A disabled button with an explanation | State and a reason the operation cannot proceed |
| Start work | A click | A command or request with explicit inputs |
| Follow progress | A status indicator | Queryable status or structured events |
| Inspect the outcome | A result view | A structured result with resource or operation IDs |
| Recover | Retry or Resume controls | Defined retry and recovery behavior |

The goal is to make the application's behavior accessible through interfaces
suited to each reader. It does not require an API endpoint for every widget.

## Install

With the [Skills CLI](https://skills.sh/docs/cli):

```bash
npx skills add adamjpatterson/agent-first
```

You can also ask your agent to install this repository using its skill installer,
or copy the `agent-first` directory into a supported skill location. Keep
`SKILL.md`, `references/`, and `LICENSE` together. The optional `agents/` directory
provides Codex UI metadata.

The skill contains instructions and examples. It has no runtime dependencies;
Node.js is needed only if you choose the `npx` installation method.

## Use it

For a new application:

```text
Use the agent-first skill to design and build a document converter. Make its conversion workflow usable through a documented programmatic interface, then build the GUI on the same application behavior.
```

For an existing project:

```text
Use the agent-first skill to review this application's CLI and API. Exercise a representative workflow in a temporary instance and fix concrete obstacles to agent use. Preserve the existing product and GUI.
```

For a smaller change:

```text
Use the agent-first skill to add this export feature. Make its inputs, availability, progress, result, and failure behavior accessible to programmatic callers as well as the GUI.
```

The skill adapts to the project. A small application may need only a good CLI.
A long-running service may need an API and events. Existing GUIs can stay while
the application gains or improves its programmatic interface.

## What the skill emphasizes

- **Shared behavior:** GUI controls and programmatic operations use the same
  application logic and consequential validation.
- **Discoverability:** Callers can find operations and understand their inputs,
  prerequisites, results, and errors.
- **Predictable interaction:** Results are structured, resource IDs are explicit,
  and unattended calls do not stop for unexpected terminal input.
- **Observability:** Callers can inspect state, follow work, and connect an
  operation to its outcome.
- **Recovery:** Acceptance, completion, retry, and resume have defined meanings.
- **Exploratory use:** The development agent uses public interfaces to discover
  problems, alongside writing and running regression tests.

The [skill instructions](SKILL.md) describe the method. The
[examples](references/examples.md) show an export operation, lessons from
[Bootstrap Graph](https://github.com/adamjpatterson/bootstrap-graph), and an
exploratory workflow.

## Design background

Agent First applies established ideas from API-first design, command-line
interfaces, and ports and adapters architecture to agents as application users.
Alistair Cockburn's [original ports and adapters description](https://alistair.cockburn.us/hexagonal-architecture)
explains how a GUI, a program, and automated tests can drive the same application.

The emphasis here is practical: give the development agent an interface it can
use to operate and investigate the software, then build the human experience
on those same capabilities. The skill uses the open
[Agent Skills format](https://agentskills.io/specification).

## License

[MIT](LICENSE).
