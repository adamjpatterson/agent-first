# Agent First development

This repository publishes a portable Agent Skills package. `SKILL.md` contains
its agent-facing workflow; `README.md` introduces it to human readers. Supporting
examples belong in `references/`. `agents/openai.yaml` is optional Codex metadata.

Keep the skill focused on an agent's ability to discover, operate, observe, and
recover application workflows. Preserve the user's product and scope. Do not
prescribe every transport, a particular framework, a GUI rewrite, or infrastructure
that the workflow does not need. Keep application behavior separate from its
presentation. Introduce constraints only where they change a meaningful decision.

Review instructions for practical use, not just frontmatter validity. Validate
Agent Skills metadata, relative links, examples, and the absence of scaffold
placeholders after edits. Use the skill-creator validator when available. No
build system or runtime dependencies are needed for this instruction-only package.

Maintain the README with plain, human-friendly prose. Attribute established
architecture and distinguish intended benefits from measured results. Keep dated
verification and future development notes in `dev/`, outside the public usage guide.

The skill version is `metadata.version` in SKILL.md. Use Git tags for milestones;
do not duplicate the version in prose. Commit focused changes with the Codex
co-author trailer when applicable. Check the remote before pushing. Do not create
GitHub Releases or ZIP packages unless requested.
