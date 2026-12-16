English · [Português (Brasil)](README.pt-BR.md)

# CODESYS-CLI — AI for CODESYS V3.5 and multi-OEM PLC IDEs from your agent
[![Version](https://img.shields.io/badge/version-v0.4.0-0a6f94)](https://startautomation.com.br/en/codesys-cli/)
[![Source](https://img.shields.io/badge/source-proprietary-07131d)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0e7a5f)](https://startautomation.com.br/en/codesys-cli/)
[![License](https://img.shields.io/badge/trial-14%20days%20free-0a7f3f)](https://startautomation.com.br/en/codesys-cli/#teste)

> **Not an MCP server.** CODESYS-CLI is a command line: any AI agent that runs terminal commands (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) drives it and reads strict JSON back. [CLI vs MCP vs vendor AI, compared](https://startautomation.com.br/codesys-cli/ia-e-mcp/) (in Portuguese).

**AI-first command-line automation for CODESYS V3.5 and OEM distributions on Windows.**

`codesys` exposes **41 JSON command-line verbs** across **3 execution rings** — pure offline declarative app compilation (`spec-build`), call-graph & `CASE` state-machine extraction (`graph-plcopen`), industrial static QA (`rules-check` with `PLC001`–`PLC010`), SHA-256 cached project index queries (`index-sync`/`index-query`), PLCopen XML parsing/diffing/generation, Structured Text linting & refactor checks, `.projectarchive` inspection, and redacted `feedback` (Ring 0), headless single-boot IDE scripting via `CODESYS.exe` or OEM IDEs such as Altus MT9000 / MasterTool IEC XE, Schneider Electric EcoStruxure Machine Expert, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze, and Bosch Rexroth including task/device/I/O/POU engineering and greenfield `ensure-app` bootstrapping (Ring 1), and local SoftPLC simulation & OPC UA Symbol Configuration guarded by `LoopbackGuard` (Ring 2). Every write verb defaults to a dry run until `--apply` is explicitly passed, zero CODESYS or OEM binaries are redistributed, and your PLC projects never leave your workstation.

> Independent commercial product by **START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`). Not affiliated with, authorized by, or endorsed by CODESYS GmbH or any OEM vendor.

## Why 3 Execution Rings?

| Ring | Engine | Touches CODESYS IDE? | Best for |
|---|---|---|---|
| **Ring 0** | Pure managed .NET 8 PLCopen XML, ST & archive engine | **No** (works even without CODESYS installed, < 100 ms) | `spec-build`, `graph-plcopen`, `rules-check`, `index-sync`, `index-query`, `parse-plcopen`, `diff-plcopen`, `gen-pou`, `gen-gvl`, `gen-dut`, `lint-st`, `check-st-refactor`, `inspect-archive`, `help --json`, `help --schema`, `feedback`, `diag`, `env` |
| **Ring 1** | Headless single-boot IDE scripting (`--noUI --runscript=...`) | **Yes** (one boot per batch via `batch` / `run --steps`) | `batch`, `run`, `tree`, `export-plcopen`, `import-plcopen`, `compile`, `save`, `export-native`, `import-native`, `save-archive`, `list-libraries`, `list-tasks`, `configure-task`, `list-devices`, `io-map`, `read-pou`, `write-pou` |
| **Ring 2** | Local SoftPLC & OPC UA simulation (`LoopbackGuard` enforced) | **Local loopback only** (physical PLC IPs refused) | `sim-status`, `sim-run`, `opcua-config` |

## Quick Install (Windows x64, zero UAC)

1. Request a **14-day free trial** or purchase a perpetual license at [startautomation.com.br/en/codesys-cli/](https://startautomation.com.br/en/codesys-cli/).
2. Run the PowerShell installer (downloads the package, verifies SHA-256, installs user-space `codesys` on PATH without UAC):

```powershell
irm https://startautomation.com.br/codesys-cli/install.ps1 | iex
```

3. Place your `codesys.lic` file in the installation folder (or set `CODESYS_LICENSE`) and verify:

```powershell
codesys diag --brief
codesys env
codesys help --search "plcopen"
```

## Example Workflows

### Offline declarative spec compilation, static QA & cached queries (Ring 0)

```powershell
codesys help spec-build --schema
codesys spec-build --spec app.json --out bundle.xml --out-steps steps.json --strict --apply
codesys rules-check --file bundle.xml --strict
codesys graph-plcopen --file bundle.xml --format mermaid
codesys index-query --project path/to/Plant.project --kind summary
```

### Single-boot headless IDE pipeline (Ring 1)

Batch multiple operations into one headless IDE boot (`--noUI --runscript=...`):

```powershell
codesys batch --project path/to/Plant.project --steps @batch/audit-project.json --apply
codesys list-tasks --project path/to/Plant.project
codesys io-map --project path/to/Plant.project --out io-map.csv --apply
```

### Local SoftPLC simulation & OPC UA Symbol Configuration (Ring 2)

```powershell
codesys sim-status
codesys opcua-config --project path/to/Plant.project --enable-opcua --export-comments --apply
codesys sim-run --project path/to/Plant.project --target simulation --steps @batch/sim-smoke.json --apply
```

Physical PLC IP addresses are refused by `LoopbackGuard` (exit code 2).

## Full Verb Reference

See [docs/VERBS.md](docs/VERBS.md) for all **41 verbs**, options, and exit codes (`0` success, `1` runtime error, `2` usage/guard error, `3` I/O error).

## Technical Documentation

- [docs/VERBS.md](docs/VERBS.md) — Complete CLI verb reference, options, and exit codes
- [docs/INSTALL.md](docs/INSTALL.md) — Installation, prerequisites, and environment setup
- [docs/BATCH.md](docs/BATCH.md) — Single-boot batch pipeline examples and step schemas
- [docs/AGENTS.md](docs/AGENTS.md) — AI agent operating manual and safety invariants
- [docs/SKILL.md](docs/SKILL.md) — Agent skill reference and workflow quickstart
- [docs/EULA.md](docs/EULA.md) — End-User License Agreement (EULA)
- [CHANGELOG.md](CHANGELOG.md) — Release history and version notes

## Support & Commercial Licensing

- Product page & 14-day free trial: [startautomation.com.br/en/codesys-cli/](https://startautomation.com.br/en/codesys-cli/)
- Buy perpetual license: [startautomation.com.br/codesys-cli/comprar](https://startautomation.com.br/codesys-cli/comprar)
- EULA: [startautomation.com.br/codesys-cli/eula](https://startautomation.com.br/codesys-cli/eula)
- Security policy: [SECURITY.md](SECURITY.md)
- Ecosystem directory: [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — curated list of AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways for PLC, HMI, and industrial automation engineering
- Contact: `contato@startautomation.com.br`
