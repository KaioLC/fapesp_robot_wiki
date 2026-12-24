# Rastreabilidade com o Plano de Atividades FAPESP (TT-2)

> Bolsa TT-2 — Processo FAPESP **2026/10798-0**, vinculada ao PIPE **2025/13244-2** (*Top Frame Hospitalar Adaptativo para Robô Autônomo*).
> Bolsista: Kaio Lopes Custódio da Silva. Pesquisador responsável: João Victor Lourenço Aguiar.

Esta wiki é a entrega **"Documentação Wiki"** do Mês 7. A tabela abaixo liga cada mês do cronograma às páginas que documentam o trabalho e ao relatório técnico correspondente.

| Mês | Atividades-chave (plano) | DoD (plano) | Páginas desta wiki | Relatório técnico |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Refinar requisitos; repositório e CI base; drivers de câmera 3D e LiDAR | Arquitetura inicial; pipeline rodando; nó `sensor_bridge` testado | [Instalação e build](../08_operations/install.md) · [Implantação](../03_architecture/deployment.md) · [Sensores e drivers](../03_architecture/sensors_drivers.md) · [Tópicos ROS 2](../04_interfaces_icd/ros2_topics_services.md) · [Teste do `sensor_bridge`](../06_testing/test_strategy.md#teste-do-nó-sensor_bridge) | `COMP_M01_01_PIPELINE`, `COMP_M01_02_PACOTES_SENSORES` |
| 2 | Telemetria (CPU, memória); navegação em corredores | Dashboards iniciais; Gazebo sem colisões | [Percurso de 100 m no Gazebo](../06_testing/test_strategy.md#percurso-de-100-m-no-gazebo) · [HMI e supervisório](../03_architecture/hmi_and_supervisor.md) · [Tópicos ROS 2](../04_interfaces_icd/ros2_topics_services.md) | `COMP_M02_01_SUPERVISOR`, `COMP_M02_02_VIDEO_PERCURSO_100M` |
| 3 | HMI do Top Frame; CI para testes de GUI | HMI v0.1; regressão aprovada | [HMI e supervisório](../03_architecture/hmi_and_supervisor.md) · [Estratégia de testes](../06_testing/test_strategy.md) | `COMP_M03_01_HMI`, `COMP_M03_02_JUSTIFICATIVA_QT` |
| 4 | `hospital_bridge` (REST/HL7-FHIR); mock-server | API documentada (OpenAPI); integração mock OK | [API HL7-FHIR](../04_interfaces_icd/hospital_bridge_fhir_api.md) | `COMP_M04_01_API` |
| 5 | Ensaios de latência; QoS DDS; início dos testes em ambiente simulado | Latência média < 80 ms; relatório de tuning DDS | [Bancada de latência](../06_testing/latency_bench.md) · [Perfis de QoS](../04_interfaces_icd/ros2_topics_services.md#perfis-de-qos-por-classe-de-tópico) | `COMP_M05_01_LATENCIA_TUNING_DDS` |
| 6 | Testes de campo; KPIs; bugs críticos; hardening | Sucesso ≥ 97 %; SAST sem falhas graves | [KPIs](../06_testing/kpis_field_acceptance.md) · [Telemetria](../04_interfaces_icd/telemetry_events.md) · [Hardening e SAST](../07_safety_minimum/security_hardening.md) · [Correções críticas](../08_operations/critical_fixes.md) | `COMP_M06_01_LEVANTAMENTO_KPIs`, `COMP_M06_02_HARDENING_SECURITY`, `COMP_M06_03_CORRECAO_BUGS` |
| 7 | **Documentação wiki** + vídeo demo; relatório final | Relatório assinado; STRL 5 | Esta wiki | `TT2_Relatorio_Atividades`, `COMP_M02_02_VIDEO_PERCURSO_100M` (vídeo em simulação) |

## Mudanças em relação ao plano

| Previsto | Executado | Motivo |
| :--- | :--- | :--- |
| HMI em Qt | HMI web (React/TypeScript) | Prototipagem mais rápida, integração nativa HTTP/WebSocket, testes sem hardware ([detalhes](../03_architecture/hmi_and_supervisor.md)) |
| CI/CD em GitHub Pipelines | Esteira via `Makefile` + Docker e suítes locais | Reprodutibilidade do ambiente isolado ([detalhes](../08_operations/install.md)) |
| Telemetria com InfluxDB + Grafana | PostgreSQL (`observability_service`) + pandas + painel web | Reaproveita o banco da pilha e o supervisório ([detalhes](../04_interfaces_icd/telemetry_events.md)) |
| Ensaios de latência com sensores físicos | Bancada com sensores emulados | Isolar a latência da camada de software e repetir a matriz de cenários de forma controlada; confirmação física na continuidade dos ensaios de campo ([detalhes](../06_testing/latency_bench.md)) |

## Autoria

As páginas listadas acima foram escritas pelo bolsista a partir das entregas do plano. Os diagramas de sequência, a arquitetura de módulos e a especificação técnica em [`docs/03_architecture/`](../03_architecture/) e [`specification/`](../../specification/) vêm do repositório de documentação da equipe Socialdroids e são mantidos aqui como contexto.
