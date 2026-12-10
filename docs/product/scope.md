# Colombian STOP — Product Scope

**Status:** Baseline v1.0  
**Source:** Colombian STOP — Project Charter & Master Engineering Roadmap v1.0  
**Stage:** S0 — Project Foundation  
**Task:** S0.01

## 1. Product Overview

Colombian STOP is a browser-based multiplayer word game inspired by the traditional Colombian game STOP, also known as Tutti Frutti.

Players join a shared room, receive a randomly selected letter, and compete to provide answers across predefined categories.

A player can call STOP according to the approved game rules. Answers are then reviewed, disputed entries are validated by players, and scores are calculated.

The game supports multiple rounds and displays cumulative results.

No registration is required.

## 2. Project Objectives

The project has four primary objectives:

1. Build and deploy a complete, playable multiplayer STOP game.
2. Refresh practical React, Next.js, and TypeScript development skills.
3. Demonstrate full stack engineering skills, including real-time communication, state management, server authority, and testing.
4. Practice spec-driven development and supervised AI-assisted coding workflows.

The finished project will serve as a portfolio and technical interview reference.

## 3. MVP Scope

### 3.1 Room Management

- Create a game room with a shareable code.
- Join an existing room using a code and display name.
- Support 2–4 players per room.
- Maintain player identities independently of individual WebSocket connections.
- Identify the room host.

### 3.2 Lobby

- Display players currently in the room.
- Provide host-only controls for starting gameplay.
- Keep room state synchronized between connected players.

### 3.3 Gameplay

- Select one shared letter on the server for each round.
- Present a fixed set of answer categories.
- Allow players to enter and edit answers during an active round.
- Support a STOP action governed by approved eligibility rules.
- Ensure only one valid STOP transition is accepted per round.
- Prevent modifications after answers are locked.

### 3.4 Answer Validation

- Allow players to review submitted answers.
- Support human validation of disputed answers.
- Apply approved voting and dispute-resolution rules.
- Ensure the server determines authoritative validation outcomes.

### 3.5 Scoring

- Distinguish valid unique, valid duplicate, invalid, and blank answers.
- Calculate scores on the server.
- Display individual round results.
- Maintain cumulative scores across rounds.
- Display a final scoreboard.

### 3.6 Match Lifecycle

- Support multiple rounds in a match.
- Allow the host to initiate the next round.
- End matches according to approved completion rules.
- Maintain consistent game state across connected participants.

### 3.7 Connectivity

- Use real-time communication to synchronize gameplay.
- Support reconnection to an existing live room.
- Restore authoritative room state when a player reconnects.
- Accept that active matches may be lost if the server process restarts.

### 3.8 User Experience and Quality

- Provide a responsive browser interface.
- Support keyboard-friendly interactions.
- Include automated tests for critical game behavior.
- Provide a publicly accessible demonstration.

## 4. Explicitly Out of Scope

The MVP will not include:

- User registration, accounts, or permanent profiles.
- Persistent match history.
- PostgreSQL or another persistent database.
- Redis or distributed room coordination.
- Public matchmaking.
- Microservices.
- Multi-region scaling.
- Tournament functionality.
- Native Android or iOS applications.
- An elaborate design system.
- Production LLM-based answer judging.
- Retrieval-Augmented Generation (RAG).
- AI agents embedded in the game.

These functionalities may be evaluated separately after completing the MVP.

## 5. Technical Boundaries

The initial architecture follows these principles:

- React, Next.js App Router, and TypeScript for the web application.
- A separate Node.js and Socket.IO server for real-time communication.
- A pure game engine independent of the UI and networking layers.
- Shared Zod schemas for validating network data.
- Server-authoritative game state, scoring, and accepted commands.
- In-memory room storage within a single server process.
- A pnpm monorepo containing separate applications and shared packages.

Detailed implementation choices will be documented during subsequent stages.

## 6. MVP Acceptance Scenario

The MVP is considered functionally complete when:

1. 2-4 players join the same room using independent browser sessions.
2. The host starts a match.
3. All participants receive the same server-selected letter.
4. Players submit answers and a valid STOP ends the round.
5. Players review and resolve disputed answers.
6. The server produces correct round results and cumulative scores.
7. The group completes multiple rounds and views the final scoreboard.
8. A temporarily disconnected player can rejoin the active room without losing their identity.
9. The game can be demonstrated through a publicly accessible deployment.

Automated tests and manual verification must support these outcomes.

## 7. Pending Product Decisions

The following decisions are not finalized by this document:

- D01: Categories, eligible letters, optional fields, and STOP eligibility.
- D02: Voting rules, ties, quorum, disconnects, and draft capture.
- D03: Match completion, host handoff, reconnect expiration, and room lifetime.

These decisions will be resolved in subsequent Stage 0 tasks and documented in `docs/product/game-rules.md`.

This document must not be treated as approval of specific game rules that remain undecided.

## 8. Scope Governance

The approved Project Charter v1.0 establishes the project's boundaries.

Changes to core product scope, architecture commitments, or learning objectives require a charter revision.

Approved game rules and detailed feature behavior will be maintained in version-controlled Markdown documents.

Feature specifications, implementation plans, tasks, and tests must remain consistent with the approved scope.