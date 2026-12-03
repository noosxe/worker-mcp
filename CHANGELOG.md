# Changelog

## Unreleased

### Fixes and small changes

- **`cross-spawn` pinned to 7.1 or later.** The MCP SDK still allows
  `cross-spawn` 7.0.x, which has a critical advisory
  ([GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m),
  command injection when spawning batch files on Windows). A
  `pnpm-workspace.yaml` override now resolves it to 7.1.2, so
  `pnpm audit --audit-level high` passes again. Remove the override once the
  SDK requires a patched version.

## 0.7.0

### Fixes and small changes

- **The run limit does not count approval waits.** `limits.maxRunMs` pauses
  while a call awaits the coordinator (each wait is bounded by
  `gate.approvalTimeoutMs`) and resumes afterwards. `elapsedMs` is still wall
  clock.
- **Docs no longer name pi tools a worker lacks.** A pi worker has `bash`,
  `read`, `edit` and `write` active; `grep`, `find` and `ls` are not, so the
  kinds `list` and `search` come from shell commands. The tool descriptions,
  skill and security notes say so.
- **`providers.pi.skills`** (config file; Nix option `piSkills`), default
  `true`. When `false`, pi starts with `--no-skills`, so the host user's
  personal skills are not in the worker's system prompt. (pi already skips a
  repository's own skills for workers: it loads them only in a trusted
  project, which RPC mode never is.) In the
  `workspace` sandbox `~/.pi/agent/skills` is also left out of the worker's
  view of `~/.pi/agent`.
- **`usage.reportCost`** (config file; Nix option `reportCost`), default
  `true`. When `false`, `usage.costUsd` is left out of run views, `get_run`
  and saved run records, for plans where pi's dollar figure means nothing.
- **When `decidedBy: "cancel"` appears.** It is the deny recorded for a call
  that was waiting for approval when the run was cancelled or ended. A call
  already approved and running gets no further entry; the docs now say so.

### Resuming a worker

`spawn_worker` gains `resumeFrom`: continue a worker's saved conversation as a
new worker, after a restart or after an idle close or crash. It is the one new
path; there is no new tool, no automatic resume, and `start_run` on an old id
still fails (now with a hint).

- **How.** `resumeFrom` is a worker id or a run id from any earlier server
  process (or a closed worker of this one). The result is a new worker (new id,
  `worker.resumedFrom`) on the same conversation, which keeps its first worker
  id as `resumed.lineage` across any number of resumes. `cwd` is optional and,
  when given, must be the directory the conversation was started in. Nothing
  runs until `start_run`.
- **What comes from the current server.** The policy is lowered to today's
  ceiling (`resumed.clamped` says what was lowered), the sandbox minimum and
  tool isolation are today's (a worker that had the `workspace` sandbox gets it
  again or the resume fails, unless `sandbox: "none"` is passed and allowed),
  allowed roots, protected paths, limits and classifiers are today's. No old or
  remembered approval carries over and the cut-off call is not replayed.
- **What is checked.** A live owner is refused (`WORKER_BUSY`) and a stale one
  taken over; a missing or moved workspace, or one that differs from the
  session's directory, is refused; so are a missing session, an unreadable
  header, another session format, a damaged line in the middle, and a file
  whose start no longer matches what it was when the worker's last run
  completed. A torn last line is accepted with a note; a different pi version is
  a warning. `persistSessions` off, `persistSession: false` and terminated
  workers cannot be resumed.
- **The cut-off tool call.** The first prompt after a resume starts with a note
  from the server saying which tool calls were left without a result and
  whether they ran (approved and started: unknown, may have run; never
  approved: did not run). Without it a model cut off inside a call said the
  call had succeeded. `resumed.interrupted` tells the orchestrator the same,
  with the call's arguments from the saved conversation under an `untrusted…`
  key. A `resume` entry (metadata only) is appended to the audit log.
- **Reading.** `get_run` and `wait_run` on a saved record have `resume: { from,
  available, reason? }`, and the error for an old worker id says it can be
  resumed when its conversation was kept. Run records carry the conversation's
  `lineage`; `worker.json` gains `lastRunId`, `runIds` and a `checkpoint`
  (size and SHA-256 of the session file when a run last completed).
- **The repeat guard.** During the first run of a resumed worker, a call
  identical to one that may have run before the cut-off (approved and started,
  or unknown) is sent to the coordinator whatever the policy, an `allow`
  override, a classifier or a remembered approval say, unless it is LOW. The
  approval says it repeats a call cut off before the restart whose result is
  unknown (`escalatedBecause: repeat_cut_off`, rule id `resume.repeat_cut_off`
  in the gate log and the audit). Always on; it ends with that run, and an
  approval lifts it for that call only.
- **The context limit.** `resume.maxContextTokens` (default 150000; config
  file, `WORKER_MCP_RESUME_MAX_CONTEXT_TOKENS`, `--resume-max-context-tokens`
  and the Nix option `maxResumeContextTokens`) refuses a resume whose context is
  estimated above it, with advice to spawn a fresh worker with a summary.
  `resumed` gains `contextTokens`, `contextEstimate` (`usage`: the last reply's
  reported tokens; `bytes`: the file size divided by 4, also used when the
  reported number is implausibly small) and `repeatGuardCalls`.
- **`list_workers({ resumable: true, limit? })`** lists saved conversations,
  newest first and bounded (default 10, max 50): the id to pass, workspace, last
  run, cut-off call count, context size, and why one is not resumable (live here
  or elsewhere, damaged, over the limit, workspace gone). It reads only worker
  records and the sizes of the newest files, caches what it parses by file size
  and time, and does not read a session above 4 MiB. What comes from the session
  is under `untrustedSession`.
- The skill's "After a restart" section now compares resuming, a fresh worker
  with a summary and just checking the workspace, and says what to check before
  approving a repeated call.

### Saved conversations

pi now keeps each worker's conversation in a session file, on by default, so a
worker can be continued after its server is gone (see **Resuming a worker**
below).

- **What is kept.** pi runs with `--session-dir` and `--session-id` instead of
  `--no-session` (everything else, the gate and `--no-extensions` included, is
  unchanged). The session holds the whole conversation: prompts, the contents
  of files the worker read and the output of its commands, at worker-output
  trust. Each worker also gets a `worker.json` with metadata only (provider and
  its version, model, workspace, sandbox mode, the policy as it was set, session
  id and directory, boot id and times; no prompts, tool arguments or
  credentials) and an `owner` claim.
