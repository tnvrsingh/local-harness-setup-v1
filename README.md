# local-harness-setup-v1
local-harness-setup-v1

# Pi + T3 Code: subagent architecture

## Overview

Pi runs as an agent provider *inside* T3 Code through the `pi-t3-bridge` package: T3 owns threads, models, and permission modes, while a Pi parent session does the reasoning and the tool calls. That parent session delegates bounded work to child sessions via `pi-subagents`, using a small fixed roster of read-only drafters, a structured reviewer, and exactly one writer. Repeatable multi-stage runs live in a saved workflow registry (`pi-subagents-workflows`) whose only file-writing stage is gated on an explicit reviewer approval. The posture is fail-closed: a permission engine plus a model-backed authorizer, an OS process sandbox around shell commands, per-agent tool budgets, and nested delegation disabled on every user agent.

---

## Diagram

```mermaid
flowchart TD
  U["User"] --> C["T3 Code composer: thread, model, permission mode"]
  C --> P["Pi parent session: pi-t3-bridge, MCP tools, cards, limits"]
  P --> T["triage: read only, budget 1, JSON plan"]
  T --> WF["worker-fast: budget 6, low"]
  T --> WD["worker-deep: budget 10, high"]
  WF --> R["reviewer: fresh context, budget 15, verdict JSON"]
  WD --> R
  R -->|"revise, at most 3"| WF
  R -->|"approve only"| I["implementer: only writer, budget 6, read/edit/write"]
  I --> F["Files: PROJECT_ROOT workspace paths"]
  subgraph GUARD["Guardrail layer: path policy, toolBudget, nesting guard"]
    T
    WF
    WD
    R
    I
  end
```

The higher-fidelity vector layout is kept in [`diagram.svg`](diagram.svg). It is a file
rather than inline markup because GitHub strips inline `<svg>` out of Markdown and
leaves its text nodes to reflow as body copy.


---

## Agents

One row per agent definition in `$PI_AGENT_DIR/agents/`. `toolBudget` is the hard per-child cap on tool calls. All eight set `allowNestedSubagents: false`, so no child can spawn a grandchild.

| name | tools | thinking | toolBudget | role | writes? |
|---|---|---|---|---|---|
| `implementer` | read, edit, write | low | `{ hard: 6 }` | Applies already-approved content; returns a diff instead of guessing when the target is ambiguous | **yes** |
| `reviewer` | read, grep, find | medium | `{ hard: 15 }` | Fresh-context review of a proposal against the original request; returns JSON verdict (`approve`/`revise`, severity, feedback, confidence) | no |
| `triage` | read | low | `{ hard: 1 }` | Classifies a request into JSON: complexity, which worker, whether review/implementation are needed | no |
| `worker-fast` | read, grep, find | low | `{ hard: 6 }` | First-pass drafter for low/medium complexity; returns full replacement content in fenced blocks | no |
| `worker-deep` | read, grep, find | high | `{ hard: 10 }` | Drafter for high-complexity / architecture-judgment requests | no |
| `text-count` | bash | unset (inherits `defaultThinkingLevel: low`) | `{ hard: 2 }` | Counts characters with exactly one bash command | no |
| `text-uppercase` | bash | unset (inherits `low`) | `{ hard: 2 }` | Uppercases input with one bash command; preloads the `text-ops` skill | no |
| `text-reverse` | bash | unset (inherits `low`) | `{ hard: 2 }` | Reverses input with one bash command | no |

Notes:

- `general-purpose`, `Explore`, and `Plan` are harness/package built-ins, not files in this directory.
- `$PI_AGENT_DIR/settings.json` contains an `agentOverrides.scout` entry, but no `scout` agent file exists in the user agent directory. The override is inert (stale).
- The three `text-*` agents are the only user agents with `bash`; they are constrained to a single-call budget and carry no write tools.

---

## Workflow registry

Registry root: `$PI_AGENT_DIR/subagent-workflows/<name>/` with `workflow.json` (metadata + parameter schema) and `script.js` (stage sequence). Invoked through the `pi_subagent_workflow` tool (`list` / `show` / `run`) or `/workflow run`.

### `triage-review`

