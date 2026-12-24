# Wiki Técnica — Top Frame Hospitalar Adaptativo para Robô Autônomo

Esta Wiki consolida a documentação técnica de desenvolvimento, integração experimental e validação funcional da camada de software de alto nível do **Top Frame Hospitalar Adaptativo para Robô Autônomo**.

O objetivo da pilha de software documentada neste repositório é estabelecer, integrar e validar a ponte entre os subsistemas eletromecânicos físicos do robô (Base Móvel e Top Frame) e o ecossistema hospitalar, garantindo operação autônoma segura, percepção 3D/LiDAR, navegação em corredores, interface homem-máquina (HMI) e interoperabilidade via padrões **ROS 2 Humble** e **HL7-FHIR / REST** em nível de maturidade **TRL 5 / STRL 5**.

---

## 1. Escopo e Dimensões de Engenharia

A estrutura de software e validação segue as seis dimensões técnicas estabelecidas no Plano de Trabalho:

| Dimensão | Descrição Técnica | Tecnologias e Ferramentas |
| :--- | :--- | :--- |
| **Arquitetura de Software** | Definição modular dos pacotes ROS 2 de navegação, percepção, interface homem-máquina (HMI) e ponte hospitalar, com diagramas de componentes, máquinas de estados (SMACC2) e fluxos DDS/gRPC. | ROS 2 Humble, DDS, gRPC / Protobuf, Mermaid |
| **Desenvolvimento & Percepção** | Implementação em C++ (`rclcpp`) e Python (`rclpy`) dos nós de percepção e abstração de sensores (fusão LiDAR 3D/4D, câmera de profundidade 3D e SLAM visual/laser), controle de missão e interface gráfica. | C++17, Python 3, PCL, OpenCV, TypeScript / NestJS |
| **Integração Hospitalar (HL7-FHIR)** | Middleware de comunicação externa (`hospital_bridge`) via API REST e padrão de mensagens clínicas/logísticas HL7-FHIR, acompanhado de especificação OpenAPI e *mock-server* para validação de pedidos e entregas. | HL7-FHIR, REST / OpenAPI, Mock Server / Harness |
| **Integração Contínua (CI/CD)** | Esteira local de build e verificação via `Makefile`, testes unitários e de integração (`pytest`, `jest`, `vitest`), gravação de *rosbags* para regressão e conteinerização para ambientes reprodutíveis. | Makefile, Docker Compose, Colcon |
| **Telemetria & Observabilidade** | Instrumentação e coleta de métricas de tópicos ROS 2 e recursos computacionais (CPU, memória, latência DDS, throughput e status de missão) com análise de indicadores de desempenho (KPIs). | PostgreSQL (`observability_service`), Python / Pandas, painel web |
| **Validação Experimental** | Ensaios em simulação e em ambiente controlado de laboratório físico para aferição de segurança operacional, tempo de resposta, evasão de obstáculos e confiabilidade logística. | Gazebo / Ignition, RViz2, `pytest-bench` |

---

## 2. Arquitetura de Software e Equivalência de Módulos

No planejamento conceitual da arquitetura, os subsistemas do Top Frame foram divididos em cinco pacotes funcionais (`top_frame_navigation`, `top_frame_perception`, `sensor_bridge`, `top_frame_hmi` e `top_frame_hospital_bridge`). Na implementação de produção, esses pacotes foram desacoplados em módulos especializados para garantir isolamento de falhas e comunicação por contratos estritos (ICD):

