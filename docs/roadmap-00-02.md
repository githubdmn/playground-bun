# AI Harness Development with Bun — In-Depth Roadmap

Your `roadmap-00-02.md` is a strong document. It gets the mental model right
(transcript as state, tools as RPC contracts, loop as state machine, permissions
as middleware), picks the right runtime for the right reasons, and — unusually
for this genre — bakes in **boss fights** and **labs with acceptance criteria**.
I'll use it as the spine, fill the gaps it leaves, and turn it into an execution
plan you can actually run week by week.

Below: what your doc gets right, what it under-specifies, then the expanded
roadmap with concrete interfaces, test contracts, and the playground repo.

---

## 1. Assessment of `roadmap-00-02.md`

### What it nails

- **The 60-line north star** (`mini-loop.ts`) is the single best thing in the
  document. It compresses the entire agent concept into runnable code and names
  the three things people get wrong: tool results ride the **user role** keyed
  by `tool_use_id`; tool errors are **data returned to the model**, not
  exceptions; the turn budget is non-negotiable.
- **The anti-corruption layer** (`ProviderEvent` + `Provider.stream()`) is the
  right abstraction boundary. Agent core never sees Anthropic/OpenAI wire
  shapes.
- **`Tool<A>` with Zod schema + `risk` field** correctly couples validation and
  policy at the contract level, not scattered through dispatch.
- **Lab 01 (SSE parser split at every byte offset)** is the correct drill. It
  teaches stream framing better than any amount of reading.
- **The system-design lens table** is honest about what you're actually
  practicing (event sourcing, middleware, boundary validation) — that's the
  transition value.
- **Stdlib-first, one dependency (Zod)** is the right stance for a learning
  repo.

### What it under-specifies (the gaps I'll fill)

1. **The state machine is named but never defined.** You list
   `thinking → tool_running → awaiting_approval → done | error | cancelled` but
   don't specify transitions, who owns cancellation, or how `awaiting_approval`
   interacts with streaming. This is the hardest part of the loop to get right
   and the easiest to get wrong silently.
2. **Event sourcing is mentioned but the event schema isn't.** "Append-only
   event log" + "resume = fold over events" is the right idea, but you need the
   concrete event types and the fold function signature before Phase 5, or
   you'll retrofit.
3. **Compaction is underspecified.** "Summarize old turns at ~80% budget" hides
   the hard questions: what's the budget unit (tokens? messages?), what's
   preserved verbatim (system prompt? last N turns? tool results?), and how do
   snapshots interact with the event log?
4. **The provider contract has no request side.** `ProviderEvent` covers
   responses; `TurnRequest` is referenced but undefined. The normalized request
   shape is where Anthropic/OpenAI divergence actually bites (system prompt
   placement, tool schema format, tool-result role).
5. **No error taxonomy.** Retries, cancellation, and policy denial all flow
   through the loop differently. You need a typed error union before Phase 2, or
   the loop becomes a try/catch swamp.
6. **Policy is described as pure functions but the `ctx` is undefined.** What
   does `decide(tool, args, ctx)` receive? Session allowlist? Cwd? Prior
   decisions? This determines whether allow-session works.
7. **Evals are named but not designed.** "Fixture dir + task + assertions" is
   right, but the harness/model separation needs a concrete runner contract.
8. **No estimate of token/cost accounting plumbing.** Usage arrives in provider
   events, but where it's accumulated and how it gates compaction isn't
   specified.
9. **Distribution is thin.** `--compile --target` is named; version stamping,
   `--help` generation, and the compile matrix script aren't.
10. **Windows is listed as a target but never addressed.** Path jail via
    `realpath` + prefix check breaks on Windows drive letters and
    case-insensitivity. Either commit to handling it or scope it out explicitly.

The roadmap below keeps your phase structure and boss fights, adds the missing
contracts, and makes each phase's acceptance criteria mechanically checkable.

---

## 2. The five contracts, fully specified

Your doc says "define the contracts first" — here they are. Build these in Phase
0/1 before any implementation.

