---
name: agent-session
description: Start a coding-agent session (claude, claude-harvard or codex) in its own tmux window inside one of the user's projects, or clean up tmux windows whose agent has exited (e.g. after the remote session was archived or deleted). Use when the user says "create/open/spawn a new session in <project>", "start a claude/codex/harvard agent in <project>", "new codex session in <project>", "list my agent windows", "clean up stale sessions/windows", "kill dead agent windows", or invokes /agent-session.
---

# agent-session

Wraps `agent-session` (`~/dotfiles/bin/agent-session`, linked into
`~/.local/bin/` by `bootstrap.sh`). Two inputs for a new session: the **agent**
and the **project**.

| Agent            | Command typed into the window                              | Window name        |
|------------------|------------------------------------------------------------|--------------------|
| `claude`         | `claude --rc` (shell alias adds `--dangerously-skip-permissions`) | `<project>`        |
| `claude-harvard` | `claude-harvard --rc`                                      | `h-<project>`      |
| `codex`          | `codex --remote unix:// -C <root>/<project>`               | `codex-<project>`  |

A repeated name gets `-2`, `-3`, … Projects live in
`/lus/eagle/projects/HetRxnEnergy/demiranda/projects/` (override with
`AGENT_PROJECTS_ROOT`).

**Hosts.** Defaults are per site, picked from the hostname.

| Site    | `claude` / `claude-harvard`                 | `codex`               | Projects root |
|---------|---------------------------------------------|-----------------------|---------------|
| Polaris | the current node, current tmux session      | **polaris-login-04**  | `/lus/eagle/projects/HetRxnEnergy/demiranda/projects` |
| Aurora  | **balanced** over `aurora-uan-0009..0012`, tmux session `agents` | **aurora-uan-0012** | `/lus/flare/projects/HetRxnEnergy/demiranda/projects` |

**Aurora soft balancing (2026-12-11).** Aurora login nodes have **no per-user
cgroup caps** (no cpu/memory limit; only the `pids` controller is delegated, so
`systemd-run --user -p MemoryMax=…` is silently NOT enforced). The risk is
crowding a shared 104-core / 1 TB node with ~40 other users, so `new claude|
claude-harvard` probes the public pool (the 4 nodes `aurora.alcf.anl.gov`
round-robins to) and picks: healthy nodes first (load/core ≤ `AGENT_MAX_LOAD`
0.9 and MemAvailable ≥ `AGENT_MIN_MEM_GB` 128), then **fewest of your running
agents** (`claude`/`claude-harvard`/`codex` processes, tagged or not), then
lowest load. It prints a `balance:` line naming the node and why. If every node
is overloaded the least-bad one is still used. `agent-session hosts` shows the
ranking without starting anything.

- Override: `--host <node>` for one call; `AGENT_CLAUDE_HOST=<node>` pins all;
  `AGENT_CLAUDE_POOL="…"` changes the pool.
- uan-0007/0008/0013/0014 accept ssh but sit outside the public rotation with
  no users — kept out of the pool until ALCF confirms they may be used.
- Codex stays pinned to one node (see below); it is not balanced.
- The tmux window tags are the registry: `list`/`cleanup` sweep every pool node,
  so you never need to remember where an agent landed. To attach by hand:
  `ssh <node> -t tmux attach -t agents`.
- Agents themselves are light (~0.2–0.5 GB). Heavy tool work (builds, big
  Python, tests) should go to compute nodes via HyperQueue, not the login node.

Remote nodes are driven over ssh, in a tmux session named `agents`. Every
command takes `--host <node>` (`login-04` and `uan-0012` are accepted). On
Aurora `claude-harvard` is the shell alias from `claude-profile-init harvard`;
on Polaris it is `bin/claude-harvard`. To drive Aurora from Polaris:
`ssh aurora agent-session new claude <project>` (set up 2026-11-16).

**Other clusters (`--host fasrc`, set up 2026-12-11).** From Aurora,
`agent-session new claude-harvard <project> --host fasrc` starts the agent on
FASRC, in the tmux session `agents` inside the **kozinsky_agents** job that also
hosts the HQ server (8 cores / 24 GB, 60-day, self-chaining; see
`scripts/hq/slurm/server.sbatch.tmpl`). The agent inherits that job's Slurm
memory/CPU cap. Path: the shared ssh link to the login node (`cluster-link fasrc
up` on the Aurora node you run from; needs the user's password + OpenAuth code),
then ssh to the compute node named in FASRC's `~/.hq/server-node`. Projects root
there: `/n/netscratch/kozinsky_lab/Lab/demiranda/projects`. `list`/`cleanup`
include FASRC whenever the link is up. Codex is not set up on FASRC.

- Link down → the script says `run: cluster-link fasrc up`; ask the user to run
  it in a tmux window (it prompts for password + code). Do not try to answer it.
- No server node recorded → the job is not running (e.g. during maintenance);
  `ssh fasrc hq-server-up` resubmits it.
- Drive the window by hand (trust prompt etc.):
  `ssh fasrc 'ssh $(cat ~/.hq/server-node) tmux capture-pane -p -t agents:<name>'`.

## Codex: opening message

A Codex session has no thread until its first message, and the Codex app only
lists threads, so a freshly started session is **invisible in the app**
(verified 2026-11-15). `agent-session new codex …` therefore types a short
opening message ("Session for the <project> project … reply ready") once the
session is ready, and reports `opening message: answered` when Codex replies.
Codex can swallow the first Enter after fast typed input, so the script
re-presses Enter until the input box is empty — do the same when sending text
to a Codex window by hand (`tmux send-keys -l "<text>"`, pause, `Enter`, check).
The opening message is skipped while a trust prompt is pending; after the user
approves trust, send a first message manually so the session appears in the app.

## Codex: one node only

Codex sessions talk to a background daemon (`codex app-server`) through
`~/.codex/app-server-control/app-server-control.sock`, a symlink in the
**shared home** pointing at a node-local socket in `/tmp/codex-daemon-<uid>/`.
A daemon on a second node fights over that path, and when either daemon stops
it deletes the link, orphaning the other one. Symptom: new sessions fail with
`Error: the requested app-server socket is not available`. The script refuses
to start codex anywhere but the codex node.

Repair (verified 2026-11-15), on the codex node:

```bash
pgrep -u $USER -fa 'codex app-server'            # daemon still running?
codex app-server daemon version                  # fails if the link is gone
# relink to the daemon's control socket; the daemon log names it
# ("control socket is already in use at /tmp/codex-daemon-<uid>/<hash>"):
ln -s /tmp/codex-daemon-$(id -u)/<hash> ~/.codex/app-server-control/app-server-control.sock
codex app-server daemon version                  # -> "status":"running"
```

If no daemon is running there, `codex app-server daemon start` instead.
`daemon restart` does NOT fix an orphaned daemon (it cannot reach it to stop it).

## Usage

```bash
agent-session new <claude|claude-harvard|codex> <project>
agent-session hosts                # Aurora: pool ranking used for placement
agent-session list                 # managed windows + state (alive / exited / dead)
agent-session cleanup              # dry run: which windows would be killed
agent-session cleanup --yes        # kill them
agent-session adopt <window> <agent> <project>   # tag a hand-started window
```

## Creating a session

1. If the agent is not stated, default to `claude`. If the project is
   ambiguous, run `agent-session new` anyway — on a bad name it prints the
   available projects; pick only on an exact or obvious match, otherwise ask.
2. Run `agent-session new <agent> <project>`. It picks the node (Aurora:
   balanced, see above), waits up to 20 s and prints the host, the window, the command, a `status:` line and (for Claude) the remote URL.
3. Report: host node, window name and number, the remote URL, and the status.
4. **`status: WAITING ON TRUST PROMPT`** — the agent asks whether to trust the
   folder, and the answer is saved. Do not answer it yourself: ask the user, and
   on a yes, **capture the pane first and check where the `❯` cursor is**: older
   Claude builds put "Trust and continue" first, but newer ones (seen
   2026-12-11, claude-harvard) list `❯ No, exit` first, so a bare Enter EXITS.
   Move to the yes option (`tmux send-keys -t <window_id> Down`, re-capture)
   before `Enter`, then capture again to confirm it is ready. For a remote
   node, wrap these in `ssh <node> tmux …` with target `agents:<window name>`.
5. Refer to windows by **name**, not number: tmux here has `base-index 1` and
   `renumber-windows on`, so indices shift when windows close.

## Cleanup

`cleanup` considers **only windows tagged by this tool** (`@agent_kind` window
option), so ordinary shells and hand-started agents are never touched — use
`adopt` to bring a hand-started one under management. A window is stale when
its agent process (`claude` / `claude-harvard` / `codex`) is no longer running
under the pane (`exited`: back at the shell prompt) or the pane is `dead`.
Running agents are always kept, even when idle.

Run the dry run first, show the user the list, then `--yes`. The list is
already restricted to agent-less windows, so no per-window confirmation is
needed when the user asked for a cleanup.

**Archived sessions do not exit (verified 2026-11-15).** When a Claude session
is archived or ended from the web/app, the local CLI keeps running and only
prints `Remote Control disconnected — this session was ended or archived from
another device or app (code 4090)`. The script reads the pane history and marks
the window `archived` (stale) when the last remote-control line is that
disconnect. **Codex (verified 2026-11-15):** an archived Codex thread
also leaves its TUI running, with nothing on screen. The only trace is that the
thread's rollout file moves from `~/.codex/sessions/` to
`~/.codex/archived_sessions/`. `new codex` records the thread id on the window
(`@agent_thread`, found via a `ref` nonce in the opening message), and the
window is marked `archived` once a rollout with that id sits in
`archived_sessions/`. A Codex window without `@agent_thread` (trust prompt
pending at launch, or adopted by hand) is only caught if its CLI exits; set the
option by hand (`tmux set-option -w -t <win> @agent_thread <id>`) to cover it.
