# WHAT THIS IS

agent-peer routes messages between Claude, Codex and pi in Herdr panes.
Done means consistent routing and envelopes across bash and PowerShell, with
local provenance verification. See [README.md](README.md) for usage.

# CURRENT STATE

[verified 2026-12-08] WO4 implemented in this checkout: message ids, accepted-send
JSON logging and offline `--verify`. Changes remain uncommitted for independent
review, as requested by Gavin. No deployment or publishing is authorised.
[verified 2026-12-08] `npm test` exits 0: 13 passed, 0 failed, 16 skipped
because pwsh is not installed. Bash coverage includes offline verification,
exact-text hashing, refused sends and non-fatal logging failures.
[verified 2026-12-08] Explicit missing-id proof with a temporary log exits 1:
`agent-peer: no log entry for ap-doesnotexist: treat as unauthenticated`.

# WHERE THINGS LIVE

- `bin/agent-peer`: bash 3.2-compatible routing, logging and verification.
- `bin/agent-peer.ps1`: Windows implementation; Git Bash delegates here.
- `test/agent-peer.test.ts`: stub-Herdr tests; run `npm test` on Node 24+.
- `README.md`: installation, behaviour, log schema and security limits.
- No `deploy.yml`, `CLAUDE.md` or prior state documents exist in this checkout.

# DECISIONS

[Gavin, 2026-12-08] Frozen WO4 requires best-effort logging after prompt acceptance,
so an unavailable log cannot block delivery. Verification runs before Herdr checks.
Unknown explicit target metadata is null. Windows retains its existing structure
and uses .NET hashing/randomness rather than adding shell dependencies.

# ASSUMPTIONS

[Gavin] All seats share one OS user; the log is provenance evidence under an
untampered-log assumption, not an isolation boundary.

# OPEN QUESTIONS & DILEMMAS

Independent provider review remains pending. PowerShell execution requires a
host with pwsh installed; skipped tests are reported with the proof result.

# NEXT STEPS

1. Independently review the uncommitted WO4 diff and proof output.
2. Run PowerShell coverage on a Windows/pwsh host.
3. Coordinator integrates and adds the receiver rule to global instructions.

# HOW TO UNWIND

Revert the WO4 checkout changes. Existing JSON logs contain fingerprints and
metadata only; retain or remove them according to local needs.
