# Bancada de Latência DDS e Tuning de QoS

> Entrega do **Mês 5** (Sprints S9–S10) — relatório `COMP_M05_01_LATENCIA_TUNING_DDS`.
> Código: `robot_ws/tools/latency/` (branch `worktree-latency-bench`).

Mede a latência **publicação → callback** dos fluxos do robô, sem depender do hardware. Os sensores são emulados com o mesmo tipo de mensagem, tamanho e frequência dos reais, e passam pelo mesmo middleware DDS. Assim a medida isola a camada de software: serialização, transporte, desserialização e despacho.

## Componentes

| Script | Função |
| :--- | :--- |
| `sensor_emulator.py` | Publica LiDAR, câmera (JPEG ou crua) e `cmd_vel` com buffers pré-alocados; carimba `header.stamp` e numera as mensagens |
| `latency_probe.py` | Processo separado que assina os fluxos e registra o instante de chegada de cada mensagem |
| `rest_latency.py` | Mede ida e volta de endpoints HTTP da pilha |
| `analyze_latency.py`, `report_figures.py` | Estatísticas (média, p50, p95, p99, máx., jitter, perda) e gráficos |
| `run_bench.sh` | Roda a matriz RMW × QoS × câmera, com proteções contra travamento |

```bash
cd robot_ws
tools/latency/run_bench.sh                          # perfil leve, ~5 min
tools/latency/run_bench.sh --profile full           # inclui câmera RGB crua (900 KB/quadro)
tools/latency/run_bench.sh --profile full --cpu-load 4 --label carga   # 4 núcleos ocupados
```

Não precisa de `colcon build`: os scripts usam o `rclpy` de `/opt/ros/humble`. Para não travar a máquina, a bancada pula o cenário se houver menos de 1 GB de RAM livre, roda com `nice` e `timeout`, usa um domínio DDS isolado (`ROS_DOMAIN_ID=77`) e não usa Gazebo.

## Fluxos emulados

| Tópico | Tipo | Tamanho | Frequência | Equivalente real |
| :--- | :--- | :--- | :---: | :--- |
| `/latency_bench/scan` | `LaserScan` | ≈ 8,4 KB | 10 Hz | LiDAR 2D |
| `/latency_bench/image_raw/compressed` | `CompressedImage` | 60 KB | 15 Hz | RealSense em JPEG |
| `/latency_bench/image_raw` | `Image` rgb8 640×480 | ≈ 900 KB | 15 Hz | RealSense crua |
| `/latency_bench/cmd_vel` | `TwistStamped` | 48 B | 20 Hz | Comando de velocidade |

## Resultados (dezembro de 2026, Intel i5-11300H, 8 núcleos, 7,5 GB)

Matriz: Fast DDS e Cyclone DDS × best effort e reliable, 30 s por cenário, sem carga e com 4 núcleos ocupados.

**Sensores e comandos (LiDAR, JPEG, `cmd_vel`)**: média ≤ 1,25 ms, p95 ≤ 3,8 ms e perda ≤ 0,83 % nos 16 cenários. A meta de 80 ms fica com margem de quase duas ordens de grandeza.

**Imagem RGB crua (900 KB):**

| Condição | Configuração | Média (ms) | p95 (ms) | Máx. (ms) | > 100 ms | Perda |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| Sem carga | Fast DDS / best effort | 1,88 | 2,15 | 3,1 | 0 | 16,9 % |
| Sem carga | Fast DDS / reliable | 10,08 | 12,86 | 13,8 | 0 | 0,2 % |
| Sem carga | Cyclone DDS / best effort | 1,77 | 3,08 | 3,6 | 0 | 26,2 % |
| Sem carga | Cyclone DDS / reliable | 4,66 | 5,94 | 74,5 | 0 | 0,0 % |
| Com carga | Fast DDS / reliable | 1,51 | 1,57 | 12,3 | 0 | 0,0 % |
| Com carga | Cyclone DDS / reliable | 4,99 | 2,32 | 302,3 | 6 / 419 | 0,2 % |

**REST** (`top_frame_drivers`, `GET /openapi.json`, 500 requisições): média de 2,84 ms, p95 de 3,33 ms, sem falhas.

### Repetição em um segundo computador

Os 16 cenários foram repetidos com a mesma bancada em outro computador: Intel de 1,60 GHz, 12 núcleos lógicos, 23,4 GB de RAM, governador `powersave`. Como o processador é outro, os valores não são diretamente comparáveis aos anteriores. A tabela traz o pior valor de cada fluxo entre as configurações de DDS e QoS:

| Condição | Fluxo | Pior média (ms) | Pior p95 (ms) | Máx. (ms) | Perda máx. |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Sem carga | LiDAR | 0,92 | 1,10 | 1,34 | 0 % |
| Sem carga | JPEG 60 KB | 0,99 | 1,22 | 1,95 | 0 % |
| Sem carga | `cmd_vel` | 2,45 | 7,87 | 10,53 | 0 % |
| Sem carga | RGB crua | 8,82 | 10,56 | 11,41 | 0 % |
| Com carga | LiDAR | 0,33 | 0,45 | 0,54 | 0 % |
| Com carga | JPEG 60 KB | 0,34 | 0,49 | 0,60 | 0 % |
| Com carga | `cmd_vel` | 0,84 | 2,62 | 3,15 | 0 % |
| Com carga | RGB crua | 2,92 | 3,26 | 3,96 | 0,44 % |

A meta de 80 ms foi atendida em todos os cenários. As perdas altas em best effort e os picos do Cyclone DDS reliable não se repetiram, o que indica que dependem do computador.

## Conclusões do tuning

1. A pior média em todos os cenários foi **10,08 ms**, o que atende à meta de **< 80 ms**.
2. **Manter Fast DDS**: o Cyclone DDS reliable teve picos acima de 100 ms com mensagens grandes, compatíveis com a retransmissão de fragmentos (ciclo heartbeat/ACKNACK).
3. **Best effort descarta o quadro inteiro** quando falta um fragmento. Imagem crua não deve trafegar assim; a câmera em JPEG, já adotada no supervisório, é a opção recomendada.
4. **Gestão de energia da CPU** importa: com o governador `powersave`, a latência da imagem reliable caiu de 10,1 para 1,5 ms quando os núcleos estavam ocupados. Avaliar o governador `performance` no computador embarcado.

## Limitações

Sensores emulados em computadores de desenvolvimento. A medida não inclui a latência interna dos sensores e dos drivers. Os valores incluem a sobrecarga do `rclpy`, por isso são um limite superior em relação aos nós C++. A confirmação com LiDAR e RealSense físicos fica para a continuidade dos ensaios de campo.