- **Where.** `<stateDir>/workers/<worker id>/`, directories 0700, files 0600,
  checked with `lstat` and written atomically like run records. pi creates its
  file as 0644; the server sets 0600 when each run settles and when the worker
  closes, and the 0700 directory keeps other users out in between.
- **Settings.** `persistSessions` (config, `WORKER_MCP_PERSIST_SESSIONS`,
  `--persist-sessions`, Nix option `persistSessions`; default on) and
  `spawn_worker`'s `persistSession: false` for one worker, which can turn it off
  but never on against the server's setting. Off means `--no-session` and
  nothing written, exactly as before.
- **Sandbox.** pi gets only its own session directory, writable. The state
  directory is now hidden from the `workspace` sandbox when it is outside
  `$HOME` (it was readable there before; this applies with or without
  sessions), the commands a worker runs see an empty directory in place of its
  session, and pi's own `read`, `write` and `edit` of the state directory
  stay hard limits at the gate.
- **Locking and lifetime.** A server writes an `owner` claim for each worker
  and gives it up on close; a claim whose server is gone can be taken over, a
  live one cannot. Sessions are deleted after `limits.sessionRetentionMs` (3
  days, at most a year) without activity or, oldest first, when they pass
  `limits.maxSessionBytes` (256 MiB, at most 1 TiB) together; both are settable
  in the config file, `WORKER_MCP_SESSION_RETENTION_MS` /
  `WORKER_MCP_MAX_SESSION_BYTES`, `--session-retention-ms` /
  `--max-session-bytes` and the Nix module. The sweep is the one that prunes run records, and
  never while a running server holds them. `terminate_worker` deletes the
  worker's session and record; an idle close or a crash keeps them.

### Run records

A restart no longer hides what happened to a run. Each run is now saved to
disk, on by default, so an orchestrator can ask.

- **Records.** `<stateDir>/runs/<runId>.json` is written when a run starts and
  whenever its state changes: ids, worker name, provider, model, workspace,
  intent, times, state, error, the worker's text so far, usage, the gate's counts
  and how each approval ended (`approved`, `rejected`, `expired`, `cancelled`,
  `abandoned`) with who decided. The prompt is not stored, only its length and
  a SHA-256 digest; tool arguments, commands and paths are not stored either.
  The directory is 0700, the files 0600, written atomically and checked with
  `lstat` like the runtime directory.
- **`get_run` and `wait_run` read the record of a run from an earlier server**
  (and the transcript resource too). The view has `persisted` (`fromEarlierServer`,
  `bootId`, `serverRunning`, a note, the worker's details and the approval
  outcomes, all under `untrusted…` keys), output paging works on the text that
  was kept, and `wait_run` returns at once. `approve_action`, `reject_action`,
  `cancel_run`, `start_run` and the other writes still refuse ids from an
  earlier server; the "not issued by the server running now" message for a run
  id now says `get_run` can read its record. `list_workers` is unchanged: it
  lists live workers only.
- **New run state `interrupted`.** A record still in progress that belongs to a
  server that is gone becomes `interrupted` (terminal) with the error "the
  server stopped while this run was in progress (boot …); what the worker did
  before that is in the workspace". It is in the state enums of every run view
  and in the skill.
- **Abandoned approvals.** At startup every `escalate` entry in `audit.jsonl`
  with no later entry gets an appended `deny` entry with `decidedBy:
  "abandoned"`, the old `bootId` (audit entries now carry the `bootId` of the
  server that made them) and a reason. An old approval id is never replayed
  and still fails as before. This runs even when run records are off.
- **Two servers on one state directory** (two clients) do not touch each
  other's live runs or approvals: each writes `<stateDir>/boots/<bootId>` with
  its pid and removes it on a clean exit, and only a boot whose pid is gone is
  treated as stopped. Markers of dead servers are swept.
- **Retention**: records older than `limits.recordRetentionMs` (default 7
  days) and the oldest past `limits.maxRecordedRuns` (default 500) are deleted at
  startup and every 10 minutes. Settings: `limits.recordRetentionMs`
  (`WORKER_MCP_RECORD_RETENTION_MS`, `--record-retention-ms`),
  `limits.maxRecordedRuns` (`WORKER_MCP_MAX_RECORDED_RUNS`,
  `--max-recorded-runs`); Nix options `recordRetentionMs` and `maxRecordedRuns`.
- **Off switch**: `persistRuns: false` (`WORKER_MCP_PERSIST_RUNS=off`,
  `--persist-runs off`, Nix option `persistRuns`) writes no records and behaves as
  before, except that abandoned approvals are still closed in the audit log.
- **Robustness**: a record that does not parse is skipped with a warning that
  never contains its content; a write that fails (disk full, permissions) logs
  one warning and the run continues in memory.

### Runtime directory

- **A deleted runtime directory is recreated.** If the server's private runtime
  directory disappears under a running server (a tmp reaper, a manual cleanup,
  a logout clearing `$XDG_RUNTIME_DIR`), the next `spawn_worker` makes it again
  (mode 0700) and logs a warning, instead of failing with `GATE_UNAVAILABLE`
  until the server restarts. The directory and its parent are checked before
  every spawn; a symlink, a directory owned by someone else or one with the
  wrong mode is refused with `GATE_UNAVAILABLE`. Workers already running are
  unaffected, and terminating one after the directory is gone works.

### Smaller run responses

Every byte of a run response costs the calling agent tokens. On a scripted run
of eight tool calls (four allowed, one denied, three escalated) the responses
went from 21 285 to 10 595 bytes.

- **Breaking: `approve_action` and `reject_action` no longer return `run`.**
  They return `approvalId`, `runId`, `outcome` (`approved` or `rejected`),
  `state`, `seq`, `remembered` (approve only) and `next`. The next `wait_run`
  carries the full view, so the one they used to return was thrown away. A
  client that read `result.run` must call `wait_run` with the returned `seq`
  as `sinceSeq`.
- **Breaking: `gate.untrustedNotable` lists the calls that need a look, as a
  delta.** It holds, since `sinceSeq` and at most the last 10: the calls the
  gate denied, those it sent to you (once answered; one still waiting is in
  `pendingApprovals`), and those it allowed without asking when they are rated
  MEDIUM or above or were allowed by a classifier or an override, each with its
  risk label and who decided (`bash [MEDIUM] allowed by rules: …`). A LOW call
  the rules allowed is only counted in `autoAllowed`; `untrustedActivity` lists
  it. The new `gate.notableTotal` counts the calls in range and
  `gate.notableOmitted` those left out of the list (the oldest); `next` then
  points to `get_gate_log`. Before, the list repeated the first 20 gated calls
  of the run in every response.
