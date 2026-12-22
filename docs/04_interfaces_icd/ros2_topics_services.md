# Tópicos, Serviços e Perfis de QoS ROS 2

> Consolida as interfaces ROS 2 documentadas nos Meses 1, 2 e 5 (`COMP_M01_01_PIPELINE`, `COMP_M02_01_SUPERVISOR`, `COMP_M05_01_LATENCIA_TUNING_DDS`).
> Distribuição: **ROS 2 Humble**. RMW em uso: **Fast DDS** (`rmw_fastrtps_cpp`, padrão da distribuição).

## Configuração do barramento DDS

| Variável | Valor padrão | Onde é definida | Efeito |
| :--- | :--- | :--- | :--- |
| `ROS_LOCALHOST_ONLY` | `1` | `scripts/robot-*-run.sh` | Descoberta e tráfego DDS restritos ao loopback (ver [hardening](../07_safety_minimum/security_hardening.md)) |
| `ROS_DOMAIN_ID` | `0` | `.env` / scripts de execução | Segrega grafos ROS 2 na mesma rede |
| `RMW_IMPLEMENTATION` | não definida (Fast DDS) | — | Recomendação do Mês 5: manter Fast DDS |

Para acessar o grafo a partir de outra máquina, defina `ROS_LOCALHOST_ONLY=0` no `.env`.

## Camada de abstração de hardware (base móvel)

Interface exposta pelo `sd-robot-comm-serial` (o `sensor_bridge` do plano), que traduz o protocolo serial da ECU em tópicos padrão:

| Fluxo | Tópico | Tipo | Função |
| :--- | :--- | :--- | :--- |
| Atuação | `/cmd_vel` | `geometry_msgs/msg/Twist` | Velocidades linear/angular → comandos seriais dos motores (quadros com CRC) |
| Odometria | `/odom`, `/odometry/filtered` | `nav_msgs/msg/Odometry` | Integração dos encoders em estimativa de pose |
| Energia | `/robot_base/battery` | `sensor_msgs/msg/BatteryState` | Tensão, corrente e estado de carga |
| Diagnósticos | `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | Temperatura, falhas de comunicação e estado da ECU |

Drivers dos sensores de percepção: ver [Sensores e drivers](../03_architecture/sensors_drivers.md).

## Tópicos consumidos pelo supervisório (`robot_supervisor`)

Configuração em `src/config/rosConfig.js` ([`KaioLC/robot_supervisor`](https://github.com/KaioLC/robot_supervisor)), via `rosbridge_server` na porta `9090`:

| Tópico | Tipo | Dir. | Taxa (ms) | Uso |
| :--- | :--- | :---: | :---: | :--- |
| `/robot_base/battery` | `sensor_msgs/msg/BatteryState` | Sub | 5000 | Porcentagem e tensão da bateria |
| `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | Sub | 1000 | Saúde de hardware, CPU, RAM, temperatura |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Pub | 100 | Teleoperação |
| `/odometry/filtered` | `nav_msgs/msg/Odometry` | Sub | 100 | Pose e velocidade |
| `/robot_base/imu` | `sensor_msgs/msg/Imu` | Sub | 100 | Orientação e aceleração |
| `/scan_front_points2`, `/scan_top_points2` | `sensor_msgs/msg/PointCloud2` | Sub | 200 | Nuvens de pontos dos LiDARs (com *throttle*) |
| `/map` | `nav_msgs/msg/OccupancyGrid` | Sub | on-change | Mapa global 2D |
| `/local_costmap/costmap` | `nav_msgs/msg/OccupancyGrid` | Sub | on-change | Costmap local |
| `/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | Sub | 100 | Vídeo JPEG (picture-in-picture) |
| `/SmNavTest/smacc/status` | `smacc2_msgs/msg/SmaccStatus` | Sub | on-change | Estado da máquina de estados SMACC2 |

## Serviços de operação

| Ação | Serviço | Tipo | Requisição |
| :--- | :--- | :--- | :--- |
| Ativar / desativar parada de emergência | `/emergency_stop` | `std_srvs/srv/SetBool` | `{"data": true}` / `{"data": false}` |
| Entrar em standby | `/enter_stand_by` | `std_srvs/srv/Trigger` | `{}` |
| Iniciar / cancelar docking | `/toggle_docking_mode` | `std_srvs/srv/SetBool` | `{"data": true}` / `{"data": false}` |

## Perfis de QoS por classe de tópico

Configuração declarada no nó de orquestração (`ros2_orchestration_module/src/ros2/rom_node.cpp`), revisada com os dados do [ensaio de latência do Mês 5](../06_testing/latency_bench.md):

| Classe de tópico | QoS atual | Recomendação | Evidência (Mês 5) |
| :--- | :--- | :--- | :--- |
| LiDAR e câmera JPEG (live view) | `SensorDataQoS` (best effort) | Manter | Média ≤ 1,25 ms, perda 0 % |
| Comandos e estado (`cmd_vel`, status, `/initialpose`) | `QoS(10)` reliable | Manter reliable | ≈ 1 ms sem perda; entrega garantida é requisito de segurança |
| Mapa (`/map`) | `QoS(1).reliable().transient_local()` | Manter | O map server publica com *latch*: assinantes tardios recebem o último mapa |
| Imagem RGB não comprimida | não trafega pelo orquestrador | Não usar best effort; preferir JPEG | Best effort perdeu 16,9–26,2 % dos quadros |
| Implementação RMW | Fast DDS | Manter | Cyclone DDS reliable teve picos > 100 ms com mensagens de 900 KB |
