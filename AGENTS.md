# AGENTS.md — pi-sharp

## Start every task with fleet main

On an owner's fleet machine, start **every new task** (including docs-only work) by checking fleet's remote `origin/main`: `gh api repos/xnoetic/fleet/git/ref/heads/main --jq .object.sha`. Read the [changelog](https://github.com/xnoetic/fleet/blob/main/CHANGELOG.md) and applicable rules at that SHA; a cached checkout is not a freshness check. Use the [fleet calltable guide](https://github.com/xnoetic/fleet/blob/main/CALLTABLE.md) for submission, waiting and evidence, and [verification routing](https://github.com/xnoetic/fleet/blob/main/VERIFICATION.md) for host selection. This repository defines what must pass. External contributors without fleet access follow the project instructions; if an owner machine is temporarily offline, report that rather than bypassing the rules.

> AI agent guidance for working on this repository. See also [CLAUDE.md](CLAUDE.md).

## What is pi-sharp?

A C# reimplementation of [pi-mono](https://github.com/badlogic/pi-mono), the AI agent
toolkit by Mario Zechner. This is a study project: learn C# by rebuilding a real-world
AI coding agent from scratch.

## For AI Agents Working on This Repo

### Build & Test

```bash
dotnet build                          # Build all projects
dotnet test                           # Run all tests
dotnet test tests/PiSharp.Ai.Tests    # Run tests for a specific project
dotnet run --project src/PiSharp.Cli  # Run the CLI
```

### Reference Material

- `pi-mono/` contains the original TypeScript implementation (gitignored, read-only)
- `docs/` contains numbered architecture documents explaining each phase
- When implementing a project, read the corresponding pi-mono source first:
  - `PiSharp.Ai` → `pi-mono/packages/ai/src/`
  - `PiSharp.Agent` → `pi-mono/packages/agent/src/`
  - `PiSharp.Tui` → `pi-mono/packages/tui/src/`
  - `PiSharp.CodingAgent` → `pi-mono/packages/coding-agent/src/`
  - etc.

### Implementation Rules

1. **Follow the dependency order**: Ai, Tui (parallel leaves) → Agent → CodingAgent → Cli
2. **One doc + one commit per phase**: each phase adds a `docs/NN-*.md` and the implementation
3. **Use MEAI as foundation**:
   - Use `IChatClient` as the LLM provider interface (do NOT create a custom `IProvider`)
   - Use `ChatMessage` / `AIContent` as the message model
   - Use `AIFunction` / `AIFunctionFactory` for tool definitions
   - Use `ChatClientBuilder` pipeline for middleware (logging, caching, telemetry)
   - Build custom event stream adapter on top of MEAI's `ChatResponseUpdate`
4. **C# idioms over TypeScript transliteration**:
   - Use `record` for immutable data types (options, config, results)
   - Use abstract `record` + `sealed` derived types for discriminated unions (Event, AgentEvent)
   - Use `interface` (with `I` prefix) for behavioral abstractions (IComponent, IExtension)
   - Use `readonly record struct` for strongly-typed IDs (`ApiId`, `ProviderId`)
   - Use `async/await` + `IAsyncEnumerable<T>` for streaming
   - Use `CancellationToken` in all async signatures
   - Use pattern matching (`switch` expressions)
5. **Tests**: every project has a corresponding test project using xUnit
6. **Do not modify** anything under `pi-mono/` — it is the read-only reference
7. **Target**: .NET 8+ (cross-platform)

### Project Structure

Each project under `src/` follows this layout:

```
src/PiSharp.Ai/
├── PiSharp.Ai.csproj       # Project file (dependencies, target framework)
├── Messages.cs              # Core message types (Message, UserMessage, etc.)
├── Models.cs                # Model definitions and registry
├── IProvider.cs             # Provider interface
├── StreamOptions.cs         # Streaming configuration
├── Providers/               # Provider implementations
│   ├── AnthropicProvider.cs
│   ├── OpenAiProvider.cs
│   └── ...
└── ...
```

Test projects:

```
tests/PiSharp.Ai.Tests/
├── PiSharp.Ai.Tests.csproj
├── MessageTests.cs
├── ProviderTests.cs
└── ...
```

### Naming Conventions

- Namespaces: `PascalCase`, match project name (e.g., `PiSharp.Ai`, `PiSharp.Agent`)
- Types/Enums: `PascalCase` (e.g., `Message`, `StopReason`)
- Methods/Properties: `PascalCase` (e.g., `StreamAsync`, `MaxTokens`)
- Local variables/parameters: `camelCase` (e.g., `modelId`, `context`)
- Private fields: `_camelCase` (e.g., `_registry`, `_options`)
- Interfaces: `I` prefix + `PascalCase` (e.g., `IProvider`, `IComponent`)
- Async methods: `Async` suffix (e.g., `StreamAsync`, `OnStartAsync`)
- Test methods: descriptive `PascalCase` (e.g., `StreamAsync_ReturnsEvents_WhenCalled`)

## Verification does not depend on GitHub CI

Since 2026-11-25 this repository does not use GitHub Actions for verification, nor for building, releasing or deploying (publishing GitHub Pages is the only exception). `.github/workflows/` may only hold a workflow that publishes GitHub Pages; do not add any other workflow.

- Run tests, checks and builds locally (or on a verification host through calltable `ct`) before pushing.
- Commit and push notes state the commands actually run and where; never write "CI passed" and do not wait for CI results.
