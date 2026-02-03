# Especificação Técnica Detalhada da Plataforma Robótica

## 1. Visão Geral da Arquitetura

Esta documentação descreve a arquitetura de hardware e software da plataforma robótica modular, composta por um **Módulo de Base** para navegação e um **Módulo Top Frame** para interação e execução de tarefas específicas. A plataforma é projetada para operar de forma autônoma em ambientes internos, com alta flexibilidade para acomodar diferentes top frames e interagir com usuários através de múltiplas interfaces.

A arquitetura é distribuída, com processamento dedicado tanto na base quanto no top frame, garantindo modularidade e escalabilidade. A base é responsável pelas funcionalidades de baixo nível, como navegação, localização e gerenciamento de energia, enquanto o top frame executa a lógica de aplicação, interação com o usuário e tarefas específicas do seu domínio.

### 1.1. Princípios de Design

- **Modularidade**: A separação clara entre a base e o top frame permite o desenvolvimento e a manutenção independentes dos módulos, além de facilitar a criação de novos top frames para diferentes aplicações.
- **Escalabilidade**: A arquitetura deve suportar um número crescente de robôs e top frames, bem como a integração de novas funcionalidades e sensores sem a necessidade de redesenhar o sistema central.
- **Robustez**: O sistema deve ser resiliente a falhas, com mecanismos de detecção e recuperação para garantir a operação contínua e segura.
- **Flexibilidade**: A plataforma deve ser agnóstica ao hardware sempre que possível, permitindo a substituição de sensores e atuadores com o mínimo de impacto no software.

## 2. Especificação de Hardware

Esta seção detalha os componentes de hardware que compõem a plataforma robótica, divididos entre o Módulo de Base e o Módulo Top Frame.

### 2.1. Módulo de Base

O Módulo de Base é a fundação da plataforma, responsável pela mobilidade e autonomia.

| Componente | Especificação | Observações |
| :--- | :--- | :--- |
| **Computador Principal** | Unidade de processamento de alto nível (Ex: Intel NUC) | Executa Ubuntu 22.04 e ROS 2 Humble. Responsável pela navegação, SLAM e comunicação principal. |
| **ECU (Firmware)** | Microcontrolador customizado (migrando de Arduino) | Gerencia motores, sensores de baixo nível e energia. Comunica-se com o computador principal via Serial/USB. |
| **Sensor de Navegação (LIDAR)** | Slamtec RPLIDAR S2 | Sensor 360° para mapeamento e detecção de obstáculos. |
| **Sensor de Profundidade** | Intel RealSense D435i | Utilizada para detecção de obstáculos, análise de cena e navegação segura. |
| **Sensores de Colisão** | 2x Bumpers (dianteiro e traseiro) | Atuam como última linha de defesa contra colisões. |
| **Capacidade de Carga** | 120 kg | Capacidade máxima que a base pode transportar, incluindo o peso do top frame. |
| **Bateria** | Sistema flexível para diferentes pacotes de bateria | O firmware da base identifica o tipo de bateria para estimar a autonomia. |
| **Comunicação com Top Frame** | Conector customizado (a ser definido) | Proverá conexão física e elétrica. |

### 2.2. Módulo Top Frame

O Módulo Top Frame é a parte interativa e funcional da plataforma, acoplada à base.

| Componente | Especificação | Observações |
| :--- | :--- | :--- |
| **Unidade de Processamento** | Raspberry Pi 5 (ou superior) | Executa a lógica de aplicação, UI, e gerenciamento de periféricos do top frame. |
| **Tela Frontal (Touch)** | Tamanho e resolução variáveis | Interface principal de interação com o usuário. Requer resposta imediata e suporte a gestos modernos. |
| **Tela Traseira (Não Touch)** | 29 polegadas, Full HD (1920x1080), vertical | Usada para publicidade, feedback visual e conteúdo dinâmico. |
| **Sensor de Obstáculos Altos** | Slamtec RPLIDAR S2 (diagonal) | Garante a detecção de obstáculos que estão acima do campo de visão do LIDAR da base. |
| **Câmera Frontal** | Webcam padrão | Utilizada para reconhecimento de pessoas e interação. |
| **Sistema de Áudio** | Alto-falantes estéreo e microfone | Para feedback sonoro, síntese de voz e captura de comandos de voz. |
| **Bateria** | Sistema flexível, similar à base | O firmware do top frame gerencia o carregamento e reporta o status. |

## 3. Arquitetura de Comunicação

