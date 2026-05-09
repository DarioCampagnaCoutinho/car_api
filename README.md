# Car API

API REST desenvolvida com FastAPI, construída ao longo do curso **Fast Master**.

## Stack

- **Python** 3.13
- **FastAPI** (standard) — framework web
- **Poetry** — gerenciamento de dependências e ambiente virtual

## Pré-requisitos

- Python 3.13+
- [Poetry](https://python-poetry.org/docs/#installation)

## Instalação

```bash
# Clonar o repositório
git clone <url-do-repositorio>
cd car_api

# Instalar dependências
poetry install
```

## Executando

```bash
# Usando poetry run
poetry run fastapi dev car_api/app.py

# OU ativando o shell do poetry primeiro
poetry shell
fastapi dev car_api/app.py
```

A API estará disponível em: http://localhost:8000

## Documentação

A documentação interativa (Swagger UI) é gerada automaticamente pelo FastAPI:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

## Estrutura do projeto

```
car_api/
├── car_api/
│   └── app.py        # Entrypoint da aplicação
├── tests/            # Testes automatizados
├── pyproject.toml    # Configurações e dependências
└── poetry.lock       # Versões fixadas das dependências
```
