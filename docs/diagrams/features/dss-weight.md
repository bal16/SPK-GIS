# Fitur Weight Configuration & DSS (SAW) — Activity & Sequence Diagram

[← Kembali ke Highlight & Router](../../diagrams.md)

Mencakup pengaturan bobot kriteria (`GET /dss/weights`, `PUT /dss/weights`), eksekusi perhitungan SAW (`POST /dss/calculate`), pembacaan hasil terbaru/riwayat (`GET /dss/runs/latest`, `GET /dss/runs`, `GET /dss/runs/:id`), dan penghapusan run (`DELETE /dss/runs/:id`, `DELETE /dss/runs/details/:id`).

---

## Activity Diagram — Weight & DSS (SAW)

```mermaid
flowchart TD
    Start(["Admin Masuk Menu Weights / DSS"]) --> Mode{Pilih Operasi}

    Mode -->|"Atur Bobot Kriteria"| LoadW["GET /dss/weights<br/>Tampilkan parent weights & sub-weights"]
    LoadW --> EditW["Ubah value & tipe (cost/benefit)"]
    EditW --> SaveW["PUT /dss/weights"]
    SaveW --> InvW["Invalidate queryKeys.weights.all"]

    Mode -->|"Jalankan Perhitungan SAW"| ExecSAW["Klik Calculate -> POST /dss/calculate"]
    ExecSAW --> FetchAll["Backend ambil Buildings + Assessment terbaru + WeightConfiguration"]
    FetchAll --> Normalize["Normalisasi Matriks SAW:<br/>Benefit (x / max) & Cost (min / x)"]
    Normalize --> ScoreRank["Hitung Skor Total & Peringkat Prioritas"]
    ScoreRank --> Persist["Simpan SawRun (snapshotWeights, avgScore, totalBuildings)<br/>+ SawRunDetail + Update Building.score & priority"]
    Persist --> InvDSS["Invalidate queryKeys.dss.all & buildings.all"]

    Mode -->|"Lihat / Hapus Riwayat"| History["GET /dss/runs atau GET /dss/runs/:id"]
    History --> DelCheck{Hapus Run / Detail?}
    DelCheck -->|Ya| DelRun["DELETE /dss/runs/:id atau /dss/runs/details/:id"]
    DelRun --> InvDSS
    DelCheck -->|Tidak| End(["Selesai"])
    InvW & InvDSS --> End

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    classDef decision fill:#FFD700,stroke:#333,color:black

    class Start,End startEnd
    class LoadW,EditW,SaveW,InvW,ExecSAW,FetchAll,Normalize,ScoreRank,Persist,InvDSS,History,DelRun process
    class Mode,DelCheck decision
```

---

## Sequence Diagram — Weight & DSS (SAW)

```mermaid
sequenceDiagram
    actor Admin as Admin
    actor Public as Public User
    participant FE as Next.js (features/weights, dss, home)
    participant TQ as TanStack Query
    participant BE as DssController & DssService
    participant DB as PostgreSQL (Prisma)

    Note over Admin,DB: 1. Update Konfigurasi Bobot SAW
    Admin->>FE: Ubah bobot kriteria di /admin/weights
    FE->>BE: PUT /dss/weights (Bearer Admin JWT)
    BE->>DB: UPDATE weight_configs
    DB-->>BE: Bobot tersimpan
    BE-->>FE: WebResponse (200 OK)
    FE->>TQ: invalidateQueries(queryKeys.weights.all)

    Note over Admin,DB: 2. Eksekusi Perhitungan SAW
    Admin->>FE: Klik "Run Calculation"di /admin/dss
    FE->>BE: POST /dss/calculate (Bearer Admin JWT)
    BE->>DB: SELECT buildings + latest assessments + weight_configs
    DB-->>BE: Dataset penilaian & bobot
    BE->>BE: Normalisasi Cost/Benefit, hitung skor SAW & ranking prioritas
    BE->>DB: INSERT saw_runs (snapshot_weights, avg_score, total_buildings)
    BE->>DB: INSERT saw_run_details & UPDATE buildings (score, priority)
    DB-->>BE: SawRun & SawRunDetail tersimpan
    BE-->>FE: WebResponse (SawRunEntity)
    FE->>TQ: invalidateQueries(queryKeys.dss.all & queryKeys.buildings.all)

    Note over Public,DB: 3. Konsumsi Hasil Terbaru di Halaman Publik
    Public->>FE: Buka halaman utama (/)
    FE->>BE: GET /dss/runs/latest
    BE->>DB: SELECT latest saw_runs + saw_run_details + buildings
    DB-->>BE: Ranking prioritas terbaru
    BE-->>FE: WebResponse
    FE-->>Public: Tampilkan peta MapLibre & tabel prioritas
```