### 2.1 Provider contract (both directions)

```ts
// src/providers/types.ts

export type Role = "system" | "user" | "assistant" | "tool";

export interface TurnRequest {
  system: string; // hoisted; adapters place it correctly
  messages: NormalizedMessage[]; // excludes system
  tools: ToolSchema[]; // JSON Schema, provider-agnostic
  maxTokens: number;
  model: string;
  signal: AbortSignal; // cancellation propagates here
}

export type NormalizedMessage =
  | { role: "user"; content: string }
  | { role: "assistant"; content: string; toolCalls?: ToolCall[] }
  | { role: "tool"; callId: string; content: string; isError: boolean };

export interface ToolCall {
  id: string;
  name: string;
  args: unknown; // unvalidated; boundary validates
}

export interface ToolSchema {
  name: string;
  description: string;
  inputSchema: Record<string, unknown>; // JSON Schema object
}

export type ProviderEvent =
  | { type: "text_delta"; text: string }
  | { type: "tool_call"; id: string; name: string; args: unknown }
  | { type: "usage"; input: number; output: number }
  | { type: "done"; stop: "end_turn" | "tool_use" | "max_tokens" }
  | { type: "error"; error: HarnessError };

export interface Provider {
  readonly name: string;
  stream(req: TurnRequest): AsyncIterable<ProviderEvent>;
}
```

**Why `system` is hoisted:** Anthropic takes it as a top-level field, OpenAI as
a `role: "system"` message. Hoisting it makes the adapter's job mechanical and
prevents the loop from ever thinking about it. **Why `ToolCall.args` is
`unknown`:** validation happens in the tool registry, not the provider. The
provider's job is wire normalization only.

### 2.2 Tool contract

```ts
// src/tools/types.ts
import { z } from "zod";

export type Risk = "read" | "write" | "exec";

export interface ToolContext {
  cwd: string;
  sessionId: string;
  signal: AbortSignal;
  // policy needs these to decide
  priorDecisions: ReadonlyMap<string, "allow" | "deny">;
}

export type ToolResult =
  | { ok: true; content: string }
  | { ok: false; content: string; retryable: boolean };

export interface Tool<A = unknown> {
  name: string;
  description: string; // prompt engineering; review it like code
  schema: z.ZodType<A>;
  risk: Risk;
  execute(args: A, ctx: ToolContext): Promise<ToolResult>;
}
```

**Key detail your doc implies but doesn't state:** `ToolResult` is a
discriminated union, and **errors are results**. `execute` never throws for
expected failures (bad path, missing file, permission denied) — it returns
`{ ok: false }`. It may throw only for programmer errors (impossible state). The
registry catches throws and converts them to `{ ok: false, retryable: false }`
with a stack-free message, so the model sees a clean error.

**Schema→JSON Schema conversion:** write one function
`zodToJsonSchema(tool.schema)` in Phase 2. Zod v4 has `z.toJSONSchema`; use it,
don't hand-roll.

### 2.3 Policy contract

```ts
// src/policy/types.ts
export type Decision = "allow" | "deny" | "ask";

export interface PolicyContext {
  cwd: string;
  sessionId: string;
  mode: "plan" | "execute" | "yolo";
  priorDecisions: ReadonlyMap<string, "allow" | "deny">; // key: `${tool}:${argsHash}`
  audit: (entry: AuditEntry) => void;
}

export function decide(tool: Tool, args: unknown, ctx: PolicyContext): Decision;
```

**Your doc's gap:** `ctx` needs `mode`, `priorDecisions`, and an `audit` sink.
Without `priorDecisions` keyed by an args hash, "allow-session" can't
distinguish "allow `write_file` to `foo.ts` for this session" from "allow all
writes." Hash `tool.name + stableStringify(args)`.

**Path jail:** `decide` for `risk: "write" | "exec"` with a `path` arg must
resolve `realpath(dirname(path))` + prefix-check against `realpath(cwd)`.
Symlink escape test: create `cwd/link → /tmp`, then
`write_file({ path: "link/evil" })` must be denied. Your doc names this; the
contract makes it testable.