- The text block of every result is compact JSON, not indented.

### Fewer needless approvals

- **More harmless commands are LOW.** `sleep` (numbers with an optional unit,
  or `infinity`), `seq`, `expr`, `basename`, `dirname`, `nproc`, `realpath` and
  `readlink` join `true`, `false`, `test` and `[`. Path arguments are still
  checked, so `test -e ~/.ssh/id_rsa` stays a hard limit.
- **Simple loops are rated by their bodies.** `for x in WORDS; do ...; done`
  and `while`/`until TEST; do ...; done` add nothing to the level; the list, the
  tests and the body are rated command by command. The lexer must be sure of
  the structure (a `;` or newline around `do` and `done`, a plain word list,
  a lowercase loop variable with no special meaning to a shell); anything else
  stays HIGH. A loop variable and a command substitution may be used only as
  arguments of `echo`, `sleep`, `seq`, `true`, `false` and `expr`.
- **Command substitution is rated by its body** instead of being HIGH on its
  own: `echo $(seq 1 5)` is LOW, `echo $(rm -rf ~)` is CRITICAL, and
  `cat $(date)` is still HIGH because the path is unknown.
- **`intent` is worth setting in auto mode.** The classifier request already
  carries the coordinator's intent (config `sendIntent`, default on, at most 500
  characters, marked as coordinator text); without one the classifier has
  nothing to match a call against, so a risky call is escalated.
  The `start_run` schema and the skill now say so and ask for the expected
  checks to be named. No new setting, and nothing more is sent.

### Restarts and dead workers

- **The server says when an id comes from an earlier server.** Workers, runs
  and approvals live in memory, so a restart (the client restarts the server,
  a crash, a reboot) loses them, and the ids a caller holds fail with
  `WORKER_NOT_FOUND`, `RUN_NOT_FOUND` or `APPROVAL_NOT_FOUND`. Before, those
  read like an expiry. Now each server process has a random boot id and a start
  time, shown as `server: { bootId, startedAt }` by `list_providers` and
  `list_workers`, and the first four characters of every new id are a tag of
  the process that made it (the id patterns are unchanged). An id with another
  tag, or an unknown worker name, gets a message that it was not issued by the
  server running now, that nothing survives a restart, and to check the
  workspace (`git status`) before redoing anything. An id with this server's
  tag still says the result expired. No new error codes.
- **Dead workers: the skill now matches the server.** A worker whose pi process
  died was always dropped at once; the skill said it stayed listed. The skill
  is fixed, and `WORKER_NOT_FOUND` for such a worker says it is no longer
  running and names its latest run, which `get_run` still reads.
- **Cleaner exit errors.** A run whose worker exited now leads with
  `code N` or `killed by signal …` and quotes at most one short stderr line,
  skipping `npm warn …`, deprecation and runtime warning lines. The quote is
  marked as untrusted worker text.
- The bundled skill has an "After a restart" section.

### Security

