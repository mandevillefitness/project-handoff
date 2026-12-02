# Project Handoff

Project Handoff helps a fresh AI session pick up a project from its current files. It captures what you decided, what you verified, and what to do next. When the handoff gets old, the skill checks it against the project's current decisions before continuing.

It was inspired by the way Jack Mandeville organizes ongoing work in JackBrain. The skill is free under the MIT license and works with your existing project documents. It has no scripts, service accounts, or additional dependencies.

## Install

Download or clone this repository. From its root, copy the skill folder to the location for your agent. If you already have a skill named `project-handoff`, check its contents before replacing it.

**Claude Code**

```sh
mkdir -p ~/.claude/skills
cp -R skills/project-handoff ~/.claude/skills/
```

**Codex**

```sh
mkdir -p ~/.agents/skills
cp -R skills/project-handoff ~/.agents/skills/
```

For a shared project install, copy that same folder into `.claude/skills/` for Claude Code or `.agents/skills/` for Codex at the project root.

## Use it

From your project, start with one of these prompts. In Claude Code, use `/project-handoff`. In Codex, use `$project-handoff`.

```text
Capture a handoff for the export work. Include the checks we actually ran,
anything still open, and the first action for the next session.
```

```text
Resume from HANDOFF.md. Check it against the current project files first,
then continue with the first action that is still in scope.
```

Try the [Trail Log example](examples/trail-log/PROJECT.md). Ask for a status-only review of its [old handoff](examples/trail-log/HANDOFF.md) and compare the response with the [worked result](examples/trail-log/EXPECTED.md).

## Contribute

If the skill reads the wrong source or makes a handoff harder to use, open an issue with a minimal example and the behavior you expected. Use fictional or redacted project material. Pull requests that fix the instructions or add a reproducible example are welcome.

[MIT license](LICENSE) · [Agent Skills specification](https://agentskills.io/specification)