### 2.4 Loop state machine

```ts
// src/agent/state.ts
export type LoopState =
  | { kind: "idle" }
  | { kind: "calling_model"; turn: number }
  | { kind: "streaming"; turn: number; partial: string }
  | { kind: "dispatching"; turn: number; calls: ToolCall[] }
  | { kind: "awaiting_approval"; turn: number; call: ToolCall; decision: "ask" }
  | { kind: "executing"; turn: number; call: ToolCall }
  | { kind: "done"; reason: "end_turn" | "max_turns" | "cancelled" }
  | { kind: "failed"; error: HarnessError };

export type LoopEvent =
  | { type: "model_start"; turn: number }
  | { type: "text"; turn: number; text: string }
  | { type: "tool_requested"; turn: number; call: ToolCall }
  | { type: "approval_needed"; turn: number; call: ToolCall }
  | { type: "approval_result"; turn: number; callId: string; approved: boolean }
  | { type: "tool_result"; turn: number; callId: string; result: ToolResult }
  | { type: "usage"; turn: number; input: number; output: number }
  | { type: "turn_complete"; turn: number; stop: StopReason }
  | { type: "loop_complete"; reason: DoneReason }
  | { type: "loop_failed"; error: HarnessError };

export async function* runLoop(
  provider: Provider,
  registry: ToolRegistry,
  policy: PolicyContext,
  initial: NormalizedMessage[],
  opts: { maxTurns: number; signal: AbortSignal }
): AsyncIterable<LoopEvent>;
```

**This is the biggest addition to your doc.** The loop is an async generator of
`LoopEvent`s. The CLI subscribes and renders. The session store subscribes and
appends. Tests subscribe and assert. No rendering inside the loop, no logging
inside the loop, no approval prompting inside the loop — the loop emits
`approval_needed` and waits for the caller to push a decision via an async
queue. That's how `awaiting_approval` stays cancellable and testable.

**Cancellation ownership:** the `signal` passed to `runLoop` is the single
source of truth. `provider.stream(req)` receives it; `tool.execute(args, ctx)`
receives it. `runLoop` checks `signal.aborted` between every state transition
and emits `loop_complete { reason: "cancelled" }`. Double Ctrl+C at the CLI
level aborts the signal; single Ctrl+C aborts only the current turn (a child
AbortController per turn, linked to the root).

### 2.5 Session event log

```ts
// src/store/events.ts
export type SessionEvent =
  | { seq: number; ts: number; type: "user_message"; content: string }
  | { seq: number; ts: number; type: "assistant_text"; content: string }
  | {
      seq: number;
      ts: number;
      type: "tool_call";
      callId: string;
      name: string;
      args: unknown;
    }
  | {
      seq: number;
      ts: number;
      type: "tool_result";
      callId: string;
      ok: boolean;
      content: string;
    }
  | {
      seq: number;
      ts: number;
      type: "approval";
      callId: string;
      decision: "allow" | "deny";
    }
  | { seq: number; ts: number; type: "usage"; input: number; output: number }
  | {
      seq: number;
      ts: number;
      type: "compaction";
      summary: string;
      replacedSeqs: [number, number];
    }
  | { seq: number; ts: number; type: "turn_end"; stop: StopReason };

export function foldToMessages(events: SessionEvent[]): NormalizedMessage[];
```

**Your doc's gap:** the event schema. The `compaction` event is the subtle one —
it names a _range_ of `seq`s it replaces and stores the summary.
`foldToMessages` walks events in order, and when it hits a compaction event, it
emits one `{ role: "assistant", content: summary }` message and skips all events
whose `seq` falls in `replacedSeqs`. Resume =
`foldToMessages(loadEvents(sessionId))`. Snapshot = the folded messages plus
`lastSeq`; on load, fold only events after `lastSeq` and append. This is the
full event-sourcing design your doc gestures at.

