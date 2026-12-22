# Implantação: Contêineres, Portas e Perfis

> Entregas dos **Meses 1 e 6** (`COMP_M01_01_PIPELINE`, `COMP_M06_02_HARDENING_SECURITY`).
> Fonte: `robot_ws/docker-compose.yml`, `robot_ws/profiles/` e `robot_ws/.env.example`.

A pilha do robô é dividida em duas partes:

- **pilha ROS 2**, nativa no host e gerenciada por `systemd` (`make services-install`): navegação, drivers e orquestração ROS;
- **microsserviços de aplicação** em Docker Compose, na rede interna `robot-stack`, com subida ordenada por *healthchecks*.

```mermaid
flowchart TB
    subgraph host[Host do robô]
      ROS[Pilha ROS 2<br/>systemd<br/>ROS_LOCALHOST_ONLY=1]
      subgraph stack[Docker: rede robot-stack]
        PG[(postgres:16)]
        SM[setup-management]
        BO[business-orchestrator]
        OBS[observability-service]
        SP[speech-service]
        RAPI[robot-control-api]
        RI[robot-interface]
        SUP[sd-supervisor]
      end
    end
    EXT[Clientes externos<br/>app, servidor, hospital] -->|HTTPS/WS :3001<br/>tokens EdDSA| RAPI
    RAPI --> BO & SM & SP & OBS
    BO --> PG
    SM --> PG
    OBS --> PG
    BO <-->|gRPC| ROS
```

## Serviços

| Serviço | Origem | Porta(s) | Bind | Responsabilidade |
| :--- | :--- | :--- | :--- | :--- |
| `postgres` | `data/local-db-sql-schema` | 5432 | 127.0.0.1 | Configuração, mapas, tarefas e telemetria. Os outros serviços esperam o status *healthy* |
| `setup-management` | `modules/setup_management_module` | 15051 | 127.0.0.1 | Wi-Fi/hotspot, provisionamento, troca de mapa (`NET_ADMIN`) |
| `business-orchestrator` | `modules/business_orchestrator` | 15052 | 127.0.0.1 | Máquina de estados do app (`delivery`, `mall_patrol`…) |
| `speech-service` | `modules/speech_service` | 15053 | 127.0.0.1 | Síntese de voz (Piper TTS local) |
| `observability-service` | `modules/observability_service` | 15054 | 127.0.0.1 | Eventos e KPIs ([telemetria](../04_interfaces_icd/telemetry_events.md)) |
| `robot-control-api` | `modules/robot_control_api` | 3001 (HTTP/WS); 50061–50065 (gRPC) | 0.0.0.0 só na 3001 | Gateway único: REST, WebSocket e proxy para serviços externos |
| `robot-interface` | `modules/robot_interface` | `FRONTEND_PORT` | — | HMI embarcada |
| `sd-supervisor` | `modules/sd_supervisor` | 5173 | — | Painel supervisório |

Somente a porta 3001 do gateway fica exposta à rede, protegida por `ROBOT_API_AUTH_MODE=enforce`. O restante usa loopback (`INTERNAL_BIND_ADDRESS=127.0.0.1`).

## Perfis de aplicação

O app é escolhido por `BUSINESS_ORCHESTRATOR_APP` no `.env` (`make select-app APP=<app>`). Cada perfil combina quatro camadas:

| Camada | Arquivo |
| :--- | :--- |
| Manifesto compartilhado | `manifests/core.repos` |
| Manifesto do app | `manifests/apps/<app>.repos` |
| Variáveis do app | `profiles/<app>.env` (criado a partir de `profiles/<app>.env.example`, não versionado) |
| Overlay Compose | `profiles/<app>.compose.yml` |

Perfis disponíveis: `delivery` (padrão, logística hospitalar), `mall_patrol`, `promoter` e `elevator`.

## Gestão de repositórios

O `robot_ws` é um workspace federado: cada módulo e pacote ROS 2 é um repositório próprio, sincronizado com `vcstool` a partir dos manifestos `.repos`. Os contratos Protobuf ficam em `contracts/proto` e são gerados para Python (`generated/python`) e TypeScript.

Instalação passo a passo: [Instalação e build](../08_operations/install.md).
