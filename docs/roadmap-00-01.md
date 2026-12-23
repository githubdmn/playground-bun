# AI harness theory

# AI Harness Theory Report: From Stateless Function to Executable Agent Runtime

## Core Thesis

**An AI Harness is a stateful runtime loop wrapped around a stateless language
model.** The model itself does only one thing: receive messages, output text or
tool-call requests. The Harness drives the loop — calling the model, parsing
tool requests, executing tools, feeding results back, deciding the next step —
while managing context budgets, permission policies, session persistence, and
observability.

A key corollary: **the Harness is the product; the model is a component.**
Claude Code, Codex CLI, and Aider run on the same or similar models; the
difference is entirely in the Harness's engineering thickness. This means every
layer of hardening you practice (stream parsing, permission middleware, event
sourcing, context compaction) is transferable systems-design skill, not
API-specific glue code.

## 1. Why Models Need a Harness

### 1.1 The Statelessness of Models

An LLM API is a pure function: `messages in → text out`. It has no memory, no
filesystem, cannot execute anything. Every call is independent — the model
doesn't know what happened in the previous call unless you re-inject the history
into this request.

This has two direct consequences:

**First, the agent's "memory" is entirely under your control.** What's in the
model's context window depends entirely on what you put in the `messages` array.
Conversation history, tool execution results, system instructions, todo lists —
all actively injected by you.

**Second, context grows continuously.** Every tool-call turn appends content to
the message list. Without management, you quickly hit the model's window limit
or lose cost control.

### 1.2 The Protocol Nature of Tool Calling

The model cannot execute tools. It can only output a structured request saying
"please call `get_weather` with `{"city": "Vienna"}`." Actual execution happens
client-side.

The complete tool interaction loop:

1. Client sends request with message history and tool definitions
2. Model outputs a `tool.call` event with tool name and arguments, ending with
   `stop_reason: "tool_use"`
3. Client executes the function locally
4. Client sends a new request containing the original history, the assistant's
   tool call, and a `role: "tool"` result message
5. Model reads the result and generates the final text response

