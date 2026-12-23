> **Reference mirror** — Operating manual shipped inside the official CODESYS-CLI installer package (https://startautomation.com.br/codesys-cli/). Do not run commands from this showcase repository without installing CODESYS-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L10     639B  AGENTS.md — Operating Manual for CODESYS-CLI (`codesys`) -->
<!--   L21     826B  1. Calling the CLI -->
<!--   L37     1.6K  2. Three-Ring Model (55 Verbs) -->
<!--   L57     2.1K  3. Core Invariants -->
<!--   L84     338B  4. Exit Codes -->
<!-- ======================= END NAV INDEX ======================= -->

# AGENTS.md — Operating Manual for CODESYS-CLI (`codesys`)

`codesys` is a `.NET 8.0` CLI for CODESYS V3.5 and OEM distributions (Altus MT9000 / MasterTool
IEC XE, Schneider Electric EcoStruxure Machine Expert, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze,
and Bosch Rexroth). It communicates via strict JSON and opens no outbound internet connections
except explicit `codesys feedback --apply` or `codesys update --apply` / license activation.

- Entry point for Claude/skills hosts: [SKILL.md](SKILL.md)
- Auto-generated verb signatures (55 verbs): [docs/VERBS.md](docs/VERBS.md)
- Product blueprint: [docs/PRODUCT.md](docs/PRODUCT.md)

## 1. Calling the CLI

Invoke through the shim (`scripts/codesys.ps1` or `codesys` on PATH):

```powershell
pwsh -NoProfile -File scripts/codesys.ps1 diag --brief
pwsh -NoProfile -File scripts/codesys.ps1 env
pwsh -NoProfile -File scripts/codesys.ps1 help --search "bloco"
pwsh -NoProfile -File scripts/codesys.ps1 help spec-build --schema
pwsh -NoProfile -File scripts/codesys.ps1 spec-build --spec app.json --out bundle.xml --strict --apply
pwsh -NoProfile -File scripts/codesys.ps1 rules-check --file bundle.xml --strict
pwsh -NoProfile -File scripts/codesys.ps1 index-sync --project path/to/Demo.project
pwsh -NoProfile -File scripts/codesys.ps1 index-query --project path/to/Demo.project --kind summary
pwsh -NoProfile -File scripts/codesys.ps1 batch --project path/to/Demo.project --steps @batch/audit-project.json
```

## 2. Three-Ring Model (55 Verbs)

- **Ring 0 (Offline Pure C#, < 100 ms, 26 verbs):** No IDE, no COM, no SoftPLC. Safe to run
  concurrently. Includes `version`, `changelog`, `license`, `help` (`--json`, `--ring`, `--schema`, `--search`),
  `kb` (`--oem`), `capabilities`, `diag`, `env`, `spec-build`, `parse-plcopen`, `diff-plcopen`, `gen-pou`,
  `gen-gvl`, `gen-dut`, `graph-plcopen`, `lint-st`, `rules-check` (`PLC001`–`PLC020`), `check-st-refactor`,
  `inspect-archive`, `export-doc`, `io-manifest`, `index-sync` (cold sync uses Ring 1 once; warm hit < 100 ms), `index-query`,
  `init`, `daemon`, and `feedback`.
- **Ring 1 (Headless IDE Scripting — Active, 25 verbs):** Drives `CODESYS.exe` or OEM IDE
  executables (Altus `MT9000.exe`, Schneider `Central.exe` / SoMachine V4.3) via
  single-boot `run` / `batch` (`--steps`, `--stop-on-error`, including `ensure-app`, `set-sim-mode`, and `export-snapshot`)
  as well as `tree`, `export-plcopen`, `import-plcopen`, `compile`, `save`, `export-native`,
  `import-native`, `save-archive`, `list-libraries`, `list-tasks`, `configure-task`, `list-devices`,
  `io-map`, `read-pou`, `write-pou`, `project-info`, `device-params`, `manage-object`, `lib-manage`,
  `textlist`, `recipe`, `diff-project`, and `imagepool`.
- **Ring 2 (SoftPLC & OPC UA — Active, 4 verbs):** Drives local `CODESYS Control Win V3` /
  GatewayPLC simulation (`sim-status`, `sim-run` with forcing/boot-app/file listing/trace-capture),
  granular OPC UA Symbol Configuration (`opcua-config`), and `trace` (`list`, `inspect`, `configure`,
  `capture`) under strict `LoopbackGuard` enforcement.

## 3. Core Invariants

1. **Dry-run by default:** Every write verb (`spec-build`, `gen-pou`, `gen-gvl`, `gen-dut`, `init`,
   `feedback`, `run`, `batch`, `export-plcopen`, `import-plcopen`, `save`, `export-native`,
   `import-native`, `save-archive`, `configure-task`, `io-map` export/import, `write-pou`,
   `sim-run`, `opcua-config --enable-opcua`) previews changes unless `--apply` is explicitly passed.
2. **Needless `--apply` is exit 2:** Read-only verbs (`Help.WritesNothing`) reject `--apply` before
   running (`needless-apply`).
3. **Unknown options exit 2:** Every verb's accepted options are derived directly from `Help.Lines`.
   Typos fail fast with exit 2 (`unknown-option`).
4. **Missing option values exit 2:** A value-taking flag followed by another `--flag` or end of
   arguments fails before execution (`missing-value`).
5. **Single-boot `run` / `batch --steps` rule (Ring 1):** Headless IDE startup costs ~10–25 s. Batch
   multiple project operations into one `run --steps` or `batch --steps` script so the IDE boots
   and opens the project once. For read-only inspection, prefer `index-sync` once + `index-query` /
   `rules-check --project` (< 200 ms offline).
6. **Loopback / simulation guard (Ring 2):** Online write/download/start/stop verbs are restricted
   to local simulation / loopback targets only; physical PLC IP addresses are refused.
7. **Redaction before sharing:** Always run `codesys diag --brief --redact` before sharing
   diagnostic payloads, and, when the user asks to send friction, run `codesys feedback --file <md> --apply` directly
   (no preview, no second confirmation); reports are redacted
   (user paths `<USERPROFILE>`, emails, secrets, machine IDs, and serials stripped).
8. **`v2` JSON envelope & 8,500 B `OutputBudget`:** `{ verb, ok, action, data, warnings, next }`
   is auto-enabled when an AI host environment variable is detected (or forced with `--envelope v2`
   / disabled with `--envelope raw`). Inline payloads over `8,500` UTF-8 bytes automatically spill
   full JSON to `%TEMP%\codesys-cli\spill\` unless `--full-output` or `--out-file FILE` is passed.

## 4. Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Runtime / unexpected error |
| `2` | Usage error (unknown verb, unknown option, needless `--apply`, missing value) |
| `3` | License error (`license-missing`/`expired`/`invalid`/`unverified`) or file not found |
| `4` | Lock contention / timeout (`lock-timeout`) |
