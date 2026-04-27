# Como usar este projeto como base

Este projeto é um boilerplate NestJS com autenticação completa (JWT, refresh token, recuperação de senha, audit log) usando Clean Architecture + Prisma + PostgreSQL.

---

## Passo a passo para um novo projeto

### 1. Renomear todas as referências para o nome do novo projeto

Este boilerplate usa `ive` como nome base. **Substitua `ive` pelo nome do seu projeto em todos os lugares abaixo** — sem isso, o container Docker e o banco de dados ainda terão o nome errado.

Faça um find & replace global (ex: `Ctrl+Shift+H` no VSCode) de `ive` para o nome do seu projeto:

| Arquivo | Campo | Exemplo atual |
|---|---|---|
| `package.json` | `name` | `ive-backend` |
| `docker-compose.yml` | `container_name` | `ive-postgres` |
| `docker-compose.yml` | `POSTGRES_DB` | `ive` |
| `.env` | `DATABASE_URL` | `@localhost:5433/ive` |
| `.env` | bucket names, URLs | `ive.com.br`, `ive` |
| `.env.local` | `DATABASE_URL` | `@localhost:5433/ive` |
| `.env.local` | bucket names, URLs | `ive.com.br`, `ive` |
| `src/main.ts` | título do Swagger | `Ive API` |
| `src/infra/messaging/nodemailer-email-sender.ts` | assunto/assinatura do email | `Ive` |

> **Por que isso importa?** O nome do container Docker e o nome do banco vêm diretamente dessas configs. Se não trocar, você vai criar um container chamado `ive-postgres` com banco `ive` mesmo sendo outro projeto — causando conflito se ambos rodarem ao mesmo tempo.

### 2. Instalar dependências

```bash
npm install
```

### 3. Configurar o `.env`

Copie `.env.local` como referência. Para desenvolvimento local, certifique-se que `DATABASE_URL` aponta para `localhost` e não para o nome do container:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5433/SEU_PROJETO?schema=public"
JWT_SECRET="uma-string-secreta-aleatoria"
JWT_EXPIRES_IN="15m"
REFRESH_TOKEN_EXPIRES_IN="7d"
```

> A porta padrão neste projeto é **5433** (não 5432) para evitar conflito com outros containers PostgreSQL locais.

### 4. Subir o banco de dados

```bash
docker-compose up -d
```

Verifique se o container subiu:

```bash
docker ps
```

### 5. Aplicar as migrations

```bash
npx prisma migrate deploy
```

### 6. Gerar o Prisma Client

```bash
npx prisma generate
```

### 7. Rodar o servidor

```bash
npm run start:dev
```

O Swagger estará disponível em `http://localhost:4000/api`.

---

## Rotas de autenticação disponíveis

| Método | Rota | Descrição |
|---|---|---|
| POST | `/auth/signup` | Cadastro de usuário |
| POST | `/auth/login` | Login (retorna JWT + refresh token) |
| POST | `/auth/refresh` | Renovar access token |
| POST | `/auth/logout` | Logout (invalida token) |
| POST | `/auth/forgot-password` | Solicitar recuperação de senha |
| POST | `/auth/reset-password` | Redefinir senha com token |
| PATCH | `/auth/change-password` | Alterar senha (autenticado) |
| GET | `/auth/users` | Listar usuários (admin) |
| GET | `/auth/audit-logs` | Listar audit logs (admin) |

---

## Observações

- O banco roda na porta **5433** para não conflitar com outros projetos PostgreSQL locais
- O `.env` com `DATABASE_URL` usando nome do container (`ive-postgres:5432`) é para uso dentro do Docker — para dev local use `localhost:5433`
- Nunca commite credenciais reais no `.env` — use `.env.local` para desenvolvimento
