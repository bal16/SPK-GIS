# Architecture Diagram — Detail Backend (`backend/`)

[← Kembali ke Highlight & Router](../diagrams.md)

Arsitektur modular **NestJS 11** dengan **Prisma 7** (`@prisma/adapter-pg`), custom JWT guards, dan `WebResponse` wrapper manual.

```mermaid
graph TB
    Incoming(["HTTP Request"])

    subgraph Bootstrap["main.ts & Global Pipeline"]
        CORS["CORS (CORS_ORIGIN, credentials: true)"]
        Logger["nestjs-pino Logger<br/>(redact: authorization, password, confirmPassword, oldPassword)"]
        ValPipe["Global ValidationPipe()"]
        ExFilter["AllExceptionsFilter<br/>{ statusCode, timestamp, path, message }"]
        Scalar["Scalar API Docs (/api/docs)<br/>dari docs/OpenApi.yaml"]
    end

    subgraph Guards["Custom Guards (src/auth/guards/)"]
        AccessG["AccessTokenGuard<br/>Verifikasi Bearer JWT -> request.user"]
        AdminG["AdminGuard<br/>Cek request.user.isAdmin"]
        RefreshG["RefreshTokenGuard<br/>Validasi Refresh Token (7d)"]
    end

    subgraph Modules["AppModule (src/app.module.ts)"]
        ConfigMod["ConfigModule (global, common/env.ts)"]
        AuthMod["AuthModule<br/>AuthController · AuthService · HashService (bcrypt)"]
        UserMod["UserModule<br/>UserService"]
        InvMod["InvitationModule<br/>InvitationController · InvitationService"]
        BldMod["BuildingModule<br/>BuildingController · BuildingService"]
        DssMod["DssModule<br/>DssController · DssService (SAW)"]
        PrismaMod["PrismaModule (global)<br/>PrismaService (@prisma/adapter-pg)"]
    end

    DB[("PostgreSQL 16<br/>Prisma Client -> src/generated/prisma")]

    Incoming --> CORS --> Logger --> AccessG & RefreshG
    AccessG --> AdminG
    AdminG & RefreshG --> ValPipe
    ValPipe --> AuthMod & InvMod & BldMod & DssMod
    AuthMod --> UserMod
    AuthMod & UserMod & InvMod & BldMod & DssMod --> PrismaMod
    PrismaMod --> DB
    AuthMod & InvMod & BldMod & DssMod -.->|"Error"| ExFilter

    classDef actor fill:#FFE66D,stroke:#F08C00,color:#000
    classDef boot fill:#FFF3BF,stroke:#E67700,color:#000
    classDef guard fill:#FFE3E3,stroke:#C92A2A,color:#000
    classDef mod fill:#EBFBEE,stroke:#2B8A3E,color:#000
    classDef db fill:#E7F5FF,stroke:#1971C2,color:#000

    class Incoming actor
    class CORS,Logger,ValPipe,ExFilter,Scalar boot
    class AccessG,AdminG,RefreshG guard
    class ConfigMod,AuthMod,UserMod,InvMod,BldMod,DssMod,PrismaMod mod
    class DB db
```
