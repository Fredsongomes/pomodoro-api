# Pomodoro API

API REST de **tarefas para o app Pomodoro [Fokus](https://github.com/Fredsongomes/Projeto-Fokus-React)**: criar, listar, filtrar, atualizar e remover as tarefas dos ciclos de foco, em Java com Spring Boot.

![Documentação Swagger da Pomodoro API](docs/swagger.png)

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | Java 25, Spring Boot 4, Spring Web MVC, Spring Data JPA, Bean Validation, OpenAPI (springdoc) |
| Banco de dados | PostgreSQL 16 |
| Qualidade | JUnit 5 |
| Infraestrutura | Docker, Docker Compose, Maven Wrapper |

## Funcionalidades

- **Tarefas**: criar, listar, buscar por id, atualizar e remover.
- **Filtro por status** de conclusão (`?completed=true|false`).
- **Validação**: o título é obrigatório e tem entre 3 e 100 caracteres, com mensagens de erro em português.
- **Erros padronizados** em JSON para dados inválidos (`{ "errors": { "title": "..." } }`).
- **Respostas HTTP semânticas**: `201` com header `Location`, `204` na remoção e `404` para tarefa inexistente.

## Arquitetura

```mermaid
flowchart LR
    C[Cliente<br/>app Fokus ou Swagger UI] -- "HTTP /tasks" --> A[API Spring Boot]
    A -- JDBC --> D[(PostgreSQL)]
```

A API é organizada em camadas: `controller` (endpoints REST), `repository` (Spring Data JPA) e `model` (entidade JPA), com DTOs em `record` separando o que entra e sai da API da entidade. Um tratamento global (`exception`) transforma erros de validação e tarefas inexistentes em respostas JSON. A tabela `task` é criada pelo Hibernate (`ddl-auto=update`).

## Estrutura de diretórios

```
pomodoro-api/
├── src/main/java/br/com/alura/pomodoro/api/
│   ├── controller/       Endpoints REST
│   ├── dto/              Records de entrada e saída da API
│   ├── model/            Entidade JPA
│   ├── repository/       Acesso a dados (Spring Data JPA)
│   ├── exception/        Tratamento global de erros
│   └── config/           Configuração do OpenAPI (Swagger)
├── src/main/resources/   application.properties
├── src/test/             Testes
├── docs/                 Imagens do README
└── docker-compose.yml    PostgreSQL + API
```

## Como executar

### Pré-requisitos

- Docker Desktop aberto.
- Para desenvolver fora do Docker: JDK 25.

### Configuração

```bash
cp .env.example .env          # no Windows (cmd): copy .env.example .env
```

Defina a senha do banco em `DB_PASSWORD`. Portas ocupadas? Troque `API_PORT` ou `DB_PORT` no `.env`.

### Execução

```bash
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| API | http://localhost:8080 |
| Documentação da API (Swagger UI) | http://localhost:8080/swagger-ui.html |

O build acontece dentro do container, então não é preciso ter Java instalado. Para parar mantendo os dados: `docker compose down`. Para apagar o banco também: `docker compose down -v`.

### Desenvolvimento fora do Docker

```bash
docker compose up -d postgres                 # só o banco
./mvnw spring-boot:run                        # API em :8080 (ou pelo IntelliJ)
```

O Spring não lê o `.env`: defina `DB_PASSWORD` no terminal ou na Run Configuration. Sem ela, a API conecta em `localhost:5432` com usuário e senha `postgres`; ajuste `DB_URL` se mudou `DB_PORT`.

## Endpoints

Os contratos completos estão no Swagger UI.

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/tasks` | Lista as tarefas (filtro opcional `?completed=true\|false`) |
| `GET` | `/tasks/{id}` | Busca uma tarefa (`404` se não existir) |
| `POST` | `/tasks` | Cria uma tarefa (`201` com `Location`; `completed` é opcional e vale `false`) |
| `PUT` | `/tasks/{id}` | Atualiza título e status |
| `DELETE` | `/tasks/{id}` | Remove uma tarefa (`204`) |

## Testes

```bash
./mvnw test      # sobe o contexto completo do Spring, por isso precisa do banco rodando
```

Para gerar o jar sem o banco: `./mvnw package -DskipTests`.

## Autor

**Fredson Gomes** · [LinkedIn](https://www.linkedin.com/in/fredson-gomes-a8082a338/) · [GitHub](https://github.com/Fredsongomes)

Projeto iniciado na formação de Java e Spring Boot da [Alura](https://www.alura.com.br/).
