# Fitur Auth & Invitation — Activity & Sequence Diagram

[← Kembali ke Highlight & Router](../../diagrams.md)

Mencakup alur **Invitation Token** (`POST /invitations`, `GET /invitations/validate/:token`), **Register** (`POST /auth/register`), **Login** (`POST /auth/login`), **Change Password** (`POST /auth/change-password`), dan **Logout** (`DELETE /auth/session`).

---

## Activity Diagram — Auth & Invitation

```mermaid
flowchart TD
    Start(["Akses Fitur Auth"]) --> Action{Pilih Aksi}

    Action -->|"Admin Buat Undangan"| CreateInv["Admin POST /invitations<br/>Generate InvitationToken (token, role, expiresAt)"]
    CreateInv --> ShareLink["Bagikan Token / Link Registrasi"]

    Action -->|"User Registrasi"| OpenReg["Buka /auth/register?token=..."]
    OpenReg --> ValidateTok["GET /invitations/validate/:token"]
    ValidateTok --> TokValid{Token Valid & Belum Dipakai?}
    TokValid -->|Tidak| RegErr["Tampilkan Error Token Invalid/Expired"]
    TokValid -->|Ya| SubmitReg["Submit Form -> POST /auth/register<br/>Hash password (bcrypt) & tandai usedAt"]
    SubmitReg --> LoginPage

    Action -->|"User Login"| LoginPage["Buka /auth/login"]
    LoginPage --> SubmitLogin["loginAction -> POST /auth/login"]
    SubmitLogin --> CredOK{Kredensial Valid?}
    CredOK -->|Tidak| LoginErr["Tampilkan Error Login"]
    LoginErr --> LoginPage
    CredOK -->|Ya| SetCookie["Set httpOnly Cookies<br/>(spk.session, spk.access-token, spk.refresh-token)"]
    SetCookie --> CheckPass{mustChangePassword?}
    CheckPass -->|Ya| ForcePass["Redirect /auth/change-password<br/>POST /auth/change-password"]
    ForcePass --> CheckAdmin
    CheckPass -->|Tidak| CheckAdmin{isAdmin?}
    CheckAdmin -->|Ya| GoAdmin(["Redirect /admin"])
    CheckAdmin -->|Tidak| GoHome(["Redirect /"])

    Action -->|"Logout"| Logout["logoutAction -> DELETE /auth/session<br/>Hapus 3 cookie auth & redirect"]

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    classDef decision fill:#FFD700,stroke:#333,color:black
    classDef error fill:#FFB6C1,stroke:#DC143C,color:black

    class Start,GoAdmin,GoHome startEnd
    class CreateInv,ShareLink,OpenReg,ValidateTok,SubmitReg,LoginPage,SubmitLogin,SetCookie,ForcePass,Logout process
    class Action,TokValid,CredOK,CheckPass,CheckAdmin decision
    class RegErr,LoginErr error
```

---

## Sequence Diagram — Auth & Invitation

```mermaid
sequenceDiagram
    actor Admin as Admin
    actor User as User
    participant FE as Next.js (features/auth & invitations)
    participant Auth as AuthController / InvitationController
    participant Hash as HashService (bcrypt)
    participant DB as PostgreSQL (Prisma)

    Note over Admin,DB: 1. Pembuatan & Validasi Invitation Token
    Admin->>FE: Buat undangan baru
    FE->>Auth: POST /invitations (Bearer token Admin)
    Auth->>DB: INSERT invitation_tokens (token, role, expires_at)
    DB-->>Auth: InvitationToken
    Auth-->>FE: WebResponse (token undangan)

    User->>FE: Buka /auth/register dengan token
    FE->>Auth: GET /invitations/validate/:token
    Auth->>DB: SELECT invitation_tokens WHERE token = ...
    DB-->>Auth: Token valid (used_at IS NULL, belum expired)
    Auth-->>FE: WebResponse (valid)

    User->>FE: Submit form registrasi
    FE->>Auth: POST /auth/register
    Auth->>Hash: hash(password, cost=10)
    Auth->>DB: INSERT users & UPDATE invitation_tokens SET used_at = NOW()
    DB-->>Auth: User tersimpan
    Auth-->>FE: WebResponse (201 Created)

    Note over User,DB: 2. Login, Force Change Password, & Logout
    User->>FE: Submit login
    FE->>Auth: POST /auth/login
    Auth->>DB: SELECT users WHERE email/name = ...
    Auth->>Hash: compare(password, user.password)
    Auth->>DB: UPDATE users SET token = refreshToken
    Auth-->>FE: { accessToken, refreshToken, mustChangePassword, isAdmin }
    FE->>FE: Set cookies (spk.session, spk.access-token, spk.refresh-token)

    opt mustChangePassword === true
        FE-->>User: Redirect ke /auth/change-password
        User->>FE: Submit password baru
        FE->>Auth: POST /auth/change-password
        Auth->>Hash: hash(newPassword)
        Auth->>DB: UPDATE users SET password, must_change_password = false
        Auth-->>FE: WebResponse (200 OK)
    end

    User->>FE: Klik Logout
    FE->>Auth: DELETE /auth/session
    Auth->>DB: UPDATE users SET token = NULL
    FE->>FE: Hapus cookies & redirect
```
