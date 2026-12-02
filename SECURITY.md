# Security Policy

## Scope

This repository (`Codyte/Codesys-CLI`) is the **public showcase and documentation repository** for
**CODESYS-CLI**, a proprietary commercial product by **START Automação Industrial Ltda**
(CNPJ `67.756.261/0001-07`). Source code is private and is not hosted here.

This policy covers security issues affecting:

- Public documentation and distribution links published in this repository;
- The commercial CODESYS-CLI Windows x64 binary package (`codesys.exe`, `scripts/codesys.ps1`,
  installers, and update mechanisms);
- License verification and the activation endpoint at `startautomation.com.br`.

## Trust Boundaries

The following behaviors are explicit security and safety boundaries in CODESYS-CLI. Any verified
bypass of these boundaries is treated as a security vulnerability:

1. **Dry-run default on every write verb:** No write verb may mutate a `.project` file or write a
   file on disk unless `--apply` is explicitly passed.
2. **Loopback / simulation guard (Ring 2):** Online simulation verbs (`sim-run`, etc.) refuse
   physical PLC IP addresses and non-loopback targets with exit code 2 (`LoopbackGuard`).
3. **Zero third-party IDE redistribution:** No CODESYS GmbH, 3S, or OEM IDE binaries/DLLs are ever
   bundled in the commercial package.
4. **Offline-first privacy:** PLC projects and Structured Text source never leave the user's
   workstation. Only one-time license activation communicates with `startautomation.com.br`.

## Reporting a Vulnerability

Please report security issues privately to `contato@startautomation.com.br` (or
`carlos@startautomation.com.br`) with steps to reproduce. Do not open public GitHub issues for
undisclosed vulnerabilities.
