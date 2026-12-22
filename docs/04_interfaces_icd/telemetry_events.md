# Telemetria, Eventos e Observabilidade

> Base para os KPIs do **Mês 6** (`COMP_M06_01_LEVANTAMENTO_KPIs`).
> Código: `robot_ws/modules/observability_service`. Schema: `robot_ws/data/local-db-sql-schema/db/init/020_observability_schema.sql` e `022_observability_latest_metrics.sql`.

O `observability_service` recebe eventos dos módulos (via gRPC e tópicos ROS 2), normaliza e persiste em PostgreSQL 16, no schema `observability`. A apuração de KPIs fica desacoplada da lógica de controle do robô.

```mermaid
flowchart LR
    HB[robot_control_api / FHIR] -->|eventos de negócio| OBS
    BO[business_orchestrator] -->|order_finished, task_requested| OBS
    ROM[ros2_orchestration_module] -->|navegação, periféricos| OBS
    OBS[observability_service<br/>porta 15054] --> PG[(PostgreSQL<br/>schema observability)]
    PG --> PY[pandas: KPIs]
    PG --> UI[supervisório web]
```

## Tabelas

| Tabela (`observability.*`) | Granularidade | KPIs alimentados |
| :--- | :--- | :--- |
| `events` | 1 linha por evento (negócio, técnico ou periférico) | Sucesso logístico, colisões, latência (`duration_ms`) |
| `event_rollups_hourly` | Agregação horária (contagem, soma/mín./máx. de `duration_ms`) | Throughput, séries históricas |
| `peripherals` | Cadastro de periféricos | — |
| `peripheral_status_intervals` | Intervalos `[started_at, ended_at]` por periférico | Disponibilidade (*uptime*), MTBF |
| `health_samples`, `latest_metrics` | Séries numéricas (`metric`, `value`, `sampled_at`) | CPU, memória, bateria, temperatura |

```sql
CREATE TABLE IF NOT EXISTS observability.events (
    event_id       UUID PRIMARY KEY,
    event_type     TEXT        NOT NULL,
    category       TEXT        NOT NULL CHECK (category IN ('business','technical','peripheral')),
    occurred_at    TIMESTAMPTZ NOT NULL,
    source_module  TEXT        NOT NULL,
    severity       TEXT        NOT NULL CHECK (severity IN ('debug','info','warn','error','critical')),
    task_id        TEXT        NOT NULL DEFAULT '',
    duration_ms    BIGINT,
    payload        JSONB       NOT NULL DEFAULT '{}'::jsonb
);
```

O acesso usa o role `observability_app`, restrito a DML (sem `CREATE`). Ver [hardening](../07_safety_minimum/security_hardening.md).

## Catálogo de eventos

Definido em `observability_service/domain/catalog.py`. Um evento que não está no catálogo é rejeitado.

| Categoria | Eventos |
| :--- | :--- |
| Negócio | `task_requested`, `order_finished`, `waypoint_leg_finished`, `confirmation_resolved`, `interaction_started`, `interaction_finished`, `patrol_lap_completed`, `patrol_run_finished`, `palm_identified`, `enrollment_finished`, `reward_delivered` |
| Técnico | `module_error`, `source_availability_changed`, `robot_activity_changed`, `access_audited` |
| Periférico | `peripheral_status_changed`, `bumper_collision`, `emergency_button_pressed`, `emergency_button_released`, `charging_started`, `charging_ended`, `door_cycle`, `navigation_recovery`, `localization_changed` |
| Amostra | `peripheral_sample` |

Métricas aceitas em `peripheral_sample` (unidade no nome): `battery.percentage_pct`, `battery.voltage_v`, `battery.plugged`, `base.ecu_temperature_c`, `base.internal_temperature_c`, `base.driver_current_a`, `base.charging_current_a`, `system.cpu_load_1m`, `system.memory_used_pct`, `system.disk_used_pct`, `network.signal_pct`.

## KPIs derivados

| KPI | Fórmula | Fonte | Meta |
| :--- | :--- | :--- | :---: |
| Taxa de sucesso logístico | missões concluídas / total × 100 | `events` (`order_finished`) | ≥ 97 % |
| Taxa de colisões | eventos de colisão / total de missões × 100 | `events` (`bumper_collision`) | < 0,3 % |
| Latência média | média de `t_recebimento − t_envio` | `duration_ms` e carimbos DDS | < 100 ms (otim. < 80 ms) |
| Disponibilidade | T_online / (T_online + T_indisponível) × 100 | `peripheral_status_intervals` | ≥ 95 % |
| Throughput e consumo | missões/hora; % CPU e RAM | `event_rollups_hourly`, `health_samples` | sem saturação |

Resultados: [KPIs e aceitação de campo](../06_testing/kpis_field_acceptance.md) e [bancada de latência](../06_testing/latency_bench.md).
