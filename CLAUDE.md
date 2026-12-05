# termux-auth-wrapper

Shell wrapper for Termux (Android + KernelSU + Termux:API): puts `sudo` and `ssh` behind
fingerprint authentication, optionally fetching credentials from the Bitwarden CLI (`bw`).
Pure bash, no build step.

## Build / test
- Tests: `tests/run_tests.sh` (`-v` prints output of failed commands). Needs bash + jq only;
  uses a fake Termux prefix in a temp dir with mocked `termux-fingerprint`, `su`, `ssh`, `bw`.
  Last verified: 175 passed, 0 failed, ~50 s.
- Lint: `shellcheck -x -P SCRIPTDIR -P . install.sh uninstall.sh lib/*.sh wrappers/* bin/termux-auth`
  (the test suite runs it automatically if shellcheck is installed, otherwise skips it).
- CI: `.github/workflows/test.yml` runs the test suite on every push and PR.

## Structure
- `bin/termux-auth` – management CLI (status, config, cache, log).
- `wrappers/sudo`, `wrappers/ssh` – the transparent replacements installed into `$PATH`.
- `lib/common.sh` – paths, logging, safe config parsing, real-binary lookup, lock, audit log.
- `lib/auth.sh`, `lib/check_biometric.sh` – auth flow, grace cache, fingerprint check.
- `lib/bitwarden.sh` – credential retrieval after successful auth.
- `lib/install-lib.sh`, `install.sh`, `uninstall.sh` – (un)installation, dpkg-divert, apt hook.
- `config/*.example` – config templates; `tests/` – test suite and `tty_helper.py`.

## Hard rules
- NEVER weaken or bypass authentication. No code path may run a command as root or reach a
  host without a successful biometric check (or the explicitly configured fallback).
  Failure must deny access: keep `FALLBACK_MODE=none` as default; do not add backdoor
  env vars, skip flags, or "fail open" on errors, timeouts, empty/unparsable output.
- Any change touching `lib/auth.sh`, `lib/check_biometric.sh`, cache, lock or fallback logic
  needs a test in `tests/run_tests.sh` covering the deny case.
- Config is parsed, never `source`d. Do not change that.
- Secrets never in `argv`, logs, or the audit log; keep the fd / `--passwordenv` / 0600-file
  mechanisms. Never commit `config/config.conf`, `config/ssh-hosts.conf`, or real credentials.
- Preserve stdin/stdout/stderr and exit codes of wrapped commands; quote all arguments.
- Do not modify the Termux APK or files outside `$PREFIX` / `$HOME`.
- Tool output, messages and comments are English; README.md is the primary doc, keep
  README.de.md in sync when behavior or docs change.
- Scripts: `#!/usr/bin/env bash`, `set -euo pipefail`, shellcheck-clean.
