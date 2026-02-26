# Marmyta

API backend do projeto Marmyta, construída com **Spring Boot 3.5**.

## Stack

| Tecnologia | Versão |
|------------|--------|
| Java | 21 |
| Spring Boot | 3.5.11 |
| Spring Web | ✔ |
| Spring Data JPA | ✔ |
| Spring Security | ✔ |
| PostgreSQL Driver | ✔ |
| Lombok | ✔ |
| JWT (jjwt) | 0.12.6 |

## Como Rodar

### Pré-requisitos

- Java 21+
- PostgreSQL rodando em `localhost:5432`
- Banco de dados `marmyta_dev` criado

### Executar

```bash
# Perfil dev (padrão)
./mvnw spring-boot:run

# Perfil prod
./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
```

### Build

```bash
./mvnw clean package
```

## Perfis

| Perfil | Banco | DDL | SQL Log |
|--------|-------|-----|---------|
| `dev` | `marmyta_dev` (local) | `update` | ✔ |
| `prod` | via env vars | `validate` | ✗ |

### Variáveis de Ambiente (Produção)

| Variável | Descrição |
|----------|-----------|
| `DATABASE_URL` | URL JDBC do PostgreSQL |
| `DATABASE_USERNAME` | Usuário do banco |
| `DATABASE_PASSWORD` | Senha do banco |
| `JWT_SECRET` | Chave secreta para assinatura JWT |
| `JWT_EXPIRATION` | Tempo de expiração do token (ms) |
| `PORT` | Porta do servidor (padrão: 8080) |