- **Parameters:** `prompt` — string, required. "The user request to process."
- **Stage sequence:**
  1. `triage` agent → JSON plan (`complexity`, `worker`, `needsReview`, `needsImplementation`, `rationale`); unparseable output falls back to a medium fast-worker plan.
  2. `draft` — the selected worker (`worker-fast` or `worker-deep`).
  3. `followup` — same worker strengthens the draft (gaps, tighter reasoning).
  4. `review-N` — `reviewer` returns a verdict; on `revise`, `revise-N` sends the worker back with the actionable feedback.
  5. `implement` — `implementer`, **only if** `verdict === "approve"` and the plan asked for implementation.
- **Loop cap:** `MAX_REVISIONS = 3` review iterations.
- **Approval gate:** the writer stage is gated on an `approve` verdict; the workflow returns `status` of `implemented`, `approved`, or `needs_human`.

### `text-pipeline`

- **Parameters:** `input` — string, required.
- **Stage sequence:** uppercase → reverse → character count, each as a separate bounded `text-*` worker child.
- **Loop cap:** none (linear, three stages).
- **Approval gate:** none (no stage can write files).
- **Status:** registry reports `workflow script is missing at $PI_AGENT_DIR/subagent-workflows/text-pipeline/script.js`. The metadata is present but the workflow is not currently runnable. Documented as-is; nothing is invented about its script.

---

## Installed extensions — role of each

Versions read from each installed package's `package.json`. `pi list` was not available (see *Not documented here*).

| name | version | what it does | why it is here | guardrail / capability |
|---|---|---|---|---|
| `pi-subagents` | 0.90.0 | Delegation runtime: spawns child Pi sessions (foreground, background, or as `runs.run` workflow stages), discovers agent definitions from `$PI_AGENT_DIR/agents/`, enforces per-agent tool lists and `toolBudget`, exposes `subagent`, `bg_wait`, `subagent_supervisor`, fleet view and steering | It is the subagent engine the whole roster depends on | Tool boundaries, `toolBudget`, `allowNestedSubagents`, spawn caps (`maxSubagentSpawnsPerRun`, default 64), agent discovery scoping |
| `@tintinweb/pi-subagents` | 0.26.3 | Second subagent implementation: Claude-Code-like parallel children, live widget/fleet view, custom agent types, mid-run steering, dynamic workflow scripts, `tool_search`-style staged tool loading | Adds the interactive fleet/steering surface and ships the `workflow-authoring` skill used to write scripts | Child lifecycle control (steer/stop), workflow script authoring guidance |
| `pi-subagents-workflows` | 0.2.1 | Saved-workflow registry and runner for `pi-subagents` workflow scripts: `pi_subagent_workflow` `list`/`show`/`run`, `/workflow run <name>`, argument validation against `workflow.json` `parameters`, registry diagnostics | Turns ad-hoc orchestration into named, parameterized, reusable runs (`triage-review`, `text-pipeline`) | Declared-parameter validation before a run; deterministic stage naming; diagnostics for broken entries |
| `@gotgenes/pi-permission-system` | 46.1.1 | Permission/policy engine: per-family rules (`path_read`, `path_write`, tool families), authorizer chain, interactive permission terminal, audit log | Primary policy layer that decides read/write/exec beyond Pi's defaults | Path policy: denies credential stores (`~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.config/gh`, `$PI_AGENT_DIR/auth.json`, `**/.env`) and confines writes to allowlisted roots; runs the `pi-auto-review` authorizer |
| `@erichll/pi-auto-review` | 0.28.4 | Fail-closed, model-backed approval broker: deterministic hard denies → bounded model review → local permission terminal → one-shot expiring grant that an OS sandbox adapter must consume before retrying | Model-backed second opinion at dangerous boundaries (paths, network, external dirs) | Authorizer inside the permission chain; **known limitation:** its trust boundary requires the package to live outside the agent-writable workspace. Installed under `$PI_AGENT_DIR/npm/`, which is agent-writable (and its non-workspace dev opt-in `PI_AUTO_REVIEW_ALLOW_UNTRUSTED_DEV=1` is not part of normal operation), so it refuses to load from there and child sessions run without it |
| `@erichll/pi-sandbox` | 0.29.5 | OS process sandbox for Bash: bubblewrap namespaces + seccomp on Linux, Seatbelt on macOS; static fail-closed filesystem policy; network deny/allow then per-connection review; one broker per Bash command or persistent subagent session; write-denies common secret files (`.env*`, `secrets/`, `*.pem`, `*.key`) | Contains shell side effects of the parent session and of process-backed subagent trees | Filesystem + network containment; private writable temp dir per command; `pip`/`git` hooks and Pi security config stay read-only |
| `pi-t3-bridge` | 0.8.3 | Pi adapter for T3 Code. `bridge.ts` connects Pi to T3 over MCP (T3 tools, cards, limits); `pstack.ts` serves pstack skills and picks subagent models via `pstack_model`, and enforces brief-declared limits on T3-delegated children; `tstack.ts` serves Theo Browne's tstack skills | This is what makes Pi a provider inside T3 Code at all | Delegated-child limits (write set, time, disk), `childSandbox: "on"` blocks a child's Bash when no sandbox can run, brief-shape validation that blocks every tool when a delegated brief is malformed |
| `pi-t3code-reload` | 0.1.0 | Adds `/t3-reload` to reload Pi from inside T3 Code without restarting the app | Extension/agent edits (including this roster) can be picked up mid-session | Operational only; no security boundary. Purpose inferred from manifest: reload Pi from T3 without restarting the app |

