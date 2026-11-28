---
name: shell-scripts
description: Use when writing or editing a shell script (bash, zsh, sh), including helper scripts written to run a complex command sequence.
---

# Shell scripts

Use `#!/usr/bin/env bash` or `#!/usr/bin/env zsh` as the shebang unless the script is explicitly intended to be POSIX compatible. Be aware that macOS ships bash 3.2 (2007), which lacks many modern features (associative arrays, `mapfile`, etc.) — Linux has bash 5.x. When writing bash scripts that need to run on macOS, either target 3.2's feature set or use `zsh` instead.

For any script longer than a few lines, enable strict mode after the shebang:

```bash
set -euo pipefail
```

Both bash and zsh support these flags. Exceptions: scripts that deliberately handle partial failures inline, or wrappers where a non-zero exit from a subcommand is expected and checked explicitly.
