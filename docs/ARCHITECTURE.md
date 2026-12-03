# Architecture

## Modules

Each feature module has a controller and a `*Services` module. Inside it, every use case gets its own folder with a DTO, a service and (when it touches a database) a repository — for example `user/services/postUser/{dto,service,repository}`.

```mermaid
graph TD
    App[AppModule] --> Config[ConfigModule global]
    App --> Shared[SharedModule]
    App --> Auth[AuthModule]
    App --> User[UserModule]
    App --> Product[ProductModule]
    App --> File[FileModule]
    App --> Report[ReportModule]
    Shared --> DB[DatabaseModule]
    Shared --> Crypto[CryptoModule]
    DB --> PG[PostgresDatabaseService]
    DB --> ORA[OracleDatabaseService]
    Auth --> JWT[JwtModule global]
    User --> ORA
    Auth --> ORA
    Product --> PG
    Report --> PG
    File --> Disk[(FILE_SERVER_PATH volume)]
```

| Module | Database | Guard |
| --- | --- | --- |
| `auth` | Oracle (`STUDY.USERS`) | — |
| `user` | Oracle (`STUDY.USERS`) | `JwtAuthGuard` + `ProfilesGuard` |
| `product` | PostgreSQL (`products`) | `SecretKeyGuard` on writes |
| `report` | PostgreSQL (`products`) | `JwtAuthGuard` |
| `file` | local disk | `SecretKeyGuard` |

## Request flow

A global `ValidationPipe` (`transform`, `whitelist`) validates DTOs before the controller runs. Guards run first; controllers stay thin and delegate to one service per use case.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as JwtAuthGuard
    participant P as ProfilesGuard
    participant Ctl as UserController
    participant S as PostUserService
    participant Cr as CryptoService
    participant R as PostUserRepository
    participant O as Oracle
    C->>G: POST /user (Bearer token)
    G->>G: verify JWT, set request.user
    G->>P: next
    P->>P: required @Profiles(ADMIN) ∩ user.roles
    P->>Ctl: allowed
    Ctl->>S: execute(dto)
    S->>Cr: hashPassword (scrypt + salt)
    S->>Cr: encryptData(document) (AES-256-GCM)
    S->>R: insert
    R->>O: INSERT INTO STUDY.USERS
    O-->>C: 201 created user (no password)
```

Login is the reverse path: `PostLoginRepository` reads the user by username, `CryptoService.comparePassword` re-derives the scrypt hash and compares with `timingSafeEqual`, inactive users (`STATUS = 'I'`) are refused, and the JWT payload is `{ user_id, username, roles }`.

## Pagination

`PaginationDTO` (`page ≥ 1`, `1 ≤ size ≤ 100`) is shared. Repositories run a `COUNT` query and a page query — `LIMIT/OFFSET` on PostgreSQL, `OFFSET … FETCH NEXT … ROWS ONLY` on Oracle — and `buildPaginationOutput` wraps the result. `GET /product` loads every matching row and slices it with `paginateInMemory`, which exists to compare against the SQL version.

## Reports and files

Reports reuse the product query without pagination and stream the generated buffer (ExcelJS workbook or PDFKit document) with `StreamableFile`. Uploads go through Multer's memory storage, are checked against a MIME allow-list, renamed to `<timestamp>-<sanitised-name>.<ext>` and written to `FILE_SERVER_PATH`; an optional description is saved next to it as `<file>.txt`.

## Data model

```mermaid
erDiagram
    USERS {
        NUMBER ID PK
        VARCHAR2 USERNAME UK
        VARCHAR2 EMAIL UK
        VARCHAR2 PASSWORD "salt:scrypt-hash"
        VARCHAR2 DOCUMENT "AES-256-GCM, iv:tag:data"
        VARCHAR2 ROLE "ADMIN | DEFAULT"
        CHAR STATUS "A | I"
        TIMESTAMP CREATED_AT
    }
    PRODUCTS {
        SERIAL id PK
        VARCHAR name UK
        TEXT description
        NUMERIC price "> 0"
        INTEGER stock ">= 0"
        TIMESTAMP created_at
    }
```

`USERS` lives in Oracle (`database/oracle/01-init.sql`, schema `STUDY` in `FREEPDB1`); `PRODUCTS` lives in PostgreSQL (`database/postgres/01-init.sql`, 35 generated rows). Both scripts run automatically on first container start.

## Deployment

```mermaid
graph LR
    Client -->|:3000| API[nest-study-api]
    API --> PG[(postgres:17-alpine)]
    API --> ORA[(gvenzl/oracle-free:23-slim-faststart)]
    API --> V[(api-storage volume)]
```

The Dockerfile is multi-stage (deps → build → prune → slim runtime running as `node`), and Compose waits for both database health checks before starting the API.
