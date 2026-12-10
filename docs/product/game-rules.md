# Colombian STOP — MVP Game Rules

**Path:** `docs/product/game-rules.md`  
**Version:** 1.0 — approved  
**Status:** **APPROVED** — S0.06 document-level product-owner sign-off  
**Updated:** 2026-11-26  
**Authority:** Colombian STOP Project Charter baseline v1.0, and product-owner decisions D01–D03 collected in S0.02–S0.04.  

> **Approval gate R0: PASSED (2026-11-26).** Product-owner approval covers the documented MVP game rules. Implementation-level questions remain explicitly deferred; no AI coding agent may invent game rules to fill gaps.

## 1. Purpose and scope

Colombian STOP is a browser-based, Spanish-first, casual game for **2–4 players** sharing a room code. Players receive a server-selected letter, fill eight categories, call STOP, vote on answers, and accumulate points over multiple rounds. No account or persistent match history is required.

The server owns authoritative identity, room/match/round state, timestamps, accepted commands, frozen drafts, voting outcomes, and scoring. The browser owns editable input and renders the authoritative state. One persistent Node.js process holds live rooms in memory; a restart may erase in-progress matches.

**Out of scope:** custom categories, multilingual rules, collective STOP, AI/dictionary judging, abuse/risk-score penalties, new players joining an ongoing match, permanent accounts, database persistence, public matchmaking, and tournaments.

## 2. Fixed categories — D01

All rounds use these **eight fixed categories**, in this order:

| Key (illustrative) | Spanish label | English gloss |
|---|---|---|
| `nombre` | Nombre | First name |
| `apellido` | Apellido | Surname |
| `lugar` | Lugar | Place |
| `animal` | Animal | Animal |
| `comida` | Comida | Food |
| `color` | Color | Color |
| `profesion` | Profesión | Profession |
| `objeto` | Objeto | Object |

`Lugar` includes geographical locations, rooms, physical spaces, buildings, and establishments. Players decide borderline semantic cases during voting. Players cannot add, remove, or rename categories in the MVP.

A player may leave fields blank. **All eight fields must be nonempty to initiate Normal STOP**; other players may have incomplete entries when a round ends. A nonempty answer qualifies as *completed for STOP eligibility* even if it is nonsense and later rejected in voting. Input shape, lengths, and technical safety constraints will be specified in network contracts; these are distinct from semantic judging.

## 3. Letters — D01

Spanish is the MVP gameplay language. The server selects one letter per round from exactly these **19 eligible uppercase letters**:

`A, B, C, D, E, F, G, H, I, J, L, M, N, O, P, R, S, T, V`

The server must not select a letter already used **within the same match**. Other rooms/matches have independent letter histories. The constant eligible-letter list is never destructively mutated to track a room's selections. A match cannot exceed 19 rounds. Future host-configurable letter sets are out of scope.

## 4. Room, match, and round lifecycle — D01 / D03

1. The room creator is initially the host. The lobby permits **2–4 players**.
2. The host selects the planned number of rounds before the match begins; it cannot be changed mid-match. The host may select any whole number from **1 through 19**, inclusive.
3. When the match begins, the **room roster is locked**. New identities cannot join until a new match/room is created. Existing players may reconnect with valid credentials.
4. The host starts rounds (subject to guard conditions). One server-selected, unused letter is assigned per round.
5. During `PLAYING`, participating players may update their own answers. There is at most one active round per room.
6. The first **valid** STOP command accepted by the server transitions the round to `VALIDATING` and freezes accepted drafts. Other STOP requests are rejected without causing a second transition.
7. During `VALIDATING`, every applicable answer is resolved in the sequential voting process described below.
8. Results and each player's round score are finalized **once**. Running totals and round results are shown (`ROUND_RESULTS`).
9. If more configured rounds remain, the authorized host may start the next round. If the configured final round has been fully validated and scored, the match transitions to `FINISHED` and displays the final scoreboard.
10. The host may also finish the match early **between rounds, after the current round's validation and scoring are finalized**. An early finish must not discard active inputs or interrupt voting.

The lifecycle above is a business-flow description. Exact TypeScript state unions and transition APIs are specified in S2, not invented by this document. A match must never be declared finished solely because the current round number equals the planned round count.

## 5. STOP actions — D01

### 5.1 Normal STOP

- **Who:** Any authenticated participant in the current `PLAYING` round.
- **When:** Immediately when **that player's** latest server-accepted answers contain nonempty values for all eight required categories; no minimum elapsed time.
- **Outcome:** The first valid command freezes the round and starts validation.
- **Semantic validity:** Nonsense text does not prevent STOP solely because its meaning is questionable; other players judge that answer later. Objective content checks relevant to scoring remain separate from STOP completion.

### 5.2 Host End Round (formerly Host STOP)