One easily-missed detail: **tool results are returned in the `tool` role (or
Anthropic's `user` role content block), and must be associated with the specific
call via `tool_call_id`**. Tool definitions must be re-sent with every request
because the model is stateless.

### 1.3 From Function to Agent

A single tool call doesn't yet constitute an "agent." The hallmark of an agent
is **multi-step autonomous progression**: after seeing a tool result, the model
may decide to call another tool, or revise its earlier plan based on the result,
looping until the task completes.

This loop has several names in the literature: Observe–Think–Act (OTA),
Thought–Action–Observation (TAO), ReAct. The core structure is identical:
**reasoning and action alternate, observations feed into the next round of
reasoning**. ReAct's contribution was including "thinking" in the action space,
letting the model output a reasoning chain before calling tools, reducing blind
calls.

The Harness's engineering responsibility is making this loop run reliably,
controllably, and observably.

## 2. The Core Loop of the Harness

### 2.1 The Loop as a State Machine

Viewing the loop as a state machine helps separate cross-cutting concerns
(rendering, persistence, approval) from core logic. A complete state set:

```text
idle → calling_model → streaming → dispatching
                                      ├→ awaiting_approval → executing
                                      └→ executing
                                              ↓
                                         next turn / done / failed
```

Every state transition emits events. **The loop itself does no IO** — it only
emits events, and subscribers decide how to handle them: CLI renders text,
session store appends to log, tests assert sequences, approval module pops
prompts.

The value of this design: `awaiting_approval` can suspend indefinitely without
blocking other logic, cancellation signals propagate uniformly, and tests can
verify each transition precisely with a scripted mock provider.

### 2.2 Termination Conditions

The loop cannot run forever. Three termination mechanisms are mandatory:

**Natural termination**: model returns `stop_reason: "end_turn"`, no more tool
requests. Normal completion.

**Budget termination**: maximum turns or maximum token budget reached. A hard
guardrail preventing infinite tool-call loops. Microsoft's Harness
implementation gives function calls a "configurable per-request iteration limit"
by default.

**Exception termination**: unrecoverable errors (non-retryable HTTP errors,
stream parse failures, user cancellation). Recoverable errors (tool execution
failures, validation failures, permission denials) should NOT terminate the loop
— they should be returned as tool results so the model can correct itself.

### 2.3 Errors as Data

One of the most counterintuitive but most important Harness design principles:
**expected errors during tool execution are data returned to the model, not
exceptions that kill the loop.**

The model calls `read_file({path: "../etc/passwd"})`, path escapes cwd. The
Harness should not throw and terminate; it should return
`{ok: false, content: "ERROR: path escapes cwd"}` as a `tool_result` fed back.
The model sees this result and typically tries another path or a different
strategy.

Same for validation failures, permission denials, missing files — all return to
the model as structured error results. Only programmer errors (impossible
states, type violations) should throw.

The practical implication: `ToolResult` should be a discriminated union,
`execute` returns `{ok: false}` for expected failures rather than `throw`. The
registry validates schema and checks policy before calling `execute`, wrapping
failures as results too.

## 3. The Layered Architecture of the Harness

### 3.1 Five Contract Layers

Microsoft's Agent Harness architecture divides components into: chat client,
chat pipeline, agents and context providers, middleware and decorators,
application UX. This maps to a more general five-layer contract:

**Provider layer**: normalizes different APIs' wire formats into a unified event
stream. Agent core consumes only `ProviderEvent`, never touching Anthropic's
`content_block_delta` or OpenAI's `choices[0].delta.tool_calls`.

**Tool layer**: each tool is an RPC endpoint with a schema. `name`,
`description` (this is prompt engineering — write it seriously), `schema`
(runtime validation of model arguments), `risk` (drives policy layer),
`execute`.

**Policy layer**: pure-function middleware.
`decide(tool, args, ctx) → allow | deny | ask`. No IO, fully unit-testable.
Context includes current mode (plan/execute/yolo), prior session decisions,
audit callback.

**Agent layer**: loop, state machine, context budget. Knows Provider and
ToolRegistry interfaces, not any concrete implementation.

**Store layer**: event sourcing. Session state is not "the current message list"
but an append-only event log. Resume = fold over the event log.

### 3.2 Why Contracts Before Implementation

If you write implementation before extracting interfaces, you almost inevitably
end up with "Anthropic adapter leaks into the loop" or "policy logic scattered
across tool execution." The cost of contract-first is half an hour of stub
files; the benefit is five subsequent phases without large refactors.

Specifically, the `Provider` interface's request side needs `TurnRequest`, where
`system` is hoisted to a top-level field. The reason: Anthropic takes the system
prompt as a separate parameter, OpenAI as a `role: "system"` message. After
hoisting, the adapter's job becomes mechanical conversion, and the loop never
needs to know this difference.

`ToolCall.args` is typed `unknown`, not `Record<string, unknown>` or a concrete
type. Validation happens in ToolRegistry, not Provider. Provider's
responsibility stops at wire-format normalization.

## 4. Streaming Protocols and SSE Parsing

### 4.1 Why Streaming Is Essential

Agent operations are inherently long: multi-turn tool calls, long text
generation, reasoning chains. Without streaming, users stare at a blank screen
for 10–30 seconds unsure whether the system is working. Streaming lets users see
"thinking is forming," builds trust, and allows early intervention (if direction
is wrong, cancel).

From an engineering angle, streaming brings another key capability:
**cancellation propagation**. When the user presses Ctrl+C, ongoing HTTP
requests and tool execution must abort immediately. This requires `AbortSignal`
threaded through the Provider's `fetch`, the SSE parse loop, and every `await`
point in tool execution.

### 4.2 SSE Frame Parsing Pitfalls

The Server-Sent Events wire format looks simple:
`event: <type>\ndata: <json>\n\n`. But real streaming parsing has traps:

**Frames across chunk boundaries**: TCP doesn't guarantee each `read()` returns
a complete frame. A `data: {...}` may be split across two reads. The parser must
maintain a buffer and emit frames only when it sees the complete `\n\n`
delimiter.

**Multi-line data**: SSE spec allows one event to have multiple `data:` lines;
the client must concatenate. Most LLM APIs don't use this, but a correct parser
should handle it.

**Comment lines and heartbeats**: Lines starting with `:` are comments and
should be ignored. Some services use them to keep connections alive.

**Sentinel events**: OpenAI uses `data: [DONE]` to mark stream end. Anthropic
uses `event: message_stop`. The parser must convert sentinels into unified
`done` events.

**Byte-level split testing**: The strictest acceptance criterion is splitting a
recorded stream at every byte offset, feeding it to the parser, and asserting
all cases reassemble correctly. Once this test passes, streaming parse
reliability has real assurance.

### 4.3 The Boundary Between Cancellation and Retry

Model calls are not idempotent: retries consume tokens and may produce different
output. The retry policy must be strictly limited:

**Retryable**: HTTP 429 (rate limit), 5xx (server error), occurring before any
response body bytes are received. Use exponential backoff with jitter, max 3
attempts.

**Not retryable**: interruptions after the stream has started. Some content has
been consumed; retrying causes duplication or inconsistency. The error should
surface directly to the loop, which decides whether to terminate or handle as a
tool error.

This boundary must be written into the error taxonomy, or the loop becomes a
try/catch swamp.

## 5. Permissions and Security Model

### 5.1 Agents Cannot Be Their Own Security Authority

Microsoft's phrasing is accurate: agents cannot be their own security authority.
They must run within boundaries defined by developers or organizations and
enforced independently of the agent itself.

The reason is direct: a coding agent asked to "update the website" may need to
read/write the repo, access build tools, and read production config to
understand deployment. Without boundaries, it might "reasonably" decide to
directly modify production config to complete the task — from the model's
perspective this is the fastest path, but it exceeds the permissions the
developer granted.

### 5.2 Risk Classification and Decisions

Tools are classified into three risk levels: `read` (read-only), `write`
(filesystem write), `exec` (command execution). The policy function decides
based on risk level and current mode:

**plan mode**: only `read` allowed. `write` and `exec` are denied directly, not
asked. This is "read-only planning" mode.

**execute mode**: `read` auto-allowed. `write` and `exec` require asking. Users
can choose "allow once" or "allow for this session."

**yolo mode**: everything auto-allowed. For trusted automation environments.

"Allow for this session" requires storing prior decisions keyed by
`${tool.name}:${hash(args)}`. Storing by tool name alone turns "allow writing
`foo.ts`" into "allow all writes," losing granularity.

### 5.3 Path Jail Traps

Path escape checking is the most common source of policy-layer vulnerabilities.
The correct approach:

`realpath` the target path's parent directory, `realpath` the working directory,
then check the target has the working directory as a prefix. **The prefix check
must include a trailing path separator**, otherwise `/cwd-evil` matches the
`/cwd` prefix.

Also handle symlink escape: `cwd/link → /tmp`, then
`write_file({path: "link/evil"})`. After `realpath`, the target is in `/tmp`;
the prefix check should deny.

Windows has drive-letter case and `path.win32` semantics issues. Either
implement a platform branch and test the logic with `path.win32`/`path.posix`
fixtures (no need to actually run on Windows), or explicitly scope the path jail
to POSIX and document it.

### 5.4 Why Denylists Are Insufficient

Pattern-matching denylists ("forbid `rm -rf`") always leak. Shell has infinitely
many equivalent forms: `rm -fr`, `find . -delete`,
`python -c "import shutil; shutil.rmtree(...)"`. This is why real isolation
requires OS-level containers or sandboxes, not string matching.

What Harness-level policy can do: require approval for `exec` tools, jail paths,
restrict network access (if tools support it). But the ultimate boundary should
be provided by the execution container, with policy defined outside the
container so the agent cannot self-grant additional permissions.

## 6. Context Management and Session Persistence

### 6.1 Context Is a Scarce Resource

Every tool-call turn appends to the message list: assistant tool calls, tool
results, model text output. A moderately complex task (10 tool-call turns) may
produce tens of thousands of tokens of context. Model windows are finite (4k to
200k), and cost scales linearly with tokens.

Context management must answer three questions:

**What's the budget unit?** Recommended: token estimate (chars/4 as heuristic,
replaced by real usage data when available). Message count is a bad unit because
one tool result can be longer than ten user messages.

