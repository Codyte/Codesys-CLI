[English](README.md) · Português (Brasil)

# CODESYS-CLI — IA para CODESYS V3.5 e IDEs OEM de CLP direto do seu agente
[![Versão](https://img.shields.io/badge/versão-v0.4.0-0a6f94)](https://startautomation.com.br/codesys-cli/)
[![Código](https://img.shields.io/badge/código-proprietário-07131d)](LICENSE)
[![Plataforma](https://img.shields.io/badge/plataforma-Windows%20x64-0e7a5f)](https://startautomation.com.br/codesys-cli/)
[![Avaliação](https://img.shields.io/badge/teste-14%20dias%20grátis-0a7f3f)](https://startautomation.com.br/codesys-cli/#teste)

> **Não é um servidor MCP.** O CODESYS-CLI é uma linha de comando: qualquer agente de IA que executa comandos no terminal (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) chama o `codesys` e lê JSON estrito de volta. [CLI vs MCP vs IA do fabricante, comparados](https://startautomation.com.br/codesys-cli/ia-e-mcp/).

**Automação por linha de comando para CODESYS V3.5 e distribuições OEM no Windows.**

O `codesys` expõe **41 verbos JSON** em **3 anéis de execução** — compilação declarativa de aplicação (`spec-build`), extração de grafos e máquinas de estado `CASE` (`graph-plcopen`), auditoria estática industrial (`rules-check` com regras `PLC001`–`PLC010`), índice de projeto em cache SHA-256 (`index-sync`/`index-query`), análise/diff/geração offline de PLCopen XML, linter e refatoração em Structured Text, inspeção de `.projectarchive` e envio redigido de `feedback` (Anel 0), automação headless da IDE em boot único via `CODESYS.exe` ou IDEs OEM como Altus MT9000 / MasterTool IEC XE, Schneider Electric EcoStruxure Machine Expert, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze e Bosch Rexroth com gestão de tarefas, dispositivos, I/O, POUs e bootstrap greenfield `ensure-app` (Anel 1), e simulação em SoftPLC local e configuração OPC UA protegidos pelo `LoopbackGuard` (Anel 2). Todo verbo de escrita opera em prévia (*dry-run*) até receber `--apply`, zero DLLs proprietárias do CODESYS ou de OEMs são redistribuídas, e seus projetos de CLP nunca saem da sua estação.

> Produto comercial independente da **START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`). Sem afiliação, autorização ou endosso da CODESYS GmbH ou de fabricantes OEM.

## Por que 3 Anéis de Execução?

| Anel | Motor | Abre a IDE CODESYS? | Melhor para |
|---|---|---|---|
| **Anel 0** | Engine .NET 8 pura para PLCopen XML, ST e arquivos | **Não** (funciona até sem CODESYS instalado, < 100 ms) | `spec-build`, `graph-plcopen`, `rules-check`, `index-sync`, `index-query`, `parse-plcopen`, `diff-plcopen`, `gen-pou`, `gen-gvl`, `gen-dut`, `lint-st`, `check-st-refactor`, `inspect-archive`, `help --json`, `help --schema`, `feedback`, `diag`, `env` |
| **Anel 1** | Scripting headless em boot único (`--noUI --runscript=...`) | **Sim** (um boot por lote via `batch` / `run --steps`) | `batch`, `run`, `tree`, `export-plcopen`, `import-plcopen`, `compile`, `save`, `export-native`, `import-native`, `save-archive`, `list-libraries`, `list-tasks`, `configure-task`, `list-devices`, `io-map`, `read-pou`, `write-pou` |
| **Anel 2** | SoftPLC local e OPC UA (com `LoopbackGuard`) | **Apenas loopback local** (IPs de CLP físico são recusados) | `sim-status`, `sim-run`, `opcua-config` |

## Instalação Rápida (Windows x64, sem UAC)

1. Peça uma **avaliação gratuita de 14 dias** ou adquira a licença perpétua em [startautomation.com.br/codesys-cli/](https://startautomation.com.br/codesys-cli/).
2. Execute o instalador no PowerShell (baixa o pacote, confere o SHA-256 e instala o `codesys` no PATH do usuário sem UAC):

```powershell
irm https://startautomation.com.br/codesys-cli/install.ps1 | iex
```

3. Coloque seu arquivo `codesys.lic` na pasta de instalação (ou defina `CODESYS_LICENSE`) e valide:

```powershell
codesys diag --brief
codesys env
codesys help --search "plcopen"
```

## Referência Completa de Verbos

Consulte [docs/VERBS.md](docs/VERBS.md) para os **41 verbos**, opções e códigos de saída (`0` sucesso, `1` erro de execução, `2` erro de uso/guarda, `3` erro de E/S).

## Documentação Técnica

- [docs/VERBS.md](docs/VERBS.md) — Referência completa de verbos da CLI, opções e códigos de saída
- [docs/INSTALL.md](docs/INSTALL.md) — Instalação, pré-requisitos e configuração do ambiente
- [docs/BATCH.md](docs/BATCH.md) — Exemplos de pipelines `batch` em boot único e esquemas de passos
- [docs/AGENTS.md](docs/AGENTS.md) — Manual operacional e invariantes de segurança para agentes de IA
- [docs/SKILL.md](docs/SKILL.md) — Referência da skill e guia rápido de fluxos de trabalho
- [docs/EULA.md](docs/EULA.md) — Contrato de Licença de Usuário Final (EULA)
- [CHANGELOG.md](CHANGELOG.md) — Histórico de versões e notas de lançamento

## Suporte e Licenciamento Comercial

- Página do produto e teste de 14 dias: [startautomation.com.br/codesys-cli/](https://startautomation.com.br/codesys-cli/)
- Comprar licença perpétua: [startautomation.com.br/codesys-cli/comprar](https://startautomation.com.br/codesys-cli/comprar)
- Contrato de licença (EULA): [startautomation.com.br/codesys-cli/eula](https://startautomation.com.br/codesys-cli/eula)
- Política de segurança: [SECURITY.md](SECURITY.md)
- Ecossistema de IA para automação: [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — lista curada de skills para agentes de IA, CLIs determinísticas, bridges MCP e gateways de protocolo para CLP, IHM e automação industrial
- Contato: `contato@startautomation.com.br`
