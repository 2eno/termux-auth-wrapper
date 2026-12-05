---
paths:
  - "lib/**/*.sh"
  - "wrappers/*"
  - "bin/*"
  - "install.sh"
  - "uninstall.sh"
---
# Shell style
- Wrappers carry `# TERMUX_AUTH_WRAPPER_MARKER` and the `@TAW_LIB_DIR@` placeholder
  (substituted by the installer); keep both intact.
- Libraries are sourced and guarded against double loading (`_TAW_*_LOADED`); do not
  `exit` from library functions meant to be sourced, return instead.
- Use `# shellcheck source=` / `disable=` comments with a reason, as in existing files.
- Error messages go to stderr with the `[component]` prefix and an actionable hint.
