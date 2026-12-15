# Receitas Canônicas `batch/`

Receitas JSON prontas para execução em **boot único** (`batch`/`run` no Ring 1 ou `sim-run` no Ring 2), evitando múltiplos boots da IDE (~10–25 s cada) e garantindo pré-validação Ring 0 com `--check` e saída compacta com `--digest`.

## Pré-validação e Saída Compacta

```powershell
# Valida steps, arquivos referenciados e --profile em Ring 0 (< 50 ms, sem abrir a IDE)
codesys batch --project Demo.project --steps @batch/0-mapear.json --check

# Executa em boot único com resumo compacto { step, action, ok, summary } por passo
codesys batch --project Demo.project --steps @batch/0-mapear.json --digest
```

## Catálogo de Receitas

| Receita | Verbo | Modo | Objetivo |
|---|---|---|---|
| `batch/0-mapear.json` | `batch` | Read-only (sem `--apply`) | Raio-X completo em 1 boot: `project-info`, `tree`, `list-devices`, `list-tasks`, `list-libraries`, `inspect-io` |
| `batch/safe-mutate-and-build.json` | `batch` | Escrita (`--stop-on-error --apply`) | Backup inicial (`save` -> `backup-before-mutate.project`), `import-plcopen` (`bundle.xml`), `compile` (`rebuild`) e `save` final apenas se o build passar |
| `batch/fat-softplc.json` | `sim-run` | Ring 2 (`--target simulation --apply`) | Ciclo FAT no SoftPLC local sob `LoopbackGuard`: `login`, `state`, `start`, `read-vars`, `stop`, `logout` |
| `batch/as-built-export.json` | `batch` | Escrita (`--apply`) | Pacote As-Built: `project-info`, `export-plcopen`, `export-io` (CSV) e `save-archive` (`.projectarchive`) |
| `batch/multi-oem-diff.json` | `batch` | Read-only (`compile` + leitura) | Baseline portátil Altus MT9000 / Schneider SoMachine V4.3 (`project-info`, `compile`, `list-libraries`) para comparar antes/depois entre OEMs |
| `batch/audit-project.json` | `batch` | Read-only | Auditoria rápida de projeto (`tree`, `list-libraries`, `list-devices`, `list-tasks`, `inspect-io`, `compile`) |
| `batch/sim-smoke.json` | `sim-run` | Ring 2 (`--target simulation --apply`) | Smoke mínimo de simulação (`login`, `state`, `logout`) |

## Exemplos de Uso

```powershell
# 1. Raio-X read-only em boot único (MT9000 ou SoMachine V4.3)
codesys batch --project path/to/Demo.project --steps @batch/0-mapear.json --digest

# 2. Mutação segura com backup prévio e rollback lógico via --stop-on-error
codesys batch --project path/to/Demo.project --steps @batch/safe-mutate-and-build.json --stop-on-error --apply

# 3. FAT automatizado no SoftPLC local (SoMachine V4.3 Tools\SoftSPS ou CODESYS Control Win V3)
codesys sim-run --project path/to/Demo.project --target simulation --steps @batch/fat-softplc.json --apply

# 4. Exportação As-Built (nota: export-io CSV e --comment no archive degradam no SoMachine 3.5.3.40 — ver docs/LIMITES.md)
codesys batch --project path/to/Demo.project --steps @batch/as-built-export.json --apply

# 5. Baseline comparativo multi-OEM (MT9000 e SoMachine Central.exe)
codesys batch --project path/to/Demo.project --steps @batch/multi-oem-diff.json --digest
```
