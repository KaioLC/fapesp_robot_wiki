# Sensores de Percepção e Drivers ROS 2

> Entrega do **Mês 1** (`COMP_M01_02_PACOTES_SENSORES`). Validação feita em conjunto com a frente de eletrônica (TT-4).

Os drivers dos sensores 3D candidatos ao Top Frame foram compilados e validados em **Ubuntu 22.04 + ROS 2 Humble**, num workspace `colcon` dedicado:

```text
fapesp_pkgs/src/
├── aurora_ros-ros2      # Slamtec Aurora (slamware_ros_sdk)
├── OrbbecSDK_ROS2       # câmeras Orbbec (orbbec_camera)
└── unilidar_sdk2        # Unitree 4D LiDAR L2 (unitree_lidar_ros2)
```

| Sensor | Pacote ROS 2 | Interface física | Tópicos principais | Status |
| :--- | :--- | :--- | :--- | :--- |
| Slamtec Aurora (localização e mapeamento) | `slamware_ros_sdk` | Ethernet (`192.168.11.1`) | `/scan`, `/odom`, `/slamware_map`, TF estática | Compilado e validado |
| Unitree 4D LiDAR L2 | `unitree_lidar_ros2` | UDP (`192.168.1.62:6101`) ou serial | `/unilidar/cloud` (`PointCloud2`), `/unilidar/imu` (`Imu`) | Compilado e validado |
| Orbbec Gemini 335 / 336L e Femto Bolt | `orbbec_camera` | USB 3.0 | `device_status` (`DeviceStatus`), RGB-D sob demanda | Compilado e validado |

## Notas de integração

**Slamtec Aurora**: o nó `slamware_ros_sdk_server_node` remapeia `map` para `slamware_map`, para não colidir com o mapa do Nav2, e publica TFs estáticas entre `base_link`, `laser` e `imu_link`.

**Unitree L2**: a documentação oficial cita Ubuntu 20.04/Foxy, mas o pacote compila no Humble. O build exige o cabeçalho `unitree_lidar_sdk_pcl.h` do `unitree_lidar_sdk` no caminho de *includes*. Modo UDP: `initialize_type: 2`, `use_system_timestamp: true`.

**Orbbec**: cada família de câmera tem seu próprio launch:

```bash
ros2 launch orbbec_camera femto_bolt.launch.py
ros2 launch orbbec_camera gemini_330_series.launch.py
```

Para usar duas câmeras ao mesmo tempo, cada instância recebe um `camera_name` próprio (por exemplo `camera_bolt` e `camera_gemini`) e a nuvem de pontos densa fica desligada quando não é necessária, para economizar banda.

## Nomes de dispositivos persistentes (udev)

Para que `/dev/video*` e `/dev/ttyUSB*` não troquem de ordem entre reinicializações (BUG-02 do Mês 6), os periféricos recebem *symlinks* fixos em `99-robot-devices.rules`:

| Periférico | VID:PID | Symlink |
| :--- | :--- | :--- |
| ECU da base móvel | fabricante próprio | `/dev/robot_ecu` |
| LiDAR frontal RPLIDAR S2 | `10c4:ea60` + serial | `/dev/laser_front_rplidar_s2` |
| LiDAR superior (S2 / C1 / A1) | `10c4:ea60` + serial | `/dev/laser_top_rplidar_*` |
| Intel RealSense D435i | `8086:0b3a` + serial | `/dev/camera_realsense` |
| Webcam Logitech C270 (HRI) | `046d:0825` | `/dev/camera_logitech` |

## Pendências

A calibração extrínseca fina entre LiDAR e câmeras depende da carcaça definitiva do Top Frame (frente de mecânica).