Esta seção define os protocolos e estratégias de comunicação entre os diferentes componentes da plataforma.

### 3.1. Comunicação Interna (Base e Top Frame)

Dado o requisito de uma comunicação robusta e a necessidade de desacoplamento, recomendamos uma abordagem em duas camadas para a comunicação entre a base e o top frame.

- **Camada Física**: A definição de um **conector customizado** é um passo importante. Este conector deve prover não apenas a alimentação elétrica, mas também uma conexão de dados de alta velocidade. A utilização de um link **Ethernet (via RJ45 integrado ao conector)** é a recomendação principal, oferecendo um throughput de 1 Gbps, baixa latência e alta confiabilidade. Como fallback, para cenários onde a conexão física não é possível ou falha, uma conexão **Wi-Fi Direct (Wi-Fi P2P)** deve ser estabelecida automaticamente entre a base e o top frame.

- **Camada de Software**: Sobre a camada física, o **ROS 2 (Humble Hawksbill)** será o framework de comunicação padrão. Todos os dados de sensores, comandos de controle e estados serão publicados e subscritos através de tópicos ROS 2. Para garantir a interoperabilidade e a evolução do sistema, as mensagens trocadas entre a base e o top frame devem ser padronizadas usando arquivos de definição de interface customizados do ROS 2 (`.msg`, `.srv`, `.action`). Isso substitui a necessidade de usar Google Protocol Buffers diretamente neste link, uma vez que o ROS 2 já possui seu próprio sistema de serialização eficiente (DDS).

#### 3.1.1. Sequência de Inicialização e Descoberta

1.  **Acoplamento Físico**: Ao conectar um top frame à base, a conexão elétrica é estabelecida.
2.  **Handshake Inicial**: A ECU da base e o processador do top frame trocam um sinal de "keep-alive" via um pino dedicado no conector.
3.  **Estabelecimento da Rede**: A conexão Ethernet é ativada. Um servidor DHCP na base atribui um endereço IP estático ao top frame conectado.
4.  **Descoberta ROS 2**: Os nós ROS 2 em ambos os módulos se descobrem automaticamente na rede local através do middleware DDS.
5.  **Troca de Identidade**: O top frame publica sua identidade (ID do modelo, versão de firmware, capacidades) em um tópico ROS 2 específico. A base lê essa informação e carrega a configuração correspondente.

### 3.2. Comunicação Externa

- **Conectividade Wi-Fi**: O robô se conectará a redes Wi-Fi 5 (802.11ac) ou Wi-Fi 6 (802.11ax) para acesso à internet e comunicação com o backend. A prioridade é **baixa latência**. Em caso de falha de conexão, o robô criará um Access Point (AP) próprio para permitir a configuração e diagnóstico local via APP.

- **Comunicação Multi-Robô**: Para a coordenação de tarefas e compartilhamento de mapas, os robôs utilizarão o middleware DDS do ROS 2 sobre a rede Wi-Fi local. Isso permite uma comunicação peer-to-peer eficiente e de baixa latência entre os robôs, sem a necessidade de um broker central para mensagens de tempo real.


## 4. Arquitetura de Software

A arquitetura de software é projetada para ser modular e distribuída, aproveitando o poder do ROS 2 para comunicação em tempo real e a flexibilidade de sistemas operacionais baseados em Linux.

### 4.1. Software Embarcado: Módulo de Base

- **Sistema Operacional**: Ubuntu 22.04 LTS
- **Framework Robótico**: ROS 2 Humble Hawksbill
- **Principais Nós ROS 2**:
    - `/navigation_manager`: Orquestra o stack de navegação (Nav2), processando dados dos sensores (LIDAR, RealSense) para realizar o SLAM, localização e planejamento de trajetória.
    - `/hardware_interface`: Abstrai a comunicação com a ECU, expondo tópicos para controle de motores (`/cmd_vel`) e leitura de sensores de baixo nível (`/battery_state`, `/bumper_state`).
    - `/docking_manager`: Gerencia o processo de acoplamento e desacoplamento com os top frames.
    - `/multi_robot_coordinator`: Responsável pela comunicação com outros robôs para sincronização de mapas e tarefas.

### 4.2. Software Embarcado: Módulo Top Frame

