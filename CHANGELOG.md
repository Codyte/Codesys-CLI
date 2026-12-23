<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L26      80B  Changelog -->
<!--   L30      17B  [Unreleased] -->
<!--   L32     468B  [0.14.0] - 2026-12-23 -->
<!--   L46     483B  [0.13.0] - 2026-12-22 -->
<!--   L55     1.2K  [0.12.0] - 2026-12-22 -->
<!--   L67     2.0K  [0.11.0] - 2026-12-20 -->
<!--   L87     2.7K  [0.10.1] - 2026-12-17 -->
<!--   L106    3.1K  [0.10.0] - 2026-12-15 -->
<!--   L133    5.0K  [0.9.0] - 2026-12-15 -->
<!--   L168    4.0K  [0.8.0] - 2026-12-15 -->
<!--   L198    184B  [0.7.0] - 2026-12-11 -->
<!--   L204    418B  [0.6.2] - 2026-12-08 -->
<!--   L211    358B  [0.6.1] - 2026-12-07 -->
<!--   L216    326B  [0.6.0] - 2026-12-06 -->
<!--   L227    418B  [0.5.1] - 2026-12-05 -->
<!--   L235    411B  [0.5.0] - 2026-12-05 -->
<!--   L246    233B  [0.4.1] - 2026-12-04 -->
<!--   L251    2.2K  [0.4.0] - 2026-12-03 -->
<!--   L270    1.5K  [0.3.0] - 2026-12-02 -->
<!--   L280    2.0K  [0.2.0] - 2026-12-02 -->
<!--   L304    326B  [0.1.0] - Phase 0 Bootstrap -->
<!-- ======================= END NAV INDEX ======================= -->

# Changelog

All notable changes to `CODESYS-CLI` are documented in this file.

## [Unreleased]

## [0.14.0] - 2026-12-23

### Added

- Compact 1-line JSON stdout by default across CLI commands with global `--pretty` flag to format indented JSON when needed.

### Changed

- Sync `Start.Cli.Kit` `1.1.0` deterministic `.nupkg` with `CliFeedbackCommand` A14 (`feedback --draft` is read-only by default and writes only with `--apply`).

### Fixed

- Enforce strict Ring-0 exit codes, `extract-st` output, `capabilities --max` bounding, and JSON schema/`env` parity.

## [0.13.0] - 2026-12-22

### Changed

- Upgrade `Start.Cli.Kit` to `1.1.0` with `CodesysRing1SessionHost` warm daemon coordinator (`daemon status` exposes live `ring1` snapshot).
- Add `CliRing1ProjectCache` for `.project` index metadata and PLCopen XML summary caching.
- Enforce exclusive mutex coordination for Ring-1 headless IDE and OPC UA sessions.
- Harden `Start.Cli.Kit.dll` alongside `Codesys.Core` and `Codesys.Cli` in a multi-module `Codesys.Protect` obfuscation pass.

## [0.12.0] - 2026-12-22

### Changed

- Adopt `Start.Cli.Kit` `1.0.0` NuGet package (`packages/Start.Cli.Kit.1.0.0.nupkg` + repo-root `nuget.config`) in `Codesys.Core` for standalone-CI compatibility while keeping `Codesys.Shim` (`net48`) single-EXE standalone with synced Kit sources.
- Migrate `feedback` to Feedback Standard v2 (`CliFeedbackCommand`: `--note`, `--draft`, `--file`/positional, `--history`, `--reset-cursor`, `--kind`, `--contact`, `--archive`, `--workspace`, `--redact`, 20 canonical JSON keys, exit `3` on `license-missing`).
- Delegate `CommercialLicense` to `CliLicenseEngine` (RSA-3072 SHA-256 + DPAPI S1-S3/R1-R5) and expose `license: { state, kind, expiresAt, next }` on `diag --brief`.
- Route project and Ring-0 file write locks through `CliWriteLock` (`lock-timeout`, exit `4`) with atomic writes via `CliWriteBackup.WriteBytesAtomically`.
- Standardize `PlcRuleFinding` (`rules-check`) and `IoManifestFinding` (`io-manifest`) with `ruleId`, `objectId`, and `next` fields.
- Split internal rules checker and headless driver script modules into smaller partial files (`<= 566` lines each) with byte-for-byte identical output.
- Slim `SKILL.md` under `3 KB` and move extended workflow recipes to `references/workflows.md`.