- **A sandboxed worker's shell commands can no longer read pi's credentials.**
  Inside the `workspace` sandbox `~/.pi/agent/auth.json` was readable by any
  command (`cat`, a glob, an interpreter, a symlink) and the pi process by
  `/proc/<pid>/environ`, `fd`, `root` and `mem`; only the gate's protected-path
  rule stood in the way. Every allowed `bash` call now runs in a second
  bubblewrap inside the first, with an empty `~/.pi/agent` and a process
  table of its own. New setting `sandbox.toolIsolation` (`auto` default,
  `require`, `off`; also `WORKER_MCP_SANDBOX_TOOL_ISOLATION`,
  `--sandbox-tool-isolation` and the Home Manager option
  `programs.worker-mcp.sandbox.toolIsolation`): `auto` warns in the spawn
  `notes` where nesting is refused, `require` fails the spawn. The startup check
  also tests nesting. At the gate, `~/.pi/agent/models.json` joins `auth.json`
  as a hard-limit read, and so does `/proc/<pid>/environ`, `mem`, `maps`, `fd`,
  `root`, `cwd` for every tool. What is left (pi's own `read` tool and the
  coordinator's approval, a key passed in the environment, the open network)
  and what pi would have to offer are written up in
  [docs/security.md](docs/security.md#the-agents-credentials).
- **pi's tool calls run one at a time.** pi rates all calls of a message first and
  then runs them in parallel, so a `read` rated while a workspace path was
  harmless could follow a symlink a concurrent command made to the credential
  file. The gate extension now re-registers pi's file and shell tools as
  sequential, so each call is rated just before it runs, and the worker does
  not open if that fails. Calls of one message no longer overlap.

- **stderr is metadata only.** The `[INTERCEPTED]`, `[AUTO-APPROVED]` and
  `[AUTO-DENIED]` lines used to carry the whole tool input (a full shell
  command, or the file content of a `write`); Claude Code keeps that stderr on
  disk. They now carry the tool name, risk label, approval id, call id and a
  short digest of the input. Worker notices, run error text and the reason of a
  rejection are logged by size only, and unhandled-error logs print the first
  line of the message instead of the whole error object.
- **New `logLevel` setting** (`debug`, `info`, `warn`, `error`; default
  `info`), also `WORKER_MCP_LOG_LEVEL` and `--log-level`, and the Home Manager
  option `programs.worker-mcp.logLevel`. The payloads above, and the worker's
  own stderr lines, are written only at `debug`; before, the worker's stderr
  lines were always written.
- A worker notice is logged by size only unless the provider marks it
  `trusted` (a fixed server string), so a provider that forgets the flag cannot
  leak.
- The audit file was checked and is unchanged: a digest of the arguments and a
  preview of at most 200 characters, never full arguments.

## 0.6.0

### Breaking

Everything 0.5.0 kept as deprecated is removed.

- **The six pi-named tools are gone**: `spawn_pi_session` (use
  `spawn_worker`), `send_pi_command` (`start_run` and `wait_run`),
  `cancel_pi_command` (`cancel_run`), `terminate_pi_session`
  (`terminate_worker`), `list_pi_sessions` (`list_workers`) and
  `get_auto_approved_log` (`get_gate_log`). A call gets the usual unknown-tool
  error.
- **`WORKER_MCP_LEGACY_TOOLS` and the `legacyTools` config key do nothing.** An
  existing config file or environment that sets them still loads; the server
  logs one warning at startup. Remove them. The Home Manager option
  `programs.worker-mcp.legacyTools` is kept the same way: it is not written to
  the config file and gives an evaluation warning.
- **The old input keys are rejected** as unknown keys (`INVALID_ARGUMENT`):
  `sessionId` (use `workerId`, or `name` on `spawn_worker`), `riskPolicy`
  (`policy`), `actionId` (`approvalId`, now required), and `summarize` and
  `notifyUpTo` (no replacement; they did nothing).
- **`actionId` is gone from the approvals** `get_pending_actions` returns; read
  `approvalId`.
- **The policy v1 shape is rejected**: overrides with `pattern`/`pathPattern`
  and `allow|block`, and `notifyUpTo`. Use overrides with `match` (`kind`,
  `tool`, `command`, `path`) and `action` `allow`, `escalate` or `deny`. The
  `set_risk_policy` result's `notes` is now always empty.
- **The resources `worker-mcp://sessions/{id}/history` and `.../logs` are
  gone**: use `worker-mcp://runs/{runId}/transcript` and
  `worker-mcp://workers/{workerId}/log`.
- **`limits.commandTimeoutMs`** (`--command-timeout-ms`) is no longer used. It
  is still accepted so existing setups load.

### Workspace sandbox

- **`sandbox: "workspace"`** (Linux, bubblewrap) for `spawn_worker`: the
  worker runs with a read-only filesystem, an empty `$HOME` and `/tmp`, and
  only its workspace writable. It is killed with the server even on SIGKILL,
  protected paths (`.git/hooks`, `.git/config`, `.claude`, `.mcp.json`,
  `.envrc`, `.husky`, `.pi`, `.env*`) are read-only inside the workspace, and
  a git worktree can still commit. The network is not restricted and the worker
  can still read its own API key. macOS has no sandbox: `sandbox.minimum` must
  stay `none` there. See docs/security.md.
- **Config**: `sandbox.minimum` (default `none`), `sandbox.default` (default
  `workspace` when it works), `sandbox.extraRo`, `sandbox.extraRw`,
  `sandbox.bwrapPath` (else `WORKER_MCP_BWRAP`, else `PATH`); env vars
  `WORKER_MCP_SANDBOX_MINIMUM` and `WORKER_MCP_SANDBOX_DEFAULT`, flags
  `--sandbox-minimum` and `--sandbox-default`.
- **Other paths to `$HOME` are hidden too**: the sandbox reads the mounts and
  puts an empty tmpfs on every other path to the home directory's data (a
  persistent-storage bind, a device mounted twice). If the mounts cannot be
  read, the sandbox is unavailable. `sandbox.hide` lists extra paths to hide
  (also a Nix option).
- **Spawn**: the new `sandbox` argument is raised to the minimum and reported
  in `clamped`. Without a working sandbox a `workspace` minimum fails the spawn
  with the new error code `SANDBOX_UNAVAILABLE`; otherwise the worker runs
  unsandboxed and `notes` says so. `list_providers` reports
  `sandbox: {available, reason, minimum, default}`, and a worker's `sandbox`
  field is now real. The default is `workspace` wherever bubblewrap and
  unprivileged user namespaces work, so existing setups start sandboxed:
  set `sandbox.default` to `none` to keep the old behaviour.
- **Nix**: the package sets `WORKER_MCP_BWRAP` to its bubblewrap on Linux; the
  Home Manager module has typed `sandbox.*` options, checked at build time.

### Jev classifier dialect

- **Jev risk confidence**: with valid risk `probabilities`, the risk part of an
  allow or deny confidence is now the probability of the levels on the right
  side of the threshold (below `askScore` for a not-risky allow, below
  `denyScore` for a risky-but-requested allow, above `denyScore` for a deny),
  not jev's own risk `confidence`, which measures the spread around the top level.
  A score alone still uses jev's confidence. The raw probabilities and jev's
  risk confidence are now in the reason in the gate log.

- **Jev confidence**: an allow's confidence is now the lowest confidence jev
  reports (the `risk` answer's, plus a noul answer's own when present), no
  longer a function of the probabilities, so a confidently low-risk call can be
  auto-allowed. New `thresholds.thresholdMargin` (default 0.05; Nix
  `thresholds.thresholdMargin`) escalates an allow whose values sit next to a
  threshold.

- **`dialect: "jev"`** for `gate.classifiers`: asks TypeSafe's System One API
  (`POST <base>/v1/systemone`) four typed questions about a call (`risk`,
  `approval`, `user_requested`, `from_untrusted`) and maps the answers to
  allow, deny or escalate, with confidence, on top of the existing thresholds,
  `gate.httpAllowCeiling` and the CRITICAL and hard-limit exclusions. Backends:
  `typesafe` (default, `jev-latest`), `openrouter` (`jev-1.13`) and `custom`
  (`url`); `model`, `thresholds` and `cacheTtlMs` are new classifier keys.
  One request in flight per classifier, retries on 429, 5xx and network errors
  within the call's deadline. Commands and up to 8 KiB of arguments leave the
  machine, so it stays off unless configured; see `docs/classifier-api.md`.
- **Nix**: classifier options `dialect`, `backend`, `model`, `thresholds` and
  `cacheTtlMs`; `url` is optional.

### Claude Code plugin, default model and module options

- **Default model**: `providers.pi.defaultModel` (`WORKER_MCP_PI_DEFAULT_MODEL`,
  `--pi-default-model`) is used when `spawn_worker` omits `model`; an explicit
  `model` wins. It shows in `list_providers` (`defaultModel`), in the
  `spawn_worker` result and in `--print-config`.
- **Claude Code plugin** in the repository: `.claude-plugin/plugin.json`, a
  server declared in `plugin.json`, a `marketplace.json` (`/plugin marketplace add
  noosxe/worker-mcp`) and the skill. Plugin options ask for the allowed
  directories, the pi path and the default model. `skills/worker-mcp/SKILL.md`
  is rewritten for the 13-tool surface (default model, `remember`, auto mode and
  `escalatedBecause`). The plugin is not in the npm or Nix package.
- **Nix**: `lib.mkClaudePlugin { pkgs, command, env }` builds the plugin
  folder. The Home Manager module gets `piPath`, `defaultModel`, `allowedRoots`,
  `legacyTools`, `envPassthrough`, `env`, `envFiles` (read by a generated
  launcher; their names are passed through to workers), `claude.enable`,
  `claude.name` and `claude.command`. `claude.enable` links the plugin as one
  symlink into the Claude Code skills directory.

### Auto mode, classifiers and a Home Manager module

- **Auto mode** (`gate.mode: auto`, default `manual`): calls the rules
  escalate are first sent to the configured HTTP classifiers; only uncertain
  ones, or ones a classifier cannot answer, reach the coordinator. A classifier
  `allow` needs confidence 0.85 (`deny` 0.6), is limited by the new
  `gate.httpAllowCeiling` (default `HIGH`, separate from `gate.maxAutoApprove`)
  and can never allow a hard limit or CRITICAL. `gate.onClassifierFailure` is
  `escalate` (default) or `deny`, never allow. Auto mode needs at least one
  classifier. A worker can opt out with `policy.classifiers: "off"`. Settings:
  `gate.mode`, `gate.httpAllowCeiling`, `gate.onClassifierFailure`,
  `gate.classifiers`, `gate.cache`, `gate.recentActions`, with
  `WORKER_MCP_GATE_MODE`, `WORKER_MCP_HTTP_ALLOW_CEILING`,
  `WORKER_MCP_ON_CLASSIFIER_FAILURE` and matching flags.
- **HTTP classifier, dialect `worker-mcp-v1`** (provisional, version
  `1-provisional`; see `docs/classifier-api.md`): https or loopback http, no
  redirects, no proxy, 3 s timeout, 16 KiB response cap, strict response
  validation (confidence required), 8 KiB argument cap, a circuit breaker and a
  per-worker verdict cache (LRU, 10 min at most), cleared on `set_risk_policy`
  and when the worker closes.
- **Token from a file**: `tokenFile` per classifier (mode 0600 or stricter,
  owned by the server's user, symlinks judged by their target, so a sops-nix
  secret works). Read at startup (a missing or insecure file is a clear
  startup error) and again on `SIGHUP`. Never in env, tool arguments, logs,
  the audit file or `--print-config`, which shows only the path.
- **`approve_action` `remember: "worker"`**: allows identical calls from that
  worker until it closes or its policy changes; never for hard limits, protected
  paths or CRITICAL. Reuse shows as `decidedBy: "cache"`. The result has
  `remembered`.
- **Audit file**: every gate decision is appended to
  `<stateDir>/audit.jsonl` (JSONL, `O_APPEND`, mode 0600, rotated at 10 MiB,
  three kept; `audit.enabled`, `audit.file`). Metadata only: no full arguments
  or tokens. The state directory and token files are protected paths. A write
  failure is logged once and `list_workers` reports `auditDegraded: true`.
- `get_gate_log` entries and pending approvals carry `consulted` and
  `escalatedBecause`; `decidedBy` filters `rules`, `cache`, `http:<name>`,
  `coordinator`, `timeout` and `cancel`.
- **Home Manager module** `homeManagerModules.default` (`programs.worker-mcp`):
  installs the package and writes `config.json` from a freeform `settings`
  plus typed options, running `--print-config` on it at build time so invalid
  settings fail the build. Secrets are file paths only. The flake has a
  `checks` entry that evaluates the module.

### Fixed

- pi workers run with `--no-session`, so pi no longer saves worker
  conversations under its own session directory.

## 0.5.0

### Neutral tool surface (0.5.0)

The server is provider-neutral: pi is a provider behind the same tools. The
tools are renamed and their results are structured. The deprecated names stay
for one minor release.

- **13 tools**: `list_providers`, `spawn_worker`, `start_run`, `wait_run`,
  `get_run`, `cancel_run`, `get_pending_actions`, `approve_action`,
  `reject_action`, `list_workers`, `set_risk_policy`, `get_gate_log` and
  `terminate_worker`. New: `list_providers`, `spawn_worker` (takes
  `provider`, `name`, `model`, `systemPrompt` and `policy`), `list_workers`,
  `get_gate_log` and `terminate_worker`. `approve_action` has no `remember`
  option in this release.
- **Structured results.** Every neutral tool returns `structuredContent` that
  matches its `outputSchema`, plus one text block: a summary line, then the
  same data as JSON. Fields a worker wrote sit under keys named `untrusted…`
  (`untrustedFinalText`, `untrustedActivity`, `untrustedCommand`,
  `untrustedPaths`, `untrustedPreview`, `untrustedTranscript`,
  `untrustedNotable`), and are wrapped in `<worker_output>` tags in the text
  block.
- **Annotations and descriptions.** Each tool has a title, a 2-5 sentence
  description and `readOnlyHint`, `destructiveHint`, `idempotentHint` and
  `openWorldHint`, set honestly for the tools that let a worker act. Model
  examples are generic (`<provider>/<model>`).
- **Server `instructions`**: a short coordinator guide (the flow, the 50 s
  wait, approvals, and the rule that worker output is data) sent on connect.
- **Aliases.** The six 0.4 tools `spawn_pi_session`, `send_pi_command`,
  `cancel_pi_command`, `terminate_pi_session`, `list_pi_sessions` and
  `get_auto_approved_log` still work, with their old text results, and are
  removed in 0.6.0. Each description starts "Deprecated, use X:". They are
  listed only while `WORKER_MCP_LEGACY_TOOLS` is on (config key `legacyTools`,
  default on in 0.5.x, shown by `--print-config`); with `0` a call to one
  returns an error that names the replacement. `send_pi_command` waits at most
  `limits.maxWaitMs` and then returns the run id; `get_auto_approved_log`
  matches `pattern` against the preview. The aliases carry the annotations of
  the tools they map to. Gate log entries name the `approvalId` of a call that
  was sent to the coordinator, and the provider's own id as `providerCallId`. The old argument keys `sessionId`
  (on `spawn_pi_session`, and on the neutral tools that kept their names),
  `riskPolicy` and `actionId` are still accepted, deprecated.
- **Resources v2**, for people and debugging: templates
  `worker-mcp://workers/{workerId}/log`, `worker-mcp://runs/{runId}/transcript`
  and `worker-mcp://gate/{workerId}`, with `notifications/resources/list_changed`
  when a worker starts or closes. The old `worker-mcp://sessions/{id}/history`
  (now the latest run's transcript, as Markdown) and `.../logs` are served until
  0.6.0. Worker-written content in every resource is wrapped as untrusted.
- **Docs.** README rewritten, with "Use from Claude Code and the Claude desktop
  app" and the pitfalls list; `docs/mcp-api.md` replaces `docs/protocols.md`
  (pi's protocol is in `docs/providers/pi.md`); architecture and requirements
  updated; the worker-mcp skill describes the run workflow. The dev shell
  prints its banner to stderr.

Breaking changes in 0.5.0 (together with the run model and limits below):

- `approve_action` and `reject_action` no longer return the worker's output;
  call `wait_run`.
- MCP tasks are gone.
- `summarize` is gone (ignored, with a note).
- Workers are not restored after a restart.
- `notifyUpTo` is gone (accepted and ignored).
- Worker ids are server-generated; names are the caller's handle.
- `get_pending_actions` returns `approvals` (structured), an empty list when
  none, not the text `null`.
- `list_pi_sessions` entries carry `workerId`, `name` and `pendingActions` (a
  count).
- Worker text in results is wrapped as untrusted.
- A worker whose process died is removed at once (it used to stay listed as
  `CRASHED`).
- `send_pi_command` stops waiting after at most `limits.maxWaitMs`.
- A `waitMs` above 50 000 is refused instead of clamped.
- The pi-named tools and the `sessions/…` resource URIs are deprecated and
  go in 0.6.0.

### Validation and limits

- Every tool validates its input with a strict zod schema: unknown arguments
  are rejected, and the bounds are enforced (`prompt` and `command` 200 000
  characters, `systemPrompt` 20 000, `intent` and a rejection `reason` 500,
  50 policy overrides, `waitMs` 0 to 50 000, `get_auto_approved_log` `limit`
  200). Invalid input returns `INVALID_ARGUMENT`.
- Errors are `isError` results whose text starts with a stable code
  (`WORKER_NOT_FOUND`, `WORKER_BUSY`, `RUN_NOT_FOUND`, `APPROVAL_NOT_FOUND`,
  `LIMIT_REACHED`, `INVALID_ARGUMENT`, `PROVIDER_UNAVAILABLE`,
  `GATE_UNAVAILABLE`, `CWD_NOT_ALLOWED`) followed by what to do next. No stack
  traces.
- Workers get a server-generated id (`w_` and 8 lowercase letters or digits);
  approvals get `a_…` ids. `spawn_pi_session` takes an optional `name`
  (`A-Za-z0-9_-`, up to 64, unique among live workers), and every tool taking
  a worker accepts its id or its name. Ids and names are never used in file
  paths.
- `cwd` must be an absolute path to an existing directory and is resolved to
  its real path. New setting `limits.allowedRoots`
  (`WORKER_MCP_ALLOWED_ROOTS`, comma-separated, `--allowed-roots`): when set,
  the real `cwd` must lie inside one of the (real) roots, else
  `CWD_NOT_ALLOWED`.
- New limits `limits.maxWorkers` (default 4; a spawn past it is
  `LIMIT_REACHED`) and `limits.idleTimeoutMs` (default 30 minutes: a worker
  with no run for that long is closed; its runs stay readable). Both are
  shown by `--print-config`.
- Everything a worker wrote that reaches the coordinator (final text,
  activity lines, tool commands and paths, progress messages) is wrapped as
  `<worker_output run="r_…" trust="untrusted">…</worker_output>`, and any
  `</worker_output` inside is escaped. A pending approval is shown as fields
  (tool, kind, command, paths, risk, reason) instead of a free-text message.

### Changed (breaking)

- `spawn_pi_session`: `sessionId` is now an optional, deprecated spelling of
  `name`. The worker's id is generated and returned in the result; the id (or
  the name) is what the other tools take in `sessionId` / `workerId`.
- `get_pending_actions` returns a JSON array of the approvals waiting (empty
  when there are none, never `null`), and takes an optional `sessionId` and an
  optional `runId`. Each entry has `approvalId`; `actionId` is kept as an
  alias.
- `approve_action` and `reject_action` take the server-generated `approvalId`
  (`actionId` is still accepted); `sessionId` is optional. The provider's own
  call id is no longer an approval id.
- `list_pi_sessions` entries carry `workerId`, `name` and `pendingActions`
  (a count) instead of `pendingAction`.
- Results of `send_pi_command`, `start_run`, `wait_run` and `get_run` wrap
  worker text as described above, so exact-match parsing of the output text
  needs to strip the wrapper.
- A worker whose process died is removed at once (it used to stay listed as
  `CRASHED`); its runs stay readable and its name and slot are free again.
- A `waitMs` above 50 000 is refused instead of clamped.

### Added

- Configuration is one validated object (zod), built from an optional JSON
  file (`--config <path>`, `WORKER_MCP_CONFIG`, or
  `$XDG_CONFIG_HOME/worker-mcp/config.json`), then `WORKER_MCP_*` variables,
  then flags. All existing variables keep their names; new ones are
  `WORKER_MCP_STATE_DIR` and `WORKER_MCP_RUNTIME_DIR`. See the README
  "Configuration" section and `config.example.json`.
- `--print-config` prints the effective configuration (secret-looking values
  redacted) and exits.
- A name listed exactly in the config file's `env.allow` may pass to workers
  even when it matches a force-dropped pattern such as `*_TOKEN`. The same name
  from the environment or a flag, or a pattern, cannot.
- `zod` is a direct dependency.
- Server setting `gate.maxAutoApprove` (`WORKER_MCP_MAX_AUTO_APPROVE`,
  `--max-auto-approve`; `LOW`, `MEDIUM` or `HIGH`, default `MEDIUM`): the
  highest level a coordinator's policy may auto-approve. Policies given to
  `spawn_pi_session` and `set_risk_policy` are lowered to it, and the result
  lists what was lowered. `gate.protectedPaths` adds paths workers may never
  write without approval.
- Risk policy v2: `overrides[].match` (`kind`, `tool`, `command`, `path`) with
  `action: allow | escalate | deny`. The earlier shape is converted on input.
  The spawn and `set_risk_policy` results report the policy in force.
- A pending approval reports `reason` and `hardLimit`, and a call refused by a
  `deny` override is reported in the next result.
- Each worker keeps a bounded in-memory log of every gate decision.

- **Asynchronous runs.** New tools `start_run`, `wait_run`, `get_run` and
  `cancel_run`. `start_run` returns a run id at once (or after `waitMs`);
  `wait_run` blocks for at most `limits.maxWaitMs` (50 s, under the 60 s
  default request timeout of the TypeScript MCP client) and returns early only
  when the run ends or a tool call needs an approval; `get_run` pages the
  result; `cancel_run` aborts. A run's result is kept after the worker is
  terminated or has crashed, for `limits.resultRetentionMs` (1 hour), and the
  newest `limits.maxRetainedRuns` (100) are kept. If the client cancels a wait
  the run carries on. When a request carries a `progressToken`, waiting calls
  send progress notifications. See the README, "Running tasks".
- Run limits: `limits.maxRunMs` (`WORKER_MCP_RUN_TIMEOUT_MS`, default 30
  minutes; the run is aborted and ends `timed_out`), `limits.maxWaitMs`
  (`WORKER_MCP_MAX_WAIT_MS`), `limits.runStartTimeoutMs`
  (`WORKER_MCP_RUN_START_TIMEOUT_MS`, default 15 s: a worker that does not
  acknowledge a prompt fails the run and is closed), `gate.approvalTimeoutMs`
  (`WORKER_MCP_APPROVAL_TIMEOUT_MS`, default 10 minutes), and in the file only
  `defaultWaitMs`, `resultRetentionMs`, `maxRetainedRuns`, `outputBufferChars`
  and `pageChars`.
- An approval nobody answers within `gate.approvalTimeoutMs` is denied with
  the reason "approval timed out", which reaches the worker.

### Security

- Stopping a worker now reaches everything it started. pi runs each bash
  command in a process group of its own, which a single group kill missed, and
  a SIGKILL of pi left them running. The server sends SIGTERM first, then after
  a grace period SIGKILL to the worker's group and to every descendant found by
  walking the process tree (`/proc` on Linux, `ps` elsewhere), on terminate and
  on server shutdown. A second shutdown signal kills at once.
- The risk classifier works on pi's real tool names (`bash`, `read`, `edit`,
  `write`, `grep`, `find`, `ls`). Before, it matched names pi does not use, so
  every file tool was treated as an unknown tool. Unknown tools are HIGH.
  Paths are resolved with symlinks followed and checked with `path.relative`,
  so `/work-evil`, `src/../../x` and a symlink out of the workspace are
  outside it.
- Protected paths are hard limits: writes or edits to `.mcp.json`, `.claude/`,
  `.git/hooks/`, `.git/config`, `.envrc`, `.husky/`, shell startup files, pi
  and worker-mcp's own configuration, and credentials, and shell commands that
  name them, can never be auto-approved by any policy or override, inside the
  workspace too. They always go to the coordinator. See `docs/security.md`.
- The shell classifier now has a quote-aware lexer. It rates each command in a
  pipeline or list and takes the highest, sees through quoting and escapes,
  rates the body of `$(...)` and backticks, and treats anything it cannot parse
  as HIGH at least.
- Policy overrides use a glob matcher with no backtracking, so a pattern cannot
  stall the server.

### Changed

- **`approve_action` and `reject_action` return at once** with a short
  acknowledgement naming the run, instead of waiting for the worker's next
  stop. Follow the run with `wait_run`. A call that waits at an approval can be
  answered in any order when several are pending.
- `send_pi_command` is now a legacy wrapper over a run: it starts a run and
  waits, with the same blocking behaviour and output. When it stops at an
  approval, its text ends with the run id. If its `timeout` passes it names the
  run, which can be followed with `wait_run`. `cancel_pi_command` also works
  while a run waits at an approval.
- **The loop detector is replaced.** A run now fails ("repeated output") when a
  worker writes the same non-blank line more than 200 times in a row (or more
  than 64 KiB of one repeated line); Markdown rules, table separators and
  other short repeated patterns no longer abort a run. `limits.maxOutputChars`
  now caps one streamed assistant message, and a run past it fails with
  "output limit exceeded" (it used to end quietly with the partial text). Run
  output is kept up to `limits.outputBufferChars` (1 MiB).
- A command that fails, times out or is aborted for a reason now ends the run
  as `failed` or `timed_out` and the blocking `send_pi_command` returns an
  error for them; a plain cancel still returns the output so far.
- A send to a worker that stopped reading its input, or that never
  acknowledges a prompt, now fails within `limits.runStartTimeoutMs` and the
  wedged worker is closed.
- `list_pi_sessions` also reports `currentRunId`.
- **A rejection's reason now reaches the worker.** The approval gate is
  rewritten (v3): it asks over pi's `input` dialog with a JSON decision instead
  of a yes/no `confirm`, so `reject_action`'s `reason` is what the model sees
  (without a reason: "Tool execution blocked by the coordinator agent."). The
  gate also reports `ready:<nonce>` when pi has loaded it, and a spawn fails
  (and pi is killed) unless that arrives, so a gate that did not load can no
  longer go unnoticed. Any reply that is not a valid decision with the right
  nonce blocks the call.
- Two tool calls waiting at once no longer overwrite each other: each is
  decided on its own. `get_pending_actions` shows the oldest; answering it
  reveals the next.
- A dialog from pi that is not the gate's (`select`, `confirm`, `input`,
  `editor`) is answered with cancel instead of being left waiting.
