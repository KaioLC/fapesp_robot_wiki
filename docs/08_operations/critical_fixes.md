# Correções de Bugs Críticos (Estabilização)

> Entrega do **Mês 6** — relatório `COMP_M06_03_CORRECAO_BUGS`.

Inventário das falhas críticas corrigidas antes dos ensaios de campo. Cada item tem sintoma, causa e correção, para servir de referência se o problema voltar.

| ID | Módulo | Falha / causa | Correção |
| :--- | :--- | :--- | :--- |
| BUG-01 | `robot_nav` | `ros2_orchestrator_node` instanciado duas vezes e nós globais fora de grupo no launch | Desduplicação em `bringup_navigation.launch.py` e reorganização dos grupos |
| BUG-02 | `robot_description` / `usb_cam` | RealSense e webcam trocavam de `/dev/video*` entre boots | Regras udev persistentes (`99-robot-devices.rules`); ver [sensores](../03_architecture/sensors_drivers.md) |
| BUG-03 | rosdep | `rosdep/socialdroids-python.yaml` apagado, quebrando `make install-deps` | Arquivo restaurado e sincronizado |
| BUG-04 | perfil `promoter` | Variáveis do `promoter.env` não chegavam ao contêiner (caía para `localhost`) | Mapeamento explícito em `profiles/promoter.compose.yml` |
| BUG-05 | `business_orchestrator` | Chamadas HTTP diretas ao leitor de palma, fora dos contratos | Arquitetura hexagonal (`PalmReaderPort`) e contrato `RApiPosService` (`pos_palm_api.proto`) no gateway |
| BUG-06 | PostgreSQL | Role legado `map_manager_app` ativo e senha obsoleta exigida | Migração idempotente `018_drop_map_manager_role.sql` |
| BUG-07 | migrações | `initdb.d` ignorado em bancos já povoados; FK falhando por paradas de rota órfãs | `scripts/robot-db-migrate.sh` com backup, resolução de órfãos e migrações idempotentes |
| BUG-08 | `ros2_orchestration_module` | Aceitava waypoints de um mapa diferente do ativo | Validação de `map_id` contra `setup_management.maps` antes de enviar ao Nav2 |
| BUG-09 | `speech_service`, Docker | Cadência fixa do Piper TTS; `node_modules` e `@generated` vazando para o build | `SPEECH_PIPER_LENGTH_SCALE`, PulseAudio nativo e `.dockerignore` revisado |

## Migração segura do banco (`robot-db-migrate.sh`)

| Etapa | O que faz | Salvaguarda |
| :--- | :--- | :--- |
| 1. Backup | `pg_dump` dentro da própria imagem do Postgres | Evita incompatibilidade de versão cliente/servidor |
| 2. Resolução automática | Liga paradas de rota órfãs quando o nome é único | Preserva rotas válidas |
| 3. Trava | Lista referências ambíguas e para | Só apaga com `--delete-orphan-route-stops` |
| 4. Aplicação | Roda as migrações a partir da `007` | Mesmo resultado em bancos novos e antigos |

## Verificação

| IDs | Como foi verificado | Resultado |
| :--- | :--- | :--- |
| BUG-01 a 03 | `test_bringup_navigation_launch.py`, reconexão USB conferindo `/dev/camera_*`, `make install-deps` (rosdep) em ambiente limpo | Orquestrador único; symlinks estáveis; rosdep sem erros |
| BUG-04, 05 | Subida do perfil `promoter`, testes da máquina de estados com `MockPalmReader` e `GrpcPalmReaderClient` | Variáveis propagadas; HTTP isolado no gateway |
| BUG-06 a 08 | `robot-db-migrate.sh` sobre dump legado; envio de waypoint de mapa inativo | Role removido; migrações idempotentes; waypoint rejeitado |
| BUG-09 | Ajuste de `SPEECH_PIPER_LENGTH_SCALE` em execução; `docker build --no-cache` | Dicção ajustável; builds herméticos |