## [0.11.0] - 2026-12-20

### Added

- `io-manifest` (Ring 0, verb 54): export deterministic `io-manifest/v1` JSON (no wall-clock timestamps, sorted by `(tag, address)`) from PLCopen TC6 XML, GVL/ST/EXP text, or directories, and audit PLC signals against an external `io-manifest/v1` (`--audit MANIFEST [--strict] [--out FILE]`) emitting canonical `MISSING_IN_PLC`, `ADDRESS_MISMATCH`, and `DIRECTION_MISMATCH` defects with `%IX0.0`/`%I0.0` cross-CLI parity normalization.
- `inspect-archive`: decode binary `.object` blobs (UTF-8 and UTF-16LE runs) inside locked CODESYS V3 / SoMachine `.library` archives to recover ST declarations and implementation bodies stored outside the plain string table (`--extract-st` and `binaryObjectStCount`).
- `sim-run`: add `--unforce-on-exit` flag (for both `--steps` and `--suite`) to automatically clear forced SoftPLC variables in the `finally` block before logout.
- `env`: add `--no-cache` flag to bypass the 5-minute discovery cache on demand.

### Changed

- Ring 0 PLCopen XML and ST analysis (`parse-plcopen`, `diff-plcopen`, `lint-st`, `rules-check`, `graph-plcopen`, `check-st-refactor`): unify BOM-safe TC6 XML loading, recursive type decoding (`ARRAY`/`POINTER`/`REFERENCE`/`STRING`), and shared IEC 61131-3 ST tokenization (nested `(* ... *)` comments and escaped strings).
- `changelog` and `feedback` (`PossiblyFixed`): delegate `CHANGELOG.md` parsing, filtering, querying, and matching to the canonical shared `Start.Cli.Kit.CliChangelogEngine`, and sync `scripts/changelog-public.py`.

### Fixed

- `diag`: verify presence of the SoMachine V4.3 `ILicensingIntegration` plugin (`7fe1b7e1`) inside `LogicBuilder-*.cache` (text or binary GUID) and warn with `F015` recovery steps when absent.
- Ring 1 / Ring 2 preflight: validate `--profile` in Ring 0 (`< 10 ms`) against static IDE profiles before headless IDE boot, returning exit `2` (`invalid-profile`) with the exact valid profile list on typos.
- `feedback`: eliminate quadratic regex backtracking during diagnostic text redaction.

## [0.10.1] - 2026-12-17

### Fixed

- `env`: detect Altus `MT8500.exe` (MasterTool IEC XE 3.22 / 3.78) as the preferred IDE executable instead of auxiliary helper binaries (`DiagnosisToolLauncher.exe`, `IECVarAccessBrowsingProxy.exe`), and prioritize folder-named executables before generic fallback.
- `diag`: detect running `MT8500` and additional OEM IDE processes (`MasterToolIECXE`, `e!COCKPIT`, `WPS`, `AutomationBuilder`, `PLCDesigner`) under `ide_processes`, and warn in `path_shadow` when `%USERPROFILE%\.local\bin` or the `codesys` shim is missing from `PATH`.
- `rules-check` (`PLC008`): recognize FB instances declared via `InterfaceAsPlainText`, DUT struct fields, or `FB_init(...)` constructor arguments so active FBs are not flagged as orphans.
- `lint-st` / `spec-build --strict` (`ST004`): only count logical `AND`/`OR` operators inside conditional headers (`IF`/`ELSIF`/`WHILE`/`UNTIL`), eliminating false positives on flat boolean alarm summary assignments.
- Ring-1 headless script runner: split step dispatch into top-level per-action handlers so IronPython 2.7 (Altus MT8500 3.22) never hits the 128-closure `MutableTuple` compiler crash during `index-sync`, `run`, or `batch`.
- `index-sync`: validate exported PLCopen XML well-formedness, automatically fall back to Application/code-only PLCopen XML export when a hardware `Device` devdesc is missing (so LD/FBD call graphs still populate), detect open `.~u` IDE lock files, surface `plcOpenError` / warnings cleanly, and never persist truncated `plcopen.xml` files.
- `spec-build` & `gen-gvl`: emit `<globalVars>` under root `<project><addData>` for Schneider SoMachine V4.3 and Altus MT9000 PLCopen TC6 import parity.

