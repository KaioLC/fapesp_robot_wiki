# Robot Platform Docs

Este repositório é a **fonte da verdade** da documentação da nossa plataforma robótica.
Aqui documentamos **como o robô é projetado, integrado, testado, operado e evoluído** com foco em:
- Arquitetura de software e integração (ROS2 + Gateway + Apps)
- Interfaces e contratos (ICD)
- MBSE/SysML (modelagem para alinhar mecânica/eletrônica/software)
- Testes e regressão
- Safety mínimo para operação em ambientes com público
- Releases e baselines (o que exatamente foi entregue em cada robô)

> **Regra de ouro:** se não está aqui (ou referenciado aqui), não é “oficial”.

---

## Como navegar (mapa do repositório)

- Visão e operação: `docs/00_overview/`
- Roadmap e fases de software: `docs/01_roadmap/`
- Requisitos e NFRs: `docs/02_requirements/`
- Arquitetura (C4 + princípios): `docs/03_architecture/`
- Interfaces (ICD): `docs/04_interfaces_icd/`
- MBSE/SysML (modelo + exports): `docs/05_mbse/`
- Testes e regressão: `docs/06_testing/`
- Safety mínimo e regras operacionais: `docs/07_safety_minimum/`
- Operação e suporte: `docs/08_operations/`
- Releases: `docs/09_releases/`

---

## Glossário rápido (para quem está chegando)

### O que é ICD?
**ICD = Interface Control Document**.

É o documento que define o **contrato entre módulos**. Em robótica, isso evita retrabalho e “gambiarras” porque:
- UI / App / Web **não falam direto com ROS2** (regra de arquitetura)
- Tudo passa por contratos claros (API do Gateway, tópicos/ações, eventos, telemetria)

Neste repositório, o ICD vive em `docs/04_interfaces_icd/` e inclui:
- **Robot Gateway API**: endpoints e payloads (ex.: `start_mission`, `dock`, `get_status`)
- **ROS2 topics/actions**: tópicos, ações e serviços relevantes
- **Telemetria e eventos**: formato e nomes de mensagens/eventos do robô

> Mudou interface? Atualize o ICD, versiona e registra no release.

---

### O que são HW-Rev / FW-Rev / SW-Rev / Config-Rev?
Esse padrão existe para indicar com precisão:
> “O que exatamente está rodando/instalado no robô X entregue ao cliente Y?”

- **HW-Rev (Hardware Revision)**  
  Revisão do hardware físico: chassis, sensores, computação, cabos, PCBs, conectores.
  Ex.: `HW-Rev A`, `HW-Rev B` (ou `A.1`, `B.0`).

- **FW-Rev (Firmware Revision)**  
  Versão do firmware em placas/controladores embarcados (MCUs, drivers, etc.).
  Ex.: `FW-Rev 1.3.0`.

- **SW-Rev (Software Revision)**  
  Versão do software de alto nível (ROS2 packages, gateway, UI, app, web, etc.).
  Normalmente é uma **tag Git** ou release. Ex.: `SW-Rev R1.0.0`.

- **Config-Rev (Configuration Revision)**  
  Versão dos **parâmetros e configurações** que alteram comportamento sem mudar código:
  calibração, mapas, parâmetros do Nav2, limites de velocidade, tópicos habilitados, etc.
  Ex.: `Config-Rev 2026-01-13-A` ou `CFG-Rev 0.4`.

> Por que isso é crítico? Porque na prática os bugs “mudam de cara” quando muda HW, firmware, parâmetros ou mapa. Com baselines, conseguimos reproduzir e corrigir com rapidez.

---

### O que é “Baseline”?
Um **baseline** é um “ponto congelado” que define um estado aprovado do robô (ou do sistema) para:
- entrega,
- testes repetíveis,
- operação,
- suporte e manutenção.

Baselines aparecem nos releases (`docs/09_releases/`) e são referenciados por:
- HW-Rev / FW-Rev / SW-Rev / Config-Rev

---

## Fluxo de trabalho (como trabalhamos aqui)

### 1) Mudanças sempre via Pull Request (PR)
- Nada de “commit direto na main”.
- Todo PR precisa de **1 revisão** (mínimo).

### 2) Regras específicas para mudanças críticas
- Se alterar **SysML/MBSE**:
  - atualizar o modelo em `docs/05_mbse/model/`
  - incluir exports atualizados em `docs/05_mbse/exports/`
- Se alterar **interfaces**:
  - atualizar ICD em `docs/04_interfaces_icd/`
  - atualizar testes/regressão relacionados em `docs/06_testing/`

### 3) Releases
- Um release deve gerar:
  - release notes (o que mudou)
  - known issues (o que ainda não está resolvido)
  - baseline (HW/FW/SW/Config)

---

## Onde começar (para novos membros)

1. Leia `docs/00_overview/conops.md` (cenários e como o robô opera)
2. Leia `docs/03_architecture/architecture_principles.md` (regras da arquitetura)
3. Consulte `docs/04_interfaces_icd/` (contratos e integrações)
4. Execute o checklist de regressão `docs/06_testing/regression_checklist.md` (entender o “funciona”)
5. Veja o release atual em `docs/09_releases/` (baseline ativo)

---

## Contribuindo (padrões rápidos)

- Preferimos **Markdown** e diagramas em **Mermaid** quando possível.
- Escreva docs de forma objetiva: o que é, por que existe, como usar, exemplos.
- Evite duplicação: se algo já existe em outro arquivo, crie link em vez de copiar.

---

## Contatos internos (previsto - a ser definido ;-)... pensando no futuro e crescimento da equipe)
- Tech Lead Robótica:
- Tech Lead Plataforma/Gateway:
- Responsável MBSE/SysML:
- Responsável Operação/Suporte:
