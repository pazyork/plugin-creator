# Plugin Creator

`plugin-creator` is an English-first Agent Skill for building, reviewing, and debugging OpenClaw plugins.

It is designed to help users understand not only the SDK details, but also the design philosophy behind:

- hooks
- tools
- skills
- slash commands
- plugin structure
- validation before install
- failure handling and debugging

## What this skill is for

Use `plugin-creator` when you need to:

- create a new OpenClaw plugin
- redesign or split an existing plugin
- decide whether a feature belongs in a hook, tool, skill, or command
- write `openclaw.plugin.json`
- validate a plugin before installation
- debug why a plugin loads but is not usable at runtime

## Why this repository exists

Many plugin guides explain *how* to register a tool or command, but do not explain *why* a feature should live in one mechanism instead of another.

This repository tries to close that gap.

The skill teaches:

- the mental model for hooks vs tools vs skills vs slash commands
- how to decompose user needs into the smallest correct plugin boundary
- how to verify manifest, registration, runtime, and surface behavior separately
- how to handle abnormal cases instead of designing only for the happy path

## Repository layout

```text
.
├── README.md
├── SKILL.md
└── references/
    ├── example-map.md
    ├── hooks-and-events.md
    ├── official-docs.md
    ├── pitfalls-and-debugging.md
    ├── plugin-layout-and-registration.md
    ├── testing-and-workflow.md
    └── observability-lab-source/
```

## Highlights

- English-first documentation
- Search-friendly wording for plugin, hook, tool, skill, and slash command workflows
- Pre-install validation guidance
- In-repo example map and bundled example plugin snapshot
- Practical debugging and failure-handling guidance

## Recommended description

If you want a short GitHub repository description, use:

> Build and debug OpenClaw plugins, hooks, tools, skills, and slash commands.

## Related OpenClaw docs

- `https://docs.openclaw.ai/plugins/building-plugins`
- `https://docs.openclaw.ai/plugins/sdk-overview`
- `https://docs.openclaw.ai/plugins/manifest`
- `https://docs.openclaw.ai/tools/plugin`
- `https://docs.openclaw.ai/tools/skills`
- `https://docs.openclaw.ai/tools/slash-commands`
- `https://docs.openclaw.ai/automation/hooks`