### Changed

- `index-query --kind pous` (plus `summary`, `pou`, `unused`, and `impact`): report POU `language` (`ST`, `LD`, `FBD`, `SFC`, `CFC`), `isGraphical`, `networkCount`, `blockCount`, and ordered graphical `calls` for LD/FBD/CFC POUs; `index-query --kind pou` additionally extracts offline graphical comments, contacts, coils, and `<connector>`-resolved block pin maps (`inputs`/`outputs`).
- `write-pou`: support `--kind GVL` and `--kind DUT` for in-place declaration updates preserving `{attribute 'qualified_only'}` and multi-section `VAR_GLOBAL` / `RETAIN` / `PERSISTENT` blocks.
- `index-query --kind tree`: return a compact indented `lines` view tagged by node role (`[device]`, `[app]`, `[PRG/LD]`, `[GVL]`, `[DUT]`, `[task]`) so medium/large project trees stay well within the 9,500 B inline output budget.
- `index-query --kind libraries`: separate project-referenced `projectLibraries` from global repository `libraries` and cap unfiltered repository listings at 40 entries to avoid output budget spills.

## [0.10.0] - 2026-12-15

### Added

- **Batched SoftPLC SIL/FAT Test Runner (`sim-run --suite`, 0 new verbs):**
  - `sim-run` adds `--suite <SPEC>`, `--junit <FILE>`, and `--stop-on-fail`, executing 100–1,000+ chained test cases in a single SoftPLC boot with per-case reset/unforce isolation, automatic trace capture on failure (`autoTraceOnFail`), and CI-ready JUnit XML output.
  - Added `wait-until` polling step (`expected`, `timeoutMs`, `pollMs`, `tolerance`) for deterministic asynchronous PLC assertions.
- **Batch Device Parameters & Modbus TCP Audit (`device-params`, 0 new verbs):**
  - `device-params --set-batch <SPEC>` writes multiple device/parameter assignments in a single headless IDE boot with dry-run preview.
  - `device-params --audit-modbus` (read-only) inventories Modbus TCP/fieldbus devices and flags `MB001` (duplicate IP/Port/UnitID), `MB002` (missing/zero IP), `MB003` (disabled device), `MB004` (timeout out of range), and `MB005` (non-standard port).
- **SCADA Tag Map Contract (`export-doc --format scada-map`, 0 new verbs):**
  - `export-doc --format scada-map --out <FILE>` exports deterministic `codesys-scada-map/v1` JSON uniting GVL, I/O mapping, OPC UA symbols, SCADA type mapping, and industrial tag categories (`alarm`, `command`, `measurement`, `setpoint`, `status`) for direct SCADA ingestion.
- **Deep Ring-0 Offline Extraction & Ring-1 User Management (0 new verbs):**
  - `inspect-archive` decodes the LEB128 string table, validates `.meta` V3 headers, detects project/device User Management offline (never exposing password hashes), and extracts offline ST/GVL/DUT blocks via `--extract-st <DIR>`.
  - `project-info --users` inspects project users and groups via Ring-1 `user_management` without exposing password hashes.
- **Declarative Visu Native-XML Templates & Read-Only Online OPC UA Audit (0 new verbs):**
  - `spec-build` accepts a `"visu"` section generating deterministic CODESYS native XML screens (`label`, `lamp`, `button`, `numeric`, `bar`, `rect` bound to PLC variables) ready for `import-native`.
  - `opcua-config --endpoint <URL> --audit-online` performs a strictly read-only live OPC UA security and exposure audit (`OA001`–`OA005`, safe on live plant PLCs and SoftPLCs without IDE boot).
- **Static QA & Ring-0/Ring-1 Hardening (`PLC018`–`PLC020`, 0 new verbs):**
  - `lint-st --dir <DIR>` supports batch directory linting; `io-map --mapped-only` filters out unmapped parameters; `list-tasks` detects `duplicateCalls` across tasks.
  - Added static QA rules `PLC018` (duplicate POU scheduled across tasks), `PLC019` (loop dead overwrite with named FB-argument guard), and `PLC020` (numeric `0`/`1` assigned to `BOOL`).

