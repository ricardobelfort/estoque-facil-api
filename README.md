# Stock Control API (Spring Boot + PostgreSQL)

API REST para controle de estoque de um mercadinho (MVP). Projeto pensado para portfólio: simples, com regras reais e stack moderna.

## ✨ Funcionalidades

- Cadastro de produtos (SKU, preço de custo/venda, unidade, estoque mínimo)
- Registro de movimentos de estoque: **IN**, **OUT**, **ADJUSTMENT**
- Kardex do produto (histórico de movimentos)
- Alerta de baixo estoque (`currentStock <= minStock`)
- Documentação automática via **Swagger/OpenAPI**

> Regras básicas:
> - `OUT` não pode gerar estoque negativo (validado na camada de serviço).
> - `salePrice >= costPrice`.
> - `quantity > 0` para IN/OUT.

## 🧱 Stack

- **Java 21**, **Spring Boot 3**
- Spring Web, Spring Data JPA, Bean Validation
- **PostgreSQL** + **Flyway** (migrações)
- **Testcontainers** (testes de integração)
- **MapStruct** (DTOs), **Lombok** (ou Records)
- **springdoc-openapi** (Swagger UI)
- Docker / Docker Compose

## 📦 Estrutura

.
├── docs/ # diagramas, coleções Insomnia/Postman
├── infra/
│ └── docker-compose.yml # app + postgres
├── src/
│ ├── main/java/... # domain, dto, controller, service, repository, config
│ └── main/resources/
│ ├── application.yml
│ └── db/migration/
│ └── V1__init.sql
└── README.md


## ⚙️ Executando com Docker Compose

Pré-requisitos: **Docker** e **Docker Compose**.

Crie um arquivo `.env` em `infra/` (ou na raiz, conforme seu compose) com:

- POSTGRES_DB=stockdb
- POSTGRES_USER=stock
- POSTGRES_PASSWORD=stock
- APP_PORT=8080