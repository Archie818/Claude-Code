# Claude Code Architecture Guide

[中文版本](./ARCHITECTURE.zh-CN.md) | [README (EN)](./README.md) | [README（中文）](./README.zh-CN.md)

This document is a deeper architecture guide for programmers and AI agents reading this source snapshot.

It is based on the code currently present in this repository. Because this snapshot does not include the full top-level project metadata, some operational details such as exact build commands, packaging, and release flow are intentionally not documented as facts.

## 1. Scope And Reading Model

The safest way to understand this repository is to treat it as a layered application runtime, not as a flat CLI.

At a high level, Claude Code looks like this:

1. Entry points bootstrap the process and select a runtime mode.
2. Commands define user-visible actions and command routing.
3. The conversation engine manages turns, messages, tools, and model interaction.
4. Tools provide concrete capabilities such as shell, file, web, and agent execution.
5. Tasks model longer-lived work that may outlive a single synchronous tool call.
6. App state and UI components drive the interactive terminal experience.
7. Services, bridge modules, and MCP integration connect the runtime to external systems.

If you keep those seven layers separate while reading, the code becomes much easier to navigate.

## 2. Source Snapshot Constraints

This snapshot clearly contains the main `src/` tree, but it does not currently expose:

- a top-level `package.json`
- dependency lockfiles
- obvious build or test scripts
- a complete release layout

That means:

- the architecture is readable
- many responsibilities are inferable from the source
- but build and distribution assumptions should be treated carefully

For documentation and reverse-engineering, this is still enough to understand the major design patterns.

## 3. Top-Level System Map

These files are the most useful anchors:

- `src/main.tsx`: main CLI bootstrap, command-line parsing, mode dispatch
- `src/entrypoints/cli.tsx`: lightweight bootstrap path and special fast paths
- `src/commands.ts`: command registry
- `src/QueryEngine.ts`: multi-turn conversation/session engine
- `src/query.ts`: lower-level query loop and model/tool orchestration
- `src/Tool.ts`: tool contracts and tool execution context types
- `src/tools.ts`: tool registry
- `src/Task.ts`: task contracts and task state model
- `src/tasks.ts`: task registry
- `src/state/AppStateStore.ts`: shape of interactive application state
- `src/entrypoints/mcp.ts`: MCP server entrypoint

Read these first before diving into any subsystem-specific implementation.

## 4. Layer 1: Process Entry Points

### CLI bootstrap

The CLI path is centered around `src/main.tsx`, with bootstrapping logic also in `src/entrypoints/cli.tsx`.

The source shows a startup design with two goals:

- support many execution modes
- keep common startup paths fast

Examples visible in the code include:

- fast-path handling for `--version`
- dedicated dispatch for bridge, daemon, background session, and template paths
- deferred imports to avoid loading the whole app on every invocation

This means Claude Code is structured less like a single monolithic binary entry function and more like a mode router.

### Runtime modes

From the visible code, the runtime can branch into several modes:

- normal interactive CLI session
- non-interactive / print-style flows
- MCP server mode
- remote / bridge related flows
- daemon or session-management flows

This is important because not every subsystem is active in every mode. When reading a module, always ask which runtime mode owns it.

## 5. Layer 2: Commands

### What commands are

Commands are the user-facing action vocabulary of Claude Code. They are aggregated in `src/commands.ts` and implemented under `src/commands/`.

Conceptually, commands do not represent the full execution engine. Instead, they sit above the engine and determine:

- how user intent is recognized
- which local flow or prompt-based flow should run
- what UI or action should be triggered

### Why commands matter

The command registry is one of the fastest ways to understand product surface area:

- auth and onboarding
- review workflows
- config and settings
- plugin and MCP management
- remote environment support
- reporting and analysis features

For architecture study, commands answer the question: "What entry actions does the app expose?"

## 6. Layer 3: Conversation And Query Engine

### QueryEngine: the session owner

`src/QueryEngine.ts` describes itself clearly: one `QueryEngine` per conversation, with state persisted across turns.

Responsibilities visible from the type and implementation include:

- storing mutable conversation messages
- keeping file-read cache and usage accounting
- handling abort control
- carrying permission denial tracking
- coordinating per-turn submission through `submitMessage()`
- rebuilding or passing the context needed by tools and model calls

This is the best place to understand how Claude Code thinks of a "conversation" as an object.

### query.ts: the turn execution loop

`src/query.ts` sits below `QueryEngine` and handles the lower-level loop for a single turn or turn sequence.

Important concerns visible in the file include:

- model request/response flow
- message normalization
- tool use and tool result handling
- auto-compact and reactive compact behavior
- token pressure and max-output recovery
- hook execution
- command lifecycle notifications

In practice:

- `QueryEngine` owns the session
- `query.ts` owns the iterative execution loop within that session

That separation is useful and intentional.

## 7. Layer 4: Tool System

### Tool abstraction

The central tool contract is defined in `src/Tool.ts`.

The key architectural idea is that a tool call is not just "run some function." A tool executes inside a rich `ToolUseContext` that carries:

- the current command set
- the current tool set
- app state getters and setters
- MCP clients and resources
- model/runtime options
- notification hooks
- elicitation hooks
- file-state cache
- permission context and related control paths

This is a strong signal that tools are first-class runtime citizens, not utility helpers.

### Tool registry

The actual tool list is assembled in `src/tools.ts`. The code shows:

- a base tool list
- feature-gated tool inclusion
- environment-sensitive inclusion
- default preset calculation

Examples include:

- `BashTool`
- file read/write/edit tools
- notebook editing
- web fetch/search
- task output and task control tools
- skill and agent tools
- MCP-related helpers

The architecture pattern here is "registry + capability contract + runtime context."

### Why this matters

When analyzing behavior, many user-visible outcomes are not implemented in commands alone. A lot of the real power lives in the tool layer.

For both humans and AI agents, if a feature seems action-oriented, look in `src/tools/` before assuming it is a pure command feature.

## 8. Layer 5: Task System

### Task abstraction

The task model is defined in `src/Task.ts`.

Tasks are distinct from tools:

- tools are capability invocations
- tasks are longer-lived units of work with lifecycle and persistence concerns

The visible task state includes:

- type
- status
- description
- start and end timing
- output file path and output offset
- notification status

Task status can move through:

- `pending`
- `running`
- `completed`
- `failed`
- `killed`

### Task registry

`src/tasks.ts` registers the available task implementations.

Visible task types include:

- `local_bash`
- `local_agent`
- `remote_agent`
- `dream`
- feature-gated workflow or monitoring tasks

This suggests a runtime that can manage both immediate execution and background or delegated execution.

### Mental model

If a tool is "do something now," a task is often "track and manage this unit of work over time."

That distinction helps a lot when reading code involving agents, background work, or task output files.

## 9. Layer 6: Interactive State And UI

### App state

The interactive app state shape lives in `src/state/AppStateStore.ts`, and React-based provider wiring exists in `src/state/AppState.tsx`.

The state model is broad. From the visible types, it includes areas such as:

- settings and model choice
- messages and interaction state
- speculation state
- MCP clients, resources, and commands
- plugin state
- agent definitions
- file history and attribution state
- todos
- notifications and elicitation queues
- thinking state
- session hooks
- bridge, tmux, browser, and other mode-specific UI state

This indicates that the terminal UI is not a thin renderer. It is a stateful application shell.

### Components

The `src/components/` directory is large and includes many interactive views, dialogs, and status widgets.

That suggests:

- the REPL experience is heavily UI-driven
- operational state is surfaced continuously
- command-line interaction and application-state rendering are tightly integrated

For UI behavior questions, inspect `src/components/`, `src/state/`, and the related hooks/context directories together.

## 10. Layer 7: Services And Infrastructure

The `src/services/` and `src/utils/` trees hold much of the operational backbone.

From the visible imports and directory names, these layers cover areas such as:

- API access and retry logic
- analytics and telemetry
- compacting and context management
- file-state and session storage
- auth and secure storage
- settings and policy limits
- model selection
- plugin loading
- memory attachment and prompt building
- shell and sandbox utilities

This code is where much of the non-UI complexity lives.

### Important architectural consequence

You should not expect business logic to live only in `commands/` or `tools/`.

Much of the real orchestration happens in:

- `src/services/`
- `src/utils/`
- `src/query.ts`
- `src/QueryEngine.ts`

## 11. Remote, Bridge, And Session Interop

The `src/bridge/` tree is large enough to be treated as a major subsystem.

From the file names and constants, it appears responsible for:

- remote control or bridge plumbing
- bridge enablement and configuration
- inbound/outbound messaging
- remote session handling
- session ID compatibility and URL generation
- trusted device workflows

`src/constants/product.ts` also shows product URL and remote session URL construction logic.

Architecturally, this means Claude Code is designed not only as a local terminal tool, but also as a system that can interact with remote session surfaces and companion clients.

## 12. MCP As An External Interface

