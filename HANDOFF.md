# WHAT THIS IS

agent-peer sends messages between Claude, Codex and pi sessions running in Herdr
panes, for anyone who runs several agents side by side. Done means the bash and
PowerShell versions route and tag messages the same way, and a recipient can
check a message against the local send log. See [README.md](README.md).

# CURRENT STATE

- Message ids, the send log and `--verify` are on `main` as `3abf317`, committed
  8 Dec 2026 11:36 SAST. [verified 2026-12-30] This supersedes the earlier note
  that the work was uncommitted and that publishing was not authorised.
- CI run 48031230626 on `3abf317` was green and ran the PowerShell tests on both
  runners: Ubuntu 26 passed, 0 failed, 3 skipped (Windows-only tests); Windows
  29 passed, 0 failed, 0 skipped. [verified 2026-12-30]
- On a machine without `pwsh`, local `npm test` skips the PowerShell tests:
  13 passed, 0 failed, 16 skipped. [verified 2026-12-30]
- Broken: [issue #2](https://github.com/gavinerasmus/agent-peer/issues/2) reports
  that Codex on Windows cannot use agent-peer. Open since 22 Oct 2026 20:50 SAST,
  not started, cause not confirmed. [verified 2026-12-30]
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
- [2026-12-30] CI keeps both operating systems on PRs and `main`, with no reduced
  PR lane: the PowerShell version needs Windows and the suite takes about a
  minute.

# ASSUMPTIONS

- [Gavin] All agent seats share one OS user. The log is provenance evidence only
  while it is untampered; it is not an isolation boundary. This would hurt most
  if wrong, because receivers act on `--verify`.

# OPEN QUESTIONS & DILEMMAS

- Issue #2 (Codex on Windows), not started. It reports three failures: the script
  folder missing from Codex's `PATH`, Herdr refusing access from the Codex
  sandbox, and an inherited pane id that Herdr does not recognise. Fixing it may
  mean code, setup documentation or both.
- The sender's pane comes from `HERDR_PANE_ID`, which the caller can set, so
  `--verify` shows that a send was logged, not who made it. Deriving the pane
  from the process would close this; it is not built. [verified 2026-12-30]
- Did anyone from another model provider review the send-log change? No evidence
  was found in the commit message, pull requests or commit comments (`3abf317`
  went to `main` without a PR). [verified 2026-12-30]

# PEOPLE

- Gavin: owner. Decides scope and releases.
- Home coordinator: Gavin's coordinating agent; approves changes to messaging
  behaviour. Reached with `agent-peer`.
- External GitHub contributors: one wrote the Windows port (PR #1) and one opened
  issue #2, which has no reply yet. Reach them on GitHub. [verified 2026-12-30]

# NEXT STEPS

1. Issue #2: reproduce on Windows with Codex. Not started. A fix changes
   messaging behaviour, so it goes in a held PR for review and approval.
2. Decide whether the send-log change still needs an independent review.
3. Decide whether to build sender-pane checking (held PR, as above).

Closed: PowerShell coverage (run 48031230626, above). Receiver rule: the global
`~/.agents/AGENTS.md` now tells recipients to run `agent-peer --verify`.
[verified 2026-12-30]

# HOW TO UNWIND

Remove the `agent-peer` symlink or `PATH` entry and the peer lines in each agent's
global instructions. To undo only the send log, revert `3abf317` through a held
PR. Existing log rows hold fingerprints and metadata; keep or delete them.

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