### Fixed

- Ring-2 `assert-vars` and `wait-until` now strip IEC typed literal prefixes (`INT#12`, `BOOL#TRUE`, `REAL#3.14`, `WORD#16#FF`) returned by live CODESYS SoftPLCs.
- Ring-1/Ring-2 project authentication now passes credentials exclusively through child process environment variables (`CODESYS_PROJECT_USER` / `CODESYS_PROJECT_PASSWORD`), eliminating duplicate login shadows and ensuring zero plaintext secrets in generated scripts, dry-run previews, or spill files.

## [0.9.0] - 2026-12-15

### Added

- **Ring-0 OOP, Graphical Call-Graph, QA (`PLC014`–`PLC017`), and Offline Impact Analysis (0 new verbs):**
  - `StLinter`, `PlcGraphBuilder`, and `PlcRulesChecker` now extract and inspect `<Method>`, `<Property>` (`Get`/`Set`), and `<Action>` bodies as well as graphical `<block typeName="...">` call nodes inside `<FBD>` / `<LD>` / `<CFC>`.
  - Strengthened `PLC014` (`__ISVALIDREF` guard for `REFERENCE TO` and forbidden `ADR()` on `VAR_TEMP`) and added `PLC015` (physical/memory `%I/%Q/%M` bit-range overlap), `PLC016` (cross-task GVL write race via project snapshot), and `PLC017` (`REAL`/`LREAL` direct equality `=`/`<>`).
  - `index-query` gains `--kind gvls`, `duts`, `unused` (dead/uncalled POUs), and `impact --name <SYMBOL>` (offline blast-radius across POUs and tasks).
- **Offline Error Self-Diagnostics, Verified API Limits & Hardened Batches (0 new verbs):**
  - `kb --error "<msg>"` matching curated `docs/error-map.json` (`F001`–`F022` and CLI errors) with embedded offline fallback, plus canonical `docs/LIMITES.md` documenting verified Altus MT9000 (`4.2.0.0`) and Schneider SoMachine V4.3 (`3.5.3.40`) Scripting API boundaries.
  - `run` / `batch` add `--check` (Ring-0 pre-flight validation of steps, files, and `--profile` without booting the IDE) and `--digest` (compact per-step summary), plus 5 canonical recipes in `batch/` (`0-mapear`, `safe-mutate-and-build`, `fat-softplc`, `as-built-export`, `multi-oem-diff`).
- **Ring-1 Graphical POU Guardrail, Hardware Lifecycle & Task Events (0 new verbs):**
  - `read-pou` detects non-textual POUs (`isGraphical: true`, `implementationLanguage`, warning); `write-pou` refuses destructive overwrites on `LD`/`FBD`/`SFC`/`CFC` (`graphical-pou-unsupported`) unless `--force` is explicitly passed.
  - `device-params` reads/writes `ScriptDriverInfo` (`enable_diagnosis`, `behaviour_for_outputs_on_stop`, `always_update_variables`, `bus_cycle_task_by_name`, `update_ios_while_in_stop`) and adds `--add-device`, `--remove-device`, `--update-device` (with `Elau.Epas5.ConvertExtension.convert` fallback on SoMachine V4.3), and `--install-device` (EDS/GSDML/ESI via `device_repository.import_device`).
  - `configure-task` adds `--event`, `--external-event`, and `--core-binding` with `3.5.3.40` compatibility guards.
- **Ring-1/Ring-2 Secure Env Credentials, OPC UA Security Audit & SoftPLC FAT Steps (0 new verbs):**
  - Environment-based authentication (`CODESYS_PROJ_USER`/`CODESYS_PROJ_PASS` for `ScriptProject.login`, `CODESYS_DEVICE_USER`/`CODESYS_DEVICE_PASS` for `set_default_credentials`, `CODESYS_TRUST_CERT=1` for loopback TLS trust) without ever embedding or logging secrets.
  - `opcua-config --audit-security` (read-only) emits structured `securityAudit` highlighting `enable_direct_io_access` and `ReadWrite` exposed symbols.
  - `sim-run` adds loopback-guarded FAT steps: `unforce-vars`, `wait-ms`, `assert-vars`, `download-file`, `upload-file`, and `reset-origin`.
