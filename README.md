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

`sha256(synthesa-decide-starter.tar.gz.gpg)` = `15b4fed17ef5a3c207dac88d8f853ea8fdfd99fb312aec5fdae55be676606a48`

## What's inside

- `bin/` — one static `synthesa-decide` binary each for macOS (arm64/Intel), Linux, Windows
- `README.md` — two ways to run: **hosted MCP** (`validity-synthesa`, no binary) or the **local binary**
- `examples/form_pf/` — Form PF Instruction 1 compiled to a proven, sealed oracle + its source text
- `tools/coverage_cert.py` — stdlib source-coverage certificate (is the spec comprehensive vs the source?)
- `COMMANDS.md` — every command used, for both the binary and the hosted MCP server

*Public SEC documents only. A flagged gap is an audited candidate for review — not legal advice.*
