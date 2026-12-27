# Agent Workspace — AI Coding Workspace

[Back to portfolio](../../README.md)

## Business problem

Fragmented coding-agent sessions and unsafe shared execution.

## My role

Designed and implemented a workspace integrating Claude Code, Codex and OpenCode.

## Architecture and capabilities

Per-chat isolated OpenSandbox environments, persistent sessions, file management, live preview and provider controls.

## Technology stack

React, TypeScript, AI SDK, OpenSandbox, Docker, PostgreSQL, Redis, S3-compatible storage.

## Engineering practices

Sandbox boundaries, administrator-managed accounts, spending reservations and session isolation.

## Engineering design

The workspace unifies three coding agents (Claude Code, Codex and OpenCode) behind a common interaction model. Each conversation has its own execution environment rather than sharing a single writable workspace across conversations. This keeps generated files and running processes associated with the correct session. The trade-off is additional container lifecycle and resource management in exchange for clearer isolation and reproducibility.

The application streams agent activity, persists conversation state, exposes workspace files and supports live application previews. A separate administrative layer controls accounts, provider configuration and spending reservations. PostgreSQL stores persistent application state, Redis supports runtime coordination, and S3-compatible storage supports workspace artifacts. Docker provides the surrounding service environment.

## My engineering contribution

I designed the agent integration, workspace lifecycle and administrative controls, and implemented the full-stack interaction between chat, execution and preview surfaces. I focused on making generated software inspectable rather than treating a model response as proof that a task succeeded.

## Delivered scope

Three distinct coding agents are integrated into a single workspace. The implementation separates agent execution from account administration and provider spending controls. This is a capability count, not a claim about customer adoption.

## Documented delivery evidence

Three coding agents share the workspace interface. The source documentation records Node.js 24, pnpm 10 and Docker Compose v2 as runtime requirements. Browser tests exercise real sandboxes and agent programs with a scripted model, allowing verification without live provider spending. Refresh recovery uses Redis, while PostgreSQL persists chats. Application spending reservations stop new turns from starting; they are not a guarantee of a provider-side hard spending cap.
