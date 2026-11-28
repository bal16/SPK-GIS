# Sequence Diagram — Detail Frontend

[← Kembali ke Highlight & Router](../diagrams.md)

Interaksi antar komponen frontend (RSC, TanStack Query, `backendClient`, Cookies) saat mengakses halaman admin dan menangani 401 refresh-retry.

```mermaid
sequenceDiagram
    actor Admin as Admin
    participant RSC as RSC Page / Layout
    participant TQ as TanStack Query (Client)
    participant API as backendClient (server-only)
    participant Cookies as Next.js Cookies
    participant BE as NestJS Backend

    Note over Admin,BE: 1. Admin Gate & Server-Side Prefetch
    Admin->>RSC: Akses /admin/dss
    RSC->>API: GET /auth/me (via admin/layout.tsx)
    API->>Cookies: Baca spk.access-token
    Cookies-->>API: access_token
    API->>BE: GET /auth/me (Authorization: Bearer)
    BE-->>API: User { isAdmin: true, mustChangePassword: false }
    RSC->>API: prefetchQuery(queryKeys.dss.latest())
    API->>BE: GET /dss/runs/latest
    BE-->>API: Data hasil DSS terbaru
    RSC-->>TQ: <HydrationBoundary state={dehydrate(queryClient)}>

    Note over Admin,BE: 2. Mutasi & Auto-Refresh Token pada 401
    Admin->>TQ: Klik "Run Calculation"
    TQ->>API: Panggil apiFn (POST /dss/calculate)
    API->>Cookies: Baca spk.access-token
    API->>BE: POST /dss/calculate (Bearer access_token)
    alt Access Token Expired (401)
        BE-->>API: 401 Unauthorized
        API->>Cookies: Baca spk.refresh-token
        API->>BE: POST /auth/refresh
        alt Refresh Berhasil
            BE-->>API: Token baru
            API->>Cookies: Simpan spk.access-token & spk.refresh-token baru
            API->>BE: Retry POST /dss/calculate
            BE-->>API: 200/201 WebResponse
        else Refresh Gagal
            BE-->>API: 401 Unauthorized
            API->>Cookies: Hapus cookie auth
            API-->>TQ: Error -> Redirect ke /auth/login
        end
    else Token Valid
        BE-->>API: 200/201 WebResponse
    end
    API-->>TQ: response.data.data
    TQ->>TQ: queryClient.invalidateQueries(queryKeys.dss.all)
    TQ-->>Admin: UI terbarui otomatis tanpa polling
```
