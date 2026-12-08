# agent-peer

Let Claude Code, Codex and [pi](https://github.com/earendil-works/pi) sessions message each other
when they run in [Herdr](https://herdr.dev) panes, whether on the same repo,
in the same Herdr workspace, or in another repo altogether.

```sh
agent-peer "Can you review the diff on this branch?"   # Claude <-> Codex
agent-peer --to pi "Summarise the open questions"      # a peer by agent kind
agent-peer --to billing "What does /invoices return?"  # another repo's Claude
agent-peer --to billing:codex "Review this contract"   # another repo's Codex
agent-peer --to w8:p1 "Done, over to you"              # a specific pane
agent-peer --list                                      # your peers
agent-peer --list --all                                # every agent pane, with its repo
```

The message arrives as the other agent's next prompt, queued if it is mid-turn.
It is tagged with the sender's pane, and tells the recipient how to answer:

```text
[agent-peer from:claude pane:w8:p2 repo:my-app id:ap-012345abcdef] Can you review the diff on this branch?
(Reply only if a reply is needed: agent-peer --to w8:p2 "<reply>")
```

It works in either direction. Nothing else to run: no daemon, inbox or tmux.

## How it picks the peer

Herdr already knows each pane's agent kind, workspace and working directory
(`herdr agent list`), and can submit a prompt into either agent (`herdr agent
prompt`). `agent-peer` adds only the choice of recipient:

1. Peers are agents in your Herdr workspace, plus agents whose git repo
   matches yours (outside git, the same directory).
2. `--to <kind>` (`claude`, `codex`, `pi`) narrows to peers of that kind.
   Without `--to`, Claude sends to Codex and Codex to Claude; any other agent
   sends to a peer of a different kind.
3. If there are still several, the ones in your current Herdr workspace.
4. If it is still ambiguous, it lists them and asks for `--to <pane>`.

`--to <repo>` looks beyond your peers, at every agent pane whose git repo folder
is named `<repo>`. It goes to that repo's Claude pane, or to its only agent if
there is no Claude. `--to <repo>:<kind>` picks the kind instead. An unknown repo
name lists the repos that have agents open. `--to <pane>` (a Herdr pane id such
as `w8:p1`) is used as given, in any workspace.

A pi pane in a Claude/Codex workspace therefore never intercepts their default
sends. Reach it with `--to pi`, and pi picks its recipient with `--to claude`
or `--to codex`.

A pane waiting on a permission prompt refuses the message, and `agent-peer`
says so rather than reporting success.

## Install

On macOS and Linux, it requires Herdr, `jq`, `git`, bash and `shasum`.
Message ids use OpenSSL when available, otherwise `/dev/urandom` with `od`.
Put the script anywhere
on your `PATH`:

```sh
curl -fsSL https://raw.githubusercontent.com/gavinerasmus/agent-peer/main/bin/agent-peer \
  -o ~/.local/bin/agent-peer && chmod +x ~/.local/bin/agent-peer
```

Or clone the repo and link `bin/agent-peer`, so `git pull` updates it.

### Windows

Requires [Herdr for Windows](https://herdr.dev), Git for Windows (which provides
Git Bash) and PowerShell 7.3+ (`winget install Microsoft.PowerShell`). No `jq`.
Clone the repo and add its `bin` folder to your user `PATH`:

```powershell
git clone https://github.com/gavinerasmus/agent-peer $HOME\src\agent-peer
[Environment]::SetEnvironmentVariable('Path', "$HOME\src\agent-peer\bin;" + [Environment]::GetEnvironmentVariable('Path', 'User'), 'User')
```

If you download `agent-peer.ps1` on its own instead, run `Unblock-File` on it:
Windows blocks unsigned scripts downloaded from the internet.

The command is `agent-peer` in every agent. Claude Code runs shell commands in
Git Bash, which runs `bin/agent-peer`, and that hands off to `agent-peer.ps1`.
PowerShell (Codex, pi) runs `agent-peer.ps1` directly. Windows PowerShell 5.1
relaunches it under `pwsh`. `cmd.exe` is deliberately not supported: it
re-parses arguments, which corrupts messages and opens them to injection.

If an agent's shell is Windows PowerShell 5.1 with scripts disabled, it cannot
run `agent-peer.ps1` until you allow local scripts, for example with
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. That is your call to make
for your machine.

## Tell your agents about it

Every message carries its own reply instruction. Recipients should verify its
id and text as described under send logging and verification below. The sender
has to know the command exists. Add this to your global
instructions, `~/.claude/CLAUDE.md` for Claude Code and `~/.codex/AGENTS.md` for
Codex, and `~/.pi/agent/AGENTS.md` for pi:

```markdown
- **Peers in Herdr:** when Claude, Codex or pi panes share a repo or a Herdr
  workspace, message another with `agent-peer "<message>"` (Claude <-> Codex) or
  `agent-peer --to <claude|codex|pi> "<message>"` (`agent-peer --list` shows peers;
  reply to a received `[agent-peer from:… pane:<id>]` message with
  `agent-peer --to <id> "<reply>"`, and only if a reply is needed). Use it for
  handoffs, second opinions and review requests instead of asking me to relay.
- **Other repos:** to reach the agent already open on another repo, use
  `agent-peer --to <repo> "<message>"` (its Claude) or `--to <repo>:codex`;
  `agent-peer --list --all` shows every agent pane and its repo.
```

A handoff that starts parallel work should name the frozen day-0 contract (schema, migration
numbers, protocol, golden tests), the files the receiving track owns, its merge-train slot, and
that open questions are batched to the decision-maker once a day. Which provider builds is a
per-project choice recorded in the repo's `HANDOFF.md` (default Codex builds, Claude coordinates).
See `~/.agents/docs/estimation-and-start-of-work.md`.

On Windows, add one more line for agents whose shell is PowerShell (Codex, pi):

```markdown
- In PowerShell, wrap the message in single quotes
  (`agent-peer --to w1:p2 'cost is $5'`): double quotes expand `$variables`
  before `agent-peer` sees them.
```

Sessions read these files at startup, so restart any that are already open.

pi reads `~/.pi/agent/AGENTS.md` and also every `AGENTS.md` from its working
folder up to the filesystem root. If you keep a shared `~/AGENTS.md` for Codex,
pi already loads it for any folder under your home directory. Put the line there
once and keep `~/.pi/agent/AGENTS.md` for pi-only notes, or pi reads it twice.

### Optional: give each agent a role

A peer is easier to use when every agent knows who does what. This setup makes
pi the security reviewer. Add the routing rule to the Claude and Codex
instructions, under the peer line:

```markdown
- **pi is the security reviewer:** route cyber-security and adversarial security
  review (threat models, auth, secrets, injection, attack paths through a diff or
  design) to pi with `agent-peer --to pi "<request>"`, naming the scope. Claude and
  Codex keep correctness and design review. pi reviews code, configs and local or
  test instances only, never live systems without my explicit go-ahead, and the
  requester verifies its findings before acting.
```

And give pi its side of the role in `~/.pi/agent/AGENTS.md`:

```markdown
## Your role: security reviewer

You are the cyber-security and adversarial security review agent for Claude and
Codex. When a request arrives, attack the named scope as an adversary would:
threat model, authentication and authorisation, secrets handling, injection,
unsafe defaults, dependency and supply-chain risk, and concrete attack paths.
Report findings ranked by severity, each with the file and line, the exploit path
or failure scenario, and a fix. Review and report; do not change code unless
asked. Work on code, configs and local or test instances only, never live
systems without my explicit go-ahead. Reply to the requester with
`agent-peer --to <pane> "<findings>"`.
```

To check that a model has picked it up, ask a fresh session from its
instructions alone, for example `pi -p "What is your role?"` or
`codex exec "Who does security review, and how do I ask them?"`.

## Limits

- Delivery is Herdr's: a message sent mid-turn waits for that turn to end.
- A send confirms delivery, not that the peer acted on it. Ask for a reply
  when you need one.
- A message is a prompt. It carries no extra authority, so the recipient's
  own permission settings still apply.
- On Windows, a bare `--` typed in PowerShell is caught only as the first
  argument (`agent-peer -- x`). PowerShell removes it before the script runs,
  so `agent-peer --to w1:p2 -- x` sends `x`.

## Tests

```sh
node --test test/*.test.ts   # Node 24+; uses a fake herdr, no live panes needed
```

Every test runs against both `bin/agent-peer` (bash) and `bin/agent-peer.ps1`
(pwsh). The pwsh runs are skipped where `pwsh` is not installed. On Windows the
bash runs go through Git Bash and its hand-off to PowerShell, and the
Windows-only tests (batch-file refusal, the 5.1 relaunch, path matching) run too.

## Licence

MIT

## Send logging and verification

Every send carries a random message id, for example
`[agent-peer from:claude pane:w8:p2 repo:my-app id:ap-012345abcdef]`.
After Herdr accepts the prompt, agent-peer appends one JSON line to
`~/.agents/logs/peer-sends.log`. Set `AGENT_PEER_LOG` to override the path.
Missing directories are created. Refused sends are not logged; a logging
failure warns once on stderr and leaves the accepted send successful.

Each row contains `id`, `at` (ISO 8601 with the SAST `+02:00` offset),
`from_kind`, `from_pane`, `from_repo`, `target_pane`, `target_kind`,
`target_repo` and `sha256`. Repo fields are folder names, as in the envelope;
unknown target kind/repo fields are null. The SHA-256 covers the exact UTF-8
message text, including newlines, without the envelope or reply instruction.
The message body is never stored. On macOS/Linux hashing uses `shasum -a 256`;
ids use OpenSSL or `/dev/urandom`. Windows uses the built-in .NET equivalents.

```sh
agent-peer --verify ap-012345abcdef
agent-peer --verify ap-012345abcdef 'exact original message text'
```

Verification works without Herdr or a pane. It prints sender, target and send
time. Exit 0 means the id was found and, if text was supplied, its hash matched.
Exit 1 means no entry was found or the hash mismatched; treat that message as
unauthenticated. Receivers must make verification a behaviour rule: an envelope
with no id or no matching log entry is unauthenticated. Supplying the exact text
also detects a copied id attached to altered text.

The security floor is one OS user: every seat can write this log. Against an
untampered log, provenance distinguishes a real send from a pasted envelope
forgery and records who sent the message fingerprint, to whom and when. It does
not stop an injected seat sending, prevent log tampering by a seat, or give a
message extra authority. Verification is a receiver behaviour rule, not an OS
identity boundary. A send whose logging failed cannot subsequently be verified.