Installed extension count: **8**.

Skill sets served by these packages (not separate extensions): `pi-subagents` → `council-mode`, `pi-subagents`; `pi-subagents-workflows` → `pi-subagents-workflow-authoring`; `@tintinweb/pi-subagents` → `workflow-authoring`; `pi-t3-bridge` → `tstack` (babysit-pr, council, file-pr, full-send, full-stop, leaving-pr-comments, modernize, sol-loop, takeover) and `pstack` (overlay-served, cached under `$HOME/.local/state/pi-t3/pstack-overlay/<hash>/`).

---

## Guardrail posture

| guardrail | main session | child sessions | where configured |
|---|---|---|---|
| Path policy | Enforced by the permission engine: credential reads denied, writes denied under `~/*` and re-allowed only for `$HOME/.t3/**`, `$PI_AGENT_DIR/sessions/**`, `$PI_AGENT_DIR/logs/**`, `$HOME/.npm/**`, `$HOME/.cache/**`, `$HOME/.local/share/**`; `.env` files denied on read and write | Children inherit Pi's tool surface, not the full authorizer chain; effective limits are the agent's `tools` list plus its `toolBudget` | `$PI_AGENT_DIR/extensions/pi-permission-system/config.json` (main); agent frontmatter (children) |
| `toolBudget` + inherited block list | Not applicable (parent is uncapped) | Hard cap per child from frontmatter: `triage` 1, `worker-fast` 6, `worker-deep` 10, `reviewer` 15, `implementer` 6, `text-*` 2. Inherited block list comes from each agent's `tools`: drafters and reviewer get `read,grep,find`, `triage` gets `read` only, `implementer` alone gets `edit`/`write` | `$PI_AGENT_DIR/agents/*.md` frontmatter |
| Nesting guard | Parent may spawn children | `allowNestedSubagents: false` on all eight user agents → no grandchildren. Extension-level spawn cap (`maxSubagentSpawnsPerRun`, default 64) remains an upper bound | Agent frontmatter; `pi-subagents` extension defaults (no `extensions/subagent/config.json` present) |
| OS sandbox | Bash runs under bubblewrap (Linux) / Seatbelt (macOS) with static filesystem policy, strict network allowlist with no allowed domains, host IPC off | Sandbox's own subagent provider is explicitly disabled (`subagents.provider: "off"`), so children are not wrapped by `pi-sandbox`; T3-delegated children instead get the bridge's own sandbox and brief limits | `$PI_AGENT_DIR/extensions/pi-sandbox/config.json`; `pi-t3-bridge` for delegated children |
| T3 permission modes | Per-thread: **Supervised** (approval required), **Auto-accept edits**, or **Full access**; selected in T3 Code | A child's runtime mode cannot be broader than its parent's; bridge-delegated children are additionally bounded by their brief | T3 Code thread settings, enforced through the bridge |
| Auto-review gap | `pi-auto-review` sits in `authorizerChain`, so boundary decisions get model review plus a one-shot grant | Not loaded for children: the package refuses to load from an agent-writable path, so child sessions run on tool allowlists and budgets without the model-backed authorizer | `pi-permission-system` config + `pi-auto-review` trust boundary |
| Workflow write gate | n/a | `implement` stage runs only when the reviewer returned `approve` and the plan set `needsImplementation`; cap of 3 revisions before the run returns `needs_human` | `$PI_AGENT_DIR/subagent-workflows/triage-review/script.js` |