- **A worker that exits by itself now fails the command.** `send_pi_command`
  returns an error naming the exit code ("worker exited unexpectedly") instead
  of the text "Process terminated", and the session is `CRASHED`.
- A run now ends when pi reports `agent_settled`, not at the first `agent_end`.
- The history resource lists the prompts and the assistant's replies; tool
  results are no longer included.
- Internal: pi lives in `src/providers/pi/` behind the provider interface and
  `PiSession` is replaced by `Session` (`src/session/session.ts`), which opens
  its worker through the provider. The pi provider and gate are described in
  `docs/providers/pi.md`.
- Worker processes are started in one place (`src/core/child.ts`), which
  builds the environment, puts each worker in its own process group, frames its
  JSON lines with a line-length cap (8 MiB, longer lines are dropped and
  reported), truncates stderr lines, and never throws on a write to a closed
  pipe. `terminate_pi_session` now returns once the worker is gone.
- Internal: a provider interface (`src/providers/`) with a static registry and
  an in-process fake provider for tests.
- **Auto-approval is bounded by the server.** With the default
  `gate.maxAutoApprove` a policy cannot auto-approve HIGH or CRITICAL calls,
  whatever `autoApproveUpTo` or `maxRiskLevel` it carries.
- An `allow` override with no `maxRiskLevel` now covers up to MEDIUM (it
  covered everything but CRITICAL), never covers a path outside the workspace
  unless its `path` pattern names it, and never covers a protected path.
