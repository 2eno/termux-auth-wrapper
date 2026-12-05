---
paths:
  - "tests/**"
---
# Tests
- Tests must run on any Linux with bash + jq; mock external tools (`termux-fingerprint`,
  `su`, `ssh`, `sshpass`, `bw`, `dpkg-divert`) inside `new_env`, never call real ones.
- Use the helpers `ok`/`bad`/`assert_*`/`section`; each test gets a fresh env via `new_env`.
- Never touch the real `$HOME` or `$PREFIX`; everything lives under the temp `$ROOT`.
- Cover the deny/failure path for every auth-related change.
