# Architecture Overview

## Status

Approved foundational architecture for the Colombian STOP MVP.

## Architecture Objectives

- Maintain clear separation between presentation, application orchestration, network contracts and domain logic.
- Keep the game engine independent of infrastructure and presentation technologies.
- Maintain server authority over game state and game rules.
- Support independent application deployment.
- Enable deterministic domain testing.
- Minimize unnecessary architectural and operational complexity.

## Repository Architecture

The project uses a private pnpm monorepo containing two deployable applications and two internal library packages.

```text
colombian-stop-game/
├── apps/
│   ├── web/
│   └── server/
├── packages/
│   ├── contracts/
│   └── game-engine/
├── docs/
└── specs/
```

## Package Responsibilities

### apps/web

Package name: `@colombian-stop/web`

Responsibilities:

- React and Next.js presentation layer.
- Player interaction and local UI state.
- Client-side input validation for user experience.
- Communication with the authoritative server.
- Rendering public game snapshots.
- Responsive and accessible user interfaces.

The web application must not act as the authority for game rules, scores or game state transitions.

### apps/server

Package name: `@colombian-stop/server`

Responsibilities:

- Node.js and Socket.IO communication.
- Runtime validation of incoming network payloads.
- Player authentication and room membership verification.
- Command orchestration.
- Authoritative room state management.
- Invocation of game-engine operations.
- Mapping internal state to public network contracts.
- Broadcasting sanitized game snapshots.
- Connection lifecycle, timers and room cleanup.

### packages/contracts

Package name: `@colombian-stop/contracts`

Responsibilities:

- Network request and response schemas.
- Socket.IO event payload definitions.
- Zod runtime validation schemas.
- Public data transfer objects.
- Public room snapshots.
- Stable network error codes.
- TypeScript types derived from network schemas where appropriate.

The contracts package must remain independent of application implementations and the game engine.

### packages/game-engine

Package name: `@colombian-stop/game-engine`

Responsibilities:

- Domain models.
- Game rules and invariants.
- Game state transitions.
- STOP eligibility.
- Answer normalization.
- Duplicate detection.
- Voting resolution.
- Score calculation.
- Match completion rules.

The game engine must remain independent of networking, persistence, authentication credentials and presentation technologies.

## Dependency Direction

The following internal package dependencies are permitted:

```text
apps/web -------> packages/contracts

apps/server ----> packages/contracts
     |
     +----------> packages/game-engine
```

All other dependencies between these four modules are prohibited unless explicitly reconsidered and approved.

The contracts package and game engine must remain independent of each other.

The server is responsible for coordinating their interaction.

Runtime communication between the web application and server does not imply a source-code dependency between them.

## Server Authority

The server is the authoritative source of game state.

Client-side validation exists to improve user experience and must never replace server-side validation.

The server must independently evaluate incoming commands against authenticated player identity, validated payloads and authoritative game state.

## Domain and Network Boundaries

Internal domain models and public network contracts represent different architectural responsibilities.

The server must explicitly map internal state to public network data transfer objects.

Private credentials, unpublished answers and internal server information must not be included in public snapshots.

TypeScript type annotations alone do not sanitize runtime objects.

## Game Engine Design Principles

The game engine should:

- Prefer pure, deterministic domain functions.
- Avoid mutating input state.
- Prefer immutable updates and structural sharing.
- Avoid direct networking and persistence operations.
- Receive time and randomness as explicit inputs where practical.
- Support independent unit testing without infrastructure dependencies.

## Package Conventions

- Internal packages use the `@colombian-stop` scope.
- Applications and libraries are private workspace packages.
- Internal dependencies use the `workspace:*` protocol.
- Packages expose explicit public entry points.
- Consumers must not depend on internal package file paths.
- Circular dependencies are prohibited.
- Additional shared packages require a concrete architectural justification.

Automated enforcement of these conventions will be introduced as the applications and packages are initialized.

## Documentation Boundaries

The `docs/` directory contains durable project knowledge, including product rules, architecture, technical decisions, stage records and learning documentation.

The `specs/` directory contains feature-specific requirements, implementation plans and actionable tasks.

Feature specifications must reference approved product rules rather than establish conflicting copies.

## MVP Constraints

- Two deployable applications.
- One authoritative game-server process.
- In-memory room storage.
- No database persistence.
- No Redis.
- No microservices.
- No native mobile application.
- No additional shared library without demonstrated need.

Architecture may evolve when actual product requirements, performance measurements or operational constraints justify changes.

## References

- Colombian STOP — Project Charter & Master Engineering Roadmap, Baseline v1.0.
- Colombian STOP — Stage-by-Stage Execution Action Plan, v1.0.
- S0.08 — Package layout and architectural boundaries.
- EC#4 — Monorepo architecture and separation of concerns.
- EC#5 — Dependency direction and domain isolation.