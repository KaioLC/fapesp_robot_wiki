# Interfaces de Operação: HMI Embarcada e Supervisório Web

> Entregas dos **Meses 2 e 3** (`COMP_M02_01_SUPERVISOR`, `COMP_M03_01_HMI`, `COMP_M03_02_JUSTIFICATIVA_QT`).

O plano previa uma HMI em Qt. Ela foi implementada com tecnologias web (React + TypeScript), o que trouxe prototipagem mais rápida, integração nativa com os serviços HTTP/WebSocket da pilha, testes automatizados sem hardware e acesso pelo navegador sem instalação. A justificativa formal está em `COMP_M03_02_JUSTIFICATIVA_QT`.

Há duas interfaces com públicos diferentes:

| | HMI embarcada (`robot_interface`) | Supervisório (`robot_supervisor`) |
| :--- | :--- | :--- |
| Público | Profissionais de saúde, na tela touch do robô | Engenharia e operação, a distância |
| Comunicação | Contratos Protobuf via `robot_control_api` (Socket.IO/gRPC) | `rosbridge_server` (WebSocket, porta 9090) |
| Código | `robot_ws/modules/robot_interface` | [`KaioLC/robot_supervisor`](https://github.com/KaioLC/robot_supervisor) |

## HMI embarcada (`robot_interface`)

SPA carregada uma vez no terminal do robô e atualizada em tempo real.

| Camada | Tecnologia | Papel |
| :--- | :--- | :--- |
| Núcleo | React 19 + TypeScript 5.7 | Renderização orientada a estado, tipos alinhados aos contratos |
| Build | Vite 7 + Tailwind CSS 4 | Telas touch responsivas, PWA embarcada |
| Estado e rotas | `@tanstack/react-router`, `zustand` | Tela sincronizada com o estado do robô |
| Contratos | `protobufjs`, `ts-proto`, `socket.io-client` | Serialização tipada de telas e comandos |
| Testes | `vitest`, Testing Library, `jsdom` | Regressão de GUI sem hardware |

### Contratos (`contracts/proto/`)

```proto
service RobotInterfaceService {
  rpc PresentScreen(PresentScreenRequest) returns (ScreenResponse);
  rpc PushScreen(PushScreenRequest) returns (PushScreenAck);
  rpc DismissScreen(DismissScreenRequest) returns (DismissScreenAck);
}

message CommandEnvelope {
  string command_id = 1;
  string type = 2;
  bytes payload = 3;
  int64 created_at_ms = 4;
  string issued_by = 5; // trilha de auditoria
}
```

O código TypeScript é gerado dos `.proto`, então uma mudança de contrato quebra a compilação em vez de falhar silenciosamente em produção.

### Telas e segurança cognitiva

- **Status** (`robot-status`): repouso, missão, chegada, recarga, obstrução. Alimentada por `useStatus` e `useSyncScreens`.
- **Avisos** (`NoticeScreen`): informam o progresso sem interromper a operação.
- **Confirmação** (`ConfirmationScreen`) e **Emergência** (`EmergencyScreen`): modais de prioridade máxima que bloqueiam a navegação até a confirmação explícita, evitando acionamentos acidentais.

## Supervisório web (`robot_supervisor`)

```mermaid
flowchart LR
    UI[React + Vite<br/>navegador] <-->|WebSocket JSON<br/>porta 9090| RB[rosbridge_server]
    RB <-->|DDS| ROS[ROS 2 Humble<br/>Nav2, SMACC2, drivers]
```

Painéis: telemetria e saúde (bateria, CPU, RAM, temperatura), mapa SLAM com costmap, teleoperação, câmera em picture-in-picture, monitor da máquina de estados SMACC2, e modos de standby e docking. A lista de tópicos está em [Tópicos e serviços ROS 2](../04_interfaces_icd/ros2_topics_services.md).

Decisões para redes Wi-Fi:

- **Throttle de nuvens de pontos** (`throttle_rate` de 200 ms) e prioridade para dados 2D (`OccupancyGrid`);
- **Câmera em JPEG** (`CompressedImage`) em vez de imagem crua; o Mês 5 confirmou que isso evita perdas e picos;
- **Cliente WebSocket resiliente** (`RosBridgeClient`): reconexão a cada 2 s com re-assinatura, desfragmentação (`op: fragment`) e controle de vazão.

Segurança operacional:

- **E-Stop global** sempre visível, que chama `/emergency_stop` com `{"data": true}`;
- **Watchdog de desconexão**, que bloqueia a teleoperação se o `rosbridge_server` cair, evitando comandos cegos.

## Testes

29 arquivos de teste no `robot_interface` (`npm test` / `vitest run`), cobrindo rotas (`robot-status`, `notice`, `confirmation`, `emergency`, `media`, `settings`), hooks (`useSyncScreens`, `useScreenResponse`, `useStatus`, `usePolled`, `useAccess`, `useCountdown`, `useSwipe`…), componentes de acesso (`PinPad`, `PairingScreen`) e clientes de API. Ver [Estratégia de testes](../06_testing/test_strategy.md).
