# Changelog

All notable changes to `@mirasoth/soothe-client` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.18] - 2026-12-06

### Changed
- Wire-golden fixture refreshed with the host's new optional card fields: `step_context_pct` (thread context-window fraction), `cognition_plan_last_message` (step-completion last agent message), and `step_reason` (`tool_budget_exhausted` diagnostic) on `STEP_PROGRESS`/`COGNITION_REASON` cards; fixture sha256 pin updated.
- `CLIENT_VERSION` bumped to `0.5.18`.

## [0.5.16] - 2026-11-24

### Changed
- Wire-golden fixture refreshed with the host's optional step retry/recovery fields (`step_retry_attempt`, `step_retry_max`, `step_recovered`, `step_prior_tool_calls`, `step_prior_duration_ms` on `STEP_PROGRESS`); fixture sha256 pin updated.
- Integration tests adapted to the loop-native job submission contract (cron soft-fail).
- `CLIENT_VERSION` bumped to `0.5.16`.

## [0.5.15] - 2026-10-18

### Added
- Golden wire contract test `test/wire_golden.test.ts` pinning the host `wire_golden.json` fixture (sha256 `ba5a5a408fc2c259b768eae2915289de1820a931da37aad30fdd410d52b16627`) and asserting decode round-trip of every case.
- `minimal` intake-scope test case covering the v1.2.0 `IntakeScope` set (minimal | simple | complex).

### Changed
- `intake_scope` accepted values renamed from `trivial` to `minimal` (`InputOptions.intakeScope`, `LoopInputParams.intake_scope`, `InputOpts.intakeScope`), matching the host `IntakeScope` enum.
- `Client.createJob` and `CommandClient.jobCreate` now require `rail_id` (the daemon rejects `job_create` without it); both take `railId` as the second parameter.
- `EventToolStarted` / `EventToolCompleted` repointed to the host event types `soothe.tool.invocation.started` / `soothe.tool.invocation.completed`; `EventToolError` repointed to `soothe.error.tool`.
- `LOOP_ASSISTANT_OUTPUT_PHASES` and `DEFAULT_DELIVERABLE_PHASES`: dropped `quiz`, added `goal_interrupted` (host `ux/loop_stream.py` parity).
- `inbound_priority` custom-frame check now matches the live `tool_call_updates_batch` custom event type instead of the removed `soothe.ux.stream_tool_wire` namespace.
- Thinking-step allowlist pruned to host-produced events: `strange_loop.step.started/completed`, `plan.created`, `goal.created`, `tool.invocation.started/completed`.
- `CLIENT_VERSION` bumped to `0.5.15`.

### Removed
- Dead RPC surface with no daemon handlers (all answered with -32601): the `autopilot_*` method set and `autopilot_events` subscription, `loop_tree` / `loop_prune` (`Client.getLoopTree`, `Client.pruneLoop`), and the service-unavailable job stubs `job_status` / `job_pause` / `job_resume` / `job_cancel` / `job_dag` / `job_guidance` with their `CommandClient` equivalents.
- Dead `EventMessageReceived` / `EventMessageSent` / `EventFinalReport` constants; client-side `soothe.protocol.message.<phase>` completion synthesis in the classifier is unchanged.

## [0.5.14] - 2026-10-07

### Removed
- Drop autopilot event constants from `events.ts` and their re-exports from `index.ts`; remove the autopilot domain arm from the verbosity classifier, aligning the TypeScript client with the autopilot cleansing.

## [0.5.13] - 2026-09-27

### Fixed
- `interactionMode` type widened from `"agent" | "ask"` to `"agent" | "ask" | "plan" | "bypass"` across `InputOptions`, `InvokeSkillOptions`, `DaemonSession.sendTurn`, `DaemonSession.invokeSkill`, and `InputOpts`, matching the daemon's accepted CoreAgent interaction modes.

## [0.5.12] - 2026-09-13

### Added
- `autopilotRailId?: string` option on `InputOptions` (`Client.sendInput`), `DaemonSession.sendTurn` options, and the `sendInput` wire param (`autopilot_rail_id` on `loop_input`). When set, the turn is pinned to a specific autopilot rail; `undefined` lets the daemon use its default rail selection.

## [0.5.11] - 2026-09-08

### Added
- `DaemonSession.setClarificationMode(mode, options?)` — hot-swap the clarification mode on a running goal (Python `DaemonSession.set_clarification_mode` parity). Sends `loop_set_clarification_mode` on the RPC sidecar under the rpc lock with `mode` ("auto"/"manual") and an optional `interactionMode` ("bypass" swaps to the bypass graph; `undefined` omits the field to match the Python "omit when None" semantics). Returns `true` when `result.applied` is truthy, `false` otherwise; returns `false` early when no `loopId` is bound (no RPC is sent).
- `Client.setClarificationMode(loopID, mode, options?, timeout?)` — corresponding convenience RPC helper exposing the same `loop_set_clarification_mode` call on the bare `Client` (mirrors how `reloadConfig` / `fetchLoopHistory` are exposed).

## [0.5.10] - 2026-08-26

### Added
- `interactionMode?: "agent" | "ask"` option (Feature Set B parity with the Python client) on `InputOptions` (`Client.sendInput`), `InvokeSkillOptions` (`Client.invokeSkill`), `DaemonSession.sendTurn` options, the new `DaemonSession.invokeSkill` method, and `InputOpts` (`inputMessageForLoop`). When set, the wire param `interaction_mode` is emitted on `loop_input` / `invoke_skill` so a turn or synthetic skill turn forces a CoreAgent interaction mode; `undefined` lets the daemon fall back to its configured default.
- `DaemonSession.invokeSkill(skill, args?, options?)` — invokes a skill on the stream socket under a read lock (matching Python `DaemonSession.invoke_skill`), forwarding `clarificationMode` and `interactionMode` to `Client.invokeSkill`.

