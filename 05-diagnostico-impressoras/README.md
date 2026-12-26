# Projeto 05 — Diagnóstico e Solução de Problemas com Impressoras no Windows 11

Diagnóstico não destrutivo do subsistema de impressão no Windows 11 via PowerShell (somente leitura), complementado por uma simulação educacional de atendimento Help Desk N1.

📄 **Relatório completo:** [Projeto 5 - Diagnóstico de Impressoras.pdf](./Projeto%205%20-%20Diagn%C3%B3stico%20de%20Impressoras.pdf)

> **Aviso de transparência:** este equipamento não possui impressora física conectada. A inspeção do sistema (serviço `Spooler`, impressora virtual, drivers, portas, fila, dispositivos PnP e logs) foi feita em ambiente real; o chamado de Help Desk N1 documentado no relatório é uma **simulação educacional** com dados e resultados fictícios devidamente sinalizados.

## Ambiente analisado
- **Sistema operacional:** Windows 11 (8 GB de RAM)
- **Hardware de impressão:** sem impressora física conectada (apenas `Microsoft Print to PDF`)
- **Ferramenta:** Windows PowerShell (`C:\WINDOWS\System32`)
- **Data da coleta:** 26/12/2026

## Etapas executadas (somente leitura)
1. Verificação do serviço `Spooler` e impressoras cadastradas (`Get-Service`, `Get-Printer`)
2. Listagem de drivers e portas de impressão (`Get-PrinterDriver`, `Get-PrinterPort`)
3. Checagem da fila de impressão e dispositivos PnP (`Get-PrintJob`, `Get-PnpDevice`)
4. Consulta ao log administrativo de impressão (`Get-WinEvent` em `Microsoft-Windows-PrintService/Admin`)

## Principais resultados (Ambiente real)
- **Serviço `Spooler`:** `Running` (`Automatic`).
- **Impressora:** `Microsoft Print to PDF` em status `Normal`, porta `PORTPROMPT:`.
- **Drivers e portas:** 6 drivers nativos Microsoft (`x64` e `x86`) e 9 portas locais (`COM1:`–`COM4:`, `FILE:`, `LPT1:`–`LPT3:` e `PORTPROMPT:`), sem portas USB ou TCP/IP.
- **Fila e dispositivos:** fila vazia; 2 dispositivos `PrintQueue` com status `OK` (`Fila de Impressão da Raiz` e `Microsoft Print to PDF`); nenhum dispositivo na classe `Printer`.
- **Eventos:** nenhum erro ou aviso recente retornado em `Microsoft-Windows-PrintService/Admin`.

## Limitações
- Ausência de impressora física impediu testes de comunicação USB/Wi-Fi/TCP-IP e impressão em papel.
- Nenhuma ação corretiva destrutiva foi executada no equipamento real.