`src/entrypoints/mcp.ts` is especially important because it exposes Claude Code capabilities as an MCP server.

Visible behavior includes:

- listing tools
- validating tool inputs
- executing tool calls through the internal tool runtime
- serializing results back over stdio transport

This is a strong architectural seam:

- internally, Claude Code has its own command/tool/task runtime
- externally, MCP can act as a compatibility layer for other clients

For AI agents studying reuse or interoperability, this is one of the most valuable files in the repository.

## 13. Safety, Permissions, And Policy

Permissions are not bolted on. They are deeply embedded in the runtime model.

Evidence for that appears in:

- `ToolPermissionContext` in `src/Tool.ts`
- permission-related state in app state
- permission and policy imports across startup and execution code
- tool execution paths that accept permission callbacks or checking functions

This implies a few design principles:

- tool execution is policy-aware
- runtime mode changes permission behavior
- some agents or background tasks must avoid interactive permission prompts
- safety is modeled as runtime state, not just UI decoration

When analyzing any execution path, always ask:

- what permission mode is active?
- can this path show UI?
- is this path interactive, headless, local, or remote?

## 14. Feature Flags And Product Variants

The code uses `feature('...')` checks in many places.

That usually means:

- multiple product variants are compiled from related code
- some modules are eliminated from specific builds
- architecture can differ depending on enabled features

This matters when reasoning about "why a module exists but seems unreachable." In this codebase, it may be gated out in some builds rather than being dead code in the usual sense.

## 15. End-To-End Request Flow

A simplified request lifecycle looks like this:

1. The process starts through a CLI or entrypoint module.
2. Startup logic selects the runtime mode and initializes config/auth/policy state.
3. Commands and tools are assembled for the session.
4. Interactive app state is created if the runtime includes UI.
5. A user message or command enters the session.
6. `QueryEngine` prepares the turn and session-scoped execution context.
7. `query.ts` runs the streaming/query loop.
8. The model emits content and possibly tool-use requests.
9. Tool calls execute through the internal tool contract and permission model.
10. Results are fed back into the message stream.
11. UI state, task state, and session state are updated.
12. The turn either completes, compacts, retries, or continues into another iteration.

This flow is the single best mental model for understanding how the pieces connect.

## 16. How Programmers Should Read This Repository

For human readers, a useful progression is:

1. Read the entrypoints and registries first.
2. Understand the core abstractions: command, tool, task, app state, query engine.
3. Follow one concrete user flow end to end.
4. Only then dive into subsystem internals such as bridge, MCP, or plugins.

Recommended order:

1. `src/main.tsx`
2. `src/commands.ts`
3. `src/Tool.ts`
4. `src/tools.ts`
5. `src/Task.ts`
6. `src/tasks.ts`
7. `src/QueryEngine.ts`
8. `src/query.ts`
9. `src/state/AppStateStore.ts`
10. `src/entrypoints/mcp.ts`

After that, branch by interest:

- remote/session work: `src/bridge/`
- UI behavior: `src/components/`, `src/state/`, `src/context/`
- platform behavior: `src/services/`, `src/utils/`
- extensibility: plugin, skill, MCP, and agent-related folders

## 17. How AI Agents Should Read This Repository

For AI-assisted analysis, these heuristics work well:

- Start from registries before implementations.
- Prefer searching for type definitions and exported registrars first.
- Separate "what is available" from "how it executes."
- Track feature gates explicitly.
- Treat `QueryEngine`, `query.ts`, and `Tool.ts` as coordination centers.
- Use directories to infer ownership boundaries.

Good AI prompts while exploring:

- "Find where commands are registered."
- "Find the central tool execution context."
- "Trace a single tool call from registry to execution."
- "Explain the difference between tools and tasks in this codebase."
- "Identify which files own session state."
- "Trace the MCP server path into internal tool invocation."

## 18. Suggested Next Documentation Steps

If this repository is going to be studied further, the most useful follow-up documents would be:

- a subsystem guide for `src/bridge/`
- a dedicated tool-runtime deep dive
- a plugin and skill architecture note
- a session and message model reference
- a glossary of internal product terms and feature flags

## 19. Short Summary

Claude Code, as represented by this snapshot, is best understood as:

- a multi-mode CLI application
- a conversation engine with persistent session state
- a tool-driven execution runtime
- a task-capable agent system
- a stateful terminal UI
- an MCP-exposed platform surface
- a product with strong policy, permission, and remote-session concerns

If you begin with the registries and core abstractions, the rest of the repository becomes much more approachable.