### Changed
- `iterTurnChunks` now mirrors `client.inboundDropped()` into `turnEventStats.inboundDropped` in its `finally` block, capturing a baseline at turn start so the count reflects drops that occurred during the turn (Feature Set C gap).

## [0.5.9] - 2026-08-23

### Added
- Integration tests for `loop_history_fetch`, `loop_execution_state_fetch`, `config_reload`, `auth`, and `cron` RPCs in `test/integration.test.ts` (the client already had the request-response methods — only integration test coverage was missing).

### Changed
- Apply Prettier formatting across all source and test files.

## [0.5.8] - 2026-08-07

### Changed
- Fix version bump for dependency sync

## [0.5.7] - 2026-08-05

### Added
- `autopilotTop` accepts `includeTerminal` (active-only forest by default)
- Prior unreleased: `autopilot_top` client method

## [0.5.6] - 2026-07-31

### Changed
- Display card wire types renamed to `soothe.card.*` (`created` / `updated` / `finalized` / `replay.begin` / `replay.end`)

### Added
- `CardProjection` / `parseCardCustomPayload` for applying live card frames
- `EventCardUpdated` / `EventCardFinalized`; card frames count as turn progress

## [0.5.3] - 2026-07-19

### Added
- Example `TurnBoundary` + expanded unit tests (stream.end gates, stopped, empty-content fail)

### Changed
- Handshake `CLIENT_VERSION` reports `0.5.3`

## [0.5.2] - 2026-07-19

### Changed
- `TurnRunner` always ends turns via `TurnBoundary` (DaemonSession contract; Go v0.4.4 parity)
- Handshake `CLIENT_VERSION` reports `0.5.2`

### Added
- `TurnBoundary`, `TurnLifecycleGate`, `isDaemonTurnEndEvent`

## [0.5.1] - 2026-07-19

### Removed
- Legacy `intent_hint` values `direct_llm`, `quiz`, and `direct_model` (rejected before send)
- Legacy loop phase `direct_model` from deliverable / loop-assistant phase sets
- Unphased `mode=messages` AI text no longer auto-completes a turn

### Changed
- Handshake `CLIENT_VERSION` aligned with package version (`0.5.1`)

## [0.5.0] - 2026-07-18

### Changed
- Align subagent wire event constants with daemon names: `EventExplorer*` (`soothe.subagent.explorer.*`) and `EventDeepResearch*` (`soothe.subagent.deep_research.*`)
- Handshake `CLIENT_VERSION` aligned with package version (`0.5.0`)
- Examples use `preferred_subagent` values `explorer` / `deep_research`

### Removed
- Legacy `EventExplore*` / `EventTacitus*` constants and `soothe.subagent.explore.*` / `soothe.subagent.tacitus.*` namespaces

## [0.4.1] - 2026-07-17

### Added
- Full protocol-1 `autopilot_*` WebSocket RPCs on `Client` and `CommandClient` (status, submit, goals, wake/dream/resume, list/get jobs)

### Changed
- Handshake `CLIENT_VERSION` aligned with package version (`0.4.1`)
- README documents WebSocket-only autopilot control (no HTTP REST)

## [0.4.0] - 2026-07-17

### Added
- `CommandClient` for ephemeral jobs/cron one-shot RPCs
- Stream `delivery_ack` on terminal frames for daemon drain gating
- Priority-aware inbound backpressure with `inboundDropped` / `setStreamDegradedCallback`
- Public-API contract tests; progressive examples `01`–`06`

### Changed
- Slimmed root and appkit exports toward the four entry-point tiers (`DaemonSession`, `CommandClient`, `Client`, pool/TurnRunner)
- Connection pool enforces `maxIdleTime` on acquire
- Handshake `CLIENT_VERSION` aligned with package version (`0.4.0`)
- README leads with `DaemonSession` and the API tier table

## [0.3.0] - 2026-07-16

### Added
- TurnRunner lifecycle knobs: idle timeout, attachment idle floor, soft-complete policies for idle / query timeout / stream-close
- `ErrIdleTimeout`, `TimeoutPolicy`, `idleTimeoutForTurn`, attachment compaction helpers (`compactImageAttachment` / `compactAttachments`; optional `sharp`)
- `EventClassifier.treatStatusIdleAsComplete` (opt-in status=idle deliverable)
- `DaemonSession` dual-socket session with `iterTurnChunks`, post-idle drain, reconnect/reattach
- `stream_terminal` helpers: turn-end detection, stale-frame peel labels, turn-progress gating
- `Client.peelStalePendingControlEvents` and `isConnectionAlive`
- Oneshoot helpers `connectedWebsocket` / `protocol1Rpc`; `fetchLoopMessages`
- Appkit `unwrapNext`, `shouldDropStreamChunkEarly`, `TurnEventStats`

### Changed
- Package version bumped to `0.3.0` for the production-facing appkit surface
- README documents appkit, DaemonSession, and optional `sharp`

## [0.2.1] - 2026-07-15

### Added
- Client reconnect/reattach upgrades and appkit (pool, gate, TurnRunner, classifier, SSE)