- **Native `.NET 8` OPC UA Client (< 100 ms, zero IDE boot, loopback-guarded, 0 new verbs):**
  - Added `OPCFoundation.NetStandard.Opc.Ua.Client` (`1.5.374.158`, JIT-isolated inside the native OPC UA client module so Ring-0 verbs never load OPC UA assemblies).
  - `opcua-config --endpoint opc.tcp://...` supports direct `--ua-info`, `--browse <NODE>`, `--read <NODES>`, and loopback-guarded `--write <NODE=VAL> --apply` without requiring `--project` or booting the IDE.
- **Stress-100 P1 Productivity Wave (0 new verbs):**
  - `gen-dut` & `spec-build` support `--kind UNION`, complex IEC types (`ARRAY`, `POINTER TO`, `REFERENCE TO`, `STRING(N)`), and `--attributes` pragmas.
  - `check-st-refactor` supports qualified `FB.pin` / `GVL.var` / `DUT.field` impact analysis and `--out-steps <FILE>` batch plan generation.
  - `export-doc --index` enriches Markdown As-Built documentation with I/O Mapping, Device Parameters, TextLists, Recipes, and OPC UA sections; `io-map --check-overlap` performs Ring-0 CSV `%I/%Q/%M` bit-range collision checks.
  - `manage-object` adds `--accessor get|set` for `PROPERTY`, `Parent.Member` addressing, `--kind transition`, and SoMachine `3.5.3.40` `PersistentVars` OEM diagnostics.
  - `lib-manage` adds `--op set-props` (`--namespace`, `--qualified-only`), `add`, and `remove`; `project-info` adds `--namespace` and `--compiler-version`; `textlist` and `recipe` add `--op create`.
- **Offline Visu Visual Previewer (`VISUAL-PREVIEW-STANDARD.md`):**
  - Added `scripts/visu-preview.py`, `scripts/test-visu-preview.py` (`7/7` PASS), and `docs/examples/visu-sample.xml` supporting CODESYS native Visu XML + JSON specs, 5 canonical views (`operator`, `audit`, `wiring`, `events`, `states`), smart single-vs-batch `--views` defaults, geometric/binding audits (`collisions`, `outOfBounds`, `textClips`, `unwiredInputs`), `--find`, `--focus`, `--ruler`, `--diff`, and self-describing JSON (`availableViews`, contextual `hints`).

### Fixed

- `KbEngine.ResolveDocsRoot` now prefers the local repo checkout over global `CODESYS_CLI_HOME` so local docs and error maps are never masked.

## [0.8.0] - 2026-12-15

### Added

- Ring-0 `changelog` verb (`--since`, `--search`, `--verb`, `--max`, `--full`) over `CHANGELOG.md`, plus `possiblyFixed` hints in `feedback --file` and the `Built outside the CLI` section in `feedback --draft`.
- Schneider Electric SoMachine V4.3 (`Central.exe` dynamic profiles, `Tools/SoftSPS`, `Tools/Gateway`) discovery, native `Elau.Epas5` `PouExtension` / `DevicePropertiesExtension` / `LibraryConfigurationExtension` support, and full live Ring-1/Ring-2 E2E parity alongside Altus MT9000 (`4.2.0.0`).
- 10 new engineering & knowledge verbs (`53` total verbs):
  - `kb`: offline search & reader for CLI docs (`SKILL.md`, `AGENTS.md`, `docs/`) and installed OEM Scripting API stubs (`.pyi`) + Online Help manuals (`.chm`) via `--oem`.
  - `project-info`: inspect/update project metadata (`title`, `version`, `author`, `company`, `description`, `released`, `defines`), extract `.projectarchive` (`--open-archive`), build `.compiled-library` (`--compile-library`), generate offline boot applications (`--boot-app`), and `--clean-all`.
  - `device-params`: inspect/update device and fieldbus parameters across MT9000 (`device_parameters`/`connectors`/`driver_info`) and SoMachine V4.3 (`get_all_parameters`/`set_parameter`), toggle `--enable`/`--disable`, and query `--list-repo`.
  - `manage-object`: CRUD for GVLs, DUTs, Interfaces, PersistentVars, OOP Members (Method/Action/Property), Folders, `rename`, `move`, `remove`, and `build-props`.
  - `lib-manage`: audit placeholders and invalid mappings, redirect placeholders, auto-map/download missing libraries, and install `.library` packages.
  - `textlist`: inspect, export/import CSV translations, add languages, and clean unused IDs in HMI TextLists.
  - `recipe`: inspect Recipe Manager definitions and update recipe values.
  - `diff-project`: native binary `.project` comparison (`compare_to`) across MT9000 and SoMachine V4.3.
  - `imagepool`: list, audit broken file links (`--op audit`), create, add, and remove HMI ImagePool items.
  - `trace`: inspect, configure, and loopback-guarded SoftPLC capture (`.csv`/`.txt`/`.trace`) of PLC Traces.
