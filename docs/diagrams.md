# Arsitektur & Diagram Sistem SPK-GIS (Highlight & Router)

Dokumentasi visual sistem **SPK-GIS** — Sistem Pendukung Keputusan berbasis GIS untuk menentukan prioritas pemeliharaan gedung Fakultas Teknik UNNES menggunakan metode **SAW (Simple Additive Weighting)**.

Dokumen ini berisi **ringkasan tingkat tinggi (highlight)** dan **router navigasi** menuju diagram detail per layer serta per fitur.

---

## Peta Navigasi (Router)

### A. Architecture & Database
| Diagram | Deskripsi | File |
| :--- | :--- | :--- |
| **Architecture — Highlight** | Gambaran besar sistem (di bawah) | [Lihat di halaman ini](#2-architecture-diagram--highlight) |
| **Architecture — Detail Frontend** | Next.js 16 App Router, `features/`, `lib/api/`, TanStack Query, Zustand, MapLibre | [architecture-frontend.md](./diagrams/architecture-frontend.md) |
| **Architecture — Detail Backend** | NestJS 11, `main.ts`, Guards, ValidationPipe, Domain Modules, PrismaService | [architecture-backend.md](./diagrams/architecture-backend.md) |
| **Entity Relationship Diagram (ERD)** | Skema Prisma 7 (`users`, `invitation_tokens`, `buildings`, `assessments`, `saw_runs`, `saw_run_details`, `weight_configs`) | [erd.md](./diagrams/erd.md) |

### B. Use Case, Activity, & Sequence (Highlight vs Detail)
| Kategori | High-Level (Highlight) | Detail Frontend | Detail Backend |
| :--- | :--- | :--- | :--- |
| **Use Case** | [Lihat di halaman ini](#1-use-case-diagram) | — | — |
| **Activity** | [Lihat di halaman ini](#3-activity-diagram--high-level) | [activity-frontend.md](./diagrams/activity-frontend.md) | [activity-backend.md](./diagrams/activity-backend.md) |
| **Sequence** | [Lihat di halaman ini](#4-sequence-diagram--high-level) | [sequence-frontend.md](./diagrams/sequence-frontend.md) | [sequence-backend.md](./diagrams/sequence-backend.md) |

### C. Diagram Per Fitur (Activity + Sequence)
| Fitur | Cakupan Endpoint & Modul | File |
| :--- | :--- | :--- |
| **Auth & Invitation** | `/auth/*`, `/invitations/*`, cookies `httpOnly`, force change password | [auth-invitation.md](./diagrams/features/auth-invitation.md) |
| **Building & Assessment** | `/buildings/*`, `/buildings/:code/assessments/*`, MapLibre coordinate picker | [building-assessment.md](./diagrams/features/building-assessment.md) |
| **Weight & DSS (SAW)** | `/dss/weights`, `POST /dss/calculate`, `/dss/runs/*`, snapshot & ranking | [dss-weight.md](./diagrams/features/dss-weight.md) |

---

## 1. Use Case Diagram

```mermaid
flowchart LR
    Public(["Public User"])
    AuthUser(["Authenticated User"])
    Admin(["Admin"])

    subgraph System["Sistem SPK-GIS"]
        UC_Map(["Lihat Peta Gedung & Prioritas SAW"])
        UC_Filter(["Filter & Pilih Detail Gedung"])
        UC_Login(["Login & Refresh Session"])
        UC_Register(["Registrasi via Invitation Token"])
        UC_ChangePass(["Ganti Password"])
        UC_Building(["Kelola Data & Koordinat Gedung"])
        UC_Assess(["Kelola Assessment 6 Kriteria"])
        UC_Weight(["Atur Bobot Kriteria SAW"])
        UC_Calc(["Jalankan Perhitungan SAW"])
        UC_History(["Lihat & Hapus Riwayat SawRun"])
        UC_Invite(["Kelola Invitation Token"])
    end

    Public --> UC_Map
    Public --> UC_Filter
    Public --> UC_Register

    AuthUser --> UC_Login
    AuthUser --> UC_ChangePass
    AuthUser --> UC_Map

    Admin --> UC_Building
    Admin --> UC_Assess
    Admin --> UC_Weight
    Admin --> UC_Calc
    Admin --> UC_History
    Admin --> UC_Invite

    UC_Login -.->|"&lt;&lt;extend&gt;&gt; bila mustChangePassword"| UC_ChangePass
    UC_Calc -.->|"&lt;&lt;include&gt;&gt;"| UC_Weight
    UC_Calc -.->|"&lt;&lt;include&gt;&gt;"| UC_Assess

    classDef actor fill:#FFE66D,stroke:#F08C00,color:#000
    classDef uc fill:#E7F5FF,stroke:#1971C2,color:#000

    class Public,AuthUser,Admin actor
    class UC_Map,UC_Filter,UC_Login,UC_Register,UC_ChangePass,UC_Building,UC_Assess,UC_Weight,UC_Calc,UC_History,UC_Invite uc
```

---

## 2. Architecture Diagram — Highlight

```mermaid
graph TB
    PublicUser(["Public User"])
    AdminUser(["Admin User"])

    subgraph FE["Frontend — Next.js 16 (App Router / RSC)"]
        NextApp["app/ + features/<br/>MapLibre · shadcn/ui · TanStack Query · Zustand"]
        NextAPI["lib/api/ (backendClient · bffClient · publicClient)"]
        NextApp --> NextAPI
    end

    subgraph BE["Backend — NestJS 11"]
        NestAPI["Guards (JWT & Admin) + ValidationPipe + AllExceptionsFilter"]
        NestMod["Modules: Auth · User · Invitation · Building · Dss (SAW)"]
        Prisma["PrismaService (Prisma 7)"]
        NestAPI --> NestMod --> Prisma
    end

    DB[("PostgreSQL 16")]

    PublicUser & AdminUser -->|"HTTPS"| NextApp
    NextAPI -->|"REST JSON + Bearer JWT"| NestAPI
    Prisma -->|"SQL"| DB

    classDef actor fill:#FFE66D,stroke:#F08C00,color:#000
    classDef fe fill:#E7F5FF,stroke:#1971C2,color:#000
    classDef be fill:#EBFBEE,stroke:#2B8A3E,color:#000
    classDef db fill:#FFF3BF,stroke:#E67700,color:#000

    class PublicUser,AdminUser actor
    class NextApp,NextAPI fe
    class NestAPI,NestMod,Prisma be
    class DB db
```

---

## 3. Activity Diagram — High-Level

```mermaid
flowchart TD
    Start(["User Mengakses SPK-GIS"]) --> Role{Peran Pengguna?}

    Role -->|"Public User"| ViewMap["Buka Halaman Utama<br/>Lihat Peta Gedung & Ranking SAW Terbaru"]
    ViewMap --> FilterMap["Filter / Pilih Gedung di Peta"]
    FilterMap --> EndPublic(["Selesai"])

    Role -->|"Admin"| Login["Login di /auth/login"]
    Login --> AuthOK{Kredensial Valid?}
    AuthOK -->|Tidak| LoginErr["Tampilkan Pesan Error"]
    LoginErr --> Login
    AuthOK -->|Ya| MustChange{mustChangePassword?}
    MustChange -->|Ya| ChangePass["Wajib Ganti Password<br/>(/auth/change-password)"]
    ChangePass --> AdminDash
    MustChange -->|Tidak| AdminDash["Masuk Dashboard Admin (/admin)"]

    AdminDash --> AdminTask{Pilih Aktivitas Admin}
    AdminTask -->|"Gedung"| CRUDBuilding["CRUD Data & Koordinat Gedung"]
    AdminTask -->|"Penilaian"| CRUDAssess["Input/Update 6 Kriteria Assessment"]
    AdminTask -->|"Bobot"| UpdateWeight["Atur Bobot & Tipe Kriteria (cost/benefit)"]
    AdminTask -->|"Undangan"| Invite["Buat Invitation Token"]

    CRUDBuilding & CRUDAssess & UpdateWeight --> RunCheck{Jalankan SAW?}
    RunCheck -->|Ya| RunSAW["POST /dss/calculate<br/>Simpan SawRun & SawRunDetail + Update Skor Gedung"]
    RunCheck -->|Tidak| AdminDash
    RunSAW --> Reflect["Hasil Terbaru Tersedia di Peta Publik"]
    Reflect --> EndAdmin(["Selesai"])

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    classDef decision fill:#FFD700,stroke:#333,color:black
    classDef error fill:#FFB6C1,stroke:#DC143C,color:black

    class Start,EndPublic,EndAdmin startEnd
    class ViewMap,FilterMap,Login,ChangePass,AdminDash,CRUDBuilding,CRUDAssess,UpdateWeight,Invite,RunSAW,Reflect process
    class Role,AuthOK,MustChange,AdminTask,RunCheck decision
    class LoginErr error
```

---

## 4. Sequence Diagram — High-Level

```mermaid
sequenceDiagram
    actor Public as Public User
    actor Admin as Admin User
    participant FE as Next.js Frontend
    participant BE as NestJS Backend
    participant DB as PostgreSQL

    Note over Public,DB: Alur Publik — Melihat Peta & Hasil DSS Terbaru
    Public->>FE: Buka halaman utama (/)
    FE->>BE: GET /buildings & GET /dss/runs/latest
    BE->>DB: Query buildings & latest saw_runs / saw_run_details
    DB-->>BE: Data gedung, skor, dan prioritas
    BE-->>FE: WebResponse { message, statusCode, data }
    FE-->>Public: Render peta MapLibre + peringkat prioritas

    Note over Admin,DB: Alur Admin — Login & Eksekusi Perhitungan SAW
    Admin->>FE: Submit kredensial di /auth/login
    FE->>BE: POST /auth/login
    BE->>DB: Verifikasi user & bcrypt password
    DB-->>BE: User valid + tokens
    BE-->>FE: Access & Refresh Token
    FE-->>Admin: Set httpOnly cookies & arahkan ke /admin

    Admin->>FE: Kelola gedung/assessment/bobot lalu klik Calculate SAW
    FE->>BE: POST /dss/calculate (Bearer token)
    BE->>DB: Hitung SAW & simpan SawRun + SawRunDetail
    DB-->>BE: Hasil kalkulasi tersimpan
    BE-->>FE: WebResponse (201/200)
    FE-->>Admin: Update tampilan tabel & riwayat run
```