- **Sistema Operacional**: Ubuntu 22.04 LTS (ou uma versão mais leve como Ubuntu Server) rodando em uma Raspberry Pi 5 ou superior.
- **Framework Robótico**: ROS 2 Humble Hawksbill
- **Principais Nós ROS 2**:
    - `/application_logic`: Contém a lógica de negócios específica do top frame (ex: gerenciamento de inventário, controle de portas, etc.).
    - `/ui_manager`: Gerencia as interfaces do usuário (tela touch frontal e tela traseira), publicando o estado da UI e recebendo eventos de interação.
    - `/perception_manager`: Processa dados da câmera frontal para reconhecimento de pessoas e gestos.
    - `/voice_interface`: Integra o microfone e os alto-falantes, utilizando bibliotecas de síntese de voz (TTS) e reconhecimento de voz (STT) para interação por voz.

### 4.3. Interface do Usuário Embarcada

Considerando a necessidade de uma interface moderna com padrões de smartphone (padrão de mercado), usamos a abordagem que combine **performance nativa** com **componentes de UI modernos**.

#### 4.3.1. Tecnologia Recomendada: Flutter Embedded

**Recomendação Principal**: **Flutter para Embedded Linux (Flutter Embedder)**

Flutter é um framework de UI moderno desenvolvido pelo Google que oferece:

- **Componentes Modernos**: Suporte nativo a Material Design 3 e Cupertino (iOS-style), com componentes ricos e atualizados (botões, cards, sliders, navegação em abas, etc.).
- **Gestos e Touch**: Suporte completo a gestos modernos (swipe, pinch, double-tap, long-press) com reconhecimento automático e customizável.
- **Performance Nativa**: Renderização via Skia (engine gráfico de alta performance), compilação para código nativo (ARM64), garantindo fluidez mesmo em hardware limitado como Raspberry Pi.
- **Hot Reload**: Desenvolvimento iterativo rápido com hot reload, permitindo testes rápidos de UI.
- **Integração com ROS 2**: Existem bindings de Dart para ROS 2 (como `rclcpp` via FFI), permitindo comunicação direta com nós ROS 2 sem overhead de WebSocket.
- **Multi-tela**: Suporte nativo para gerenciar múltiplas displays (frontal e traseira) através de um único aplicativo Flutter.
- **Animações Fluidas**: Framework nativo para animações complexas com 60+ FPS, ideal para expressões faciais e feedback visual.

**Arquitetura Recomendada**:
```
┌─────────────────────────────────┐
│  Flutter App (Dart)             │
│  - UI Components (Material 3)   │
│  - Gestos e Interações          │
│  - Expressões e Animações       │
└──────────────┬──────────────────┘
               │
        ┌──────▼──────┐
        │  Dart FFI   │
        │  (C++ Bridge)
        └──────┬──────┘
               │
        ┌──────▼──────────────┐
        │  ROS 2 C++ Nodes    │
        │  (rclcpp)           │
        └─────────────────────┘
```

**Vantagens sobre Qt**:
- Componentes de UI muito mais modernos (Material Design 3 vs. estilos desktop)
- Melhor suporte a gestos e interações touch
- Desenvolvimento mais rápido e intuitivo
- Comunidade maior e mais ativa
- Melhor documentação para UI moderna

**Vantagens sobre Web (React/Svelte)**:
- Performance nativa sem overhead de JavaScript/WebAssembly
- Integração direta com ROS 2 sem latência de WebSocket
- Melhor controle de hardware (GPIO, I2C, etc.)
- Compilação para código nativo (ARM64)

#### 4.3.2. Alternativa: Web Moderna Otimizada (Se Preferência por Web)

Se houver preferência por tecnologias web, a abordagem pode ser mantida com melhorias significativas:

- **Framework**: **SvelteKit** ou **SolidJS** (em vez de React)
  - Compiladores que geram código JavaScript otimizado
  - Sem Virtual DOM (overhead reduzido)
  - Melhor performance em hardware limitado
  - Suporte nativo a Material Design 3 via bibliotecas como `Material Web`

- **Backend Local**: Um nó ROS 2 em **Python** ou **C++** que:
  - Expõe uma API WebSocket otimizada (não Rosbridge genérico)
  - Implementa autenticação e validação
  - Gerencia a serialização de mensagens ROS 2
  - Reduz latência e complexidade

- **Renderização**: Usar **Chromium Embedded Framework (CEF)** em vez de navegador genérico para:
  - Melhor integração com o sistema
  - Controle de recursos
  - Otimizações específicas

**Latência Esperada**:
- Flutter Embedded: < 5ms (comunicação direta)
- Web Otimizada: 10-20ms (via WebSocket local)

#### 4.3.3. Estrutura do Projeto Flutter para Top Frame

