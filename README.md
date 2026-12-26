# Sintaxe do wrapper build-and-test

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `ps-build-wrapper-syntax`
- **Purpose:** Smoke/static check do arquivo PowerShell que coordena restore, build e testes da solução.
- **What it checks:** O parser PowerShell consegue analisar o wrapper que chama dotnet restore, build e test, ou retorna erros de sintaxe com status não zero.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Build-And-Test.ps1`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Build-And-Test.ps1)

## Test evidence

- No dedicated test file; this consumer runs the source-script syntax validator.

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: ps-build-wrapper-syntax` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && pwsh -NoLogo -NoProfile -Command '$t=$null;$e=$null;[System.Management.Automation.Language.Parser]::ParseFile((Resolve-Path "powershell/Build-And-Test.ps1").Path,[ref]$t,[ref]$e)>$null;if($e.Count){$e;exit 1}'
```

## Limitations

- Não há teste dedicado desse wrapper na árvore examinada; é verificação de sintaxe, não executa os comandos .NET nem valida seu resultado.
- Requer PowerShell 7 (`pwsh`); não requer módulo externo.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
