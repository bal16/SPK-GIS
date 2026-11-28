# Fitur Building & Assessment — Activity & Sequence Diagram

[← Kembali ke Highlight & Router](../../diagrams.md)

Mencakup manajemen gedung (`GET/POST /buildings`, `PUT/DELETE /buildings/:id`) beserta koordinat MapLibre, serta penilaian 6 kriteria gedung (`GET/POST /buildings/:code/assessments`, `PUT /buildings/:code/assessments/:assessmentId`, `DELETE /buildings/assessments/:assessmentId`).

---

## Activity Diagram — Building & Assessment

```mermaid
flowchart TD
    Start(["Admin Masuk Menu Buildings / Assessments"]) --> Choice{Pilih Operasi}

    Choice -->|"Lihat Daftar"| FetchBld["GET /buildings<br/>Tampilkan di AdminDataTable<T>"]
    Choice -->|"Tambah / Edit Gedung"| FormBld["Isi Kode, Nama & Pilih Koordinat di Peta MapLibre"]
    FormBld --> ValidBld{Validasi Zod OK?}
    ValidBld -->|Tidak| ErrBld["Tampilkan Error Form"]
    ErrBld --> FormBld
    ValidBld -->|Ya| MutateBld["POST /buildings atau PUT /buildings/:id"]
    MutateBld --> InvBld["Invalidate queryKeys.buildings.all"]

    Choice -->|"Hapus Gedung"| DelBld["DELETE /buildings/:id<br/>(Cascade hapus assessments & saw_run_details)"]
    DelBld --> InvBld

    Choice -->|"Kelola Assessment Gedung"| FetchAssess["GET /buildings/:code/assessments"]
    FetchAssess --> FormAssess["Input 6 Kriteria:<br/>age, structure, architecture, mep, utility, damage<br/>+ lastMaintenance"]
    FormAssess --> MutateAssess["POST/PUT /buildings/:code/assessments<br/>atau DELETE /buildings/assessments/:assessmentId"]
    MutateAssess --> InvAssess["Invalidate queryKeys.buildings.details(code)"]
    InvBld & InvAssess --> End(["Data Tersinkronisasi"])

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    classDef decision fill:#FFD700,stroke:#333,color:black
    classDef error fill:#FFB6C1,stroke:#DC143C,color:black

    class Start,End startEnd
    class FetchBld,FormBld,MutateBld,DelBld,FetchAssess,FormAssess,MutateAssess,InvBld,InvAssess process
    class Choice,ValidBld decision
    class ErrBld error
```

---

## Sequence Diagram — Building & Assessment

```mermaid
sequenceDiagram
    actor Admin as Admin
    participant UI as Frontend (buildings / assessments)
    participant TQ as TanStack Query
    participant BE as BuildingController & BuildingService
    participant DB as PostgreSQL (Prisma)

    Note over Admin,DB: 1. Tambah / Update Gedung dengan Map Coordinate Picker
    Admin->>UI: Pilih titik di MapLibre & isi form gedung
    UI->>UI: Validasi skema Zod (React Hook Form Controller)
    UI->>TQ: Trigger mutation (POST /buildings atau PUT /buildings/:id)
    TQ->>BE: Request + Bearer Admin JWT
    BE->>BE: AccessTokenGuard + AdminGuard + ValidationPipe
    BE->>DB: INSERT / UPDATE buildings (code, name, latitude, longitude)
    DB-->>BE: Building record
    BE-->>TQ: new WebResponse(message, building, statusCode)
    TQ->>TQ: invalidateQueries(queryKeys.buildings.all)
    TQ-->>UI: Tabel & peta terbarui

    Note over Admin,DB: 2. Tambah / Update Assessment 6 Kriteria
    Admin->>UI: Buka detail gedung (:code) & isi 6 kriteria + lastMaintenance
    UI->>TQ: Trigger mutation (POST /buildings/:code/assessments)
    TQ->>BE: Request + Bearer Admin JWT
    BE->>DB: INSERT assessments (building_id, age, structure, architecture, mep, utility, damage, last_maintenance)
    DB-->>BE: Assessment record
    BE-->>TQ: new WebResponse(message, assessment, statusCode)
    TQ->>TQ: invalidateQueries(queryKeys.buildings.details(code))
    TQ-->>UI: Daftar assessment gedung terbarui
```
