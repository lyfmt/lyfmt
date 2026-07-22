<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/profile-header-mobile-dark.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/profile-header-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header-light.svg">
  <img width="100%" src="./assets/profile-header-light.svg" alt="lyfmt - backend systems and agent runtimes">
</picture>

<p align="center">
  <strong>University student building backend systems and AI agent infrastructure.</strong><br>
  Interested in the engineering around the model: sessions, tools, permissions, state, and memory.
</p>

## Selected work

### [ly-pi](https://github.com/lyfmt/lypi)

A local coding agent built in Java. It combines append-only sessions, context budgeting, multi-provider streaming, auditable tool execution, permission modes, subagents, long-term memory, and a native terminal UI.

`Java 21` `Spring Boot` `JLine` `JSONL` `Maven`

### [rp4pi](https://github.com/lyfmt/rp4pi)

A modular role-playing runtime built on [Pi](https://github.com/earendil-works/pi). Replaceable world packs connect GM adjudication, Writer output, deterministic SQLite state, snapshots, character agents, and optional long-term memory.

`TypeScript` `Node.js` `SQLite` `OpenViking`

## More experiments

| Project | What it explores | Stack |
| --- | --- | --- |
| [liiy-llm-wiki](https://github.com/lyfmt/liiy-llm-wiki) | A local-first knowledge agent that keeps model output grounded in traceable source material. | TypeScript, Node.js |
| [gemini-for-claude-code](https://github.com/lyfmt/gemini-for-claude-code) | A Claude Code plugin for scheduled Gemini jobs and bounded tool-driven code generation. | JavaScript, Shell |
| [liiy-filePlatform](https://github.com/lyfmt/liiy-filePlatform) | A small, database-free file relay with expiring uploads and a single-binary deployment. | Go |

## How I build

- **Recoverable by default** - history should be append-only, inspectable, and safe to branch.
- **Explicit at the boundaries** - tools, permissions, state transitions, and provider differences should stay visible.
- **Small core, replaceable edges** - runtimes should depend on contracts instead of one model, interface, or storage layer.
- **Grounded memory** - durable knowledge should lead back to sources, not just preserve generated summaries.

## Toolbox

| Languages | Runtime and storage | Engineering |
| --- | --- | --- |
| Java, TypeScript, Go, Python | Spring Boot, Node.js, SQLite, JSONL | Git, Maven, npm, GitHub Actions |

<p align="center">
  <a href="mailto:gailongya@gmail.com">Email</a>
  &nbsp;/&nbsp;
  <a href="https://github.com/lyfmt?tab=repositories">Repositories</a>
</p>
