<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/profile-header-mobile-dark.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/profile-header-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header-light.svg">
  <img width="100%" src="./assets/profile-header-light.svg" alt="lyfmt - backend systems and agent runtimes">
</picture>

<p align="center">
  <strong>University student turning agent ideas into inspectable, stateful systems.</strong><br>
  Working on coding agents, role-playing runtimes, and source-grounded knowledge tools.
</p>

## Building now

### [ly-pi](https://github.com/lyfmt/lypi)

A local Java coding agent designed for long-running codebase work. Append-only sessions preserve branching history, while contract-driven modules keep models, tools, permissions, subagents, memory, and the terminal UI replaceable.

`Java 21` `Spring Boot` `JLine` `JSONL` `Maven`

[Architecture](https://github.com/lyfmt/lypi/blob/master/README.md#%E6%9E%B6%E6%9E%84%E6%A6%82%E8%A7%88) | [CI](https://github.com/lyfmt/lypi/actions/workflows/ci.yml)

### [rp4pi](https://github.com/lyfmt/rp4pi)

A modular role-playing runtime built on [Pi](https://github.com/earendil-works/pi) that keeps storytelling and state transitions separate. World packs compose GM decisions, Writer output, deterministic SQLite state, character agents, snapshots, and optional long-term memory.

`TypeScript` `Node.js` `SQLite` `OpenViking`

[Design notes](https://github.com/lyfmt/rp4pi/blob/main/docs/design/project-control-plane.md) | [CI](https://github.com/lyfmt/rp4pi/actions/workflows/ci.yml)

## Experiments

- **[liiy-llm-wiki](https://github.com/lyfmt/liiy-llm-wiki)** - A local-first knowledge agent that keeps model output grounded in traceable source material. `TypeScript` `Node.js`
- **[gemini-for-claude-code](https://github.com/lyfmt/gemini-for-claude-code)** - A Claude Code plugin for scheduled Gemini jobs and bounded tool-driven code generation. `JavaScript` `Shell`
- **[liiy-filePlatform](https://github.com/lyfmt/liiy-filePlatform)** - A database-free file relay with expiring uploads and a single-binary deployment. `Go`

## What I optimize for

> My recurring design question: what must remain inspectable when the model, provider, process, or interface changes?

- **Recoverability.** Append-only history should make work safe to branch and resume.
- **Explicit boundaries.** Tools, permissions, and state transitions should stay visible and auditable.
- **Replaceable edges.** Models, interfaces, and storage should sit behind stable contracts.
- **Grounded memory.** Durable knowledge should lead back to sources, not preserve generated summaries alone.

## Toolbox

- **Primary languages:** `Java` `TypeScript`
- **Runtime and data:** `Spring Boot` `Node.js` `SQLite` `JSONL` `JLine`
- **Also using:** `Go` `Python` `Shell` `Maven` `npm` `GitHub Actions`

<p align="center">
  <a href="mailto:gailongya@gmail.com">Email</a>
  &nbsp;/&nbsp;
  <a href="https://github.com/lyfmt?tab=repositories">Repositories</a>
</p>