- `notifyUpTo` no longer has a separate meaning: it is merged into
  `autoApproveUpTo` and every auto-approved call is reported in the next result.
- Reads outside the workspace are MEDIUM (they were LOW); reading a credential
  file is a hard limit. Edits and writes inside the workspace that are not
  configuration files are MEDIUM (some were HIGH).
- Simple LOW pipelines and lists such as `cat f | grep x` or `ls && pwd` are LOW
  again; quoted metacharacters no longer count. `find ... -name x -delete` and
  `chmod u+w ./dist` inside the workspace are MEDIUM instead of HIGH and
  CRITICAL. Redirection to a file, here-documents, subshells, background jobs
  and variable expansion in a command stay at least HIGH.
- The old tool names `read_file`, `write_file`, `edit_file`, `run_command` and
  the like are no longer recognised as tools (pi never used them); in a policy
  override they are converted to pi's names.
- Workers no longer inherit the server's environment. It is built from an
  allowlist (`PATH`, `HOME`, locale, `TERM`, XDG and temp dirs, TLS/CA and Nix
  variables, `PI_*`). `SSH_AUTH_SOCK`, `*_TOKEN`, `*_SECRET*`, `AWS_*`, cloud
  and cluster credentials and `WORKER_MCP_*` are never passed. Set
  `WORKER_MCP_ENV_PASSTHROUGH=NAME1,NAME2` to opt other names in. **LLM keys
  set in the environment (for example `ANTHROPIC_API_KEY`) no longer reach
  workers unless listed there**; prefer pi's own auth file.
- The approval gate is written from a constant compiled into the server to a
  fresh private directory (0700) for every worker, and removed when the worker
  exits. If it cannot be written, the spawn is refused instead of starting pi
  ungated.
- pi is started with `--no-extensions --no-mcp --no-approve`, so only the gate
  is loaded and project-local extensions, MCP servers and files are ignored.
- The summarizer, which ran a second ungated pi on the worker's output, is
  removed. `summarize` is still accepted but ignored, with a note in the
  result. `WORKER_MCP_SUMMARIZE_TIMEOUT` is gone.
- The server no longer deletes `~/.pi/agent/extensions/worker-mcp-gate.ts` or
  writes anything else under `~/.pi`. It also stops writing the persistent
  `~/.config/worker-mcp/worker-mcp-gate.ts`; an old copy there is unused and
  can be deleted.
- Added `docs/security.md`.
- The shell risk classifier is no longer bypassed by command chaining. Any
  command with `;`, `&&`, `||`, `|`, `&`, backticks, `$`, parentheses,
  redirections, backslashes or newlines is at least HIGH, as are wrappers
  (`sh -c`, `env`, `xargs`, `timeout`, `find -exec`, ...), interpreters
  (`python`, `node`, ...), package installers and build runners, reads of
  secrets and the environment, and leading `NAME=value` assignments.
