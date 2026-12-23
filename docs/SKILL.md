---
name: codesys
description: >-
  Drive CODESYS V3.5 and OEM IDEs (Altus MT9000, Schneider Machine Expert, WAGO, WEG, ABB) via JSON CLI.
  Ring-0 offline PLCopen XML/ST/QA/index, Ring-1 single-boot headless IDE, Ring-2 SoftPLC/OPC UA simulation.
allowed-tools: Bash(codesys diag:*) Bash(codesys help:*) Bash(codesys capabilities:*)
---

> **Reference mirror** — Operating manual shipped inside the official CODESYS-CLI installer package (https://startautomation.com.br/codesys-cli/). Do not run commands from this showcase repository without installing CODESYS-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L18     146B  CODESYS-CLI (`codesys`) -->
<!--   L22     189B  Boot & Discovery -->
<!--   L32     692B  Verbs (55) -->
<!--   L38     274B  Rules -->
<!--   L45     778B  Feedback loop (`codesys feedback`) -->
<!-- ======================= END NAV INDEX ======================= -->

# CODESYS-CLI (`codesys`)

Docs: [AGENTS.md](AGENTS.md) · [docs/VERBS.md](docs/VERBS.md) · [references/workflows.md](references/workflows.md).

## Boot & Discovery

```powershell
codesys diag --brief
codesys help --search "bloco"
codesys help --json
```

Use `codyte` MCP (`cli_run`/`cli_batch`) or `help <verb> --schema` (< 2 KB).

## Verbs (55)

- **Ring 0 (26):** `version`, `changelog`, `license`, `help`, `kb`, `capabilities`, `diag`, `env`, `spec-build`, `parse-plcopen`, `diff-plcopen`, `gen-pou`/`gvl`/`dut`, `graph-plcopen`, `lint-st`, `rules-check`, `check-st-refactor`, `inspect-archive`, `export-doc`, `io-manifest`, `index-sync`/`query`, `init`, `daemon`, `feedback`.
- **Ring 1 (25):** `run`/`batch`, `tree`, `*-plcopen`, `compile`, `save`, `*-native`, `save-archive`, `list-*`, `configure-task`, `io-map`, `read`/`write-pou`, `project-info`, `device-params`, `manage-object`, `lib-manage`, `textlist`, `recipe`, `diff-project`, `imagepool`.
- **Ring 2 (4):** `sim-status`, `sim-run`, `opcua-config`, `trace`.

## Rules

1. Writes need `--apply`; read-only rejects `--apply` (exit 2).
2. Exits: `0` ok, `1` err, `2` usage, `3` license/file, `4` lock/timeout.
3. Batch Ring-1 in one boot; loopback-only Ring-2; `diag --brief --redact` before sharing.

<!-- BEGIN START-CLI FEEDBACK -->
## Feedback loop (`codesys feedback`)

Log real CLI bugs, gaps, and workarounds in `workspace/feedback.md` while working, never agent typos, never interrupting. At the end of a block offer to send. When the user asks to send feedback (also from the trial e-mail): run `codesys feedback --draft --apply` (or `--draft` alone to preview read-only), read the draft, drop false positives, add the user's own opinion in `## O`, then run `codesys feedback --file workspace/feedback.md --archive --apply`. The request is the approval, unless the user asked to read it first: then show the preview text and wait. For one remark use `codesys feedback --note "..."`. Never invent an opinion for the user; ask for it in one short question if they gave none.
<!-- END START-CLI FEEDBACK -->
