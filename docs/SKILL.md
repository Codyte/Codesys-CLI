---
name: codesys
description: >-
  Drive CODESYS V3.5 and multi-OEM IDEs (Altus MT9000 / MasterTool, Schneider Machine Expert,
  WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze, Bosch Rexroth) from the command line. Ring-0
  offline PLCopen XML / ST / spec / QA / index analysis, Ring-1 single-boot headless IDE scripting,
  and Ring-2 SoftPLC/OPC UA simulation with strict JSON output.
allowed-tools: Bash(codesys diag:*) Bash(codesys help:*) Bash(codesys capabilities:*)
---

> **Reference mirror** — Operating manual shipped inside the official CODESYS-CLI installer package (https://startautomation.com.br/codesys-cli/). Do not run commands from this showcase repository without installing CODESYS-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L21     413B  CODESYS-CLI (`codesys`) -->
<!--   L30     261B  1. Boot Sequence (Ring 0, < 100 ms) -->
<!--   L40     301B  2. Discover Verbs & Schemas (PT / EN) -->
<!--   L52     1.3K  3. Three-Ring Architecture (55 Verbs) -->
<!--   L60     1.1K  4. Recommended Workflows -->
<!--   L70     1.2K  5. Non-Negotiable Rules -->
<!-- ======================= END NAV INDEX ======================= -->

# CODESYS-CLI (`codesys`)

Drive CODESYS V3.5 and OEM distributions with deterministic JSON output (`v2` envelope), offline
PLCopen XML / ST / spec compilation, cached project snapshots, and single-boot headless batching.

Full operating manual and invariants: [AGENTS.md](AGENTS.md).
Auto-generated verb catalog (55 verbs): [docs/VERBS.md](docs/VERBS.md).
Product blueprint: [docs/PRODUCT.md](docs/PRODUCT.md).

## 1. Boot Sequence (Ring 0, < 100 ms)

Always start a session with a single Ring-0 diagnostic call — no IDE launch, no UI:

```powershell
codesys diag --brief
```

Use `--redact` before pasting output into tickets or logs (`codesys diag --brief --redact`).

## 2. Discover Verbs & Schemas (PT / EN)

Do not guess verb names, flags, or JSON step payloads. Query the catalog or schema first:

```powershell
codesys help --search "bloco"
codesys capabilities --search "plcopen"
codesys help --json
codesys help spec-build --schema
codesys help run --schema
```

## 3. Three-Ring Architecture (55 Verbs)

| Ring | Engine | Cost | Scope |
|---|---|---|---|
| **Ring 0** (26) | Pure C# (`net8.0`), zero IDE | < 100 ms (warm) | `version`, `changelog`, `license`, `help` (`--json`/`--ring`/`--schema`), `kb` (`--oem`), `capabilities`, `diag`, `env`, `spec-build`, `parse-plcopen`, `diff-plcopen`, `gen-pou`, `gen-gvl`, `gen-dut`, `graph-plcopen`, `lint-st`, `rules-check` (`PLC001`–`PLC014`), `check-st-refactor`, `inspect-archive`, `export-doc`, `io-manifest`, `index-sync`, `index-query`, `init`, `daemon`, `feedback` |
| **Ring 1** (25) | Headless IDE (`--noUI --runscript`) | ~10–25 s boot | Single-boot `run`/`batch` (`--steps`, `--stop-on-error`) plus `tree`, `export-plcopen`, `import-plcopen`, `compile`, `save`, `export-native`, `import-native`, `save-archive`, `list-libraries`, `list-tasks`, `configure-task`, `list-devices`, `io-map`, `read-pou`, `write-pou`, `project-info`, `device-params`, `manage-object`, `lib-manage`, `textlist`, `recipe`, `diff-project`, `imagepool` |
| **Ring 2** (4) | SoftPLC (`CODESYSControlService`) & OPC UA | Local runtime | Loopback-guarded `sim-status`, `sim-run` (incl. `force-vars`, `unforce-all`, `list-forced`, `boot-app`, `list-files`, `trace-capture`), granular `opcua-config` (`--list-symbols`, `--expose`, `--hide`, `--direct-io`), and `trace` (`list`, `inspect`, `configure`, `capture`) |

## 4. Recommended Workflows

1. **Declarative PLC Generation + QA (Ring 0):**
   - Author `codesys-app/v1` JSON (`duts`, `interfaces`, `gvls`, `pous`, `templates`, `instances`, `tasks`), then run `codesys spec-build --spec app.json --out bundle.xml --out-steps steps.json --strict --apply`.
   - Inspect call graphs and `CASE` state machines with `codesys graph-plcopen --file bundle.xml --format mermaid`, and run industrial QA (`PLC001`–`PLC014`) with `codesys rules-check --file bundle.xml --strict`.
2. **Cached Project Queries (`index-sync` + `index-query`):**
   - Run `codesys index-sync --project P` once (SHA-256 cached under `%LOCALAPPDATA%\codesys-cli\index`), then query offline in < 200 ms (`codesys index-query --project P --kind summary|tree|pous|tasks|devices|libraries|pou`, `codesys rules-check --project P`).
3. **Single-Boot Headless Mutation (Ring 1):**
   - Bundle `import-plcopen`, `configure-task`, `write-pou`, `read-pou`, `io-map`, `compile`, `save`, `save-archive`, `export-plcopen`, and `export-native` into one `codesys batch --project P --steps @steps.json --apply`.

## 5. Non-Negotiable Rules

1. **Dry-run by default** on every mutating verb; `--apply` is explicit and never accepted on read-only verbs (exit 2 `needless-apply`).
2. **Unknown options exit 2** before execution; missing option values also exit 2.
3. **Single-boot batching** for Ring 1 (`run`/`batch --steps`): never launch the headless IDE once per verb when multiple steps can share one boot.
4. **Loopback/simulation guard** for Ring 2: never write to physical PLC IPs.
5. **AI-host `v2` envelope & 8,500 B budget**: `{ verb, ok, action, data, warnings, next }` activates automatically under AI hosts; payloads > 8,500 B spill to `%TEMP%\codesys-cli\spill\` (override with `--out-file FILE` or `--full-output`).
6. **Continuous CLI feedback loop (`feedback`)**: accumulate real CLI bugs, gaps, or workarounds locally in `workspace/feedback.md` across a work block (never agent typos, never interrupting the task) and offer to send at the end of the block; when the user asks, fill `references/feedback-template.md` (no `{{...}}` left) or run `codesys feedback --draft`, send directly with `codesys feedback --file workspace/feedback.md --apply` (the request is the approval: no preview, no second confirmation), and archive/clear the sent file.
