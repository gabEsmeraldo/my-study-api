# my-study-api

A NestJS study API that puts the everyday pieces of a backend into one codebase: JWT login with access profiles, user CRUD with hashed passwords and encrypted personal data, file upload, paginated listings, Excel and PDF reports, and two databases (PostgreSQL and Oracle) behind the same service pattern. It ships with Swagger docs, unit tests and a Docker Compose stack that brings up both databases with seed data.

![Swagger UI](docs/screenshots/swagger-ui.png)

## What it demonstrates

- **Authentication and authorization** — `POST /auth/login` checks a scrypt hash and returns a JWT; a `JwtAuthGuard` puts the token payload on `request.user`, and a `ProfilesGuard` plus a `@Profiles()` decorator restrict routes to `ADMIN` or `DEFAULT` users.
- **A second auth style** — write routes for products and files use an `x-api-key` header checked by `SecretKeyGuard` with a constant-time comparison.
- **Password and data protection** — passwords are hashed with `scrypt` and a random salt; the user's CPF (`document`) is encrypted at rest with AES-256-GCM and decrypted only when read back.
- **Two databases, one pattern** — products live in PostgreSQL (`pg`), users live in Oracle (`oracledb`). Each feature is split into controller → service → repository, and repositories talk to a small database service per engine.
- **Pagination** — shared `page`/`size` DTO (size capped at 100) and a helper that builds `{ page, size, total, total_pages, data }`. Products can be paginated in SQL (`LIMIT/OFFSET`) or in memory, side by side, to compare the two.
- **File upload** — multipart upload with a 5 MB limit and a MIME allow-list (PNG, JPEG, PDF, plain text), file names sanitised, stored on a Docker volume; list, download and delete.
- **Reports** — product list exported as `.xlsx` (ExcelJS) or `.pdf` (PDFKit), streamed back with `StreamableFile`.
- **Tests** — Vitest unit tests for the guards, crypto service, file upload, user creation, product services and both report generators.

## Stack

NestJS 12 · TypeScript (ESM) · PostgreSQL 17 · Oracle Database 23 Free · `pg` / `oracledb` · `@nestjs/jwt` · class-validator · ExcelJS · PDFKit · Swagger (`@nestjs/swagger`) · Vitest · Docker / Docker Compose

## Running it

### Tests

```bash
npm ci
npx vitest run
```

Output from a local run:

```
 Test Files  9 passed (9)
      Tests  33 passed (33)
```

### Full stack with Docker Compose

Copy `.env.example` to `.env` and fill it in (see below), then:

```bash
docker compose up -d --build
```

This starts PostgreSQL (seeded with 35 sample products), Oracle Free (seeded with an `admin` user, role `ADMIN`) and the API on port 3000. With `DEV` set, Swagger UI is served at <http://localhost:3000/api>.

Smoke test against the running stack (seed user `admin` / `admin123`, token shortened):

```bash
curl -s -XPOST localhost:3000/auth/login -H 'content-type: application/json' \
  -d '{"username":"admin","password":"admin123"}'
# {"access_token":"eyJhbGciOi…","user_id":1,"username":"admin","roles":["ADMIN"]}

curl -s "localhost:3000/product/product?page=1&size=2"
# {"page":1,"size":2,"total":35,"total_pages":18,"data":[{"product_id":1,"name":"Produto 01",…}]}
```

`GET /user` with that token returned the admin from Oracle, and `GET /report/product/pdf` returned a one-page `application/pdf`.

`scripts/generate-hash.mjs` prints a password hash in the format the API expects, which is how the seed user was created.

## Environment variables

From `.env.example`:

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port (default 8080; the Compose file maps 3000) |
| `DEV` | When set, Swagger UI is mounted at `/api` |
| `FILE_SERVER_PATH` | Folder where uploaded files are stored |
| `DATA_ENCRYPTION_KEY` | 32-byte key in hex (64 chars) for AES-256-GCM, e.g. `openssl rand -hex 32` |
| `JWT_SECRET` / `JWT_EXPIRES_IN` | JWT signing secret and lifetime (default `1d`) |
| `API_SECRET_KEY` | Value expected in the `x-api-key` header |
| `ORACLE_DB_HOST` / `_PORT` / `_DATABASE` / `_USER` / `_PASSWORD` | Oracle connection (`DATABASE` is the service name, e.g. `FREEPDB1`) |
| `POSTGRES_DB_HOST` / `_PORT` / `_DATABASE` / `_USER` / `_PASSWORD` | PostgreSQL connection |
| `DB_LOGGING` | Log SQL statements |

## Endpoints

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/` | — | Health check: API and both databases reachable |
| `POST` | `/auth/login` | — | Username + password → JWT and roles |
| `GET` | `/user` | JWT · ADMIN or DEFAULT | Paginated users, filter by `search` / `user_id` |
| `POST` | `/user` | JWT · ADMIN | Create user (password hashed, CPF encrypted) |
| `PUT` | `/user/:user_id` | JWT · ADMIN | Update user |
| `DELETE` | `/user/:user_id` | JWT · ADMIN | Delete user |
| `GET` | `/product/product` | — | Products paginated in SQL (`page`, `size`, `search`, `alphabetic`) |
| `GET` | `/product` | — | Same listing paginated in memory |
| `POST` | `/product/product` | `x-api-key` | Create product |
| `PUT` | `/product/product/:product_id` | `x-api-key` | Update product |
| `DELETE` | `/product/product/:product_id` | `x-api-key` | Delete product |
| `POST` | `/file` | `x-api-key` | Upload a file (multipart, field `file`, optional `description`) |
| `GET` | `/file/file` | `x-api-key` | List stored files |
| `GET` | `/file/file/:file_name` | `x-api-key` | Download a file |
| `DELETE` | `/file/file/:file_name` | `x-api-key` | Delete a file |
| `GET` | `/report/product/excel` | JWT | Products as `.xlsx` (optional `search`) |
| `GET` | `/report/product/pdf` | JWT | Products as `.pdf` (optional `search`) |

Architecture, request flow and data model: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