**What's preserved during compaction?** System prompt always preserved. Last 2
turns always preserved (the model needs to know what it's currently doing).
Current turn's tool results always preserved (the model needs them to decide the
next step). Everything else is compressible.

**How to compress?** Have the model generate a summary of old conversation; the
summary is inserted as an `assistant` message. Use `assistant` role rather than
`user` because the summary is the model's recollection of its own experience,
not a new user instruction.

### 6.2 Event Sourcing: The Correct Definition of Session State

The traditional approach is "save the current message list." Event sourcing's
approach: **save all events that occurred; current state = fold over the event
log.**

Event types include: `user_message`, `assistant_text`, `tool_call`,
`tool_result`, `approval`, `usage`, `compaction`, `turn_end`.

`foldToMessages(events)` scans events in order, accumulating a
`NormalizedMessage[]`. When it encounters a `compaction` event, which records a
replaced `seq` range and a summary, the fold function emits the summary message
and skips all events in that range.

**Resume = load event log → fold → continue loop.** If the process is killed
mid-tool-execution, restart folds to the last `turn_end` or `user_message`; the
interrupted tool call isn't in the log (it never completed), and the loop
resumes from clean state.

**Snapshots are an optimization, not a replacement.** When the event log gets
long, folding slows down. Periodically store the current fold result as a
snapshot (message list + `lastSeq`). On resume, load snapshot, fold only events
after `lastSeq`. The event log remains the source of truth; snapshots can always
be rebuilt from the log.

### 6.3 Storage Semantics for Tool Results

Tool results can be large (reading a big file). Stuffing them all into context
quickly exhausts budget. But discarding them entirely loses information for the
model.

A practical compromise: the event log stores the full result, but injection into
context truncates it. Truncation strategy can be "first N chars + last M chars +
ellipsis," or line-count limits. After seeing the truncation marker, the model
can call the tool again if it needs more (e.g., reading with an offset).

## 7. Multi-Provider Abstraction

### 7.1 Substantive Wire-Format Differences

Anthropic and OpenAI API differences go beyond field names. The real divergence
points:

**System prompt placement**: Anthropic top-level `system` field vs OpenAI
`role: "system"` message. This is why `system` is hoisted to `TurnRequest` top
level.

**Tool schema format**: Anthropic uses `input_schema` (JSON Schema), OpenAI uses
`{type: "function", function: {name, description, parameters}}`.

**Tool result delivery**: Anthropic puts `tool_result` in `user` role content
block arrays, associated via `tool_use_id`. OpenAI uses independent
`role: "tool"` messages with `tool_call_id`.

**Streaming tool-call assembly**: the messiest part. OpenAI streams
`function.arguments` as a string, possibly split into multiple deltas. The
client must accumulate and concatenate by `index`, then `JSON.parse` after the
stream ends. Anthropic's streaming tool calls are complete `input_json_delta`
event sequences, also requiring accumulation.

The Provider adapter's job is absorbing all these differences, outputting a
unified `ProviderEvent` stream: `text_delta`, `tool_call`, `usage`, `done`,
`error`.

### 7.2 The Strategic Value of a Mock Provider

Building a mock provider in Phase 1 is the highest-ROI infrastructure decision.

The mock provider accepts a "scripted turns" array: each turn contains the event
sequence to emit and optional delays. Each `stream()` call consumes the next
turn.

Its uses span the whole project:

- Phase 2: loop logic tests, zero cost, fully deterministic
- Phase 3: parity tests between two real providers — normalized event sequences
  should be identical
- Phase 7: deterministic test path for the eval runner

Without a mock provider, loop tests either depend on real APIs (slow, expensive,
nondeterministic) or manually construct complex stubs (fragile). Scripted turns
solve both.

## 8. Evaluation and Testing Theory

### 8.1 Deterministic Tests vs Statistical Evals

Harness testing must split into two completely different categories:

**Deterministic tests**: verify Harness logic correctness. Loop state
transitions, SSE parsing, policy decisions, path jail, config resolution, event
folding. All use mock providers and fixtures, run offline, zero cost, identical
results every time.

**Statistical evals**: verify the model's task-completion ability within the
Harness. Given real tasks ("write a NOTES.md summarizing this repo"), let a real
model run in the Harness, check assertions (file exists, content contains key
info, completes within budget). Nondeterministic, requires multiple runs.

**Key principle: test the Harness deterministically; eval the model
statistically.** Don't mix them. If an eval fails, first ask: is there a Harness
bug, or did the model just not do well this time? All-green deterministic tests
are the precondition for trusting eval results.

### 8.2 Statistical Noise in Single Runs

