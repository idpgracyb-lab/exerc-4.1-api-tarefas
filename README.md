# Exercício 4.1 — API REST de TODO list (POST, GET e PUT)

API REST mínima, feita com **FastAPI**, que serve de backend para uma aplicação
de lista de tarefas. Os dados ficam **em memória** (um `dict`) e são apagados
quando o servidor reinicia.

## Recurso `tarefa`

```json
{ "id": 1, "titulo": "estudar APIs", "concluida": false }
```

## Endpoints

| Método | Rota            | Corpo                                      | Resposta |
|--------|-----------------|--------------------------------------------|----------|
| GET    | `/health`       | —                                          | `200` `{"status":"ok"}` |
| POST   | `/tarefas`      | `{"titulo": "<str>"}`                      | `201` tarefa criada (`concluida: false`) |
| GET    | `/tarefas/{id}` | —                                          | `200` a tarefa; `404` se não existe |
| GET    | `/tarefas`      | —                                          | `200` lista de tarefas |
| PUT    | `/tarefas/{id}` | `{"titulo": "<str>", "concluida": <bool>}` | `200` tarefa atualizada; `404` se não existe |

O `id` é autoincrementado a partir de `1`.

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

Documentação interativa gerada pelo FastAPI: <http://localhost:8000/docs>

## Testando com curl

```bash
curl -s http://localhost:8000/health
curl -s -X POST http://localhost:8000/tarefas -H "Content-Type: application/json" -d '{"titulo":"estudar APIs"}'
curl -s http://localhost:8000/tarefas/1
curl -s -X PUT http://localhost:8000/tarefas/1 -H "Content-Type: application/json" -d '{"titulo":"estudar APIs REST","concluida":true}'
curl -s http://localhost:8000/tarefas
```

## Validação

Com a API rodando (e recém-reiniciada), em outro terminal:

```bash
autograde validar 4.1
```
