# Development notes

This directory is agent-maintained development context. Human-facing usage lives
in the root README; standing maintenance instructions are in AGENTS.md.

## Initial scope

One portable skill, a conditional examples reference, optional Codex UI metadata,
and MIT licensing. The package supports new application work and focused reviews
of existing interfaces. It does not depend on Bootstrap Graph, a programming
language, a transport, or another skill.

The acceptance question is whether an agent can complete, inspect, and recover a
representative workflow through documented application interfaces. A formal test
pass alone does not establish that usability. A GUI remains subject to visual
and interaction checks.

## Review priorities

Use real application work to look for ambiguous guidance, needless architectural
expansion, or missing operational semantics. Refine narrowly when a demonstrated
case warrants it. Keep examples illustrative rather than turning each observed
failure into a universal requirement. Avoid popularity or novelty claims without
relevant evidence.

## Initial validation — 2026-12-21

The skill-creator validator passed. Checked frontmatter, version metadata, Codex
UI metadata, relative links, Markdown fences, whitespace, and scaffold removal.
The standard Skills CLI discovered exactly one `agent-first` skill from the local
repository using `add --list`. Discovery ran in a temporary directory with
telemetry disabled and did not install into any existing project.

Reviewed the method against the concrete CLI/API lessons from Bootstrap Graph,
including configured record paths, correlated events, unavailable terminal input,
and explicit resume semantics. This was an editorial and packaging review, not
an independent agent trial or a measurement of improved development outcomes.
Use the skill on subsequent application work to assess its behavioral usefulness.
