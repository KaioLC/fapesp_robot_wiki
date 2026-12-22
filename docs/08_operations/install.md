# Instalação e Build do `robot_ws`

> Entrega do **Mês 1** (`COMP_M01_01_PIPELINE`). Fonte: `robot_ws/README.md` e `robot_ws/Makefile`.

## Requisitos

- Ubuntu 22.04
- `git`, `sudo`, Docker com o plugin `docker compose`
- acesso SSH aos repositórios privados da organização

## Instalação numa máquina nova (perfil `delivery`)

```bash
git clone git@github.com:socialdroids/robot_ws.git
cd robot_ws

cp .env.example .env
make select-app APP=delivery     # grava o perfil no .env e cria profiles/delivery.env

make install-vcs                 # instala o vcstool
make repos-import                # clona os repositórios dos manifestos .repos
make install-ros2-humble         # ROS 2 Humble (ros-humble-desktop por padrão)

sudo rosdep init
make install-deps                # apt + rosdep só dos pacotes do perfil

make contracts-tools             # .venv-proto com grpcio-tools
make contracts-lint
make build                       # gera os contratos e roda colcon build
make docker-build
make docker-up                   # sobe os microsserviços (Postgres primeiro)
make services-install            # instala os serviços systemd da pilha ROS 2
```

Em máquinas sem interface gráfica, defina `ROS_APT_PACKAGE=ros-humble-ros-base` no `.env`. O perfil `mall_patrol` também precisa de `make face-runtime-deps`.

## Esteira de build

| Estágio | Alvo | Ferramentas | Critério |
| :--- | :--- | :--- | :--- |
| 1. Sincronização | `make repos-import` / `repos-pull` | vcstool, Git | Todos os repositórios do manifesto na revisão certa |
| 2. Contratos | `make contracts-lint`, `contracts-generate` | protoc, grpcio-tools | Lint sem erros; código Python/TS gerado |
| 3. Dependências | `make install-deps` | rosdep, apt, pip | Dependências resolvidas |
| 4. Compilação ROS 2 | `make build` | colcon | Pacotes C++ e Python compilam |
| 5. Imagens e testes | `make docker-build`, `verify-bo-artifact` | Docker, pytest | Imagens geradas e testes do orquestrador aprovados |

## Operação do dia a dia

| Tarefa | Comando |
| :--- | :--- |
| Ver o estado e os logs da pilha ROS | `make status-ros`, `make logs-ros` |
| Reiniciar / parar a pilha ROS | `make restart-ros`, `make stop-ros` |
| Subir / derrubar os contêineres | `make docker-up`, `make docker-down` |
| Trocar o mapa ativo | `make change-map MAP=<nome>` |
| Mapeamento | `make mapping-start`, `make mapping-stop`, `make mapping-status` |
| Simulação e visualização | `make gazebo`, `make rviz` |
| Parear um cliente / refazer o enrollment | `make pair-client`, `make reset-enrollment` |

## Variáveis principais do `.env`

| Grupo | Variáveis |
| :--- | :--- |
| ROS | `ROS_DISTRO`, `ROS_DOMAIN_ID`, `ROS_APT_PACKAGE`, `ROBOT_MODEL` |
| App | `BUSINESS_ORCHESTRATOR_APP` (`delivery`, `mall_patrol`…) |
| Rede interna | `INTERNAL_BIND_ADDRESS` (padrão `127.0.0.1`), portas `*_SERVICE_PORT` |
| Segurança | `ROBOT_API_AUTH_MODE`, `SETUP_MGMT_DEFAULT_ADMIN_PIN`, `SETUP_MGMT_SERVER_FINGERPRINT` |
| Banco | `POSTGRES_*`, `*_APP_PASSWORD` (uma senha por role) |

O `.env` e os arquivos `profiles/<app>.env` são locais e não devem ser versionados.

Problemas conhecidos: [Troubleshooting](troubleshooting.md) e [Correções de bugs críticos](critical_fixes.md).