- `help --json --ring 0|1|2` ring-filtered catalog support while keeping full 53-verb `help --json` within the `8,500 B` inline budget.
- Concurrency, safety, and operational hardening: per-`.project` named `Mutex` lock, `Ctrl+C` headless IDE process-tree cleanup, `--stop-on-error` for `run`/`batch`, Ring-0 `--profile` pre-flight validation, `CODESYS_IDE_ROOT`/`CODESYS_IDE_EXE` discovery with 5-minute TTL cache and non-OEM skip-list, `OutputBudget` spill 24 h / 100-file TTL pruning, `diag` PATH-shadow / active-IDE / PlugInCache checks, and dual-OEM live smoke regression (`live-smoke-dual-oem`).
- Ring-2 upgrades: `sim-run` adds `force-vars`, `unforce-all`, `list-forced`, `boot-app`, and `list-files` (all under `LoopbackGuard`); `opcua-config` adds `--list-symbols`, `--expose`, `--hide`, `--direct-io`, and `--filter`.
- Ring-0 QA expansion: 4 new static rules (`PLC011` write to `VAR_INPUT`, `PLC012` `FOR` loop counter mutation, `PLC013` empty control-flow branch, `PLC014` unchecked `POINTER TO` dereference) plus UTF-8 BOM and recursive TC6 `<pointer>`/`<reference>`/`<array>` XML hardening across all Ring-0 parsers.

### Fixed

- Legacy ScriptEngine `3.5.3.40` compatibility across `export-plcopen`, `import-plcopen`, `list-tasks`, `configure-task`, `read-pou`, `write-pou`, `io-map`, `save-archive` (`F018`), `index-sync` (`export-snapshot`), `manage-object create-gvl` (`F021`), `lib-manage` (`F022`), and `opcua-config` (`F020`).
- `manage-object --op build-props` safely checks `*_is_valid` guards on MT9000 `build_properties` (`F019`).
- Ring-2 `sim-run --target simulation` resolves the active application's hosting PLC device (`app.parent`) before enabling simulation mode (`F017`).
- Modularized headless Ring-1 IronPython script builder for multi-OEM maintainability.
- Eliminated O(N²) regex backtracking during feedback redaction on large reports and derived CLI version directly from assembly metadata.

## [0.7.0] - 2026-12-11

### Added

- Ring-0 deterministic `export-doc` Markdown report verb over PLCopen XML/ST and cached index snapshots (`--out`, `<= 9.5 KB` inline; `42` verbs).

## [0.6.2] - 2026-12-08

### Fixed

- Safe self-update when invoked via the native `codesys.exe` shim (renames running shim to `codesys.exe.old` during clean replace and cleans it up automatically).
- Commercial packages now ship `package-manifest.json`; `init.ps1` and `cli-update.ps1` automatically prune orphan files and stale scripts from older versions while preserving `codesys.lic`, `workspace/`, and `proj/`.

## [0.6.1] - 2026-12-07

### Security
- Hardened commercial builds (`Codesys.Core.dll`, `codesys.dll`, and the `scripts/codesys.exe` shim) with multi-module IL obfuscation, scrambled and modulus-pinned RSA public key tables (zero embedded XML key resources or debug symbols), 5-stage runtime capability sealing, and cryptographic string-vault entanglement.

## [0.6.0] - 2026-12-06

### Added