```
top_frame_ui/
├── lib/
│   ├── main.dart
│   ├── screens/
│   │   ├── home_screen.dart
│   │   ├── interaction_screen.dart
│   │   ├── status_screen.dart
│   │   └── error_screen.dart
│   ├── widgets/
│   │   ├── robot_expression.dart
│   │   ├── status_indicator.dart
│   │   ├── action_button.dart
│   │   └── gesture_detector_custom.dart
│   ├── models/
│   │   ├── robot_state.dart
│   │   ├── user_interaction.dart
│   │   └── navigation_state.dart
│   ├── services/
│   │   ├── ros2_bridge.dart
│   │   ├── audio_service.dart
│   │   └── perception_service.dart
│   ├── themes/
│   │   ├── app_theme.dart
│   │   └── colors.dart
│   └── utils/
│       ├── logger.dart
│       └── constants.dart
├── windows/
│   └── runner/
│       └── main.cpp  # Embedder para Raspberry Pi
├── pubspec.yaml
└── CMakeLists.txt
```

#### 4.3.4. Componentes de UI Modernos (Material Design 3)

O Flutter fornece componentes modernos prontos para uso:

| Componente | Uso | Exemplo |
| :--- | :--- | :--- |
| **Material Buttons** | Ações primárias e secundárias | `ElevatedButton`, `OutlinedButton`, `TextButton` |
| **Cards** | Agrupamento de conteúdo | Informações de status, opções de ação |
| **Bottom Navigation** | Navegação entre telas | Abas para Home, Histórico, Configurações |
| **Sliders** | Controle de valores contínuos | Ajuste de volume, brilho |
| **Chips** | Seleção de categorias | Filtros, tags |
| **Dialogs** | Confirmações e alertas | Confirmação de ações críticas |
| **Snackbars** | Notificações rápidas | Feedback de ações |
| **Animated Widgets** | Animações fluidas | Transições entre telas, feedback visual |

#### 4.3.5. Suporte a Gestos Modernos

Flutter oferece suporte nativo a gestos:

```dart
GestureDetector(
  onTap: () { /* Toque simples */ },
  onDoubleTap: () { /* Duplo toque */ },
  onLongPress: () { /* Toque longo */ },
  onHorizontalDragEnd: (details) { /* Swipe horizontal */ },
  onVerticalDragEnd: (details) { /* Swipe vertical */ },
  child: ScaleGestureRecognizer(
    onUpdate: (details) { /* Pinch to zoom */ },
  ),
)
```

## 5. Aplicativo Móvel (APP)

O aplicativo móvel é uma peça central para a interação do usuário com o ecossistema de robôs.

### 5.1. Tecnologia Recomendada

- **Framework**: **Flutter**. Para o desenvolvimento multiplataforma (iOS e Android), Flutter se destaca pela sua performance nativa, UI consistente entre as plataformas e um ecossistema de desenvolvimento em rápido crescimento. Ele permite criar interfaces ricas e responsivas, ideais para um aplicativo com as funcionalidades descritas.
- **Versões Mínimas de SO**: Recomenda-se suportar **iOS 13+** e **Android 6.0+ (API 23)**, cobrindo a grande maioria dos dispositivos ativos no mercado.

### 5.2. Funcionalidades Detalhadas

O APP terá dois perfis principais: Administrador e Usuário Comum.

| Perfil | Funcionalidade | Descrição |
| :--- | :--- | :--- |
| **Administrador** | Configuração do Robô | Definir nome, rede Wi-Fi, logo, tema da UI (claro/escuro), e voz do robô. |
| | Gerenciamento de Mapas | Iniciar o processo de mapeamento, editar mapas (adicionar zonas proibidas, zonas de velocidade controlada, pontos de interesse), e definir a localização da estação de recarga. |
| | Acesso a Logs | Visualizar logs de operação, erros e requisições de tarefas para diagnóstico e manutenção. |
| **Usuário Comum** | Cadastro e Perfil | Criar uma conta pessoal, definir preferências de interação (nome, permissão para reconhecimento facial, etc.). |
| | Comunidade | Opt-in para fazer parte da comunidade, permitindo que o robô reconheça o usuário pela face para uma experiência personalizada. |
| | Interação Rápida | Escanear o QR Code de um robô para acessar funções básicas, como ver o status, fazer um pedido ou chamar o robô. |
| | Localização de Robôs | Visualizar em um mapa a localização do robô mais próximo disponível. |
| | Funções Específicas | Acessar funcionalidades exclusivas do top frame acoplado ao robô (ex: escolher um produto de uma prateleira inteligente). |

