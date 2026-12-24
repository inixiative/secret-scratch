# @inixiative/secret-scratch

> One of the [inixiative](https://www.inixiative.com) building blocks. Stop rediscovering what you need to build. See [all the projects](https://github.com/inixiative).

[![M8ven Score](https://m8ven.ai/badge/mcp/inixiative-secret-scratch-f4kp4y?v=1da258d6a541b305a1a317f3eeb380d3)](https://m8ven.ai/mcp/inixiative-secret-scratch-f4kp4y?s=readme)

**Pass secrets to coding agents as `$$value` without the LLM, agent session transcript, or tool logs ever seeing them: a drop-in Agent Client Protocol (ACP) middleware proxy, a stdio MCP server, and a zero-dependency TypeScript library.**

Pasting an API key, deploy token, or private key into an agent prompt sends plaintext to the model provider and leaves it in transcripts and logs. `@inixiative/secret-scratch` lifts marked (`$$value`) and shaped secrets into a `0600` per-thread scratch pad before inference, hands the agent opaque references (`†m1.1`), provides a write-only MCP tool (`secret_scratch`) and a pipe-only MCP tool (`secret_pipe`, which returns only the exit code and whether the reference was consumed), blocks reads of written files, and scrubs held values from outgoing updates. MIT licensed.

![secret-scratch split-pane demo showing $$secret lifted to †m1.1 before inference, written via secret_scratch, piped via secret_pipe, and cat .env.local blocked](https://raw.githubusercontent.com/inixiative/secret-scratch/main/assets/demo.gif)

```text
You type:       Put $$FlyV1 fm2_aB3x9K2mPqR7vW4nYz8L1cD5eF6gH0 in .env.local as FLY_API_TOKEN
                and sk_live_example9876543210 as STRIPE_KEY, then push STRIPE_KEY to GitHub Actions.
Agent sees:     Put †m1.1 in .env.local as FLY_API_TOKEN
                and †m1.2 as STRIPE_KEY, then push STRIPE_KEY to GitHub Actions.
Agent calls:    secret_scratch(action: "env", ref: "†m1.1", path: ".env.local", key: "FLY_API_TOKEN")
                secret_scratch(action: "env", ref: "†m1.2", path: ".env.local", key: "STRIPE_KEY")
                secret_pipe(envFile: ".env.local", key: "STRIPE_KEY", command: "gh secret set STRIPE_KEY")
Agent gets:     { ok: true, exitCode: 0, consumed: false }
Agent tries:    cat .env.local  ->  BLOCKED (.env.local is private: it is never read, searched or printed...)
```

## The goal: make the safe way the easy way

People paste keys into agent chats because doing it properly is a hassle. Once pasted, the key sits in the model provider's logs, the transcript and the tool output. `secret-scratch` makes avoiding that cost two characters: type `$$` before the value and carry on. The agent still gets the job done, without the key.

**Judge it on two questions:** does the key stay out of the model's context, transcripts and logs in everyday use, and is it easy enough that you use it every time?

**It is not a vault or a sandbox.** An agent with a shell and your user account can find a secret if it sets out to, and this tool doesn't claim otherwise. The path blocks and output scrubbing are there to catch accidents, such as an agent running `cat .env.local` while debugging. A change that closes a deliberate workaround but makes the tool harder to use works against the goal. If you need to contain an agent you don't trust, see [Security boundaries](#security-boundaries).

## Three ways to integrate

| Surface | Entry point | Purpose |
| --- | --- | --- |
| [ACP middleware proxy](#run-as-an-acp-middleware-proxy) | `secret-scratch -- <agent>` | Wraps Claude ACP, Codex ACP, Gemini CLI ACP, or any ACP agent in Zed, JetBrains, or another ACP host. |
| [Stdio MCP server](#embed-the-mcp-server-or-acp-proxy) | `secret-scratch mcp` | Exposes `secret_scratch` and `secret_pipe` over JSON-RPC 2.0 stdio, scoped to one session by default. |
| [TypeScript library](#lift-secrets-before-inference) | `@inixiative/secret-scratch` | Embeds lifting, dotenv/file writing, stdin piping, path gating, and scrubbing in custom harnesses. |

## Install

```bash
bun add @inixiative/secret-scratch
# or: npm install @inixiative/secret-scratch
# or run the ACP proxy directly without installing:
npx -y @inixiative/secret-scratch -- <your-acp-agent-command> [args...]
```

Zero runtime dependencies and zero peer dependencies. Uses Node.js built-ins only (`node >= 20.0.0`, tested on Bun 1.4+).

## Run as an ACP middleware proxy

Wrap any ACP agent in your host configuration. For Zed (`settings.json`):

```json
{
  "agent_servers": {
    "Claude Code (secret-scratch)": { "type": "custom", "command": "npx", "args": ["-y", "@inixiative/secret-scratch", "--", "claude-agent-acp"] },
    "Codex (secret-scratch)": { "type": "custom", "command": "npx", "args": ["-y", "@inixiative/secret-scratch", "--", "codex-acp"] },
    "Gemini CLI (secret-scratch)": { "type": "custom", "command": "npx", "args": ["-y", "@inixiative/secret-scratch", "--", "gemini", "--acp"] }
  }
}
```

Each entry wraps an installed ACP agent binary ([`@zed-industries/claude-agent-acp`](https://github.com/zed-industries/claude-agent-acp), [`@zed-industries/codex-acp`](https://github.com/zed-industries/codex-acp), or [`@google/gemini-cli`](https://github.com/google-gemini/gemini-cli)). At runtime, the proxy intercepts four ACP boundaries:

- **Session open (`session/new`, `session/load`, `session/resume`, `session/fork`):** Injects the `secret-scratch` stdio MCP server into `mcpServers` (preserving all other servers) and persists which scratch-pad thread each `sessionId` uses in `sessions.json` (`0600`) so resumed sessions keep their pad.
- **Prompts (`session/prompt`):** Lifts `$$value` markers and recognised secret shapes across `text` and `resource.text` blocks, appends a usage note telling the agent how to use `†` references (`SECRET_SCRATCH_GUIDANCE`) on the first turn carrying a secret, and appends a warning when a secret was lifted by shape or unmarked credential-like text remains.
- **Tool and filesystem calls:** Rejects `session/request_permission`, `fs/read_text_file`, `fs/write_text_file`, and `terminal/create` targeting files the pad has written into (held files), any path with a `.private` segment or suffix, extra globs passed via `--private <glob>` (repeatable), or the scratch pad directory, while letting the proxy's own `secret_scratch` and `secret_pipe` tools through.
- **Outgoing updates (`session/update`):** Scrubs held values (6+ characters) out of `text`, `data`, `title`, `message`, `output`, `stdout`, `stderr`, `newText`, `oldText`, `description`, `summary`, and `rawOutput` fields back into their `†` reference.

```text
secret-scratch [options] -- <acp-agent-command> [args...]
secret-scratch mcp [--dir <path>] [--thread <id>] [--cwd <path>] [--allow-cross-thread]
secret-scratch list [--dir <path>] [--thread <id>]
secret-scratch clear <thread> [--dir <path>]

Options:
  --dir <path>          Scratch pad directory (default: ~/.secret-scratch)
  --private <glob>      Extra private path glob to block (repeatable)
  --no-lift-shaped      Only lift explicit $$value markers
  --no-scrub            Disable scrubbing held values from session/update
  -v, --version         Print version
  -h, --help            Print help
```

For `mcp`, `--dir` defaults to `~/.secret-scratch` and `--thread` defaults to `default`; `--allow-cross-thread` lets one session's MCP server use references from another thread (blocked by default). `list` prints pending references as JSON without secret values; `clear` deletes a thread's pad.

## Lift secrets before inference

`SecretScratchPad.lift` extracts explicit `$$value` markers and optional shaped patterns before text reaches the model, storing each value in `<dir>/<thread>.pad` (`0600`) inside a `0700` directory:

```ts
import { mkdtempSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import {
  contextSecretHits,
  SHAPED_SECRET_PATTERNS,
  SecretScratchPad,
  scrubSecrets,
  secretNotice,
} from '@inixiative/secret-scratch';

const workspace = mkdtempSync(join(tmpdir(), 'secret-scratch-'));
// Stored under a .private subdir so path checks block direct reads
const pad = new SecretScratchPad(join(workspace, '.private', 'scratch'));

const lifted = pad.lift(
  'Put $$FlyV1 fm2_aB3x9K2mPqR7vW4nYz8L1cD5eF6gH0 in .env.local as FLY_API_TOKEN and sk_live_example9876543210 as STRIPE_KEY',
  { thread: 'thr_1', message: 'm1' },
  { patterns: SHAPED_SECRET_PATTERNS },
);
// lifted.text === 'Put †m1.1 in .env.local as FLY_API_TOKEN and †m1.2 as STRIPE_KEY'
// lifted.refs === ['†m1.1', '†m1.2']
// lifted.recognised === 1 (STRIPE_KEY was lifted by shape; FLY_API_TOKEN was explicitly marked with $$)

const notice = secretNotice({
  recognised: lifted.recognised,
  contextHits: contextSecretHits(lifted.text),
});
// 'Recognised a secret by shape and lifted it into the scratch pad.'

const redacted = scrubSecrets('Authorization: Bearer supersecretvalue123456');
// { text: 'Authorization: Bearer [REDACTED:credential]', hits: 1 }
```

- **Explicit `$$` marker (`SECRET_MARKER`):** Matches at start of text, after whitespace, or after delimiters (`=`, quotes, brackets, `,`, `:`, `;`), keeping closing delimiters outside the secret (`"$$tok"` becomes `"†m1.1"`). Mid-word `a$$b` and bare `$$` are left untouched.
- **Two-word and multi-line merge:** `$$` on its own lifts one non-whitespace word. When `SHAPED_SECRET_PATTERNS` is passed, `$$FlyV1 <body...>` (including comma-joined multi-macaroon Fly tokens) and `$$-----BEGIN ... PRIVATE KEY-----...` merge with the shaped match into a single lifted entry.
- **14 shaped patterns + 4 context rules:** `SHAPED_SECRET_PATTERNS` (built by `buildShapedLiftPatterns` from `SHAPED_SECRETS`) recognises Anthropic keys, Fly tokens, `sk-...` API keys, GitHub tokens, Google API keys, Slack tokens and webhooks, AWS keys, PEM private keys, JWTs, `*_live/test/prod/runtime_*` tokens, and npm/GitLab/Hugging Face tokens. Loose prefixes (`sk-...` and `*_live_*`) require a word boundary and at least one digit so ordinary identifiers are not lifted. `contextSecretHits` counts remaining `Bearer`/`Basic`/`DPoP` headers, URL passwords, and `KEY=value` pairs; `scrubSecrets` redacts both sets to typed `[REDACTED:...]` labels.
- **References and corruption handling:** References format as `†<message>.<n>` within the same thread (`thread: 'thr_1'`, `message: 'm1'`) or `†<thread>/<message>.<n>` across threads (`formatScratchRef` and `parseScratchRef`, where leading `†` is optional on parse). An unreadable `.pad` file throws `SecretScratchError` instead of being overwritten.

## Write, pipe, and consume by reference

Once a secret is held in the pad, write it into a confined workspace file, pipe it to a CLI on `stdin`, or pass it to in-process code without exposing the plaintext to the agent:

```ts
import { scratchTarget } from '@inixiative/secret-scratch';

// Confines target inside workspace; rejects .., symlink escapes, .git, .claude, .ssh, .mcp.json
const target = scratchTarget(workspace, '.env.local');

// Write STRIPE_KEY and drop †m1.2 from the pad; keep †m1.1 for scrubbing and in-process use
pad.env({ ref: '†m1.2' }, 'thr_1', target, 'STRIPE_KEY', { consume: true });
pad.env({ ref: '†m1.1' }, 'thr_1', target, 'FLY_API_TOKEN');
// .env.local contains:
// STRIPE_KEY=sk_live_example9876543210
// FLY_API_TOKEN='FlyV1 fm2_aB3x9K2mPqR7vW4nYz8L1cD5eF6gH0'

// Pipe from the held env file to a CLI's stdin (stdout and stderr are discarded)
const { exitCode } = await pad.pipe(
  { envFile: target, key: 'STRIPE_KEY' },
  'thr_1',
  'gh secret set STRIPE_KEY',
  { cwd: workspace },
);
// 0 in an authenticated git repo; non-zero in this empty temp workspace with no remote (pass --repo owner/repo)

// Scrub any held value (6+ chars) out of outgoing text back into its † reference
const scrubbed = pad.scrub('thr_1', 'Token FlyV1 fm2_aB3x9K2mPqR7vW4nYz8L1cD5eF6gH0 leaked');
// 'Token †m1.1 leaked'

// Hand a held secret to in-process code; consume drops the block only if the callback succeeds
const tokenLength = await pad.use('†m1.1', 'thr_1', (value) => value.length, { consume: true });
// 40 (last block consumed, so thr_1.pad is deleted)
```

- **Three `ScratchSource` inputs:** `env`, `write`, and `pipe` accept `{ ref }`, `{ envFile, key }`, or `{ value }` (a secret held by the host). Every file written by `env` or `write` gets mode `0600`, preserves existing symlinks, and is recorded in `held-files.json`; `env` also preserves CRLF line endings.
- **Confined targets (`scratchTarget`):** Resolves `~`, `$HOME`, `$PWD`, and symlink chains (including dangling symlinks), rejecting paths outside `cwd` and guarded paths (`.git`, `.claude`, `.codex`, `.foundry`, `.agents`, `.ssh`, `.gnupg`, `.aws`, `.mcp.json`, `settings.json`, `settings.local.json`). `SecretScratchPad` also refuses its own pad directory as any target.
- **Silent piping and safe consumption:** `pad.pipe` spawns `/bin/sh -c <command>` detached, writes the secret to `stdin`, discards `stdout` and `stderr`, kills the entire process group on timeout (default `120_000` ms), and drops a `ref` on `consume: true` only when `exitCode === 0`. Use `pad.write` (`mode: 'replace' | 'append'`) for raw files such as PEM keys, `pad.consume(ref, thread)` to drop a single block, and `pad.clear(thread)` to remove an entire thread pad. `SecretScratchError` messages name references and paths only, never secret values.

## Gate private paths and held files

Every file written by the pad is tracked in `pad.heldFiles()`. Pass that list and `pad.dir` to `privatePathGate` to block file and shell tools before execution:

```ts
import { isPrivatePath, privatePathGate } from '@inixiative/secret-scratch';

const gate = privatePathGate({
  scratchDir: pad.dir,
  heldFiles: pad.heldFiles(),
  privatePaths: ['*.pem'],
  cwd: workspace,
  isOwnTool: (req) => req.toolServer === 'secret-scratch',
});

gate({ toolName: 'Bash', toolInput: { command: 'cat .env.local' } });
// { behavior: 'deny', message: '.env.local is private: ...' }
gate({ toolName: 'Read', toolInput: { file_path: 'certs/prod.pem' } });
// { behavior: 'deny', message: 'certs/prod.pem is private: ...' }
gate({ toolName: 'secret_scratch', toolServer: 'secret-scratch', toolInput: { action: 'env', path: '.env.local' } });
// { behavior: 'allow' }

isPrivatePath('.private/keys.env'); // true
isPrivatePath('src/privateRoutes.ts'); // false
```

`privatePathGate` (and `privatePathDenial`, which returns `string | undefined`) blocks three sources: `scratchDir` (the pad directory itself), `heldFiles` (every pad-written file and any symlink pointing to one), and `privatePaths` (extra globs alongside the built-in `.private` rule matching any segment equal to `.private`, ending in `.private`, or containing `.private.`). `isOwnTool` exempts your own `secret_scratch` and `secret_pipe` tool calls. The gate inspects path fields (such as `file_path`, `path`, `paths`, `envFile`, `changes`, and `blockedPath`) and tokenizes shell inputs (`command`, `cmd`, `script`, `args`, `env`), catching quote-split paths (`.env"".local`), backslash escapes (`.pri\vate`), globs (`.env.*`), `@file`, `file://`, and `~`/`$HOME`/`$PWD`.

## Embed the MCP server or ACP proxy

Custom harnesses can embed the JSON-RPC 2.0 MCP handler or stateful ACP interceptor directly without spawning the CLI:

```ts
import { createAcpProxy, createSecretScratchMcpHandler, SECRET_SCRATCH_TOOL_NAME } from '@inixiative/secret-scratch';

const handleMcp = createSecretScratchMcpHandler({ pad, thread: 'thr_1', cwd: workspace });
const listResult = await handleMcp({
  jsonrpc: '2.0',
  id: 1,
  method: 'tools/call',
  params: { name: SECRET_SCRATCH_TOOL_NAME, arguments: { action: 'list' } }, // 'secret_scratch'
});
// { jsonrpc: '2.0', id: 1, result: { content: [{ type: 'text', text: '{"pads":[]}' }] } }

const proxy = createAcpProxy({
  pad,
  mcpCommand: 'npx',
  mcpArgs: ['-y', '@inixiative/secret-scratch', 'mcp'],
});
const forwarded = proxy.handleClientMessage({
  jsonrpc: '2.0',
  id: 2,
  method: 'session/prompt',
  params: {
    sessionId: 'sess_1',
    prompt: [{ type: 'text', text: 'Set FLY_API_TOKEN to $$FlyV1 fm2_aB3x9K2mPqR7vW4nYz8L1cD5eF6gH0' }],
  },
});
// forwarded.forward replaces the token with †m1.1 and appends [secret-scratch] guidance

const blocked = proxy.handleAgentMessage({
  jsonrpc: '2.0',
  id: 3,
  method: 'fs/read_text_file',
  params: { sessionId: 'sess_1', path: target },
});
// blocked.forward === undefined; blocked.respondToAgent is a -32000 JSON-RPC error
```

- **MCP handler (`createSecretScratchMcpHandler` / `serveSecretScratchMcp`):** Scopes all calls to `thread` and `cwd` (pass `allowCrossThread: true` to opt out of single-session scoping). Both tools in `SECRET_SCRATCH_TOOLS` declare all four boolean MCP annotation hints (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) and reject a `secret_pipe` `timeoutMs` outside 1,000 to 300,000 ms (default 120,000).
- **ACP interceptor (`createAcpProxy` / `runAcpProxy`):** `mcpCommand` and `mcpArgs` form the injected `secret-scratch` MCP server command on session open. Pass host-to-agent frames through `proxy.handleClientMessage(msg)` (`{ forward?, respondToClient? }`), and pass every agent-to-host frame through `proxy.handleAgentMessage(msg)` (`{ forward?, respondToAgent? }`) so the proxy records new session IDs from `session/new` responses, blocks guarded file/permission/terminal calls, and scrubs `session/update`. Use `runAcpProxy` to spawn the ACP agent and pipe its stdio through `createAcpProxy`.

## Exports

All exports come from the single root entry `@inixiative/secret-scratch`:

| Category | Exports |
| --- | --- |
| Pad and references | `SecretScratchPad`, `formatScratchRef`, `parseScratchRef`, `SecretScratchError`, `SECRET_MARKER`, `SECRET_REFERENCE_PATTERN`, `SECRET_SCRATCH_GUIDANCE` |
| Patterns and scrubbing | `SHAPED_SECRETS`, `CONTEXT_SECRETS`, `SHAPED_SECRET_PATTERNS`, `buildShapedLiftPatterns`, `contextSecretHits`, `scrubSecrets` |
| Path gating and confinement | `isPrivatePath`, `privatePathDenial`, `privatePathGate`, `scratchTarget` |
| MCP server | `createSecretScratchMcpHandler`, `serveSecretScratchMcp`, `SECRET_SCRATCH_TOOL_NAME`, `SECRET_PIPE_TOOL_NAME`, `SECRET_SCRATCH_TOOLS` |
| ACP proxy | `createAcpProxy`, `runAcpProxy`, `secretNotice` |
| Types | `ScratchRef`, `ScratchDagger`, `ScratchPadSummary`, `ScratchSource`, `ScratchUse`, `ToolRequest`, `ToolGateDecision`, `ToolGate`, `PrivatePathOptions`, `SecretScratchMcpOptions`, `AcpProxyOptions`, `AcpProxyController`, `RunAcpProxyOptions` |

## Security boundaries

- **Stops accidental exposure to LLMs, transcripts, and tool logs.** This is [the goal](#the-goal-make-the-safe-way-the-easy-way); the limits below are deliberate, not gaps to close. Lifted secrets never enter model context, prompt caches, or downstream session transcripts.
- **On-disk pads are `0600` plaintext in a `0700` directory.** Files live under `~/.secret-scratch/<thread>.pad` until consumed or cleared with `secret-scratch clear <thread>`. This guards against LLM and transcript leaks, not another process running as your OS user.
- **Not a standalone sandbox against a hostile model.** If a downstream agent runs local subprocesses directly without routing through ACP `session/request_permission` or `terminal/create`, the ACP proxy cannot intercept those calls. Likewise, an untrusted model allowed arbitrary `secret_pipe` commands could write `stdin` to an untracked file or encode bytes in the exit code. Against untrusted models, combine `secret-scratch` with an OS sandbox or a harness that routes every tool call through `privatePathGate` and restricts pipe commands.
- **Multi-line secrets outside PEM.** Pass arbitrary multi-line secrets other than PEM private keys through a file or env key rather than `$$` markers.

**Footprint (`v0.1.1`):** 2,438 lines (80.0 KB) of production TypeScript across 13 files in `src/`; 1,077 lines (41.1 KB) across 5 test files (45 tests, 194 `expect()` calls); 61.0 KB ESM library (`dist/index.js`) and 65.0 KB CLI (`dist/cli.js`) with zero runtime dependencies.

## Documentation

- [Verb catalog (`docs/VERBS.md`)](./docs/VERBS.md): one verb per public function and class (enforced by `tests/verbs.test.ts`), plus the exported constants.

Extracted from [Foundry](https://inixiative.com/foundry/), a source-available (BSL 1.1) local agent harness built by [inixiative](https://inixiative.com).

## Contributing

Contributions are welcome. Read the [contributing guide](https://github.com/inixiative/.github/blob/main/CONTRIBUTING.md) before you open a pull request. Aron Greenspan and the inixiative project own inixiative. You keep ownership of what you contribute and give them full rights to use it under the contributor agreement.

## License

MIT