**Why `assistant` role for the summary:** it's the model's own recollection of
what happened. Putting it in `user` role makes the model treat it as a new
instruction. Minor but it matters.

### 2.6 Error taxonomy

```ts
// src/util/errors.ts
export type HarnessError =
  | { kind: "provider_http"; status: number; body: string; retryable: boolean }
  | { kind: "provider_stream"; message: string; retryable: boolean }
  | { kind: "validation"; tool: string; issues: z.ZodIssue[] }
  | { kind: "policy_denied"; tool: string; reason: string }
  | { kind: "tool_failed"; tool: string; message: string; retryable: boolean }
  | { kind: "cancelled" }
  | { kind: "budget_exceeded"; turns: number };
```

**Routing rule:** `validation`, `policy_denied`, and `tool_failed` become
`ToolResult { ok: false }` fed back to the model. `provider_http` with
`retryable: true` triggers backoff retry (max 3, jittered). `provider_http`
non-retryable, `provider_stream`, `cancelled`, and `budget_exceeded` terminate
the loop with `loop_failed` / `loop_complete`. This taxonomy is what keeps the
loop from becoming a try/catch swamp.

---

## 3. Expanded roadmap

Your phase structure is right. I'm keeping it and adding: the contracts to build
in each phase, the acceptance criteria as concrete tests, and the gaps closed.

### Phase 0 — Bun as a systems runtime (2–3 days)

**Build:** `hl doctor` (as you specified) **plus** the contract files above as
empty-ish stubs with `// TODO` bodies, so TypeScript compiles and the shapes are
locked before implementation.

**New acceptance criteria:**

- `hl doctor --json` outputs
  `{ apiKey: boolean, git: boolean, cwd: string, bun: string }` and exits 0.
- `bun test` runs one trivial test per contract file (type-level smoke tests:
  `const _: Provider = ...`).
- `./dist/hl doctor` runs on a clean container (test with
  `docker run --rm -v $PWD:/w oven/bun:distroless` or just `scratch` image).

**Gap filled:** contract stubs mean Phase 1–5 never redefine shapes; they only
fill bodies.

### Phase 1 — Wire protocol & streaming (week 1)

**Build:** as you specified, plus:

- `parseSSE` returns `AsyncIterable<{ event: string; data: string }>` — the
  framing layer, no JSON parsing. A separate `parseAnthropicStream` consumes
  frames and yields `ProviderEvent`s.
- Retry policy: `retry.ts` with
  `withRetry(fn, { maxAttempts: 3, baseMs: 500, jitter: true, retryOn: (e) => e.kind === "provider_http" && e.retryable })`.
  **Idempotency note:** model calls are not idempotent (they cost tokens and
  produce different output), so retries are only safe for 429/5xx _before_ any
  body bytes are received. Once streaming starts, a mid-stream error is not
  retried — it surfaces to the loop.
- `AbortSignal` plumbing: `provider.stream(req)` must check `req.signal.aborted`
  before each `yield` and in the fetch's `signal` option.

**Acceptance criteria:**

- SSE parser tests: split a recorded Anthropic stream at **every byte offset**
  (your criterion — keep it), plus: multi-line `data:`, `event:` with no
  `data:`, comment lines (`:` prefix), `[DONE]` sentinel, CRLF line endings.
- Cancellation test: start a stream against a mock server that sends 3 chunks
  then stalls; abort after chunk 2; assert the generator yields exactly the
  pre-abort events and terminates within 50ms.
- Retry test: mock server returns 429 twice then 200; assert 3 attempts, 200
  result, backoff timings within tolerance (fake timers).
- **New:** mid-stream error test: mock server sends 2 chunks then closes; assert
  no retry, error event surfaced.

### Phase 2 — The agent loop (week 2)

**Build:** as you specified, plus:

- Implement `runLoop` as the async generator from §2.4.
- Implement `ToolRegistry` with `register(tool)`, `list()`, `toSchemas()`,
  `execute(call, ctx)` — execute validates args against `tool.schema`, runs
  policy `decide`, prompts if `ask`, runs `tool.execute`, wraps result. **The
  registry is where policy and validation compose; the loop never calls
  `tool.execute` directly.**
