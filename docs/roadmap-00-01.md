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

```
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

```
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
