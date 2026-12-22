# AI Harness Development with Bun — Concept, Roadmap, Playground

## 1. What an "AI harness" actually is

Strip away the marketing and an LLM API is a **stateless function**:
`messages in → text out`. It has no memory, no filesystem, no ability to _do_
anything.

The **harness** is the program wrapped around that function which turns it into
an agent:

```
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

```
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

```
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

```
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
