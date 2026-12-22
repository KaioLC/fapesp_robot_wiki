# Hardening de Segurança e Análise Estática (SAST)

> Entrega do **Mês 6** — relatório `COMP_M06_02_HARDENING_SECURITY`.

## Visão geral das medidas

| Frente | Medida | Onde |
| :--- | :--- | :--- |
| Autenticação local | PIN de 4–8 dígitos com hash PBKDF2-SHA256 (200 000 iterações); bloqueio de 60 s após 5 tentativas | `setup_management_module` |
| Enrollment | HTTPS com *pinning* de certificado (`SETUP_MGMT_SERVER_FINGERPRINT`) e trava de setup inicial | `setup_management_module` |
| Pareamento externo | Tokens assinados (EdDSA), escopos RBAC e trilha de auditoria (`access_audited`) | `robot_control_api` |
| Banco de dados | Um schema e um role por módulo, DDL bloqueado para a observabilidade, menor privilégio | `local-db-sql-schema` |
| Sistema de arquivos | Prevenção de *path traversal*, inspeção binária de mapas PGM, escrita atômica | gestão de mapas |
| Rede | Serviços internos só em loopback; gateway único na porta 3001; DDS em `ROS_LOCALHOST_ONLY=1` | `docker-compose.yml`, scripts ROS |
| Segredos | Credenciais externas só no gateway; política de não registrar segredos em log | `robot_control_api` |

## Controle de acesso (RBAC)

| Escopo | Perfil | Operações autorizadas |
| :--- | :--- | :--- |
| `screen` | visor do robô | Telas de interação, toque para iniciar, confirmação de presença, interrupção de fala |
| `observe` | admin / user | Telemetria, posição, saúde de periféricos, métricas |
| `operate` | admin / server | Comandos de missão (voltar à base, pular waypoint, E-STOP) |
| `configure` | admin / server | Wi-Fi, mapa ativo, waypoints, revogação de clientes |
| `live` | user (token EdDSA) | Streaming de mapa, LiDAR, telemetria e câmeras |
| `teleop` | user (token EdDSA) | Joystick, sujeito à política de presença local (`teleopRequiresPresence`) |

## Privilégios no PostgreSQL

| Role | Schema | Privilégios |
| :--- | :--- | :--- |
| `setup_management_app` | `setup_management` | ALL no próprio schema; sem acesso a `business_orchestrator`; sem `CREATE` em `public` |
| `business_orchestrator_app` | `business_orchestrator` | ALL no próprio schema; `SELECT` em mapas e horários de `setup_management` |
| `observability_app` | `observability` | Só DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`); DDL bloqueado |
| `map_manager_app` | — | Removido (migração `018`) |

## Exposição de rede

| Serviço | Porta(s) | Bind | Proteção |
| :--- | :--- | :--- | :--- |
| `postgres` | 5432 | 127.0.0.1 | Roles de menor privilégio |
| `setup-management`, `business-orchestrator` | 15051, 15052 | 127.0.0.1 | gRPC só na rede interna |
| `speech`, `observability` | 15053, 15054 | 127.0.0.1 | Isolados da LAN |
| `robot-control-api` (gRPC) | 50061–50065 | 127.0.0.1 | Confinado ao host |
| `robot-control-api` (HTTP/WS) | 3001 | 0.0.0.0 | `ROBOT_API_AUTH_MODE=enforce`, guards HTTP/WS, tokens EdDSA |
| Barramento DDS | UDP | loopback | `ROS_LOCALHOST_ONLY=1`; `/cmd_vel` inacessível de fora da máquina |

## Análise estática (SAST)

Ferramentas: Bandit (Python), Semgrep (`security-audit`, `owasp-top-ten`, `python`, `typescript`), npm audit, Trivy (configuração, dependências e segredos), Hadolint (11 Dockerfiles), ShellCheck, Gitleaks e Cppcheck. Os resultados brutos ficam em `robot_ws/sast-results*/`.

| Ferramenta | Crítica / Alta (antes → depois) | Média | Baixa / Info | Em aberto |
| :--- | :---: | ---: | ---: | ---: |
| Bandit | 0 → 0 | 33 | 3431 | 0 |
| Semgrep | 12 → 0 | 11 | 0 | 0 |
| npm audit | 62 → 0 | 25 | 1 | 0 |
| Trivy | 101 → 0 | 2 | 12 | 0 |
| Hadolint | 0 → 0 | 34 | 9 | 0 |
| ShellCheck | 1 → 0 | 9 | 19 | 0 |
| Gitleaks | 8 → 0 | 0 | 0 | 0 |
| Cppcheck | 16 → 0 | 17 | 29 | 0 |
| **Total** | **200 → 0** | 131 | 3501 | **0** |

Critério de aceite: nenhum achado crítico ou alto em aberto. Os achados restantes estão classificados como falso positivo ou risco aceito, com justificativa no relatório.

## Pendência conhecida

O DDS do ROS 2 não tem autenticação nem criptografia (SROS2 não habilitado). A proteção hoje é o confinamento ao loopback. Habilitar SROS2 fica como próximo passo, caso o grafo precise ser exposto em rede.
