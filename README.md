# Deadline Store API

![CI](https://github.com/ericpatricio23/dead-line-store-spring/actions/workflows/ci.yml/badge.svg)

API REST de estoque e vendas da **Deadline**, loja física em Alegrete (RS), feita com Spring Boot. Faz parte de um sistema maior: o projeto completo, com a interface e a orquestração de produção, está em [estoque-loja](https://github.com/ericpatricio23/estoque-loja).

## Funcionalidades

- CRUD de produtos (escrita somente para administrador)
- Venda com vários itens em uma única transação: se faltar estoque em qualquer item, nada é gravado
- Cancelamento de venda com devolução do estoque
- Relatório de vendas por dia, semana (segunda a domingo) e mês, somente administrador
- Login individual com JWT e perfis `ADMIN` e `FUNCIONARIO`
- Gestão de usuários (criar, listar, remover), com invalidação imediata do token ao remover
- Tratamento global de exceções e validação de DTOs
- Datas gravadas no fuso `America/Sao_Paulo`

## Tecnologias

Java 21 · Spring Boot 3.5 · Spring Security + JWT · Spring Data JPA · PostgreSQL · H2 (testes) · Lombok · Actuator · Docker

## Perfis e rotas

| Rota | Perfil |
|---|---|
| `POST /auth/login`, `GET /actuator/health` | público |
| `GET /produtos`, `GET`/`POST /vendas`, `POST /vendas/completa` | qualquer usuário logado |
| `POST`/`PUT`/`DELETE /produtos`, `DELETE /vendas/{id}` | `ADMIN` |
| `/usuarios/**`, `/relatorios/**` | `ADMIN` |

O usuário `admin` é criado na **primeira** execução, com a senha da variável `ADMIN_PASSWORD`.

## Como rodar localmente

Requisitos: Java 21 e Docker.

1. Suba o banco (container de **desenvolvimento**, com porta aberta e senha simples):

```bash
docker compose up -d postgres
```

2. Defina as variáveis (a configuração só lê variáveis, sem segredo no código):

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/deadline
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=postgres
export JWT_SECRET="$(openssl rand -base64 48)"
export ADMIN_PASSWORD="escolha-uma-senha"
```

3. Rode:

```bash
./mvnw spring-boot:run
```

`CORS_ALLOWED_ORIGINS` define quais endereços podem chamar a API (padrão: `http://localhost:5173`).

## Testes

```bash
./mvnw test
```

São 64 testes (unitários e de integração, com H2). O CI roda a suíte a cada push e pull request.

## Imagem Docker e produção

A cada push na `main`, o GitHub Actions testa e, se passar, publica:

```
ghcr.io/ericpatricio23/estoque-api:latest
```

A imagem roda sem root e tem *healthcheck* em `/actuator/health`. O `docker-compose.yml` deste repositório é só para **desenvolvimento**; o de produção está em [estoque-loja](https://github.com/ericpatricio23/estoque-loja).

## Documentação da API

Com a API rodando localmente, o Swagger fica em `http://localhost:8080/swagger-ui/index.html`. Ele é público nesta versão, então desative-o se expuser a API na internet.
