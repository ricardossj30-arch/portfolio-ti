# Projeto 4 — Diagnóstico Avançado do Windows

Diagnóstico técnico não destrutivo realizado em um notebook com Windows 11 Pro via Windows PowerShell 5.1, com foco em inventário, consumo de recursos, serviços essenciais, armazenamento, logs de eventos e integridade do sistema.

📄 **Relatório completo:** [Projeto 4 - Diagnóstico Avançado do Windows.pdf](./Projeto%204%20-%20Diagn%C3%B3stico%20Avan%C3%A7ado%20do%20Windows.pdf)

## Ambiente analisado
- **Sistema operacional:** Windows 11 Pro (64 bits, build `26300`; rótulo legado `Windows 10 Pro` / versão `2009` retornado pelo `Get-ComputerInfo`)
- **Equipamento:** LENOVO, modelo `83MM`
- **Hardware:** 8 GB de RAM | SSD NVMe `SAMSUNG MZAL4256HBJD-00BL2` (238,5 GB)
- **Ferramenta:** Windows PowerShell `5.1.26100.9711`
- **Data da coleta:** 25/12/2026

## Etapas executadas (somente leitura)
1. Validação do ambiente PowerShell (`Get-Date`, `$PSVersionTable`)
2. Inventário básico do sistema (`Get-ComputerInfo`)
3. Análise de processos e consumo de RAM/CPU (`Get-Process`)
4. Verificação de serviços essenciais (`Get-Service`)
5. Estado reportado do SSD NVMe e espaço no volume `C:` (`Get-PhysicalDisk`, `Get-Volume`)
6. Consulta de erros e avisos recentes nos logs (`Get-WinEvent`)
7. Verificação de integridade da imagem e arquivos do sistema (`DISM /CheckHealth`, `sfc /verifyonly`, `findstr` no `CBS.log`)

## Principais resultados
- **Serviços:** `Dhcp`, `Dnscache`, `Spooler`, `WinDefend` e `WlanSvc` ativos (`Automatic`); `wuauserv` parado (`Manual`, comportamento esperado).
- **Armazenamento:** `Healthy` / `OK` reportado pelo `Get-PhysicalDisk`, com `139,9 GB` livres de `237,6 GB` no volume `C:` (~58,9%).
- **Logs de eventos:** 9 erros cíclicos `DistributedCOM` ID `10029` (intervalo de 4 min e 1 s), compatíveis com timeout entre `AppCaptureShell` e `BcastDVRUserService`, sem impacto funcional observado durante o diagnóstico; 1 aviso ID `10016`.
- **Integridade:** `DISM /CheckHealth` sem corrupção detectada; `sfc /verifyonly` indicou violações de integridade, com entrada `[SR] Repairing file` para `OneDriveSetup.exe` localizada no `CBS.log` (sem auditoria completa da sessão para confirmação isolada).

## Limitações
- Dados referentes apenas ao momento da coleta, sem execução de rotinas de reparo (`sfc /scannow` ou `DISM /RestoreHealth`).
- Caminhos contendo o nome da pasta de usuário foram ocultados nas capturas de tela em `evidencias/`.