- Tools: `read_file`, `list_dir`, `glob`, `write_file` (write gated by
  approval).
- `zodToJsonSchema` wrapper.

**Acceptance criteria:**

- `hl ask "write NOTES.md summarizing this repo"` succeeds via ≥2 tool turns,
  unattended except the write approval prompt.
- Loop tests with a **scripted mock provider** (below) covering: end_turn on
  first turn; one tool turn then end_turn; tool error fed back and model
  self-corrects; validation error fed back; policy deny fed back; max_turns hit;
  cancellation mid-stream; cancellation mid-tool-execution.
- **New:** a test asserting `runLoop` never calls `console.*` — subscribe to
  `LoopEvent`, assert the sequence matches an expected trace.

**Mock provider design (build this now, it pays off through Phase 7):**

```ts
// src/providers/mock.ts
export interface ScriptedTurn {
  events: ProviderEvent[]; // yielded in order
  delayMs?: number; // optional, for cancellation tests
}
export function mockProvider(
  turns: ScriptedTurn[],
  opts?: { failAt?: number }
): Provider;
```

The mock is a script of turns; each `stream()` call consumes the next turn.
Tests assert on the `LoopEvent` sequence and on the final messages. This is how
you get $0 deterministic loop tests, and it's the foundation of the eval runner
in Phase 7.

### Phase 3 — Provider abstraction & config (week 3)

**Build:** as you specified, plus:

- `openai.ts` adapter must handle: system prompt as a message, tool schema
  format (`{ type: "function", function: { name, description, parameters } }`),
  tool results as `role: "tool"` messages with `tool_call_id`, and **streaming
  tool-call deltas** (OpenAI streams `function.arguments` as a string that must
  be concatenated per `index` before JSON.parse). This last part is the real
  divergence and the reason the adapter exists.
- Config layering: `defaults < ~/.hl/config.json < .env < flags`. Implement as a
  pure `resolveConfig(sources: ConfigSource[]): Config` so it's testable without
  touching the filesystem.
- `--provider` flag selects adapter; `--model` overrides.

**Acceptance criteria:**

- Same scripted task runs on Anthropic and OpenAI adapters, producing
  **identical `LoopEvent` sequences** (normalize usage numbers out).
- OpenAI streaming tool-call test: a recorded stream where `arguments` is split
  across 3 deltas reassembles to valid JSON.
- Config resolution tests: each layer overrides the previous; missing keys fall
  through; invalid values error with the source named.

### Phase 4 — Policy & safety (week 3–4)

**Build:** as you specified, plus:

- Implement `decide` per §2.3. `mode` from config/flag.
- Path jail: `realpath` both sides, prefix check with trailing separator to
  avoid `/cwd-evil` matching `/cwd`. **Windows:** either normalize drive letters
  to lowercase and use `path.win32` semantics, or explicitly scope the jail to
  POSIX and document it. Recommend: implement `isPathInside(child, parent)` with
  platform branch, test both branches with `path.win32`/`path.posix` fixtures —
  you don't need Windows to test the logic.
- Allow-session: `priorDecisions` map keyed by
  `${tool.name}:${sha256(stableStringify(args))}`. "Allow session" inserts;
  subsequent identical calls return `allow` without prompting.
- Audit log: append to the session event log as `approval` events; also a
  `~/.hl/audit.jsonl` append-only file for cross-session audit.

**Acceptance criteria:**

- Policy unit tests: read auto-allow in all modes except `plan` (where writes
  deny, not ask); write/shell ask in `execute`, allow in `yolo`, deny in `plan`;
  symlink escape denied; `..` traversal denied; absolute path outside cwd
  denied; allow-session suppresses second prompt for identical args but not for
  different args; audit entry written for every side effect.
- **New:** a test asserting `decide` is pure — call it twice with the same
  inputs, get the same output, no filesystem mutation (except `audit`, which is
  injected and can be a no-op).

