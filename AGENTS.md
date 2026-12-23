# Agent instructions

Canonical for this repository. Follow the latest explicit owner instruction; consult README/design docs only as relevant.

## Execution
- Check branch, git status, and target files first. Preserve unrelated work.
- Make the smallest reversible change; no speculative features, broad refactors, or unrelated cleanup.
- Conserve tokens/tool calls: narrow searches/ranges; no whole-repo tours, repeated searches, subagents, web research, dependency installs, or broad suites unless needed.
- Test changed behavior first. Never claim a test, build, device check, or upstream lookup that did not happen.
- Public repo: use a branch and PR; never push directly to default branch. No force-push/history rewrite.
- No merge, release, signing, or publication without explicit owner authorization.
- Keep secrets, personal identity/location/contact data, and client data out of code, fixtures, logs, filenames, and artifacts.
- Preserve the read-only purpose and local data. Report exact commit/branch, checks/results, skipped checks, blockers, and artifact status.

## Update Auditor invariants
- Read-only Android device-state/package-provenance auditor. Report observations; do not mutate packages, install/update apps, or claim currentness without checking an authoritative upstream source.
- Preserve v0.1 offline posture: no INTERNET permission/network code unless owner explicitly approves documented v0.2 posture change.
- No telemetry, analytics, account, VPN, accessibility service, device-admin, updater, installer, or package-mutation path.
- Keep allowBackup=false and cleartext traffic disabled.
- UNKNOWN, UNVERIFIED, and MANUAL_CHECK_REQUIRED must never be treated as OUTDATED.
- Keep verdict logic deterministic and unit-testable without Android/network. Providers return observations; verdict engine applies policy.
- Never publish debug builds as operational releases. CI/setup scripts must not print secrets.

## Validation
- Run the smallest relevant checks: gradle test, assembleDebug, or assembleRelease as scope requires.
- A successful build is not device validation. Read SECURITY.md before security-sensitive work; report device checks as NOT_RUN until performed.
