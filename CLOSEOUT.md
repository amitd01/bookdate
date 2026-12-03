# CLOSEOUT — BookDate (4 Dec 2026)

**Status:** v1.2.0 (visual refresh v2, dark mode) is built. Per draft PR #10 (19 Oct), iOS is in TestFlight and
Android is in Play internal testing; `CLAUDE.md` on `main` still says "v1.2 is live", which PR #10 corrects.
Secrets guard (pre-commit hook + CI check) landed on `main` 19 Oct (#9). Backlog open: #21–24 (typing indicator,
nearby-popular search, Android blur, colour glow), #25 icon colour decision, and #26–28 in PR #10 (auth email via
Resend, Play pre-launch credentials, store reviewer demo account).

**Verdict: ship-next.**
**Done looks like:** 1.2.0 promoted from TestFlight and Play internal testing to both stores, PR #10 merged, and the
backlog trimmed to what you will actually build.

## Next 3 steps
1. Review and merge draft PR #10 (docs only: HANDOVER, backlog, learnings, release state).
2. Set up the store reviewer demo account (#28) and Play pre-launch credentials (#27); then promote 1.2.0 on both stores.
3. Decide #25 (app icon colour) and whether the remaining P1 items are worth a 1.3, or park after 1.2.

Structure check: README, CLAUDE, TOOLING, LEARNINGS all present. Note: the Mac clone is one commit behind
`origin/main` (#9); pull before the next session.
