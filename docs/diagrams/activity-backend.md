# Activity Diagram — Detail Backend

[← Kembali ke Highlight & Router](../diagrams.md)

Siklus hidup request di backend NestJS: Guard → ValidationPipe → Controller → Service → PrismaService → `WebResponse` / `AllExceptionsFilter`.

```mermaid
flowchart TD
    Start(["HTTP Request Masuk ke NestJS"]) --> CORS["CORS & nestjs-pino Logger"]
    CORS --> GuardCheck{Endpoint Membutuhkan Guard?}

    GuardCheck -->|"Public"| Pipe
    GuardCheck -->|"Auth User"| AccessGuard["AccessTokenGuard<br/>Verifikasi Bearer JWT & set request.user"]
    GuardCheck -->|"Refresh Token"| RefreshGuard["RefreshTokenGuard<br/>Validasi Refresh Token"]
    GuardCheck -->|"Admin Only"| AdminGuard["AccessTokenGuard + AdminGuard<br/>Cek request.user.isAdmin === true"]

    AccessGuard --> GuardFail{Valid?}
    RefreshGuard --> GuardFail
    AdminGuard --> GuardFail
    GuardFail -->|Tidak| ExFilter["AllExceptionsFilter<br/>{ statusCode, timestamp, path, message }"]
    GuardFail -->|Ya| Pipe["Global ValidationPipe()"]

    Pipe --> Controller["Controller Domain<br/>(Auth, Invitation, Building, Dss)"]
    Controller --> ServiceDispatch{Operasi Service?}

    ServiceDispatch -->|"Auth & Invitation"| AuthLogic["bcrypt Hash/Verify · Sign JWT<br/>Validasi InvitationToken · Update User"]
    ServiceDispatch -->|"Building & Assessment"| CrudLogic["Prisma CRUD Building & Assessment<br/>(6 kriteria + lastMaintenance)"]
    ServiceDispatch -->|"Weight Config"| WeightLogic["Update WeightConfiguration<br/>(key, type, value, subWeightFrom)"]
    ServiceDispatch -->|"DSS SAW Calculate"| SawLogic["Ambil Buildings, Assessments & Weights<br/>Normalisasi Cost/Benefit → Hitung Skor & Ranking<br/>Simpan SawRun + SawRunDetail + Update Building"]

    AuthLogic & CrudLogic & WeightLogic & SawLogic --> DBExec["Eksekusi Query PostgreSQL<br/>via PrismaService"]

    DBExec --> DBError{Terjadi Error?}
    DBError -->|Ya| ExFilter
    DBError -->|Tidak| WebResp["Return new WebResponse(message, data, statusCode)"]
    WebResp --> End(["HTTP Response Terkirim"])
    ExFilter --> End

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#EBFBEE,stroke:#2B8A3E,color:#000
    classDef decision fill:#FFD700,stroke:#333,color:#000
    classDef error fill:#FFB6C1,stroke:#DC143C,color:#000

    class Start,End startEnd
    class CORS,AccessGuard,RefreshGuard,AdminGuard,Pipe,Controller,AuthLogic,CrudLogic,WeightLogic,SawLogic,DBExec,WebResp process
    class GuardCheck,GuardFail,ServiceDispatch,DBError decision
    class ExFilter error
```
