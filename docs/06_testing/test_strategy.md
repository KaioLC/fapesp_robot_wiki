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

## Checklist de regressão antes de um ensaio de campo

- [ ] `make build` sem erros e `make verify-bo-artifact` aprovado
- [ ] suítes pytest do `robot_ws`, `business_orchestrator` e `observability_service` passando
- [ ] `npm test` do `robot_interface` passando
- [ ] `make docker-up` com todos os serviços *healthy*
- [ ] `/dev/robot_ecu`, `/dev/laser_*` e `/dev/camera_*` presentes (regras udev)
- [ ] `run_bench.sh` com latência média < 80 ms
- [ ] SAST sem achados críticos ou altos em aberto
- [ ] missão de teste em Gazebo (`make gazebo`) concluída sem colisão