- `uninstall.cmd` next to `install.cmd`: double-click, preview, confirm; keeps the folder and the license file.
- The installers (`install.cmd`, `irm | iex`, `install-from-zip.ps1`) keep the window open until Enter, so the result can be read.

### Fixed

- `feedback` redacts bare tokens.

## [0.5.1] - 2026-12-05

### Security
- Perpetual license activation now sends the signed license file, and the server binds only a verified grant. Trial activation is unchanged.
- Security: the updater refuses a package when no expected SHA-256 is available.
- Licensing: clock rollback, activation-date and receipt I/O handling hardened.
- Fix: numeric arguments keep the decimal point under comma-decimal locales.

## [0.5.0] - 2026-12-05

### Added
- Native `codesys.exe` shim.
- `feedback --draft` builds a friction report from local telemetry.

### Changed
- Installer, updater, init, support and uninstall scripts now share one common engine.
- Inline JSON output size now adapts to the calling host; larger payloads spill to a file.
- Installer and updater verify and register the CLI folders on the user PATH (no UAC).

## [0.4.1] - 2026-12-04

### Changed
- `codesys feedback`: when the user asks to send feedback, that request is the approval. The agent runs `--apply` directly, with no preview and no second confirmation (docs, skill and template).

## [0.4.0] - 2026-12-03