| Módulo Conceitual (Plano de Atividades) | Implementação Real na Stack (`robot_ws` / `fapesp_pkgs` / `api_hl7_fhir`) | Responsabilidade Principal |
| :--- | :--- | :--- |
| **`top_frame_navigation`** | `robot_nav`, `ros2_orchestration_module`, `smacc_clients` (`docking_client`, `robot_comm_client`) | Planejamento de rotas, navegação autônoma (Nav2), máquina de estados de missão (SMACC2), controle de docking e comunicação com a ECU da base (`sd-robot-comm-serial`). |
| **`top_frame_perception`** & **`sensor_bridge`** | `OrbbecSDK_ROS2`, `unilidar_sdk2` / `unitree_lidar_ros2`, `aurora_ros-ros2`, `dynamic_obstacle_detector`, `sd_dock_detector` | Aquisição e publicação de nuvens de pontos 3D (`PointCloud2`), varredura laser (`LaserScan`), odometria inercial (`Imu`) e localização/mapeamento (SLAM) via câmera 3D Orbbec Gemini, LiDAR 4D Unitree L2 e Slamtec Aurora. |
| **`top_frame_hmi`** | `robot_interface`, `sd_app`, `sd_supervisor`, `speech_service` | Interface gráfica embarcada (status da missão, confirmação de entregas, configuração de rede/mapas), supervisão operacional e síntese de voz local. |
| **`top_frame_hospital_bridge`** | `robot_control_api` (módulo `fhir`), `business_orchestrator` (`delivery`), `sd_hl7fhir_api`, `sd_hl7fhir_harness` | Gateway e proxy reverso REST/gRPC para integração com o servidor HL7-FHIR, orquestração de filas de entregas hospitalares e *harness* para validação ponta a ponta. |

---

## 3. Requisitos de Desempenho e Critérios de Validação (KPIs)

A validação funcional do sistema em laboratório e ambiente hospitalar simulado é regida pelos seguintes indicadores quantitativos de desempenho (KPIs) e metas de maturidade tecnológica:

| Indicador (KPI) | Meta Estabelecida | Escopo de Aferição |
| :--- | :---: | :--- |
| **Taxa de Colisões** | `< 0,3%` | Navegação autônoma em corredores e desvio de obstáculos estáticos e dinâmicos (Gazebo e laboratório físico). |
| **Latência de Comunicação / DDS** | `< 100 ms` *(meta de tuning em laboratório: `< 80 ms`)* | Tempo de resposta fim a fim nos tópicos críticos de percepção, controle e comutação de estados com ajuste de perfis QoS DDS. |
| **Disponibilidade Operacional (*Uptime*)** | `≥ 95%` | Operação contínua da pilha de software embarcada sem reinicializações não planejadas ou travamentos de nós críticos. |
| **Taxa de Sucesso Logístico** | `≥ 97%` | Conclusão bem-sucedida do ciclo completo de missão (recebimento da requisição HL7-FHIR, deslocamento entre waypoints e confirmação de entrega). |
| **Maturidade Tecnológica e de Software** | **TRL 5 / STRL 5** | Pilha de software versionada, documentada, integrada aos subsistemas eletromecânicos e validada em ambiente relevante. |

---

## 4. Documentação Técnica do Repositório

### Plano de Atividades FAPESP (TT-2)
- [Rastreabilidade: Meses 1–7 × páginas da wiki × relatórios técnicos](./docs/10_fapesp/plano_de_atividades.md)

### Especificação Geral
- [Especificação Técnica Detalhada da Plataforma (Base Móvel + Top Frame)](./specification/Technical%20Specification.md)

### Arquitetura e Fluxos de Comunicação (`docs/03_architecture/`)
- [Implantação: Contêineres, Portas e Perfis de Aplicação](./docs/03_architecture/deployment.md)
- [Interfaces de Operação: HMI Embarcada e Supervisório Web](./docs/03_architecture/hmi_and_supervisor.md)
- [Sensores de Percepção e Drivers ROS 2](./docs/03_architecture/sensors_drivers.md)
- [Arquitetura de Módulos (Camadas de Apresentação, Nuvem e Robô)](./docs/03_architecture/architecture_modules.md)
- [Arquitetura de Comunicação (Fluxos REST, WebSocket, gRPC, SQL e ROS 2)](./docs/03_architecture/communication_architecture.md)
- [Modelo Declarativo de Nós e Camadas (`architecture.yaml`)](./docs/03_architecture/architecture.yaml)
- **Diagramas de Sequência Operacionais:**
  - [Requisição e Despacho de Tarefa/Pedido (`task_request.md`)](./docs/03_architecture/sequence_diagrams/task_request.md)
  - [Execução da Fila de Missões no Orquestrador e ROS 2 (`task_execution.md`)](./docs/03_architecture/sequence_diagrams/task_execution.md)
  - [Fluxo de Primeiro Mapeamento (`first_mapping.md`)](./docs/03_architecture/sequence_diagrams/first_mapping.md)
  - [Registro Inicial do Robô (`register_robot.md`)](./docs/03_architecture/sequence_diagrams/register_robot.md)
  - [Provisionamento e Recuperação de Wi-Fi (`wifi.md`)](./docs/03_architecture/sequence_diagrams/wifi.md)