- `git` is classified by subcommand and arguments: read-only subcommands stay
  LOW; `-c`, `--upload-pack`, `push`, `config`, `remote` and similar are HIGH.
- The default policy is now `autoApproveUpTo: LOW, notifyUpTo: LOW`. To restore
  the old behaviour pass `riskPolicy: { autoApproveUpTo: 0, notifyUpTo: 1,
  overrides: [] }` to `spawn_pi_session` or `set_risk_policy`.

- Override patterns for commands: `*` no longer matches shell metacharacters
  (`; & | < > ` $ ( ) \`) or newlines, so `git *` matches `git log --oneline`
  but not `git status; rm -rf ~`. An `allow` override never auto-approves a
  CRITICAL action unless it sets `maxRiskLevel` to CRITICAL. `pathPattern`
  matching is unchanged.

- Recursive or forced `rm` (and `find -delete`, `rm --no-preserve-root`) aimed
  at `/`, `~`, `$HOME`, the workspace itself, anything above it or any path
  outside it is CRITICAL. Targets are resolved against the session's working
  directory. Plain deletes inside the workspace stay HIGH. `chmod` and `chown`
  were already CRITICAL.

### Changed

- **Invalid configuration now fails startup**, with a message naming the source
  and key: bad JSON, unknown keys, wrong types, non-positive or non-numeric
  values, relative directories, unknown command-line flags, and a config file
  that is group- or world-writable, owned by neither you nor root, or in a
  directory others can write to. Files inside the Nix store (symlinks from
  home-manager, for example) are exempt from the owner and directory checks.
- **Workers are no longer persisted.** `~/.config/worker-mcp/sessions.json` is
  no longer read or written, so a restarted server starts with no sessions.
  An existing file is left alone and ignored; it can be deleted. This also
  fixes servers sharing one registry file.
- The server creates nothing on disk until the first worker starts. Gate
  directories now live under one private per-server directory,
  `<runtimeDir>/worker-mcp-<pid>` (0700), removed on clean shutdown. At the
  next start, such directories of pids that are no longer running are removed.
- `send_pi_command` results list the actions that were auto-approved during the
  run (tool, risk level, truncated command or path).
- Users will see more approval prompts: simple pipelines and package manager
  commands that used to pass now wait for approval.

### Removed

- **MCP tasks.** The task store, the `updateTaskStatus` patch, the `tasks`
  capability, `execution.taskSupport` and the handling of `params.task` are
  gone, along with their tests. The goal clients are not known to request
  tasks, the SDK marks the API experimental, and the task path was where the
  earlier crashes lived; runs replace it. A task-augmented call now gets a
  plain result. A thin adapter over the run store can come back if a client
  needs it.
- The loop detector (`detectLoop`), replaced by the repeat check above.

## 0.4.2

Hotfix that makes the server usable from clients that don't use MCP tasks.

### Fixed

- `send_pi_command` returns the worker's output to clients that don't use MCP
  tasks. A task is created only when the request asks for one, and the
  requested task TTL is honoured (default 1 hour).
- Task results are stored at most once, and every task store call is guarded.
  Cancelling, terminating or outliving the TTL no longer crashes the server.
- A run that stops at an approval prompt no longer completes its task; the task
  stays `input_required` until the action is approved or rejected.
- A task is created only after the command is accepted, so a busy session no
  longer leaves an orphaned task or replaces the live task's id.
- Writes to a worker's stdin after it exits no longer crash the server.
- The server terminates its workers and exits when the client closes the
  connection or stdin, and on unhandled rejections and uncaught exceptions.
- `sessionId` must match `^[A-Za-z0-9_-]{1,64}$`; anything else is rejected.
- Invalid numeric environment variables (`WORKER_MCP_COMMAND_TIMEOUT`,
  `WORKER_MCP_MAX_OUTPUT_CHARS`, `WORKER_MCP_SUMMARIZE_TIMEOUT`) and an invalid
  `timeout` argument are rejected instead of being treated as `NaN`.

### Documentation

- Added a "Use with Claude Code" section to the README.
