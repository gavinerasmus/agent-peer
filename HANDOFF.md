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
- At `3abf317`, on a machine without `pwsh`, local `npm test` skips the
  PowerShell tests: 13 passed, 0 failed, 16 skipped. [verified 2026-12-30]
- **The sender pane check (PR #4, branch `verify-sender-pane`) is not live until
  the main checkout is updated.** Merging it does not release it. Until that
  update, running agents take the sender pane from `HERDR_PANE_ID` and
  `--verify` does not check the target. [2026-12-30]
- The home coordinator approved the merge of PR #4 on 30 Dec 2026. Going live is a
  separate approval, not yet given. [2026-12-30]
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

- Issue #2 (Codex on Windows), not started. It reports three failures: the script
  folder missing from Codex's `PATH`, Herdr refusing access from the Codex
  sandbox, and an inherited pane id that Herdr does not recognise. Fixing it may
  mean code, setup documentation or both.
- The limits of `--verify` are in the README. Open agent-peer follow-ups are kept in
  the private incident register, `~/.agents/security/incident-register.md`.

## Issue #2: draft reply (DRAFT, not posted; for Gavin to post)

Hi Tom, thanks for the clear report, and sorry for the slow reply. I read it as
three separate problems: the script folder is missing from Codex's PATH, Herdr
refuses the connection from inside the Codex sandbox, and Herdr does not list the
pane id that Codex inherits. We have not reproduced any of them yet. It would help
to know two things: 1. Does `herdr agent list` run in that Codex pane show the
pane at all? 2. Was the Herdr server started from an administrator terminal?

## Issue #2: fix plan

Confirmed from the code only: agent-peer exits 3 when `herdr agent list` fails or
does not include `HERDR_PANE_ID`, and it relies on `PATH` to be found. Everything
below about Codex and Windows is the reporter's observation and needs reproducing.

1. **PATH.** Reproduce: compare the user `PATH` with the one inside Codex, after
   restarting Codex and Herdr. Likely fix: setup documentation (processes started
   before the `PATH` change keep the old one; Codex may also filter it).
2. **Sandbox access to an elevated Herdr server.** The reported error text asks
   for the server to be restarted with `--allow-unelevated-clients`. Reproduce
   with an elevated and an ordinary server, inside and outside the sandbox.
   Likely fix: document a supported setup (ordinary server, or approved execution
   outside the sandbox). No agent-peer code change expected.
3. **Pane not in the detected agent list.** Reproduce: record `herdr agent list`
   and the inherited `HERDR_PANE_ID` in a Codex pane. Find out whether Herdr
   fails to detect Codex there or the id is stale. The fix depends on which.

The sender check does not fix any of these: a pane Herdr does not list still fails
as before. Once 3 is fixed, check whether Codex sends on Windows come out verified
or `sender:unverified`: that depends on how Herdr reports the shell there and on
whether Codex's commands descend from it.

# PEOPLE

- Gavin: owner. Decides scope and releases.
- Home coordinator: Gavin's coordinating agent; approves changes to messaging
  behaviour. Reached with `agent-peer`.
- Tom (GitHub `Tom271`): external contributor. Wrote the Windows port (PR #1) and
  opened issue #2, which has no reply yet. Reach on GitHub. [verified 2026-12-30]

# NEXT STEPS

1. Sender check (PR #4): get approval to go live through the home coordinator;
   only after that, update the main checkout.
2. Issue #2: reproduce on Windows with Codex. Not started. A fix changes
   messaging behaviour, so it goes in a held PR for review and approval.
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
To undo the sender check after it is released, revert its PR and update the main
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