- **Who:** Only the room's **current** host.
- **When:** No earlier than **180 seconds after the server-authoritative round start** and only while the round is `PLAYING`.
- **Outcome:** Ends the round regardless of whether all categories are completed.
- **Security:** A disabled frontend button is not enforcement. The server rejects unauthorized or premature requests, even if manually emitted through Socket.IO.

### 5.3 Concurrent requests

- The **first valid request processed by the authoritative server** wins; an earlier *invalid* request (for example Host End Round at 40 seconds) does not block a later valid Normal STOP.
- A rejected subsequent request returns a stable error (such as `ROUND_ALREADY_STOPPED`); only one `PLAYING → VALIDATING` transition succeeds.
- Collective STOP and behavioral penalties are post-MVP ideas.

## 6. Draft synchronization and freezing — D02

- The React client owns editable drafts while the server maintains each player's latest **accepted** draft.
- **Implementation direction:** send changed drafts periodically (approximately every 500 ms) and immediately when a player changes fields. The precise transport protocol and interval are finalized in S4; the earlier debounce-only suggestion was superseded.
- Accept answer updates **only while** the addressed round remains `PLAYING`, from an authenticated authorized participant, under valid round/command identifiers.
- When STOP is accepted, the server atomically transitions to `VALIDATING` and freezes its latest accepted drafts.
- Reject draft updates arriving after that transition, even if a browser claims they were typed before STOP.
- Client timestamps and synchronized client clocks do **not** override server acceptance order.
- Preserve partial answers for human review; disconnected players retain their last accepted server drafts.
- Unpublished answers must not be exposed to opponents while `PLAYING`.

**Known tradeoff:** Last keystrokes not accepted before STOP may be absent from the frozen draft. No after-STOP “final upload” is accepted.

## 7. Voting — D02

### 7.1 Eligibility and participants

- Only players who participated in the current round may vote on other participants' answers. **No self-voting.**
- A player connected when a round starts is a participant even if they never submit any answer.
- An existing, roster-locked room member who was offline at round start may reconnect and join that round **before STOP** while `PLAYING`.
- At the accepted STOP transition, the server **freezes the round's eligible participant set**. Players not included by then may watch validation but cannot vote in that round.
- Disconnections during the round or during voting **do not remove existing participants from eligibility** or change vote thresholds. An eligible player who reconnects while a vote remains open may vote; nobody may vote after an answer is finalized.
- The answer author's disconnection does not pause review of their answer. Two-player matches retain the same rule: the other player is the one eligible voter, with no special fairness override.

**Superseded:** The initial proposal to make the round participant set immutable at round start is **not** the approved rule. It was replaced by the rule allowing original room members to reconnect and enter a round before STOP.

### 7.2 Order and timing

- Voting proceeds **category by category**, and **within each category one player's answer at a time** (not all answers simultaneously).
- For each answer, display the author, answer, and Accept/Reject controls to eligible voters. The active voting window lasts **at most 10 seconds per answer**, measured by server-authoritative timing.
- Resolve the current answer completely before progressing to the next answer; resolve all answers in a category before advancing to the next category.
- At the beginning of each validation phase, the server randomly shuffles the participating players into one answer-review order. This order is shared by all clients and stays fixed across the eight categories of that round. A new shuffle occurs for the next round; repeated orders by chance are allowed.

### 7.3 Decisions

For an answer, let `N` be the count of eligible voters (all frozen round participants **except its author**). Each eligible player may cast at most one decision for that answer.

- **Early approval:** Approvals exceed `N / 2`. Resolve `APPROVED` immediately.
- **Early rejection:** Rejections exceed `N / 2`. Resolve `REJECTED` immediately.
- **Final tie:** All eligible votes have arrived, the counts are tied, and neither side has a majority: resolve with a server-authoritative fair coin flip without waiting for the deadline.
- **Deadline:** If the 10-second window expires with no absolute majority (including an unequal number of submitted votes and/or no votes), resolve by server-authoritative coin flip.
- The server determines a coin-flip result **once**, saves it, and broadcasts the stable outcome. Duplicated events, reconnection, and replays must not reroll or change a finalized decision.
- Unresolved-vote fallback is deliberately simple for the casual MVP. The host has no special tie-breaking vote.

**Blank answers:** A blank answer is automatically finalized as invalid for **0 points**, with no voting window and no coin flip. Advance to the next answer.

## 8. Scoring and text comparison — approved S0.06

| Classification | Points |
|---|---:|
| Approved/valid and unique within the category | 100 |
| Approved/valid and duplicated within the category | 50 |
| Rejected/invalid, including blank or incorrect starting letter | 0 |

Only **approved answers** can contribute to duplicate classification: if two or more approved answers in the **same category and round** have the same normalized text, each matching approved answer receives 50 points. A rejected answer never causes a valid answer to become a duplicate. Blank answers automatically receive 0 and skip voting. An answer whose normalized first letter does not match the round's selected letter is objectively invalid for scoring without semantic voting.