---

## Settings shape

### `$PI_AGENT_DIR/settings.json`

Redaction rule applied: any key matching `/(key|token|secret|password|auth|credential|api[_-]?key)/i` is shown as `"<REDACTED>"`. No such key exists in this file, so the structure below is complete; no values were altered.

```json
{
  "lastChangelogVersion": "1.5.2",
  "defaultProvider": "<provider-id>",
  "defaultModel": "<model-id>",
  "packages": [
    "npm:@erichll/pi-auto-review",
    "npm:@erichll/pi-sandbox",
    "npm:@gotgenes/pi-permission-system",
    "npm:@tintinweb/pi-subagents",
    "npm:pi-subagents",
    "npm:pi-t3-bridge",
    "npm:pi-t3code-reload",
    "npm:pi-subagents-workflows"
  ],
  "extensionChangelogVersions": {
    "{\"source\":\"npm:@erichll/pi-auto-review\",\"scope\":\"user\"}": "0.28.4",
    "{\"source\":\"npm:@erichll/pi-sandbox\",\"scope\":\"user\"}": "0.29.5",
    "{\"source\":\"npm:@gotgenes/pi-permission-system\",\"scope\":\"user\"}": "46.1.1",
    "{\"source\":\"npm:pi-subagents\",\"scope\":\"user\"}": "0.90.0",
    "{\"source\":\"npm:@tintinweb/pi-subagents\",\"scope\":\"user\"}": "0.26.3",
    "{\"source\":\"npm:pi-t3-bridge\",\"scope\":\"user\"}": "0.8.3"
  },
  "defaultThinkingLevel": "low",
  "subagents": {
    "agentOverrides": {
      "scout": {
        "model": "<provider>/<model>",
        "thinking": "low"
      }
    }
  }
}
```

| key | controls |
|---|---|
| `lastChangelogVersion` | Last Pi version whose changelog was acknowledged; suppresses the changelog prompt |
| `defaultProvider` / `defaultModel` | Session default model, and the model children inherit unless an agent or override pins another |
| `packages` | Installed extension packages (npm sources, user scope). This list *is* the extension inventory |
| `extensionChangelogVersions` | Per-package version that was last acknowledged (keyed by source + scope) |
| `defaultThinkingLevel` | Default reasoning level for the parent session; children without a `thinking` field inherit it |
| `subagents.agentOverrides` | Per-agent model/thinking overrides applied at launch; the `scout` entry here has no matching agent file (inert) |

Provider and model identifiers are published elsewhere and carry no authority, but they are environment-specific, so they are shown as placeholders here.

### `$PI_AGENT_DIR/extensions/subagent/config.json`

**Not present on this machine.** `pi-subagents` reads this optional file; because it is absent, all extension defaults apply. The supported shape (defaults in effect) is:

```json
{
  "toolActivation": "auto",
  "toolDescriptionMode": "compact",
  "pinToolDeclarations": true,
  "disabledFeatures": [],
  "modelResponseAliases": {}
}
```

| key | controls |
|---|---|
| `toolActivation` | Whether a fresh parent starts with the `subagents_enable` loader (`auto`) or the full `subagent` tool immediately (`eager`), or always uses the loader (`dynamic`) |
| `toolDescriptionMode` | Prompt footprint of the `subagent` tool description (`compact` / `full` / `custom`) |
| `pinToolDeclarations` | Whether resumed sessions keep their recorded tool definitions (avoids prompt-cache misses) |
| `disabledFeatures` | Feature groups removed from the model-facing tool schema (watchdog, panes, gates, `toolBudget`, …). Empty here, so `toolBudget` stays available |
| `modelResponseAliases` | Exact accepted response-model IDs for strict model verification |

Because this file is absent, delegation cost/limit knobs that would live here (spawn caps, budgets, watchdog) are all at their packaged defaults.

### Other config files read

- `$PI_AGENT_DIR/extensions/pi-permission-system/config.json` — `authorizerChain: ["pi-auto-review"]` plus `path_read` / `path_write` rule maps (see *Guardrail posture*).
- `$PI_AGENT_DIR/extensions/pi-sandbox/config.json` — `subagents.provider: "off"`, `network.strictAllowlist: true` with empty allowed/denied domain lists, `hostIPC.mode: "off"`.
- `$HOME/.config/pi-t3/config.json` (bridge settings) — **not present**; bridge defaults apply (`childSandbox: "on"`, `bashTimeoutSeconds: 300`, `steer: "on"`).

