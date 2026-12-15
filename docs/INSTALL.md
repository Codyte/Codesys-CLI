<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L17     768B  CODESYS-CLI commercial edition: installation runbook for the AI agent -->
<!--   L28     996B  Rules -->
<!--   L44     626B  1. Location -->
<!--   L60     551B  2. Unblock the download -->
<!--   L73     552B  3. Prerequisites -->
<!--   L86     258B  4. Diagnose (read-only) -->
<!--   L95     297B  5. Install -->
<!--   L107    1.5K  6. License -->
<!--   L138    378B  7. Verify the installation -->
<!--   L148    185B  8. Smoke test -->
<!--   L157    258B  9. Update -->
<!--   L166    713B  10. Uninstall -->
<!-- ======================= END NAV INDEX ======================= -->

# CODESYS-CLI commercial edition: installation runbook for the AI agent

You are the AI agent on the buyer's machine. Run this runbook top to bottom. **Do every step that
works. Stop only at a step that needs a human or fails, say exactly what is needed, and resume from
that step when it is done.** Never ask the user to do something you can run yourself.

**Zero-friction user-space install:** CODESYS-CLI requires **zero UAC / administrator elevation** and
**zero scheduled tasks**. A **single `.NET 8` CLI** provides Ring 0 (pure offline PLCopen XML / ST /
archive engine, works even without CODESYS installed), Ring 1 (single-boot headless IDE scripting against
the user's licensed CODESYS V3.5 or OEM IDE), and Ring 2 (loopback-guarded SoftPLC & OPC UA tools).

## Rules

- **Converge, do not track.** Every step has a *done when* check. Run the check first; if it holds,
  skip the step. After any interruption, restart at step 1: finished steps cost one command each.
- Reply to the user in their language. Keep commands, paths and error text verbatim.
- Do not install third-party software (such as `pwsh` or `.NET 8`) without telling the user first and getting a yes.
- Never run `--apply` on production `.project` files during installation.
- Never edit, patch, rename, or re-sign `codesys.exe`, `Codesys.Core.dll`, `codesys.build.json`, or `codesys.lic`.
  A refused file means a wrong package or license: report it, do not work around it.
- Run `codesys` through the shim (`scripts\codesys.ps1`, `scripts\codesys.cmd`, or `codesys` on User PATH).
- Report problems to the vendor, never to any public issue tracker.

**Vendor:** START Automação Industrial Ltda, `carlos@startautomation.com.br`.

`$repo` below is the folder that contains this file.

## 1. Location

First, compare the zip's SHA-256 hash (`(Get-FileHash <zip> -Algorithm SHA256).Hash`) with the hash
provided by the vendor. If they differ, stop and tell the user the file is corrupt or not the original.

*Done when:* `$repo` is under `%USERPROFILE%\.agents\skills\codesys-cli`.

```powershell
$repo = '<folder holding this INSTALL.md>'
Test-Path "$repo\scripts\init.ps1"          # must be True
```

If the folder sits elsewhere (Downloads, Desktop), propose moving it to
`$HOME\.agents\skills\codesys-cli`, and move it only after the user agrees. Never overwrite an existing
folder of that name; ask first.

## 2. Unblock the download

**Installed with the one-line bootstrap?** `irm https://startautomation.com.br/codesys-cli/install.ps1 | iex`
already verified the hash, cleared the download mark on the zip, extracted to
`$HOME\.agents\skills\codesys-cli`, and ran step 5. Skip to step 4 to read the gates, then step 6.
The user double-clicked `install.cmd` instead? Same result (`scripts\install-from-zip.ps1`).

If extracted manually from a browser download, clear `Zone.Identifier`:

```powershell
Get-ChildItem $repo -Recurse -File | Unblock-File
```

## 3. Prerequisites

*Done when:* PowerShell 7 and .NET 8 Runtime are available on 64-bit Windows 10/11.

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.Major'    # 7 or higher
dotnet --list-runtimes | Select-String 'Microsoft.NETCore.App 8.'
```

- **No `pwsh`:** offer `winget install --id Microsoft.PowerShell`. Needs the user's yes.
- **No .NET 8 Runtime:** offer `winget install --id Microsoft.DotNet.Runtime.8`. Needs the user's yes.
- **CODESYS / OEM IDE (Ring 1 / Ring 2):** Ring 0 works even with no CODESYS IDE installed.

## 4. Diagnose (read-only)

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json
```

Read the JSON by field name: `ok`, `nextAction`, and the first `gates[]` entry with `applicable=true` and
`ok=false`. Exit 1 still prints valid JSON.

## 5. Install

*Done when:* `init.ps1 -Check -Json` returns `"ok": true`.

No UAC prompt will appear. Everything runs strictly in user space:

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1"
```

Run step 4 again to confirm `"ok": true`. `init.ps1` is idempotent and safe to re-run.

## 6. License

*Done when:* `codesys license` reports `status` equal to `valid`.

- **14-day free trial (`codesys.lic`):** requested at `https://startautomation.com.br/codesys-cli/` with a
  verified corporate email. The first gated verb activates it on this machine for **14 days**.
- **Perpetual license (`codesys.lic`):** a paid license **never expires**; it activates online once, then
  needs no network (`activation: server`). Hardware replacement reissue is free up to twice per license year:
  email `machineId` from `codesys license` to `carlos@startautomation.com.br`.

**A `machine=any` licence (trial or paid) is activated online once, then runs fully offline.** The install
or the first gated verb sends one HTTPS `POST` to `https://startautomation.com.br/codesys-cli/activate`:

```json
{ "v": 1, "machineId": "0123456789ABCDEF", "serial": "<licence serial>", "nonce": "<32 hex>", "board": "<16 hex>", "kind": "trial" }
```

`board` is a hash of the mainboard UUID and `kind` is `trial` or `perpetual`. That is the whole request: no
file name, path, user name, hostname, or PLC project content. The signed answer is stored in
`%LOCALAPPDATA%\codesys-cli\activation.json`; while it is valid nothing else is sent. A trial asks again only
if its clock record is lost. Without one successful activation nothing runs. A licence issued for a listed
machine id never makes a network call.

Check status:

```powershell
& "$repo\scripts\codesys.ps1" license
```

Place `codesys.lic` unchanged in `$repo` (or set `CODESYS_LICENSE` to its full path).

## 7. Verify the installation

*Done when:* all three commands succeed and `codesys license` shows `status: valid`.

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json     # "ok": true
& "$repo\scripts\codesys.ps1" license                            # status: valid
& "$repo\scripts\codesys.ps1" diag --brief --redact              # Ring 0 preflight
```

## 8. Smoke test

Run Ring-0 offline verification (requires no CODESYS IDE):

```powershell
& "$repo\scripts\codesys.ps1" env
& "$repo\scripts\codesys.ps1" help --search "plcopen"
```

## 9. Update

```powershell
codesys update --check          # preview available version
codesys update --apply          # verify SHA-256, update files, preserve codesys.lic/workspace
```

For offline stations: `codesys update --file <path-to-zip> --apply`.

## 10. Uninstall

No terminal: double-click `uninstall.cmd` (next to `install.cmd`). It shows what will go, asks `S/N`, then runs the `-Apply` below. The folder and the license file stay, so `install.cmd` later finds the license in place.

```powershell
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1"          # dry-run preview
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1" -Apply   # user-space cleanup, zero UAC
```

Removes User `PATH` entry, `CODESYS_CLI_HOME`, skill junctions pointing here, and `workspace\telemetry.tsv`
(unless `-KeepLogs`). Preserves the installation folder, `codesys.lic`, and the license clock witnesses
(`HKCU:\Software\codesys-cli`, `%LOCALAPPDATA%\codesys-cli\lastseen`).