Only the server calculates authoritative round and running totals; it finalizes each player/round score at most once. Unrelated synonyms are not merged.

### Spanish normalization rules

- Preserve each player's original submitted text for display. Generate a **separate comparison key** for scoring, letter matching, and duplicate detection.
- Ignore upper/lowercase differences and diacritical marks on **vowels** (á, é, í, ó, ú, ü compare to a, e, i, o, u as applicable). For example, `Plátano` and `Platano`, `María` and `Maria`, and `MÉDICO` and `medico` compare equal.
- Preserve Spanish **Ñ as a distinct letter from N**. `Año` and `Ano` must not compare equal. A generic Unicode NFD + remove-all-combining-marks implementation is **not valid** for this rule because it turns `ñ` into `n`.
- Trim leading/trailing whitespace and collapse runs of internal whitespace to a single space for comparisons.
- Check the normalized first letter against the round's selected letter. A mismatched starting letter scores **0**, even if its semantic category would otherwise be acceptable.
- Do not collapse unrelated synonyms or otherwise infer that two different words mean the same thing.

**Implementation note:** Specify/test a Unicode-safe algorithm that removes permitted vowel diacritics **without erasing Ñ**. Text punctuation policy (e.g., hyphens/apostrophes) and technical input-length limits remain bounded implementation details to finalize before their affected feature tests; do not invent broad punctuation-stripping rules.

## 9. Host, reconnection, and expiry — D03

### 9.1 Host handoff

- An ongoing round continues if the host disconnects; accepted drafts and identity remain intact.
- When the current host disconnects, a **30-second grace period** begins.
- If that host reconnects during the same disconnection episode before the period elapses, handoff is cancelled and they remain host.
- Otherwise, the server selects the **currently connected room member with the earliest original join order** as the new host. If no candidate is connected, the room waits until a replacement becomes available.
- After handoff, the replacement remains host unless another handoff is required. A previous host who reconnects does **not** reclaim the role automatically.
- Check authoritative connection/host state when any delayed handoff executes; stale timers must not grant host rights.

### 9.2 Reconnect identity and permissions

- Player ID is not authentication. The server issues a **non-guessable reconnect credential** associated with the player; reconnect requests must prove possession of that credential.
- A restored player retains their identity and existing round history; creating another player/vote/score record is not permitted.
- Credentials are validated against live in-memory room/player state; no account or database is needed for MVP.
- Valid identity does not imply host authorization: the room's **current** host ID controls host-only actions.
- The match roster is fixed when the match begins. Only its original members may reconnect; no new players can fill temporarily empty slots.
- Starting the **next** round requires at least **two connected players**. One connected player may keep the room alive and wait, but cannot start the next round alone.

### 9.3 Idle room expiration

- When **the last connected player disconnects**, start a **five-minute** server-side inactivity timer.
- Any successful reconnection before expiry cancels that timer.
- If all players disconnect again later, start a fresh five-minute timer.
- If the timer expires while nobody is connected, remove the room and its in-memory state.
- An attempt to restore an expired/nonexistent room fails with an explicit error. The player must create a new room; no automatic restoration is offered.
- A server restart may lose all matches, a documented prototype limitation.

**OPEN R1 (implementation detail):** Define exact reconnect-token storage, rotation/expiry, revocation, and stale-session handling in S3/S6 without changing the product rules above.

## 10. Invariants and negative cases

The system must guarantee:

1. At most one active round per room.
2. At most one accepted STOP transition per round; subsequent STOP requests cannot rewrite the frozen answers.
3. One immutable finalized answer outcome and one immutable finalized per-player/round score.
4. No client-provided score, identity, timestamp, or host status is accepted as authoritative.
5. Unauthorized, stale, malformed, or wrong-round requests are rejected safely.
6. Voting eligibility is derived from the fixed **at-STOP** participant set, never from the momentary connected count.
7. Disconnected players cannot create extra roster slots or votes by reconnecting.
8. No unfinished round may cause a match to be declared finished.

## 11. Acceptance scenarios — examples for future specs/tests