### Interfaces e Contratos — ICD (`docs/04_interfaces_icd/`)
- [API HL7-FHIR (`hospital_bridge`) e Harness de Validação](./docs/04_interfaces_icd/hospital_bridge_fhir_api.md)
- [Tópicos, Serviços e Perfis de QoS ROS 2](./docs/04_interfaces_icd/ros2_topics_services.md)
- [Telemetria, Eventos e Observabilidade](./docs/04_interfaces_icd/telemetry_events.md)

### Testes e Validação (`docs/06_testing/`)
- [Estratégia de Testes e Regressão](./docs/06_testing/test_strategy.md)
- [Bancada de Latência DDS e Tuning de QoS](./docs/06_testing/latency_bench.md)
- [KPIs Logísticos e Ensaios de Aceitação](./docs/06_testing/kpis_field_acceptance.md)

### Segurança (`docs/07_safety_minimum/`)
- [Hardening de Segurança e Análise Estática (SAST)](./docs/07_safety_minimum/security_hardening.md)

### Operação, Troubleshooting e Runbooks (`docs/08_operations/`)
- [Instalação e Build do `robot_ws`](./docs/08_operations/install.md)
- [Correções de Bugs Críticos (Estabilização)](./docs/08_operations/critical_fixes.md)
- [Índice de Troubleshooting Operacional e de Hardware](./docs/08_operations/troubleshooting.md)
- [Runbook: Resolução de Incompatibilidade de iGPU Intel Arrow Lake (`8086:7d67`) no Ubuntu 22.04 LTS](./docs/08_operations/runbooks/igpu_arrow_lake_ubuntu2204.md)

---

## 5. Glossário e Padrões de Baseline

### ICD (Interface Control Document)
Define o **contrato estrito entre módulos** da arquitetura:
- As interfaces de usuário (UI embarcada, aplicativo móvel e sistemas hospitalares externos) **não se comunicam diretamente com o barramento ROS 2**.
- Toda integração ocorre por contratos versionados: endpoints REST/HL7-FHIR, serviços gRPC/Protobuf (`contracts`) e tópicos/ações ROS 2 gerenciados pelo `robot_control_api`, `business_orchestrator` e `ros2_orchestration_module`.

### Controle de Revisões e Baselines (`HW-Rev` / `FW-Rev` / `SW-Rev` / `Config-Rev`)
Para garantir reprodutibilidade científica e rastreabilidade nos ensaios de laboratório e campo, cada baseline validado é identificado por quatro dimensões:
- **HW-Rev (Hardware Revision):** Revisão física do chassi, sensores (LiDAR, câmera 3D), computação embarcada e cabos.
- **FW-Rev (Firmware Revision):** Versão de firmware embarcado nos microcontroladores (ECU da base, controladores do Top Frame e firmware interno dos sensores).
- **SW-Rev (Software Revision):** Versão dos pacotes ROS 2, serviços do gateway, orquestrador de negócios e interfaces (identificada por commit/tag Git).
- **Config-Rev (Configuration Revision):** Conjunto de parâmetros operacionais (perfis de QoS DDS, parâmetros do Nav2, mapas ativos, regras `udev` e modos de operação dos sensores).
