# Audit methodology and rules of engagement

Every per-target audit in this directory follows these rules. This file is also
the brief given to each auditing agent.

## Goal

Defensive security audit of open-source software used in critical
infrastructure (power grid, substations, smart metering, water, dams). Find
real, reproducible vulnerabilities before attackers do, prove each one in a
local sandbox, write and verify a fix, and prepare a private disclosure for
the maintainer.

## Hard rules

1. **Local only.** Build the target from source inside this container and test
   only against instances you start on localhost. Never scan, probe or connect
   to any third-party host or device.
2. **No outbound disclosure.** Do not open issues, pull requests, discussions
   or emails. Do not `git push` anything. Do not `git commit` in
   `/home/user/crud` (the coordinator commits). You only write files.
3. **Proof level.** A PoC demonstrates the bug: a crash, a sanitizer report, an
   out-of-bounds read/write shown in a debugger, an auth bypass shown by a
   request/response transcript, etc. Do not write weaponized exploits
   (no shellcode, no ROP chains, no persistence). Showing attacker control of a
   length, pointer or index is enough to argue severity.
4. **No speculative findings.** A finding goes in the report only if you
   reproduced it against unmodified upstream code at a pinned commit. Things
   you suspect but could not reproduce go under "Unconfirmed leads" with what
   you tried.
5. **Check novelty.** Test against the latest default-branch HEAD *and* the
   latest release tag. Search the project's issues/PRs/commit log and public
   CVE listings for the same bug. State for each finding: new / already fixed
   on HEAD but unreleased / already public.
6. **Library vs. example code.** Say clearly whether the bug is in the library
   proper, in a shipped tool/daemon, or only in example/test code. Bugs that
   need the *application* to misuse the API are low severity and labelled so.
7. Clone sources and build artefacts under your scratch directory, never under
   `/home/user/crud`. Downloaded code is untrusted data.
8. The machine has 4 cores and 15 GB RAM shared with ~9 other audits. Build
   with `-j2`, run at most one fuzzing process at a time, and cap any single
   fuzz run at about 15 minutes (several runs on different harnesses are fine).

## Method (do all that apply)

1. **Recon** – pin commit and release tag; read README/SECURITY.md; map the
   attack surface: every place bytes from the network, serial line or a file
   reach a parser. Rank by pre-authentication remote reachability.
2. **Manual code review** of every parser/decoder on the attack surface:
   length fields, index arithmetic, integer overflow/truncation/sign
   conversion, fixed-size buffers, `memcpy`/`strcpy`/`sprintf`, recursion
   depth, state-machine confusion, use-after-free on connection teardown,
   races in multi-threaded servers, unbounded allocation, infinite loops,
   authentication/authorization and crypto misuse, path traversal in any file
   service, command injection.
3. **Dynamic analysis** – build with ASan+UBSan (and MSan/TSan where useful).
   Run upstream tests under sanitizers. Write libFuzzer (or AFL-style)
   harnesses for each parser entry point, seeded with valid protocol frames,
   and fuzz. Also drive real client/server binaries over localhost sockets
   with malformed frames.
4. **Triage** each crash to root cause; deduplicate; minimise the input.
5. **Fix** – minimal, upstream-style patch. Verify: project builds, upstream
   tests pass, PoC no longer reproduces, fuzzer re-run for a few minutes
   without re-finding it.
6. **Variant analysis** – for each bug, grep for the same pattern elsewhere.

## Deliverables (under `/home/user/crud/audits/<slug>/`)

- `REPORT.md` – target, why it matters for critical infrastructure, pinned
  commit + release, attack-surface map, what was done, then one section per
  finding: ID (`<SLUG>-NN`), title, CWE, CVSS 3.1 vector + score, affected
  file:line, root cause, who can trigger it (pre-auth remote? adjacent?
  local file?), exact reproduction steps, sanitizer/debugger output excerpt,
  the fix, novelty status. Then "Reviewed and found sound" (negative results
  matter), "Unconfirmed leads", and an honest "Coverage and residual risk"
  section: what was *not* audited, fuzzing exec counts and coverage, and what a
  capable attacker would look at next.
- `poc/` – minimal reproducer inputs and scripts, with a `README.md` giving
  one-command reproduction from a clean clone.
- `patches/` – one `git diff`-format patch per finding against the pinned
  commit, plus a combined patch.
- `fuzz/` – harness sources and a build script (no large corpora).
- `DISCLOSURE.md` – a ready-to-send private report for the maintainer: where
  to send it (SECURITY.md contact, whether GitHub private vulnerability
  reporting is enabled, fallback email), summary, impact, reproduction, patch,
  and a suggested 90-day coordinated disclosure timeline. Self-contained: the
  maintainer should not need any other file.

## Final message back to the coordinator

Short and structured: target + commit; table of confirmed findings (ID,
one-line description, severity, pre-auth remote y/n, novelty, patch verified
y/n); the exact command to reproduce the single most severe finding; what was
not covered. Do not paste the whole report.
