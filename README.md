# Portfólio de Suporte Técnico & TI

Repositório com projetos práticos de diagnóstico de sistemas, redes, atendimento Help Desk e análise técnica em ambiente Windows, documentados com evidências, procedimentos e resultados, incluindo simulações educacionais devidamente identificadas.

## Sobre

Profissional em transição para a área de Tecnologia da Informação, com experiência prévia como Instrutor de Treinamento — rotina que exigiu comunicação objetiva, organização, análise de falhas e resolução de problemas sob pressão.

Os projetos abaixo registram a aplicação prática de conceitos de suporte técnico, infraestrutura básica e documentação estruturada.

## Competências Técnicas

- **Sistemas Operacionais:** Diagnóstico e inspeção de Windows 11 (hardware, processos, serviços e armazenamento)
- **Linha de Comando & Automação:** PowerShell 5.1 (`Get-ComputerInfo`, `Get-Process`, `Get-Service`, `Get-PhysicalDisk`, `Get-Volume`, `Get-WinEvent`) e CMD
- **Integridade & Logs:** Análise de eventos do sistema, `DISM`, `sfc /verifyonly` e filtragem preliminar de logs (`CBS.log` com `findstr`)
- **Impressão & Periféricos:** Diagnóstico do subsistema de impressão no Windows 11 (`Get-Printer`, `Get-PrinterDriver`, `Get-PrinterPort`, `Get-PrintJob`, `Get-PnpDevice` e `PrintService/Admin`)
- **Redes:** Diagnóstico de conectividade e resolução de nomes (`ipconfig`, `ping`, `nslookup`, `tracert`)
- **Produtividade & Colaboração:** Microsoft Office e Microsoft 365 (Excel, Word, Outlook, Teams, OneDrive, OneNote e Planner)
- **Atendimento & Documentação:** Registro estruturado de chamados, isolamento de causa provável, proteção de dados sensíveis em evidências e relatórios técnicos em PDF

## Projetos

### [01. Diagnóstico de Computador — Windows 11](./01-diagnostico-windows)
Levantamento de informações do sistema, consumo de recursos, verificação de armazenamento e análise das condições básicas de operação do equipamento.

### [02. Diagnóstico de Conectividade de Rede](./02-diagnostico-rede)
Testes de configuração IP, resolução de nomes DNS, comunicação com o gateway, latência, perda de pacotes e rastreamento de rota utilizando utilitários nativos do Windows.

### [03. Simulação de Atendimento Help Desk](./03-simulacao-help-desk)
Documentação completa de um chamado técnico referente a um aplicativo do Windows que não inicializa, cobrindo triagem, hipóteses, testes, plano de ação e validação.

> *Projeto educacional simulado — os registros e resultados fictícios estão sinalizados no documento.*

### [04. Diagnóstico Avançado do Windows — PowerShell](./04-diagnostico-avancado-windows)
Diagnóstico não destrutivo em Windows 11 Pro via PowerShell 5.1, abrangendo inventário, processos/RAM, serviços essenciais, estado reportado do SSD NVMe, eventos recorrentes (`DistributedCOM`) e verificação de integridade com `DISM` e `sfc /verifyonly`.

### [05. Diagnóstico e Solução de Problemas com Impressoras — Windows 11](./05-diagnostico-impressoras)
Inspeção não destrutiva do subsistema de impressão via PowerShell (`Spooler`, impressora virtual `Microsoft Print to PDF`, drivers, portas, fila, dispositivos PnP e logs `PrintService/Admin`), acompanhada de um registro de atendimento Help Desk N1 simulado.

> *Sem impressora física no ambiente de teste: o diagnóstico do sistema é real e o chamado de Help Desk está sinalizado como simulação educacional.*

## Formação Complementar

- **Cisco Networking Academy** — Conceitos Básicos de Redes (*Networking Basics*)
- **Fundação Bradesco** — Fundamentos de TI: Hardware e Software
- **SENAI-SP** — Tecnologia da Informação e Comunicação
- **SENAI-SP** — Competência Transversal: Lógica de Programação (14 horas)
- **Fundação Bradesco** — Atendimento ao Público; Microsoft Excel 2016 (Básico); Microsoft Word 2016 (Básico e Intermediário); Microsoft Office 365 (Outlook, Teams, OneDrive, OneNote e Planner)

---

*Repositório em evolução contínua conforme novos estudos e projetos práticos são concluídos.*