| ID | Setup / action | Expected result |
|---|---|---|
| AC-01 | Only 3 of 8 fields are nonempty; player requests Normal STOP | Reject; round stays `PLAYING` |
| AC-02 | All 8 fields are nonempty; requesting player is authorized; round `PLAYING` | Accept Normal STOP, even if words are nonsense; freeze accepted drafts |
| AC-03 | Host sends End Round at 40 seconds | Reject as premature; a later valid Normal STOP may still succeed |
| AC-04 | Two valid STOP requests compete | Exactly one succeeds; the other receives an appropriate rejection |
| AC-05 | Draft update arrives after STOP was accepted | Reject; frozen draft remains unchanged |
| AC-06 | 4-player round: an answer gets 2 approvals of 3 eligible voters | Approve immediately; do not wait for third vote |
| AC-07 | 3-player round: one approval and one rejection, both voters have voted | Resolve once with a coin flip |
| AC-08 | 4-player round: one approval and two missing votes at 10 seconds | Resolve once with a coin flip |
| AC-09 | Eligible voter disconnects and reconnects with 2 seconds left in the still-open vote | Voter may vote before deadline and before resolution |
| AC-10 | Offline roster member reconnects while a round is `PLAYING`, before STOP | Can enter that round and participate |
| AC-11 | Offline roster member not participating reconnects only after STOP | Can observe, but cannot vote on that round |
| AC-12 | Original host reconnects after completed handoff | Rejoins as a normal player; new host keeps authority |
| AC-13 | Room has zero connected players for 5 minutes | Server removes room; subsequent restore fails |
| AC-14 | Host tries to finish match during `VALIDATING` | Reject; active voting and scoring cannot be bypassed |
| AC-15 | Configured final round reaches STOP but voting is incomplete | Match remains unfinished until outcome and scores are finalized |
| AC-16 | `Plátano` and `Platano` are both accepted in the same category | Compare as duplicates while displaying their original text |
| AC-17 | `Año` and `Ano` are entered | Preserve the Ñ/N distinction during comparison |
| AC-18 | Validation of a new round begins | Server generates one player evaluation order, which all clients use for every category in that round |
| AC-19 | Blank answer occurs during review | Auto-finalize as invalid/0, no vote and no coin flip |
| AC-20 | Approved `Platano` and approved `Plátano` occur in the same category | Both score 50 as duplicates |
| AC-21 | One approved `Platano` and one rejected `Plátano` occur in the same category | Approved answer scores 100 (unique); rejected scores 0 |
| AC-22 | An otherwise plausible answer begins with a letter other than the selected one | Automatically invalid/0 |
| AC-23 | Host configures a one-round or nineteen-round match | Accept both; reject 0, non-integers, or values greater than 19 |

## 12. Open decisions and explicitly deferred work

### Product decisions resolved during S0.06

| ID | Decision | Approved resolution |
|---|---|---|
| M1 | Match length | Host chooses an integer **1–19** before match start. |
| V1 | Player answer presentation order | One server-generated random order per validation phase, reused for all categories in that round. |
| V2 | Blank answers | Auto-finalize invalid/0; skip voting. |
| S1 | Scoring | Approved unique 100, approved duplicated 50, invalid/blank 0. |
| S2 | Spanish normalization | Ignore case and vowel accents; preserve Ñ/N distinction; trim and collapse whitespace; reject incorrect initial letter for scoring. |

### Nonblocking implementation questions (schedule at specified stage)

| ID | Question | Stage |
|---|---|---|
| I1 | Draft update protocol, ordering/versioning, exact heartbeat/sync interval | S4 |
| I2 | Stable network error codes, request IDs, validation order, and event contracts | S2–S4 |
| I3 | Reconnect credential storage, lifecycle, stale-session protection | S3/S6 |
| I4 | Specific handling when no connected voter remains, apart from the general 10-second fallback | S5; existing timeout+coin flip rule is sufficient for product behavior |
| I5 | Exact UI of coin flip, input constraints, and host control affordances | S1/S5; must not change server-authoritative rules |
| I6 | Punctuation handling for word comparison (e.g., hyphens/apostrophes) | S2; preserve characters by default until specific rules are approved |

### Post-MVP backlog — explicitly excluded

- Host-customizable categories or letter sets; multilingual games.
- Collective STOP (group request/vote after a waiting interval).
- AI-assisted answer verification and challenge-only voting.
- Risk scoring, penalties, bans, and anti-abuse systems.
- More advanced two-player voting fairness or voting deferrals.
- Accounts, persistence, matchmaking, tournaments, and multi-server coordination.

## 13. Approval record

- **D01:** Product decisions agreed during S0.02.
- **D02:** Voting, participant eligibility, and draft-freeze behavior agreed during S0.03; earlier contradictory proposals superseded as noted.
- **D03:** Match lifecycle, host handoff, and expiry behavior agreed during S0.04.
- **S0.06 review additions:** Randomized review order per round, accent-insensitive vowel comparisons, Ñ/N distinction, match length 1–19, blank-answer handling, 100/50/0 scoring, whitespace normalization, and incorrect-initial-letter handling all approved by product owner.
- **This document:** **APPROVED** by product owner after review. Nonblocking implementation questions in Section 12 remain deferred and must not be treated as permission to invent product rules.

**Product-owner approval:** Explicitly confirmed after reading the full document.  
**Approved version / date:** 1.0 / 2026-11-26.
