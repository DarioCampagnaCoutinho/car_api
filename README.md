# Car API

API REST de usuários construída com FastAPI.

## Visão geral

- Framework: FastAPI
- Validação de dados: Pydantic
- Gerenciamento de dependências: Poetry
- Runtime Python: `>=3.13`
- Armazenamento atual: lista em memória (`car_api/db.py`)

## Funcionalidades atuais

- Health check da aplicação
- Criação de usuário
- Listagem de usuários
- Atualização de usuário por ID
- Remoção de usuário por ID

## Estrutura do projeto

```text
car_api/
├── car_api/
│   ├── app.py                 # Aplicação FastAPI e registro de rotas
│   ├── db.py                  # Banco em memória (lista USERS)
│   ├── routers/
│   │   └── users.py           # Endpoints de usuários
│   └── schemas/
│       └── users.py           # Schemas Pydantic
├── tests/
├── pyproject.toml
└── README.md
```

## Pré-requisitos

- Python 3.13+
- Poetry instalado: <https://python-poetry.org/docs/#installation>

## Instalação

```bash
git clone <url-do-repositorio>
cd car_api
poetry install
```

## Execução local

```bash
poetry run fastapi dev car_api/app.py
```

A API sobe por padrão em `http://localhost:8000`.

## Documentação automática

- Swagger UI: <http://localhost:8000/docs>
- ReDoc: <http://localhost:8000/redoc>

## Endpoints

### Health check

- `GET /health_check`
- Resposta: `200 OK`

```json
{
  "status": "ok"
}
```

### Usuários

- `POST /api/v1/users/`
- `GET /api/v1/users/`
- `PUT /api/v1/users/{user_id}`
- `DELETE /api/v1/users/{user_id}`

#### Payload de criação/atualização

```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "123456"
}
```

#### Exemplo com `curl`

```bash
# Criar usuário
curl -X POST "http://localhost:8000/api/v1/users/" \
  -H "Content-Type: application/json" \
  -d '{"username":"johndoe","email":"john@example.com","password":"123456"}'

# Listar usuários
curl "http://localhost:8000/api/v1/users/"

# Atualizar usuário (ID 1)
curl -X PUT "http://localhost:8000/api/v1/users/1" \
  -H "Content-Type: application/json" \
  -d '{"username":"john2","email":"john2@example.com","password":"abcdef"}'

# Deletar usuário (ID 1)
curl -X DELETE "http://localhost:8000/api/v1/users/1"
```

## Observações importantes do estado atual

- Os dados são mantidos apenas em memória. Ao reiniciar a aplicação, os usuários são perdidos.
- O endpoint de `PUT` usa o schema completo de criação (`UserSchema`) e retorna `201 Created`.
- O schema `UserUpdateSchema` existe no código, mas ainda não é utilizado nos endpoints.
- Não há tratamento explícito para IDs inexistentes em update/delete, então o comportamento atual depende da indexação da lista em memória.