### Phase 5 — Context & sessions (week 4–5)

**Build:** as you specified, plus the event schema from §2.5 and:

- `foldToMessages` per §2.5.
- Compaction:
  `compact(messages, budget): { messages: NormalizedMessage[]; summary: string; replacedRange: [number, number] }`.
  Budget unit: **tokens**, estimated by a cheap heuristic (chars/4) in Phase 5,
  replaced by real usage from provider events when available. Preserve: system
  prompt (always), last 2 turns verbatim (always), all tool results from the
  current turn (always). Summarize: everything older. Summary is a `user`
  message asking the model to summarize? No — **it's an assistant message
  generated by a separate model call** with a "summarize this transcript for
  continuation" prompt. That call is itself budgeted and logged.
- Snapshot: `{ messages, lastSeq, tokenCount }` stored in SQLite `snapshots`
  table; on load, if snapshot exists, fold events after `lastSeq` and prepend
  snapshot messages.

**Acceptance criteria:**

- Kill the process mid-session (SIGKILL during a tool execution), resume:
  `hl --resume` reconstructs the transcript up to the last completed event; the
  interrupted tool call is **not** in the transcript (it was never completed),
  and the loop resumes from the last `turn_end` or the user message, whichever
  is later.
- Long session compaction: a scripted session of 100 turns with a 4k-token
  budget compacts at ~80%, the resulting transcript contains the summary + last
  2 turns, and a follow-up question that references a fact from turn 10 is
  answered correctly (assert the summary contains the fact).
- Event log is append-only: test opens the DB, attempts an UPDATE, asserts it's
  rejected (use a trigger or a repository-level guard).

### Phase 6 — Real CLI UX (week 5–6)

**Build:** as you specified, plus:

- REPL: readline with history (`~/.hl/history`), slash commands `/model`,
  `/clear`, `/compact`, `/sessions`, `/resume <id>`, `/exit`, `/help`.
- Rendering: subscribe to `LoopEvent`; `text_delta` streams to stdout;
  `tool_requested` prints `⚙ name(args)` to stderr; `approval_needed` prints a
  diff for writes and a y/n/a(dd-session) prompt; `usage` accumulates a running
  token counter in the status line.
- Ctrl+C: single = abort current turn (child AbortController), double within
  500ms = exit. Implement with a `SIGINT` handler that tracks last-press
  timestamp.
- `--help` generated from a command registry, not hand-written.
- Shell completion: `hl completion bash|zsh|fish` emits a script.

**Acceptance criteria:**

- A real 10-minute coding session using only `hl` completes without the tool
  annoying you (your criterion — keep it, it's the right one).
- Diff preview test: `write_file` approval shows a unified diff for an existing
  file, full content for a new file.
- Ctrl+C test: send SIGINT during streaming, assert the turn aborts and the REPL
  returns to prompt within 100ms; send two SIGINTs 200ms apart, assert process
  exits 130.

### Phase 7 — Testing, evals, distribution (week 6–7)

**Build:** as you specified, plus:

- Golden SSE fixtures: `tests/fixtures/sse/*.txt` recorded from real API calls
  (scrub keys), with a manifest of expected `ProviderEvent` sequences.
- Eval runner contract:

```ts
// evals/run.ts
export interface EvalTask {
  id: string;
  prompt: string;
  setup?: (dir: string) => Promise<void>; // seed files
  assertions: EvalAssertion[];
  budget: { maxTurns: number; maxTokens: number };
}
export type EvalAssertion =
  | { kind: "file_exists"; path: string }
  | { kind: "file_contains"; path: string; substring: string }
  | { kind: "file_matches"; path: string; pattern: RegExp }
  | { kind: "transcript_contains"; substring: string }
  | { kind: "exit_reason"; reason: DoneReason };
```

- Eval runner runs each task in a temp dir with a real provider, applies
  assertions, reports pass/fail + token cost. Run it manually (`bun run evals`),
  not in CI (nondeterministic, costs money).
- Compile matrix: `scripts/build.ts` loops targets, stamps version from
  `package.json` + git SHA into a `--define __VERSION__` constant, outputs to
  `dist/hl-<target>`.

**Acceptance criteria:**

- `bun test` green offline, $0 (all provider calls mocked).
- Eval suite ≥80% on a real model (your criterion — keep it), with the failing
  20% documented as known model limitations, not harness bugs.
- Binaries for linux-x64, darwin-arm64, windows-x64; `hl --version` prints
  `0.x.y-<sha>`; `hl doctor` runs on each.

### Phase 8 — Stretch: protocols & scale (week 8+)

**Build:** as you specified, plus:

- MCP client: JSON-RPC over stdio via `Bun.spawn`. Namespace tools as
  `mcp__<server>__<tool>`. Register them in the same `ToolRegistry` with
  `risk: "exec"` by default (MCP tools can do anything). Connection lifecycle:
  spawn on demand, kill on exit, restart on crash with backoff.
- Parallel tool calls: when the model returns N tool calls in one turn, execute
  with a concurrency limit (default 4), respecting per-tool policy (exec tools
  serialize). Results collected in original order, appended as one user message
  with N tool_result blocks.
- Subagents: a `spawn_subagent` tool that runs a nested `runLoop` with a scoped
  registry (read-only tools only), a turn budget, and a separate session. The
  subagent's final text is the tool result. This is how you practice budget
  propagation and capability scoping.
- Cost tracking: per-session and per-turn token totals, priced by a model table,
  surfaced in `hl sessions --cost`.

**Acceptance criteria:**

- A real MCP server's tools appear in `hl tools list`, namespaced, and a task
  using one succeeds.
- Parallel tool test: scripted provider returns 3 tool calls; assert execution
  overlap (timestamps) and result ordering.
- Subagent test: subagent cannot call `write_file`; its budget exhaustion
  surfaces as a tool error, not a loop crash.

---

## 4. The playground repo, expanded

Your tree is right. I'm adding the files the contracts imply:

```text
harness-lab/
├── package.json
├── tsconfig.json
├── .env.example
├── labs/
│   ├── 00-bun-basics/
│   │   └── doctor.ts
│   ├── 01-wire-protocol/
│   │   ├── sse-parser.ts          # you write
│   │   ├── anthropic-stream.ts    # frames → ProviderEvent
│   │   └── fixtures/              # recorded streams, nasty splits
│   ├── 02-agent-loop/
│   │   └── mini-loop.ts           # the 60-line north star
│   └── 03-policy-drill/
│       └── decide.ts
├── src/
│   ├── cli/        main.ts · args.ts · repl.ts · render.ts · completion.ts
│   ├── agent/      loop.ts · state.ts · context.ts · compact.ts · retry.ts
│   ├── tools/      types.ts · registry.ts · fs.ts · shell.ts · zod-schema.ts
│   ├── providers/  types.ts · anthropic.ts · openai.ts · mock.ts
│   ├── policy/     types.ts · permissions.ts · path-jail.ts · audit.ts
│   ├── store/      config.ts · events.ts · sessions.ts · snapshots.ts
│   └── util/       errors.ts · stable-stringify.ts · version.ts
├── tests/
│   ├── contracts.test.ts          # type-level smoke tests
│   ├── sse-parser.test.ts
│   ├── loop.test.ts               # against mock provider
│   ├── policy.test.ts
│   ├── path-jail.test.ts
│   ├── config.test.ts
│   ├── compact.test.ts
│   └── session-resume.test.ts
├── evals/
│   ├── tasks/                     # *.task.ts
│   └── run.ts
├── scripts/
│   └── build.ts
└── dist/                          # gitignored
```

**Additions vs your tree:** `retry.ts`, `compact.ts`, `path-jail.ts`,
`audit.ts`, `snapshots.ts`, `completion.ts`, `stable-stringify.ts`,
`version.ts`, `zod-schema.ts`, `contracts.test.ts`, `session-resume.test.ts`,
`eval run.ts` contract. Each is small and each maps to a gap identified in §1.

**package.json additions:**

```json
{
  "scripts": {
    "dev": "bun run src/cli/main.ts",
    "test": "bun test",
    "test:watch": "bun test --watch",
    "typecheck": "tsc --noEmit",
    "build": "bun run scripts/build.ts",
    "build:dev": "bun build src/cli/main.ts --compile --outfile dist/hl",
    "evals": "bun run evals/run.ts"
  }
}
```

---

## 5. The north star, annotated with the contracts

Your `mini-loop.ts` stays as-is for Lab 02 — it's the teaching artifact. But
Phase 2's real `runLoop` should differ in exactly these ways, and the diff is
the lesson:

| `mini-loop.ts`                   | `src/agent/loop.ts`                             | Why                      |
| -------------------------------- | ----------------------------------------------- | ------------------------ |
| `callModel` returns full JSON    | `provider.stream` yields `ProviderEvent`s       | streaming + cancellation |
| `executeTool` inlines validation | `registry.execute` validates + policy + prompts | single composition point |
| Errors returned as strings       | `ToolResult` discriminated union                | type-safe routing        |
| `for turn < 10`                  | `maxTurns` from budget, emits `loop_complete`   | observable termination   |
| `console.error` for tool calls   | emits `tool_requested` event                    | loop has no IO           |
| No cancellation                  | `signal` threaded through every await           | Ctrl+C works             |
| No usage tracking                | `usage` events accumulated by subscriber        | compaction input         |
| Hardcoded Anthropic              | `Provider` interface                            | two providers, one loop  |

**Recommendation:** keep `mini-loop.ts` unmodified as the reference; write
`src/agent/loop.ts` fresh. The diff between them is your Phase 2 study material.

---

## 6. Start today (revised)

Your three steps are right. Add two:

1. `bun init harness-lab`, paste package.json, create the tree, commit. **Also
   create the six contract files from §2 as stubs** — `providers/types.ts`,
   `tools/types.ts`, `policy/types.ts`, `agent/state.ts`, `store/events.ts`,
   `util/errors.ts`. This is ~30 minutes and saves refactors across every
   subsequent phase.
2. `.env` with `ANTHROPIC_API_KEY`. No key? Ollama later; Phases 0–2 drills and
   all mock tests cost $0.
3. Lab 00: `doctor.ts`, compile, tag `v0.0-doctor`.
4. **New:** Lab 01's SSE parser. It's the highest-leverage drill in the repo —
   do it before the loop, because the loop's streaming path depends on it and
   you want the framing layer correct before it's buried under agent logic.
5. **New:** write `mockProvider` and the scripted-turn type. You'll use it in
   Phase 2 tests, Phase 3 parity tests, and Phase 7 eval infrastructure.
   Building it in week 1 means every subsequent phase has a $0 test path.

---

## 7. Summary of changes to your document

- **Added** five full contracts (provider both directions, tool, policy with
  `PolicyContext`, loop state machine + `LoopEvent`, session event log with
  compaction semantics, error taxonomy). These were named or implied in your
  doc; they're the load-bearing pieces.
- **Added** the `runLoop` async-generator signature and the rule that the loop
  has no IO — subscribers render, persist, and test. This makes
  `awaiting_approval` cancellable and the loop traceable.
- **Added** the mock provider design and moved it to week 1, because it's
  infrastructure for three later phases.
- **Added** OpenAI streaming tool-call delta reassembly as the specific
  divergence the adapter must handle — your doc says "adapter" but doesn't name
  the hardest part.
- **Added** compaction contract: token budget, preserve rules, summary as
  assistant message, snapshot + tail-fold on resume.
- **Added** path-jail platform branch and the `/cwd-evil` prefix bug.
- **Added** error taxonomy routing rules.
- **Added** eval runner contract.
- **Added** contract stubs to Phase 0 and `mockProvider` to the start-today
  list.
- **Kept** your phase structure, boss fights, north star, lab specs, and repo
  tree — they're good and the additions sit inside them.
