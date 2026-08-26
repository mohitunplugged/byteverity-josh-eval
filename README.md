# byteverity-josh-eval

A private evaluation kit for **synthesa-decide** — a provable decision-oracle compiler — prepared for
Josh Dunn (Hyperlinear). It contains platform binaries, a worked **public SEC Form PF** example, a
source-coverage (GIGO) checker, and a command log.

## Download & open

The kit is a single **password-protected** archive (AES-256). The password is shared with you
separately.

```sh
# macOS / Linux (needs gnupg — 'brew install gnupg' if missing)
gpg -d synthesa-decide-starter.tar.gz.gpg | tar xz
# -> prompts for the password, unpacks ./synthesa-decide-starter/
```

On **Windows**, decrypt `synthesa-decide-starter.tar.gz.gpg` with Gpg4win/Kleopatra (or 7-Zip),
then extract the resulting `.tar.gz`.

`sha256(synthesa-decide-starter.tar.gz.gpg)` = `731071a3fb6166a74c30941c002fec058291b92402681ac963d65369eccdd037`

## What's inside

- `bin/` — one static `synthesa-decide` binary each for macOS (arm64/Intel), Linux, Windows
- `README.md` — two ways to run: **hosted MCP** (`validity-synthesa`, no binary) or the **local binary**
- `examples/form_pf/` — Form PF Instruction 1 compiled to a proven, sealed oracle + its source text
- `tools/coverage_cert.py` — stdlib source-coverage certificate (is the spec comprehensive vs the source?)
- `COMMANDS.md` — every command used, for both the binary and the hosted MCP server

*Public SEC documents only. A flagged gap is an audited candidate for review — not legal advice.*