---

## Restore checklist

1. Install Pi (`npm i -g @earendil-works/pi-coding-agent`, Pi ≥ 1.4.0 for the bridge; this setup runs 1.5.2) and T3 Code, then add the T3 ↔ Pi integration.
2. Create the directory skeleton: `mkdir -p $PI_AGENT_DIR/{agents,skills,subagent-workflows,extensions}` and, for the pstack/tstack skill sets, `mkdir -p $HOME/.agents/skills`.
3. Copy the agent definitions into `$PI_AGENT_DIR/agents/` (`implementer`, `reviewer`, `triage`, `worker-fast`, `worker-deep`, `text-count`, `text-uppercase`, `text-reverse`), preserving each file's frontmatter (`tools`, `toolBudget`, `allowNestedSubagents`, `thinking`).
4. Copy the skills (`$PI_AGENT_DIR/skills/text-ops/SKILL.md`, plus any global `$HOME/.agents/skills/*`).
5. Copy the workflow registry: `$PI_AGENT_DIR/subagent-workflows/triage-review/{workflow.json,script.js}` and `.../text-pipeline/{workflow.json,script.js}` (the second script is missing in the current install — restore it from source or drop the entry).
6. Recreate settings: `$PI_AGENT_DIR/settings.json` (packages list, defaults, `defaultThinkingLevel`), `$PI_AGENT_DIR/extensions/pi-permission-system/config.json` (authorizer chain + path policy), `$PI_AGENT_DIR/extensions/pi-sandbox/config.json` (strict allowlist, host IPC off), and optionally `$PI_AGENT_DIR/extensions/subagent/config.json`.
7. Install each extension from the extensions table, in this order (the authorizer needs its host): `pi install npm:@gotgenes/pi-permission-system`, `npm:@erichll/pi-auto-review`, `npm:@erichll/pi-sandbox` (plus `bubblewrap` and unprivileged user namespaces on Linux), `npm:pi-subagents`, `npm:@tintinweb/pi-subagents`, `npm:pi-subagents-workflows`, `npm:pi-t3-bridge`, `npm:pi-t3code-reload`. Install the reviewer package outside the agent-writable workspace or accept that it will not load.
8. `/login` to re-authenticate the model provider(s), then set `defaultProvider` / `defaultModel` if the IDs moved.
9. `/reload` (or `/t3-reload` inside T3 Code) to load extensions, agents, skills, and workflows.
10. Verify: `pi_subagent_workflow({ "action": "list" })` shows `triage-review` (and `text-pipeline` only once its script exists), and `subagent({ "action": "list" })` shows the eight user agents plus the packaged built-ins. Run `subagent({ "action": "list" })` *after* delegation is authorized in the session, or activate the tool first.

---

## Not documented here

Intentionally excluded, with reasons:

- **Project content** — no workspace, worktree, source file, or diff was read. This document describes architecture only.
- **Credentials and secrets** — `auth.json`, `.env` files, tokens, cookies, OAuth material, API keys, and `Bearer` strings were never opened. Key names that appear in policy rules are references to paths, not values.
- **Sessions, transcripts, run logs, traces** — `$PI_AGENT_DIR/sessions/**`, `status.json`, `runner.stderr.log`, background runner artifacts, TUI history, and caches are out of scope.
- **`node_modules` contents** — beyond reading each installed package's `package.json` (name, version, description) and public docs shipped in the package.
- **`pi list` output** — the shell was unavailable in the generation sandbox (`bwrap: loopback: RTM_NEWADDR: Operation not permitted`), so versions come from each installed package's `package.json` and `settings.json`'s `extensionChangelogVersions` rather than from a live CLI listing. No extension was inferred; only installed ones are listed.
- **T3 Code version** — no readable version file was identified without a shell, so it is omitted rather than guessed.
- **The `text-pipeline` script body** — the file is missing in this install; only its `workflow.json` metadata is documented.
- **Extension-level nesting depth default** — the exact `pi-subagents` default depth cap is not stated here because the config file that would override it is absent; per-agent `allowNestedSubagents: false` is the enforced guardrail.
- **Local absolute paths and usernames** — replaced with `$HOME`, `$PI_AGENT_DIR`, and `<PROJECT_ROOT>`.
