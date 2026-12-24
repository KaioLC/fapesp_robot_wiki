# Estratégia de Testes e Regressão

> Consolida os testes dos Meses 1 a 6.

A estratégia tem quatro níveis, do mais barato ao mais caro:

```mermaid
flowchart LR
    U[Unitários e de componente<br/>pytest · vitest] --> I[Integração<br/>contratos gRPC · mock FHIR · launch ROS]
    I --> B[Bancada<br/>latência DDS · SAST]
    B --> F[Campo<br/>Gazebo · ensaio físico · KPIs]
```

## Suítes automatizadas

| Componente | Ferramenta | Onde | O que cobre |
| :--- | :--- | :--- | :--- |
| Workspace `robot_ws` | pytest | `robot_ws/tests/` (10 arquivos) | Migrações do banco, troca e registro de mapa, scripts de runtime, perfis do orquestrador, mapeamento |
| `business_orchestrator` | pytest | `modules/business_orchestrator/tests/` (31 arquivos) | Serviço gRPC, fluxos `delivery` e patrulha, waypoints, agendamento, observabilidade, clientes ROS 2 |
| `observability_service` | pytest | `modules/observability_service/tests/` (15 arquivos) | Normalização e ingestão de eventos, consultas, contrato de armazenamento, coletores (sistema, rede, portas, ROM), retenção, serviço gRPC |
| HMI `robot_interface` | vitest + Testing Library + jsdom | `modules/robot_interface/src/**/*.test.ts(x)` (29 arquivos) | Rotas de tela, hooks de sincronização e resposta, acesso por PIN e pareamento, clientes de API |
| API HL7-FHIR | pytest | `fhir_mock_api/tests/` | `Task`, `Device`, `Location`, healthcheck |
| Navegação | pytest (launch) | `robot_nav/tests/test_bringup_navigation_launch.py` | Launch sem nós duplicados (BUG-01) |

Comandos:

```bash
# robot_ws (raiz)
python3 -m pytest tests/

# módulos Python
cd modules/business_orchestrator && python3 -m pytest
cd modules/observability_service && python3 -m pytest

# HMI
cd modules/robot_interface && npm test        # vitest run, headless
```

## Testes de GUI sem hardware

A HMI conversa com o resto do sistema só por contratos tipados. Por isso os testes injetam eventos simulados e validam avisos, respostas de tela, contagem regressiva, interrupção de fala e estados de erro sem subir o ROS 2 nem o hardware. A legibilidade na tela física continua sendo conferida nos ensaios presenciais.

## Bancada e análise estática

- **Latência DDS e REST**: `robot_ws/tools/latency/` (ver [Bancada de latência](latency_bench.md)).
- **SAST**: Bandit, Semgrep, npm audit, Trivy, Hadolint, ShellCheck, Gitleaks e Cppcheck (ver [Hardening](../07_safety_minimum/security_hardening.md)).

## Resultados da execução das suítes

Execução local, sobre o workspace compilado:

| Componente | Ferramenta | Resultado |
| :--- | :--- | :--- |
| `business_orchestrator` | pytest | 287 aprovados |
| `setup_management_module` | pytest | 293 aprovados, 5 não executados (*skip*) |
| `speech_service` | pytest | 117 aprovados |
| `robot_control_api` | jest | 269 aprovados |
| `robot_interface` | vitest | 402 aprovados |
| Pacotes ROS 2 (10 pacotes) | colcon test | 41 aprovados, 6 falhas de estilo de código |
| Raiz do `robot_ws` | pytest | 129 aprovados, 3 falhas |

As 3 falhas da raiz vêm de arquivos ausentes: as cópias locais dos submódulos estavam desatualizadas em relação ao branch principal.

### Teste do nó `sensor_bridge`

O nó `robot_comm_serial` foi testado com uma ECU emulada em porta serial virtual, usando o protocolo da base (Protobuf, CRC-8 e COBS), sem hardware físico. As 7 verificações foram aprovadas:

| Verificação | Resultado |
| :--- | :--- |
| Conexão serial | 381 quadros recebidos pela ECU emulada |
| `cmd_vel` para serial | 383 de 384 quadros com os valores enviados, a 96 Hz; nenhum erro de CRC |
| Parada por perda de comando | Velocidade zero 2,0 s após o último `cmd_vel` |
| Odometria para ROS 2 | 367 de 376 mensagens em `/robot_base/odometry`, com posição correta |
| Bateria para ROS 2 | 25,20 V e 80 % em `/robot_base/battery` |
| Rejeição de quadros corrompidos | Nenhuma mensagem publicada a partir de cerca de 150 quadros inválidos |
| Recuperação após corrupção | 95 mensagens de odometria após o retorno do fluxo válido |

### Percurso de 100 m no Gazebo

Navegação autônoma com Nav2 em simulação, em idas e voltas por um trecho de cerca de 39 m de um corredor hospitalar, registrada em rosbag:

| Medida | Resultado |
| :--- | :--- |
| Distância percorrida | 100,13 m em 277,6 s de tempo simulado (média de 0,36 m/s) |
| Contatos registrados | 0 |
| Recuperações do Nav2 | 0 |
| Erro de localização (AMCL) | 5,5 cm em média; 13,9 cm no máximo |

As paredes do ambiente 3D foram geradas a partir do próprio mapa 2D e não havia obstáculos móveis. Por isso, o erro de localização representa uma condição favorável.

## Checklist de regressão antes de um ensaio de campo

- [ ] `make build` sem erros e `make verify-bo-artifact` aprovado
- [ ] suítes pytest do `robot_ws`, `business_orchestrator` e `observability_service` passando
- [ ] `npm test` do `robot_interface` passando
- [ ] `make docker-up` com todos os serviços *healthy*
- [ ] `/dev/robot_ecu`, `/dev/laser_*` e `/dev/camera_*` presentes (regras udev)
- [ ] `run_bench.sh` com latência média < 80 ms
- [ ] SAST sem achados críticos ou altos em aberto
- [ ] missão de teste em Gazebo (`make gazebo`) concluída sem colisão
