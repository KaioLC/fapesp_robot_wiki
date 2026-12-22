# API HL7-FHIR (`hospital_bridge`) e Harness de Validação

> Entrega do **Mês 4** (Sprints S7–S8) — relatório `COMP_M04_01_API`.
> Repositórios: [`fhir_mock_api`](https://github.com/KaioLC/fhir_mock_api), [`harness_fhir`](https://github.com/KaioLC/harness_fhir), orquestrados em [`harness_mock_api_hosp`](https://github.com/KaioLC/harness_mock_api_hosp).

A integração do robô com o hospital segue o padrão **HL7 FHIR** (recursos `Task`, `Device` e `Location`). Para validar o fluxo sem um sistema hospitalar real (HIS/ERP), foram construídos:

- **`fhir_mock_api`** (`sd_hl7fhir_api`) — mock-server FastAPI (porta `9123`), validação de esquema com Pydantic e estado em memória (`state_store.py`);
- **documentação OpenAPI 3.1** gerada automaticamente em `/docs` (Swagger) e `/openapi.json`;
- **`harness_fhir`** (`sd_hl7fhir_harness`) — aplicação React + TypeScript (porta `5173`) para disparar ordens e acompanhar os estados ponta a ponta.

No robô, o papel de `hospital_bridge` é exercido pelo `robot_control_api` (módulo `fhir`) e pelo `business_orchestrator` (app `delivery`). Veja a [arquitetura de módulos](../03_architecture/architecture_modules.md).

## Subindo o ambiente

Os dois serviços são repositórios independentes importados com `vcstool` (manifesto `core.repos`):

```bash
git clone git@github.com:KaioLC/harness_mock_api_hosp.git
cd harness_mock_api_hosp
make repos-import      # clona modules/fhir_mock_api e modules/harness_fhir
make docker-build
make docker-up
# API:     http://localhost:9123/docs
# Harness: http://localhost:5173
```

```yaml
# docker-compose.yml (trecho)
services:
  fhir-api:
    container_name: fhir_mock_api_service
    ports: ["9123:9123"]
    networks: [mock-hospital-net]
  harness:
    container_name: harness_fhir_service
    ports: ["5173:5173"]
    environment:
      - VITE_API_URL=http://localhost:9123
      - VITE_SD_SERVER_URL=${VITE_SD_SERVER_URL:-http://localhost:3000}
      - VITE_ROBOT_API_URL=${VITE_ROBOT_API_URL:-http://localhost:8000}
    depends_on: [fhir-api]
```

## Endpoints

| Recurso / Rota | Métodos | Roteador (`app/routers/`) | Finalidade |
| :--- | :--- | :--- | :--- |
| `/fhir/Task`, `/fhir/Task/{id}` | `POST`, `GET`, `PATCH` | `task_router.py` | Criar, listar (filtros `status`, `owner`), consultar e atualizar ordens de transporte |
| `/fhir/Device`, `/fhir/Device/{id}` | `POST`, `GET` | `device_router.py` | Registrar e consultar robôs/agentes de transporte |
| `/fhir/Location`, `/fhir/Location/{id}` | `POST`, `GET` | `location_router.py` | Setores, postos de enfermagem e pontos de coleta/entrega |
| `/health`, `/docs` | `GET` | `health_router.py` / FastAPI | Healthcheck e Swagger |

## Ciclo de vida de uma ordem (`Task`)

```mermaid
stateDiagram-v2
    [*] --> requested: POST /fhir/Task (201)
    requested --> accepted: PATCH owner=Device/ROBOT
    accepted --> in_progress: PATCH status
    in_progress --> completed: PATCH status + businessStatus
    completed --> [*]
```

**Criação** (`POST /fhir/Task` → `201 Created`, cabeçalho `Location: /fhir/Task/{id}`):

```json
{
  "resourceType": "Task",
  "id": "task-30b57925",
  "status": "requested",
  "intent": "order",
  "priority": "routine",
  "description": "Transporte de bolsa de sangue O-",
  "location": { "reference": "Location/nurse-station-01", "display": "Nurse Station - 1" },
  "authoredOn": "2026-09-04T17:13:35.841016Z",
  "lastModified": "2026-09-04T17:13:35.841028Z"
}
```

**Aceite pelo robô** (`PATCH /fhir/Task/{id}` → `200 OK`; só os campos alterados são enviados e `lastModified` é atualizado pelo servidor):

```json
{
  "status": "accepted",
  "owner": { "reference": "Device/MOCK-ROBOT-01", "display": "Robo Simulado 01" },
  "businessStatus": { "text": "Robo aceitou a ordem e iniciou preparacao" }
}
```

## Matriz de validação

| Cenário | Método e rota | HTTP | Comportamento validado |
| :--- | :--- | :---: | :--- |
| Criação de ordem | `POST /fhir/Task` | 201 | Persistência, cabeçalho `Location`, status `requested` |
| Aceite pelo robô | `PATCH /fhir/Task/{id}` | 200 | Vínculo de `owner` e transição para `accepted` |
| Em trânsito e conclusão | `PATCH /fhir/Task/{id}` | 200 | `in-progress` → `completed`, `lastModified` atualizado |
| Fila filtrada | `GET /fhir/Task?status=requested` | 200 | Recuperação seletiva por `status` e/ou `owner` |
| ID inexistente | `GET`/`PATCH /fhir/Task/invalido` | 404 | Rejeição com mensagem estruturada |
| Payload inválido | `POST`/`PATCH /fhir/Task` | 422 | Validação estrita de esquema (Pydantic/OpenAPI) |

Testes automatizados da API: `fhir_mock_api/tests/` (`test_health.py`, `test_locations.py`, `test_devices.py`, `test_tasks.py`), executados com `pytest`. O harness é validado manualmente, pela interface. Ver [Estratégia de testes](../06_testing/test_strategy.md).

## Limitações

- Persistência em memória e autenticação simplificada: o mock-server serve à validação em laboratório.
- No robô, o acesso externo passa pelo gateway único `robot_control_api` (porta 3001, tokens EdDSA). Ver [Hardening de segurança](../07_safety_minimum/security_hardening.md).
- Latência da camada REST medida no Mês 5: ver [Bancada de latência](../06_testing/latency_bench.md).

## Referências

- HL7 International. *FHIR — Task, Device and Location Resources*. <https://hl7.org/fhir/>
- OpenAPI Initiative. *OpenAPI Specification v3.1.0*. <https://spec.openapis.org/oas/v3.1.0>