## 6. Backend e Infraestrutura em Nuvem

Um backend robusto é necessário para orquestrar a comunicação entre os robôs e os aplicativos móveis, além de persistir os dados da plataforma.

- **Arquitetura de Microserviços**: Recomendamos uma arquitetura baseada em microserviços para o backend, implantada em um provedor de nuvem como AWS, Google Cloud ou Azure. Cada serviço terá uma responsabilidade única:
    - **Serviço de Identidade**: Gerencia a autenticação e autorização de usuários e robôs (usando OAuth 2.0 e JWT).
    - **Serviço de Robôs**: Mantém o estado de cada robô (localização, status, bateria, tarefa atual) e expõe uma API para o APP.
    - **Serviço de Mapas**: Armazena e gerencia os mapas criados pelos robôs, permitindo o compartilhamento entre eles.
    - **Serviço de Tarefas**: Orquestra a distribuição de tarefas entre os robôs disponíveis.
- **Comunicação**: A comunicação entre o APP e o backend será feita via **API RESTful (HTTPS)**. A comunicação em tempo real entre o backend e os robôs (para atualizações de status) será feita via **MQTT** ou **WebSockets**, garantindo baixa latência e eficiência.
- **Banco de Dados**: **PostgreSQL** para dados relacionais (usuários, robôs, tarefas) e um banco de dados NoSQL como **MongoDB** ou **DynamoDB** para dados não estruturados (logs, histórico de interações).


## 7. Segurança e Privacidade

A segurança é um pilar fundamental da plataforma, abrangendo desde a comunicação até o armazenamento de dados.

- **Criptografia**: Toda a comunicação externa (robô-backend, app-backend) deve ser criptografada usando **TLS 1.3**. A comunicação interna na rede local também deve ser protegida, e o ROS 2 (com o plugin SROS2) oferece mecanismos para criptografar e autenticar a comunicação entre os nós.
- **Autenticação**: O acesso ao APP e às funções de administrador será protegido por **OAuth 2.0**. A interação física com o robô via QR Code gerará um token de curta duração (JWT) para autorizar operações específicas.
- **Privacidade de Dados**: Os dados do usuário, especialmente dados biométricos como a face, devem ser tratados com o máximo de cuidado. O armazenamento deve ser feito de forma criptografada, e o usuário deve ter controle total sobre seus dados, com a possibilidade de revogar permissões e solicitar a exclusão de suas informações, em conformidade com a LGPD e o GDPR.

## 8. Recomendações e Próximos Passos

1.  **Prova de Conceito (PoC) da Comunicação Base-Top Frame**: O primeiro passo técnico deve ser a construção de um protótipo para validar a comunicação entre a base e um top frame usando a arquitetura recomendada (Ethernet + ROS 2). Isso permitirá identificar e mitigar os riscos de integração no início do projeto.

2.  **Definição do Conector Padrão**: Paralelamente à PoC, a equipe de hardware deve focar na definição e prototipagem do conector customizado. A especificação elétrica e mecânica deste conector é crítica para o sucesso da plataforma modular.

3.  **Desenvolvimento da UI Embarcada com Flutter**: Iniciar o desenvolvimento de uma UI de teste com Flutter para a tela touch. O objetivo é validar a performance, a fluidez das animações, o suporte a gestos modernos e a integração com o ROS 2. Isso fornecerá dados concretos sobre a viabilidade da abordagem em hardware limitado (Raspberry Pi).

4.  **Estruturação do Backend e do APP**: Começar a projetar a arquitetura de microserviços do backend e a estrutura inicial do aplicativo móvel em Flutter. Definir os esquemas de API (OpenAPI) e os modelos de dados será fundamental para o desenvolvimento paralelo das equipes.

5.  **Validação de Performance**: Realizar testes de performance em hardware real (Raspberry Pi 5) para validar:
   - Latência de renderização (target: < 16ms para 60 FPS)
   - Latência de interação touch (target: < 100ms)
   - Consumo de memória e CPU
   - Integração com ROS 2 (latência < 5ms)

## 9. Comparação de Tecnologias de UI

Para referência, aqui está uma comparação entre as opções avaliadas:

| Aspecto | Flutter Embedded | Qt/QML | Web (Svelte) |
| :--- | :--- | :--- | :--- |
| **Componentes Modernos** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **Suporte a Gestos** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Performance** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Integração ROS 2** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Curva de Aprendizado** | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Comunidade** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Maturidade** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Desenvolvimento Rápido** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Latência** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |



