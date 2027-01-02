# WHAT THIS IS

agent-peer sends messages between Claude, Codex and pi sessions running in Herdr
panes, for anyone who runs several agents side by side. Done means the bash and
PowerShell versions route and tag messages the same way, and a recipient can
check a message against the local send log. See [README.md](README.md).

# CURRENT STATE

- `--to grok` is built in a held PR (branch `grok-kind`); until it is live, use
  `--to <repo>:grok` or a pane id, which already work. A real send to a Grok pane
  was delivered and passed `--verify`. [verified 2027-01-02]
- Message ids, the send log and `--verify` are on `main` as `3abf317`, committed
  8 Dec 2026 11:36 SAST. [verified 2026-12-30] This supersedes the earlier note
  that the work was uncommitted and that publishing was not authorised.
- CI run 48031230626 on `3abf317` was green and ran the PowerShell tests on both
  runners: Ubuntu 26 passed, 0 failed, 3 skipped (Windows-only tests); Windows
  29 passed, 0 failed, 0 skipped. [verified 2026-12-30]
- At `3abf317`, on a machine without `pwsh`, local `npm test` skips the
  PowerShell tests: 13 passed, 0 failed, 16 skipped. [verified 2026-12-30]
- **The sender pane check (PR #4) is live on Gavin's machine.** Merged as `abe2ecc`
  on 31 Dec 2026 13:56 SAST; Gavin approved go-live and the main checkout was
  updated on 2 Jan 2027, about 05:33 SAST. On the live copy a forged sender was
  refused with exit 8, and a real send was logged `verified` and passed
  `--verify`. [verified 2027-01-02]
- No Codex pane on Gavin's machine was using Codex's shared background server on
  2 Jan 2027 (see issue #2, failure 3). If one does, its sends may carry another
  pane's id or come out unverified. [verified 2027-01-02]
- Caller audit, 30 Dec 2026: no legitimate caller found that the sender check would
  refuse. Agents in their own panes verify; processes detached from their pane are
  delivered `sender:unverified`. Scripts that call `herdr agent prompt` directly
  bypass agent-peer and its checks. [2026-12-30]
- With the sender check, sends run from a Git Bash shell on Windows (Claude Code)
  come out `sender:unverified`, so `--verify` fails them and a wrong pane id is
  not refused. Seen in CI run 52811282207; tests pin it. Not checked against a
  real Herdr on Windows. The home coordinator accepted this as a known limit on
  30 Dec 2026. [2026-12-30]
- pi independently reviewed `3abf317` and PR #4 on 30 Dec 2026, then re-checked
  the fixes: no blocking findings, all three findings closed. [2026-12-30]
- Broken: [issue #2](https://github.com/gavinerasmus/agent-peer/issues/2) reports
  that Codex on Windows cannot use agent-peer. Gavin approved the reply, posted
  2 Jan 2027; waiting for Tom's answers. Not reproduced: there is no Windows
  machine with Herdr and Codex here. [verified 2027-01-02]
- For CI on `main`, run `gh run list --branch main`.

# WHERE THINGS LIVE

- Repository: public, `github.com/gavinerasmus/agent-peer`, default branch `main`.
- `bin/agent-peer`: bash 3.2-compatible routing, logging and verification.
- `bin/agent-peer.ps1`: Windows implementation; Git Bash hands off to it.
- `test/agent-peer.test.ts`: stub-Herdr tests; `npm test` on Node 24+.
- `.github/workflows/test.yml`: CI. A `changes` job skips the tests when only
  Markdown or `LICENSE` changed; otherwise they run on Ubuntu and Windows.
- `.claude/settings.json`: Claude Code plugin map.
- `README.md`: installation, behaviour, log schema and security limits.
- Send log: `~/.agents/logs/peer-sends.log`, or `AGENT_PEER_LOG`.
- Threat model: `~/.agents/docs/fleet-threat-model.md` (F-A8 and R2), outside
  this repo.
- There is no `deploy.yml`, `CLAUDE.md` or `REVIEW.md`.

**The installed command is live from the main checkout.** On Gavin's machine
`~/.local/bin/agent-peer` is a symlink into its `bin/`, so whatever is checked
out there runs for every agent. [verified 2026-12-30] Work in a `git worktree`,
never switch branches in that checkout, and treat a pull there as a release.

# DECISIONS

- [Gavin, 2026-12-08] Logging is best-effort and happens after the prompt is
  accepted, so an unavailable log cannot block delivery. (Frozen work order for
  the send log.)
- [Gavin, 2026-12-08] Verification runs before the Herdr checks, so it works
  outside a pane.
- [Gavin, 2026-12-08] Unknown metadata for an explicit target is logged as null.
- [Gavin, 2026-12-08] The Windows version keeps its structure and uses .NET
  hashing and randomness instead of adding shell dependencies.
- [home coordinator, 2026-12-30] Any change to how agents message needs a held,
  reviewed PR that the coordinator approves, because a merge and pull reaches
  every running agent.
- [2026-12-30, PR #4] A send checks `HERDR_PANE_ID` against the
  caller's parent processes: another pane's shell means exit 8; no answer means
  deliver, marked `sender:unverified`, and `--verify` fails it. Rejected: always
  refusing when unknown (sandboxed and daemon-run tools, and some Windows setups,
  may land there and would be cut off); trusting `herdr pane current` (it repeats
  `HERDR_PANE_ID` back).
- [home coordinator, 2026-12-30] Windows Git Bash sending unverified is an
  accepted known limit.
- [2026-12-30, PR #4] When two panes report the nearest shell PID, the send is
  unverified: the claim of either cannot be proved. Rejected: letting the claimed
  pane win.
- [2026-12-30, PR #4] `--verify` exits 1 when the row's target is not the
  caller's pane (or the `--for` pane). Exit 1 was chosen over a warning because
  an agent can miss a warning.
- [2026-12-30, PR #4] Control characters are stripped from repo names in the
  envelope and log, and from every log field `--verify` prints, so a folder name
  or crafted row cannot add lines or escape sequences.
- [2026-12-30] CI keeps both operating systems on PRs and `main`, with no reduced
  PR lane: the PowerShell version needs Windows and the suite takes about a
  minute.

# ASSUMPTIONS

- [Gavin] All agent seats share one OS user. The log is provenance evidence only
  while it is untampered; it is not an isolation boundary. This would hurt most
  if wrong, because receivers act on `--verify`.

# OPEN QUESTIONS & DILEMMAS

- Issue #2 (Codex on Windows): is failure 3 caused by Codex's shared background
  server? Likely, not confirmed. Tom's answers or a Windows test would settle it.
- The limits of `--verify` are in the README. Open agent-peer follow-ups are kept in
  the private incident register, `~/.agents/security/incident-register.md`.

## Issue #2: findings and plan

From the Herdr 0.9.5 documentation and public issues, not from a Windows test:

1. **PATH.** Setup. Programs started before the `PATH` change keep the old one.
   Not confirmed as Tom's cause.
2. **Access denied from the sandbox.** Herdr's documented behaviour: a server
   started as administrator refuses ordinary clients. Fix: start Herdr from an
   ordinary terminal. Sharing an administrator server is possible but lets any
   ordinary process of that account control administrator panes.
3. **Pane not in the agent list.** Likely cause: since Codex 0.157, Codex windows
   can share one background server that keeps the `HERDR_*` values of the terminal
   that started it (herdrdev/herdr#4649, openai/codex#48500, both open). Workaround
   given there: `codex --no-daemon`. Reported on Linux and macOS; not confirmed on
   Windows.

No agent-peer code change is planned. Once failure 3 is settled, check whether
Codex sends on Windows come out verified.

# PEOPLE

- Gavin: owner. Decides scope and releases.
- Home coordinator: Gavin's coordinating agent; approves changes to messaging
  behaviour. Reached with `agent-peer`.
- Tom (GitHub `Tom271`): external contributor. Wrote the Windows port (PR #1) and
  opened issue #2; replied to on 2 Jan 2027. Reach on GitHub. [verified 2027-01-02]

# NEXT STEPS

1. Issue #2: a held PR adds a Codex on Windows setup section to the README. Merge it
   once Tom or a Windows test confirms the steps.
2. Issue #2: if the steps do not work for Tom, reproduce on Windows with Codex. Any
   code fix goes in a held PR.
3. Work through the open agent-peer follow-ups in the private incident register
   (held PR, as above).
4. Non-blocking review follow-ups (held PR, as above): `--verify` reads only the
   first row with an id, so report duplicates; PowerShell `--verify` prints a blank
   where bash prints `unknown` for a null target kind or repo; `--list` and the
   unknown-repo error print folder names without stripping control characters.

Closed: PowerShell coverage (run 48031230626, above). Receiver rule: the global
`~/.agents/AGENTS.md` now tells recipients to run `agent-peer --verify`.
[verified 2026-12-30]

# HOW TO UNWIND

Remove the `agent-peer` symlink or `PATH` entry and the peer lines in each agent's
global instructions. To undo only the send log, revert `3abf317` through a held
PR. Existing log rows hold fingerprints and metadata; keep or delete them.
To undo the sender check, revert its PR and update the main
checkout. Rows with `sender_check` stay readable by the older `--verify`.

## global-standards-v1 (30 Dec 2026)

- Step 1, handoff: done. Rewritten to the standard format.
- Step 2, plugin map: done. Client connector deny block n-a: no client data.
- Step 3, other directives: n-a. No other directive has a row for this repo.
- Step 4, threat model, data register, access log, incident log: n-a. No client
  or personal data; the fleet threat model covers agent-peer.
- Step 5, Dependabot: done. Alerts, security updates and dependency graph are on,
  with 0 open alerts on 30 Dec 2026.
- Step 6, CI: done. Times below.
- Step 7, `deploy.yml` and deploy log: n-a. The repo deploys nothing.
- Step 8, Google Workspace REST calls: n-a. There are none.
- Step 9, `REVIEW.md`: n-a. No qualifying incident.

CI before: the two test jobs took 25 to 83 s each on the last five runs, on
every push, with no timeouts; run 48031230626 took 77 s from creation to the
last job. After: PR run 52805789407 took 87 s (`changes` 4 s, Ubuntu 39 s,
Windows 72 s), with 5-minute timeouts. A docs-only run should be the `changes`
job alone, about 4 s of job time [inferred]; none has run on GitHub yet. That
lane has no linter because the repo has none.

Public-repo privacy search, 30 Dec 2026, over file and commit-message history:
0 private repository or organisation names, 0 personal email addresses, 0 home
paths with a username.