### Added (41 Verbs, Declarative Spec Compiler, Static QA, Cached Index & Ring-1 Engineering)
- **AI Ergonomics & Telemetry:**
  - `OutputBudget`: enforces 8,500 B inline `v2` JSON envelope budget with automatic spill to `%TEMP%\codesys-cli\spill\` plus `--out-file FILE` and `--full-output` global flags.
  - `help --json` & `help <verb> --schema`: machine-readable verb catalog and per-verb option/payload schemas (including runnable `spec-build` template/instance examples).
  - `batch`: single-boot alias for `run --steps`.
  - `feedback --file F [--apply]`: redacted friction report preview and submission (`references/feedback-template.md`, EULA §7.8).
- **Declarative Spec Compiler & Graph Extraction:**
  - `spec-build --spec F [--out FILE] [--out-steps FILE] [--strict] [--apply]`: compiles `codesys-app/v1` JSON/JSONC specs (DUTs, Interfaces, GVLs, POUs, OOP Methods/Actions/Properties, and parameterized `templates`/`instances` replication with `{{key}}` expansion) into multi-object TC6 PLCopen XML bundles and Ring-1 `steps.json`.
  - `graph-plcopen --file F [--pou NAME] [--format json|mermaid]`: builds POU call graphs (roots, orphans, cycles) and extracts `CASE` state-machine transitions.
- **Industrial Static QA & Cached Project Index:**
  - `rules-check [--file F] [--project P] [--profile all|safety|scan|iec] [--strict]`: enforces deterministic IEC 61131-3 static rules `PLC001`–`PLC010` offline on `.st`, PLCopen XML, or cached project snapshots.
  - `index-sync --project P [--force]` & `index-query --project P [--kind summary|tree|pous|tasks|devices|libraries|pou]`: SHA-256 cached project snapshots for sub-second offline queries without booting the IDE.
- **Extended Ring-1 Headless Engineering:**
  - New verbs: `list-tasks`, `configure-task`, `list-devices`, `io-map`, `read-pou`, and `write-pou`, plus `ensure-app` (greenfield Device/Application bootstrapping), `set-sim-mode`, and `export-snapshot` batch actions, Application-scoped `import-plcopen`, and compiler-category `compile` diagnostics.
- **Verification:**
  - Verified `41/41` verbs in live field benchmark against Altus `MT9000` (`0` failures, `0` payloads > 9,500 B, `0` orphan processes) and greenfield `spec-build` → `compile` build (`0` errors).

## [0.3.0] - 2026-12-02

### Added (Commercial Licensing, Packaging & Docs)
- Commercial licensing engine: RSA-3072 SHA-256 license verification (`codesys.lic`, `product=codesys-cli`), machine/board fingerprinting, online v1 activation (`/codesys-cli/activate`) with signed local receipt (`%LOCALAPPDATA%\codesys-cli\activation.json`), and DPAPI-protected `LastSeen` anti-rollback witnesses.
- `COMMERCIAL` conditional compilation (`-p:Commercial=true` / `-c Commercial`) embedding public key tables and `BuildDate` metadata; the CLI entry point enforces the license gate on commercial builds while keeping `diag`, `version`, `help`, `init`, and `license` accessible.
- New Ring-0 read-only `license` verb (`codesys license`) and `machineId` (plus `license` in commercial builds) in `codesys diag`.
- Offline license test suite covering RSA-3072 verification, named/trial/perpetual grants, clock rollback, DPAPI witnesses, malformed/wrong-product refusal, and `license` verb invariants.
- Commercial packaging, install, update, uninstall, and release scripts: `scripts/license-issue.ps1`, `scripts/pack.ps1`, `scripts/pack-commercial.txt`, `scripts/release.config.json`, `scripts/release.ps1`, `scripts/install-from-zip.ps1`, `scripts/uninstall.ps1`, `scripts/init.ps1`, `scripts/codesys-update.ps1`, and `scripts/friction.ps1`.
- Commercial documentation: `docs/comercial/EULA.md` (v2026-12.1), `docs/comercial/README.md`, `docs/comercial/INSTALL.md`, `docs/comercial/ACTIVATION.md`, `docs/comercial/install.cmd`, and `docs/PRODUCT.md`.

## [0.2.0] - 2026-12-02

### Added (Phase 1 — Ring 0 Complete)
- `diff-plcopen --left F1 --right F2 [--ignore-comments]`: semantic diff of PLCopen XML TC6 POUs, GVLs, DUTs, variables, and ST bodies.
- `gen-pou`, `gen-gvl`, `gen-dut`: TC6 PLCopen XML generators with dry-run by default and explicit `--apply`.
- `lint-st --file F [--strict] [--xref]`: IEC 61131-3 ST linter (rules `ST001`–`ST006`), cyclomatic complexity, and variable/call cross-references for `.st` and PLCopen `.xml`.
- `check-st-refactor --file F --symbol OLD [--to NEW] [--kind var|pou]`: symbol occurrence roles, IEC identifier validation, and collision analysis.
- `inspect-archive --file F [--entries]`: pure `.NET 8` offline inspector for `.projectarchive`, `.library`, and `.zip` containers.
- `init [--dir DIR] [--apply]`: zero-UAC user-space `codesys.cmd` shim installer.

### Added (Phase 2 & 2.5 — Ring 1 Headless IDE Scripting)
- Single-boot IronPython 2.7 driver for `MT9000.exe` / `CODESYS.exe` (`--profile="<name>" --noUI --runscript=...`).
- Verbs: `run --steps` (inline JSON or `@file.json`), `tree`, `export-plcopen`, `import-plcopen`, `compile`, `save`, `export-native`, `import-native`, `save-archive`, `list-libraries`.
- Live-verified single-boot E2E on `Altus MT9000 4.0.0` (`Mastertool X 4.0.0.27`, ~10 s per single-boot pipeline).

### Added (Phase 3 — Ring 2 SoftPLC & OPC UA)
- `LoopbackGuard`: strict pre-flight guard refusing all physical PLC IP addresses and remote hostnames with exit 2 (`loopback-guard-refused`).
- `SoftPlcInspector` & `sim-status [--port N]`: fast (< 500 ms) local Windows service and loopback port (`1217`, `4840`) diagnostics with locale-independent `sc.exe` parsing (`F003`).
- `sim-run` & `opcua-config`: loopback-guarded simulation runner and OPC UA `SymbolConfiguration` management.

### Added (Governance & AI Ergonomics)
- Internal friction ledger (`F001`–`F003`) and continuous improvement loop documentation.
- Golden batch pipelines in `batch/audit-project.json` and `batch/sim-smoke.json`.

## [0.1.0] - Phase 0 Bootstrap
- Initialized `.NET 8.0` solution with `Codesys.Core`, `Codesys.Cli` (`codesys`), and `Codesys.Tests`.
- Added Ring-0 core (`Envelope`, `EnvDiscovery`, `Diag`, `VerbSearch`, `PlcOpenXml`, `Help`), CLI wrapper, verb reference generator, rebuild pipeline, and documentation contract/scrub checks.
