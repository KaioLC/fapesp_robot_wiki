# KPIs Logísticos e Ensaios de Aceitação

> Entrega do **Mês 6** (Sprints S11–S12) — relatório `COMP_M06_01_LEVANTAMENTO_KPIs`.
> Definições e fontes de dados: [Telemetria e eventos](../04_interfaces_icd/telemetry_events.md).

## Metodologia

A validação combina duas camadas:

1. **Simulação em volume (Gazebo)**: corredores, obstáculos estáticos e perturbações repetíveis, para indicadores de eventos raros. A meta de colisões < 0,3 % exige centenas de execuções.
2. **Validação física em ambiente controlado**: o robô real executa o fluxo de entrega completo, confirmando fusão sensorial, Nav2 e integração dos módulos.

Os KPIs são calculados por scripts Python/pandas sobre o schema `observability`:

```python
def compute_logistics_kpis(events_df, health_df) -> dict:
    missions = events_df[events_df["event_type"].isin(["mission_completed", "mission_failed"])]
    total = len(missions)
    succeeded = (missions["event_type"] == "mission_completed").sum()
    collisions = (events_df["event_type"] == "navigation_collision").sum()
    lat = events_df.loc[events_df["duration_ms"].notna(), "duration_ms"]
    return {
        "success_rate_pct": succeeded / total * 100.0 if total else 0.0,
        "collision_rate_pct": collisions / total * 100.0 if total else 0.0,
        "latency_mean_ms": float(lat.mean()) if not lat.empty else None,
        "latency_p95_ms": float(lat.quantile(0.95)) if not lat.empty else None,
    }
```

## Protocolo do ensaio físico

50 missões consecutivas de entrega entre pontos mapeados. Uma missão conta como sucesso quando o robô chega ao destino sem colisão, sem o Nav2 abortar e sem intervenção manual.

## Resultados

| KPI | Meta | Resultado | Situação |
| :--- | :---: | :--- | :--- |
| Taxa de sucesso logístico | ≥ 97 % | **100 %** (50/50) | Atendido |
| Taxa de colisões | < 0,3 % | **0 %** (0/50) | Atendido no ensaio físico; validação em volume prevista em Gazebo |
| Latência média | < 100 ms (otim. < 80 ms) | Instrumentada no pipeline; **10,08 ms** no pior caso da bancada do Mês 5 | Ver [bancada de latência](latency_bench.md) |
| Disponibilidade | ≥ 95 % | Sem quedas nas 50 entregas | Quantificada via `peripheral_status_intervals` |
| Throughput e consumo | sem saturação | Instrumentados no pipeline | Via `health_samples` |

## Limitações

50 missões confirmam a taxa de sucesso, mas são poucas para afirmar a taxa de colisões < 0,3 % com significância estatística. Para isso é preciso a campanha em volume no Gazebo e um piloto em ambiente hospitalar real (Fase 2).
