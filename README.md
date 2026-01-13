# Robot Platform Docs

Este repositório é a **fonte da verdade** da documentação da plataforma robótica:
arquitetura de software, interfaces (ICD), MBSE/SysML, testes, safety mínimo (ou personalizado de acordo com o momento do produto/empresa) e releases.

## Como navegar
- Visão e operação: `docs/00_overview/`
- Roadmap e fases de software: `docs/01_roadmap/`
- Requisitos e NFRs: `docs/02_requirements/`
- Arquitetura (C4 + princípios): `docs/03_architecture/`
- Interfaces (ICD): `docs/04_interfaces_icd/`
- MBSE/SysML (modelo + exports): `docs/05_mbse/`
- Testes e regressão: `docs/06_testing/`
- Safety e regras operacionais: `docs/07_safety_minimum/`
- Operação e suporte: `docs/08_operations/`
- Releases: `docs/09_releases/`

## Fluxo de trabalho (resumo)
1. Mudanças via Pull Request
2. 1 revisão obrigatória
3. Se alterar SysML: incluir exports em `docs/05_mbse/exports/`
4. Se alterar interfaces: atualizar ICD + checklist de regressão

## Baselines
Cada release deve registrar:
- HW-Rev / FW-Rev / SW-Rev / Config-Rev