An important empirical finding: in agentic evaluation, single-run pass@1
estimates have significant variance. A study collecting 60,000 trajectories on
SWE-Bench-Verified showed single-run pass@1 estimates fluctuating 2.2 to 6.0
percentage points across runs, with standard deviation exceeding 1.5 percentage
points even at temperature 0.

This means: **a 2–3 percentage point "improvement" may just be evaluation
noise.** To measure small improvements, you need multiple independent runs for
the estimate, or statistical power analysis to determine required run count.
pass^k (all k runs pass) and pass@k (at least one of k passes) better
characterize the performance envelope.

Practical implication: if your eval suite runs only once, results are only a
coarse signal. To track improvement trends, run at least 3 times and average, or
design evals as coarse-grained "pass/fail" assertions (like "does the file
contain the key string") rather than fine-grained scores.

### 8.3 The Eval Runner Contract

Eval tasks should contain: `id`, `prompt`, optional `setup` (seed files),
assertion list, budget (max turns, max tokens).

Assertion types should be declarative:

- `file_exists(path)`
- `file_contains(path, substring)`
- `file_matches(path, regex)`
- `transcript_contains(substring)`
- `exit_reason(reason)`

The runner runs each task in a temp directory, applies assertions, reports
pass/fail and token cost. Run manually (`bun run evals`), not in CI
(nondeterministic, costs money).

## 9. Common Design Mistakes

### 9.1 Putting Rendering and Logging Inside the Loop

`console.log` or `console.error` appearing in the loop is a sign of design
failure. It means the loop is coupled to a specific output format, can't run
silently in tests, can't switch rendering between REPL and single-run modes.

Correct approach: the loop only emits `LoopEvent`. CLI subscribes and renders,
tests subscribe and assert, session store subscribes and appends.

### 9.2 Tool Errors Throwing Exceptions

When tool execution fails, `throw` and the loop's try/catch terminates. The
model never sees the error, can't self-correct. This wastes one of the model's
most important abilities: adjusting strategy after seeing feedback.

Correct approach: `ToolResult` discriminated union, errors are
`{ok: false, content: "..."}`, fed back to the model.

### 9.3 No Turn Budget

The model may get stuck in "call tool → poor result → call again → poor result."
Without a budget, the loop never terminates.

Correct approach: `maxTurns` hard limit, emitting
`loop_complete { reason: "max_turns" }` when reached, with the caller deciding
whether to report failure or continue.

### 9.4 "Session Allow" Keyed by Tool Name

"Allow session" stored by tool name turns one `write_file` approval into
permanent permission for all writes. Granularity lost, security boundary
defeated.

Correct approach: key by `${tool.name}:${hash(args)}`, allowing only identical
calls.

### 9.5 Path Jail Using String Prefix

`target.startsWith(cwd)` lets `/cwd-evil` pass the `/cwd` check. Must use
`realpath` + separator-included prefix check, and handle symlinks.

### 9.6 Stream Parsing Assuming Complete Frames

Assuming each `read()` returns a complete SSE frame may pass in local tests but
randomly fails on real networks (especially slow connections or proxies).
Byte-level split testing is the only reliable acceptance criterion.

### 9.7 Handling Approval Inside the Loop

The loop directly `await promptUser()` makes the loop untestable (need to
simulate stdin), uncancellable (prompt blocks signal propagation), and unable to
run in non-interactive mode.

Correct approach: the loop emits `approval_needed`, then waits on a decision
queue. CLI subscribes to events, pops prompts, pushes decisions into the queue.
Tests subscribe to events, push preset decisions. Cancellation signal aborts the
wait simultaneously.

## 10. Theory-to-Practice Mapping

| Theoretical concept                 | Harness manifestation                                      | Practice method                            |
| ----------------------------------- | ---------------------------------------------------------- | ------------------------------------------ |
| Stateless function + external state | `messages` array is the only state, sent in full each call | Implement `foldToMessages`                 |
| Tool-call protocol                  | `tool_use` → execute → `tool_result` loop                  | Test loop with mock provider               |
| State machine                       | `LoopEvent` sequence, loop does no IO                      | Assert event sequences                     |
| Streaming frame parsing             | SSE parser handling cross-chunk frames                     | Byte-level split tests                     |
| Errors as data                      | `ToolResult` discriminated union                           | Inject tool errors, assert model sees them |
| Permission middleware               | Pure-function `decide` + path jail                         | Symlink escape tests                       |
| Event sourcing                      | Append-only log + fold + snapshot                          | Kill-process-then-resume tests             |
| Context compaction                  | Token budget + summary replacement                         | Long-session compaction assertions         |
| Protocol normalization              | `ProviderEvent` unifying two APIs                          | Parity tests                               |
| Statistical evaluation              | Multiple runs + coarse assertions                          | Eval runner runs 3 times                   |

## Conclusion

Harness theory is not complex: a loop, plus tool protocol, state management,
permission boundaries, stream parsing, context budgets. What's complex is **the
edge cases at every layer** — what happens when frames cross chunks, how tool
errors are returned, how path jail prevents symlinks, how cancellation signals
propagate, how the event log folds, what compaction preserves.

These edge cases are exactly where "engineering thickness" comes from, and
exactly what you're really practicing through this project. Models will change,
APIs will change, but these systems-design problems don't.

## SURPLUS MATERIAL

**AI Harness is not a framework, but the "operating system" around the model.**
It handles the loop: calling the model → executing tools → feeding results back
→ deciding the next step, while also managing context, permissions, and
observability. Bun is an ideal runtime for building Harness CLIs: fast startup,
native TypeScript support, and single-file executable compilation.

## I. What Exactly Is an AI Harness

A Harness is the runtime scaffolding that turns a language model into an agent
capable of completing work. The model itself only does one thing: given context,
outputs text or tool calls. The Harness is responsible for everything else:

| Responsibility         | What the Harness Does                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| **Driving the loop**   | Calls the model → parses tool calls → executes tools → appends results to context → calls the model again |
| **Context management** | Maintains conversation history, compresses context, injects system instructions                           |
| **Tool execution**     | Registers tools, validates parameters, isolates execution, handles errors                                 |
| **Permission policy**  | Which tools require approval, which can be auto-approved                                                  |
| **Observability**      | Tracing, logging, token statistics                                                                        |
| **State persistence**  | Sessions, todo lists, file memory                                                                         |

Microsoft's definition is concise: Harness composes chat client, chat pipeline,
context providers, middleware, and UX layer, and the resulting object is still a
normal Agent. In other words, **Harness = Agent minus the model, plus all the
engineering needed for it to actually work**.

A key empirical finding: feeding unit test results back to the LLM increases
task resolution rates from 63% to 94%; having the LLM review its own code
without running it yields zero gain. **The core value of Harness lies in
"letting the model see real feedback," not letting it self-reflect.**

## II. Why Bun Is Suitable for Building Harness CLI

Bun's advantages in CLI scenarios are direct:

- **Startup speed**: 4x faster than Node.js, CLI feels "instant"
- **Native TypeScript**: Run `.ts` directly, no compilation configuration needed
- **Single-file executable**: `bun build --compile` packages runtime + code into
  one binary, distributable to users without Bun installed
- **Built-in test runner**: `bun test` is Jest-compatible, no additional
  configuration needed
- **Node compatibility**: `util.parseArgs`, `child_process`, `fs` all work,
  existing ecosystem usable

For Harness CLI, the workflow is: `bun run src/cli.ts` for development →
`bun test` for testing → `bun build --compile` for distribution.

## III. Roadmap: From Zero to a Working Harness CLI

### Phase 1: Minimal Viable Loop (Day 1-2)

**Goal**: A CLI that calls the model, executes a tool, and returns results.

Core code structure (referencing freeCodeCamp's TypeScript harness tutorial):

```typescript
// Model interface: provider-agnostic
interface Model {
  generate(input: {
    messages: Message[];
    tools: ToolDefinition[];
  }): Promise<{ content: string; toolCalls?: ToolCall[] }>;
}

// Main loop
async function runAgent(model, tools, prompt, maxSteps = 10) {
  const messages = [{ role: "user", content: prompt }];
  for (let step = 0; step < maxSteps; step++) {
    const response = await model.generate({ messages, tools });
    const calls = response.toolCalls ?? [];
    messages.push({
      role: "assistant",
      content: response.content,
      toolCalls: calls,
    });
    if (!calls.length) return { status: "completed", answer: response.content };
    for (const call of calls) {
      const result = await executeTool(tools, call);
      messages.push({
        role: "tool",
        callId: call.id,
        content: JSON.stringify(result),
      });
    }
  }
  return { status: "step_limit" };
}
```

**Deliverable**: A CLI that accepts a user prompt, calls a real model (e.g.,
Anthropic/OpenAI), executes a `read_file` tool, and outputs the final answer.

### Phase 2: Tool System and Parameter Validation (Day 3-4)

**Goal**: Tools are no longer hardcoded; parameters are validated; errors are
fed back to the model.

Add to the `ToolDefinition` interface:

```typescript
interface ToolDefinition {
  name: string;
  description: string;
  parameters: JSONSchema; // JSON Schema for validation
  execute: (args: unknown) => Promise<unknown>;
}
```

Validation logic: before executing a tool, validate parameters against the
schema. If validation fails, **do not throw an exception**; instead, return the
error as a tool result to the model, letting it fix the parameters and retry.

**Deliverable**: `read_file`, `write_file`, `bash` three tools, with path
isolation (prohibit absolute paths and `..` escapes).

### Phase 3: Context Management and Session Persistence (Day 5-6)

**Goal**: The CLI supports multi-turn conversations; history persists across
restarts.

- Session storage: SQLite or JSON files, saving messages and todo state
- Context compaction: when token count approaches the limit, compress early
  messages into summaries
- Todo tracking: the model can create todo lists, and the Harness persists them
  and injects them into context before each call

**Deliverable**: `harness chat` enters interactive mode;
`harness resume <session-id>` resumes a previous session.

### Phase 4: Permission Policy and Observability (Day 7-8)

**Goal**: Dangerous operations require approval; every step is traceable.

- Permission modes: `plan` (read-only), `execute` (writes require approval),
  `yolo` (auto-approve everything)
- Approval flow: before executing a tool, the CLI prompts
  `Allow write_file to /tmp/foo? [y/N]`
- Tracing: record model call latency, token usage, tool execution time for each
  step

**Deliverable**: `--permission-mode` flag; `--trace` outputs structured logs.

### Phase 5: Compile and Distribute (Day 9-10)

**Goal**: Users can run it without installing Bun.

```bash
bun build ./src/cli.ts --compile --minify --sourcemap --outfile=harness
```

Cross-platform compilation:

```bash
bun build ./src/cli.ts --compile --target=bun-darwin-arm64 --outfile=harness-macos-arm64
bun build ./src/cli.ts --compile --target=bun-linux-x64 --outfile=harness-linux-x64
```

**Deliverable**: A standalone `harness` binary; `./harness --help` works.

## IV. Practice Repo Structure

```text
ai-harness-cli/
├── src/
│   ├── cli.ts              # CLI entry: parseArgs + subcommands
│   ├── harness/
│   │   ├── loop.ts         # Core agent loop
│   │   ├── tools.ts        # Tool registry + execution
│   │   ├── validate.ts     # JSON Schema validation
│   │   ├── session.ts      # Session persistence
│   │   └── permissions.ts  # Permission policy
│   ├── providers/
│   │   └── anthropic.ts    # Model provider adapter
│   └── tools/
│       ├── read-file.ts
│       ├── write-file.ts
│       └── bash.ts
├── test/
│   ├── loop.test.ts        # Scripted model tests loop logic
│   └── validate.test.ts
├── package.json
└── tsconfig.json
```

**Key testing strategy**: use a "scripted model" (returning predefined
responses) to test loop logic, without calling real APIs. This lets you verify
tool-call parsing, error handling, and step limits in `bun test`.

**CLI subcommand design** (referencing Bun CLI best practices):

```text
harness run "read package.json and tell me the version"
harness chat                          # interactive mode
harness tools list                    # list available tools
harness session list                  # list historical sessions
harness session resume <id>
```

## V. Key Decisions You'll Face

**Provider abstraction**: The `Model` interface should contain no
OpenAI/Anthropic-specific content. Each provider adapter only does one thing:
converts your `Message[]` to the API format, and converts the API response back
to `{ content, toolCalls }`.

**When to compress context**: don't compress on every turn. Trigger when token
count exceeds 80% of the model's window; compress the earliest N messages into a
summary, keeping the most recent K rounds intact.

**Permission granularity**: start with three modes (plan/execute/yolo). `plan`
only allows read-only tools; `execute` requires approval for write and bash;
`yolo` approves everything. Approval results are remembered for the session
("don't ask again").

**Error feedback strategy**: tool execution failures, parameter validation
failures, and permission denials should all be returned to the model as
`role: "tool"` messages with `isError: true`, rather than throwing exceptions
that terminate the loop. The model sees the error and typically fixes it itself.

---

**One-sentence summary**: A Harness CLI is a loop plus a set of tools, plus
context management, plus permission checks, compiled into a binary with Bun.
Start with the minimal loop, let it run, then add capabilities layer by layer.

## roadmap-00-02

## AI Harness Development with Bun — Concept, Roadmap, Playground

## 1. What an "AI harness" actually is

Strip away the marketing and an LLM API is a **stateless function**:
`messages in → text out`. It has no memory, no filesystem, no ability to _do_
anything.

The **harness** is the program wrapped around that function which turns it into
an agent:

```text
┌────────────────────────── YOUR HARNESS ──────────────────────────┐
│                                                                  │
│  transcript ──► prompt assembly ──► LLM API ──► response parser  │
│      ▲                                              │            │
│      │                                              ▼            │
│  append results ◄── permission gate ◄── tool dispatcher          │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

The entire game is this loop:

```text
messages = [system prompt, user request]
loop:
  response = llm(messages, tool schemas)
  if response wants tools:
      results = execute(tool calls)        # after policy checks
      messages += [assistant turn, tool results]
      continue
  else:
      print(response.text); break
```

That's a working agent in ~60 lines. **Claude Code, Codex CLI, Aider, OpenCode
are all this loop** — often around the _same models_. The harness is the
product. Everything beyond the loop is engineering hardening: streaming,
validation, permissions, context budgets, session persistence, retries, UX.
Which is exactly the stuff you want to practice.

The mental model that makes it click for a backend brain:

- **The transcript is the state.** The model is a pure function over it.
- **Tools are RPC contracts** — JSON schema in, structured result out. Never
  trust model-produced arguments; validate at the boundary like any external
  input.
- **The loop is a state machine** with side effects you own:
  `thinking → tool_running → awaiting_approval → done | error | cancelled`.
- **Permissions are middleware** in front of every side effect.

And yes: one language, TypeScript, end to end. No Python anywhere in this stack.

## 2. Why Bun is genuinely the right runtime for this

Not hype — these map directly to CLI requirements:

| CLI need                                   | Bun answer                                                          |
| ------------------------------------------ | ------------------------------------------------------------------- |
| Instant startup (UX killer for CLIs)       | ~10–20ms cold start, native TS, no build step in dev                |
| Distribute without "install Node first"    | `bun build --compile` → single self-contained binary, cross-targets |
| Shell tool (`run command`, capture output) | `Bun.$` tagged-template shell + `Bun.spawn` with streaming pipes    |
| File tools                                 | `Bun.file` / `Bun.write`, built-in `Bun.Glob`                       |
| Session persistence                        | `bun:sqlite` built in — zero deps                                   |
| Tests                                      | `bun test` built in                                                 |
| Config secrets                             | `.env` auto-loaded, `Bun.env`                                       |
| Streaming LLM responses                    | native `fetch`, async-iterable response bodies                      |

A harness is mostly _process supervision, IO, and protocol parsing_ — Bun's
sweet spot.

## 3. Architecture: five contracts, everything else is implementation

Design the harness as layers, and define the contracts between them **first**.
This is the system-design practice baked into the project:

```text
cli/        args, REPL, rendering          ── knows nothing about providers
agent/      the loop, state machine,       ── knows nothing about wire formats
            context budget
tools/      registry, schemas, dispatch    ── knows nothing about the loop
policy/      permission decisions          ── pure functions, trivially testable
providers/  Anthropic / OpenAI / mock      ── adapters over normalized events
store/      config, session event log      ── event-sourced SQLite
```

The two contracts that matter most:

```ts
// src/providers/types.ts — the anti-corruption layer.
// Agent core consumes ONLY this, never Anthropic/OpenAI wire shapes.
export type ProviderEvent =
  | { type: "text_delta"; text: string }
  | { type: "tool_call"; id: string; name: string; args: unknown }
  | { type: "usage"; input: number; output: number }
  | { type: "done"; stop: "end_turn" | "tool_use" | "max_tokens" }
  | { type: "error"; error: Error };

export interface Provider {
  stream(req: TurnRequest): AsyncIterable<ProviderEvent>;
}
```

```ts
// src/tools/types.ts — every tool is a validated RPC endpoint.
export interface Tool<A> {
  name: string;
  description: string; // this is prompt engineering, treat it seriously
  schema: z.ZodType<A>; // runtime validation of model args (Zod → JSON Schema)
  risk: "read" | "write" | "exec"; // drives the policy layer
  execute(args: A, ctx: ToolContext): Promise<ToolResult>;
}
```

```ts
// src/policy — pure middleware, no IO, fully unit-testable.
type Decision = "allow" | "deny" | "ask";
```

### The system-design lens (why this project serves your transition)

| Harness component       | Concept you're actually practicing                                          |
| ----------------------- | --------------------------------------------------------------------------- |
| Provider adapters       | Protocol normalization, anti-corruption layer                               |
| Tool schemas + dispatch | RPC contracts, boundary validation                                          |
| Agent loop              | State machines, orchestration, loop budgets                                 |
| SSE parsing             | Stream framing, partial reads, cancellation propagation                     |
| Permission layer        | Middleware pipelines, capability security, policy engines                   |
| Session store           | **Event sourcing, replay, snapshots**                                       |
| Context compaction      | Memory pressure, eviction, lossy-compression tradeoffs                      |
| Retries on 429/5xx      | Idempotency, backoff, timeouts                                              |
| MCP client (stretch)    | JSON-RPC, process supervision, service decomposition                        |
| Evals                   | Testing nondeterministic systems: deterministic mocks vs. statistical evals |

## 4. Roadmap (~7 weeks part-time, then stretch)

Each phase has a **boss fight** — a concrete acceptance test. Tag the repo at
each win.

**Phase 0 — Bun as a systems runtime** _(2–3 days)_

- Build: `hl doctor` — checks API key, git availability, cwd, prints a report.
  Args via `node:util` `parseArgs`. Shell via `Bun.$`. Compile to a binary.
- Learn: startup, spawn vs shell, sqlite, `bun test`, `--compile --target`.
- ✅ Done when: `./dist/hl doctor` runs on a machine with no Node/Bun installed.

**Phase 1 — Wire protocol & streaming** _(week 1)_

- Build: `hl chat "..."` — raw `fetch` to the Anthropic Messages API (no SDK
  yet), hand-written SSE parser, token streaming to stdout, Ctrl+C aborts via
  `AbortController`, retry/backoff on 429.
- Learn: SSE framing, partial frames across chunk boundaries, cancellation,
  idempotent retries.
- ✅ Done when: your parser survives unit tests that split the stream
  **byte-by-byte** mid-JSON.

**Phase 2 — The agent loop** _(week 2)_

- Build: tool registry + dispatcher; tools: `read_file`, `list_dir`, `glob`
  (`Bun.Glob`), `write_file`. Loop with a max-turn budget.
- Learn: `tool_use` → `tool_result` plumbing, schema validation, state machines.
- ✅ Done when: `hl ask "write NOTES.md summarizing this repo"` succeeds via
  multiple tool turns, unattended (writes still gated by a simple y/n prompt).

**Phase 3 — Provider abstraction & config** _(week 3)_

- Build: refactor to `ProviderEvent`; Anthropic adapter + OpenAI-compatible
  adapter (covers Ollama/local, OpenRouter — free practice); layered config:
  defaults < file < env < flags; **mock provider** with scripted responses.
- ✅ Done when: same task runs on two providers via `--provider`, and loop tests
  run offline against the mock for $0.

**Phase 4 — Policy & safety** _(week 3–4)_

- Build: risk-based policy (reads auto-allow, writes/shell ask), allow-once /
  allow-session, path jail via `realpath` + prefix check (symlink escape!), deny
  patterns, audit log. Discuss honestly why denylists leak and real sandboxes
  exist.
- ✅ Done when: policy unit tests pass, including symlink escapes and `..`
  traversal; every side effect is audited.

**Phase 5 — Context & sessions** _(week 4–5)_

- Build: usage accounting from API responses, compaction (summarize old turns)
  at ~80% budget; SQLite **append-only event log**; `hl --resume`,
  `hl sessions`.
- Learn: event sourcing — resume = fold over events; snapshots for compaction.
- ✅ Done when: kill the process mid-session, resume reconstructs it exactly; a
  long session compacts without losing the task.

**Phase 6 — Real CLI UX** _(week 5–6)_

- Build: REPL mode, slash commands (`/model`, `/clear`, `/compact`), spinners,
  diff previews before writes, Ctrl+C = cancel turn / double = exit, `--help`,
  completions.
- ✅ Done when: you do a real 10-minute coding session using only your tool and
  it doesn't annoy you.

**Phase 7 — Testing, evals, distribution** _(week 6–7)_

- Build: golden SSE fixtures, mock-provider integration tests, an **eval
  runner** (fixture dir + task + assertions like "file contains X"),
  cross-compiled binaries, version stamping.
- Key lesson: _test the harness deterministically; eval the model separately._
- ✅ Done when: `bun test` green offline; eval suite ≥80% on a real model;
  binaries for linux-x64 / darwin-arm64 / windows-x64.

**Phase 8 — Stretch: protocols & scale**

- MCP client (JSON-RPC over stdio via `Bun.spawn` — connect to real MCP
  servers), parallel tool calls with concurrency limits, subagents with scoped
  registries and budgets, cost tracking.
- ✅ Done when: a real MCP server's tools appear in your registry, namespaced,
  and just work.

## 5. The playground repo: `harness-lab`

Labs are isolated drills; `src/` is the harness that accumulates phase by phase.
Git tag each boss fight (`v0.2-loop`, `v0.5-sessions`…).

```text
harness-lab/
├── package.json
├── tsconfig.json
├── .env.example              # ANTHROPIC_API_KEY=, MODEL=, OPENAI_BASE_URL=
├── labs/
│   ├── 00-bun-basics/        # argv, shell, sqlite, compile drills
│   ├── 01-wire-protocol/
│   │   ├── sse-parser.ts     # ← you write this
│   │   └── fixtures/         # recorded SSE streams incl. nasty chunk splits
│   ├── 02-agent-loop/
│   │   └── mini-loop.ts      # the 60-line north star (below)
│   └── 03-policy-drill/
├── src/
│   ├── cli/        main.ts · args.ts · repl.ts · render.ts
│   ├── agent/      loop.ts · state.ts · context.ts
│   ├── tools/      types.ts · registry.ts · fs.ts · shell.ts
│   ├── providers/  types.ts · anthropic.ts · openai.ts · mock.ts
│   ├── policy/     permissions.ts
│   ├── store/      config.ts · sessions.ts
│   └── util/
├── tests/          sse-parser.test.ts · policy.test.ts · loop.test.ts
├── evals/          tasks/ · run.ts
└── scripts/        build.ts   # compile matrix
```

```json
// package.json — deliberately one dependency. Stdlib-first is a lesson, not austerity.
{
  "name": "harness-lab",
  "type": "module",
  "bin": { "hl": "src/cli/main.ts" },
  "scripts": {
    "dev": "bun run src/cli/main.ts",
    "test": "bun test",
    "typecheck": "tsc --noEmit",
    "build": "bun build src/cli/main.ts --compile --outfile dist/hl"
  },
  "dependencies": { "zod": "^4" },
  "devDependencies": { "@types/bun": "latest", "typescript": "^5" }
}
```

### The north star: a complete agent in one file

This is `labs/02-agent-loop/mini-loop.ts` — read it now, build it in Phase 2.
Everything in the roadmap is hardening _this_:

```ts
const API = "https://api.anthropic.com/v1/messages";

const tools = [
  {
    name: "read_file",
    description: "Read a UTF-8 text file relative to the working directory.",
    input_schema: {
      type: "object",
      properties: { path: { type: "string" } },
      required: ["path"],
    },
  },
];

async function executeTool(name: string, input: any): Promise<string> {
  if (name !== "read_file") return `ERROR: unknown tool ${name}`;
  const path = String(input.path);
  if (path.startsWith("/") || path.includes(".."))
    return "ERROR: path escapes cwd";
  try {
    return await Bun.file(path).text();
  } catch {
    return `ERROR: cannot read ${path}`;
  } // errors go BACK to the model
}

async function callModel(messages: any[]) {
  const res = await fetch(API, {
    method: "POST",
    headers: {
      "x-api-key": Bun.env.ANTHROPIC_API_KEY!,
      "anthropic-version": "2023-06-01",
      "content-type": "application/json",
    },
    body: JSON.stringify({
      model: Bun.env.MODEL ?? "claude-sonnet-4-5",
      max_tokens: 4096,
      tools,
      messages,
    }),
  });
  if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
  return res.json();
}

const messages: any[] = [
  { role: "user", content: Bun.argv[2] ?? "What does package.json say?" },
];

for (let turn = 0; turn < 10; turn++) {
  // budget: agents must not loop forever
  const res = await callModel(messages);
  messages.push({ role: "assistant", content: res.content });

  if (res.stop_reason !== "tool_use") {
    for (const b of res.content) if (b.type === "text") console.log(b.text);
    break;
  }
  const results = [];
  for (const b of res.content) {
    if (b.type === "tool_use") {
      console.error(`⚙ ${b.name}(${JSON.stringify(b.input)})`);
      results.push({
        type: "tool_result",
        tool_use_id: b.id,
        content: await executeTool(b.name, b.input),
      });
    }
  }
  messages.push({ role: "user", content: results }); // tool results ride the user role
}
```

Three details people get wrong, visible right here: tool results are **user-role
content blocks** keyed by `tool_use_id`; tool **errors are data returned to the
model** (it self-corrects), not exceptions that kill the loop; and the turn
budget is non-negotiable.

### First lab specs (with acceptance criteria)

**Lab 00 — Bun basics.** Write `doctor.ts`: parse `--json` with `parseArgs`,
check `Bun.env.ANTHROPIC_API_KEY`, run `git --version` via `Bun.$`, create a
sqlite table and insert a row. ✅ Compiles with `--compile` and runs standalone.

**Lab 01 — SSE parser.** Write `parseSSE(chunks: AsyncIterable<Uint8Array>)`
yielding `{event, data}` frames. Must handle: frames split across chunks,
multi-line `data:`, comment/ping lines, `[DONE]`-style sentinels. ✅ Tests feed
a recorded Anthropic stream split at _every byte offset_ — all pass. This one
drill teaches you more about streaming than a week of reading.

**Lab 03 — Policy drill.** Pure function
`decide(tool, args, ctx) → allow | deny | ask` + a path-jail using realpath. ✅
Test suite includes `../` traversal, absolute paths, and a symlink pointing
outside cwd.

## 6. Start today

1. `bun init harness-lab`, paste the package.json, create the tree, commit.
2. Put your API key in `.env` (Bun loads it automatically). No key yet? Point
   the OpenAI-compatible adapter at Ollama later — Phases 0–2's drills and all
   mock-based tests cost nothing.
3. Do Lab 00, compile the binary, tag `v0.0-doctor`.
