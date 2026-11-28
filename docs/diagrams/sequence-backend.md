# Sequence Diagram — Detail Backend

[← Kembali ke Highlight & Router](../diagrams.md)

Urutan eksekusi internal NestJS pada endpoint `POST /dss/calculate`.

```mermaid
sequenceDiagram
    participant Client as Frontend / Client
    participant Guards as AccessTokenGuard & AdminGuard
    participant Pipe as ValidationPipe
    participant Ctrl as DssController
    participant Svc as DssService
    participant Prisma as PrismaService
    participant DB as PostgreSQL

    Client->>Guards: POST /dss/calculate (Authorization: Bearer <jwt>)
    Guards->>Guards: Verifikasi JWT & cek request.user.isAdmin
    alt Tidak Valid / Bukan Admin
        Guards-->>Client: 401 / 403 via AllExceptionsFilter
    else Valid Admin
        Guards->>Pipe: Lanjutkan request
        Pipe->>Ctrl: Panggil handler calculate()
        Ctrl->>Svc: calculate()
        Svc->>Prisma: Ambil semua Building + Assessment terbaru
        Prisma->>DB: SELECT buildings & assessments
        DB-->>Prisma: Data gedung & nilai 6 kriteria
        Svc->>Prisma: Ambil WeightConfiguration
        Prisma->>DB: SELECT weight_configs
        DB-->>Prisma: Bobot & tipe (cost/benefit)
        Svc->>Svc: Normalisasi matriks SAW, hitung skor & ranking prioritas
        Svc->>Prisma: Simpan SawRun (snapshotWeights, avgScore, totalBuildings)
        Prisma->>DB: INSERT INTO saw_runs
        Svc->>Prisma: Simpan SawRunDetail per gedung & update Building.score/priority
        Prisma->>DB: INSERT INTO saw_run_details & UPDATE buildings
        DB-->>Prisma: Commit sukses
        Prisma-->>Svc: SawRunEntity
        Svc-->>Ctrl: Hasil kalkulasi SAW
        Ctrl-->>Client: new WebResponse(message, data, statusCode)
    end
```
