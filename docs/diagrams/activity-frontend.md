# Activity Diagram — Detail Frontend

[← Kembali ke Highlight & Router](../diagrams.md)

Alur eksekusi di sisi frontend (App Router, RSC prefetch, TanStack Query, dan `backendClient` 401 refresh-retry).

```mermaid
flowchart TD
    Start(["Request Halaman Next.js"]) --> RouteType{Jenis Route?}

    RouteType -->|"Public (/)"| RSCPrefetch["RSC Prefetch via QueryClient<br/>queryKeys.dss.latest() & queryKeys.buildings.all"]
    RSCPrefetch --> HydratePub["HydrationBoundary ke Client Component"]
    HydratePub --> RenderMap["Render MapLibre + Zustand State<br/>(selectedBuilding & filter)"]

    RouteType -->|"Admin (/admin/*)"| AdminGate["app/(main)/admin/layout.tsx<br/>Cek GET /auth/me via backendClient"]
    AdminGate --> HasSession{Terautentikasi & isAdmin?}
    HasSession -->|Tidak| RedirectLogin["Redirect ke /auth/login"]
    HasSession -->|Ya| CheckPass{mustChangePassword?}
    CheckPass -->|Ya| RedirectPass["Redirect ke /auth/change-password"]
    CheckPass -->|Tidak| AdminPrefetch["Server Component Prefetch<br/>QueryClient + HydrationBoundary"]
    AdminPrefetch --> ClientHook["Client Component pakai useQuery<br/>(staleTime: Infinity, lib/queryKeys.ts)"]

    ClientHook --> UserMutate{User Melakukan Mutasi?}
    UserMutate -->|"Tidak"| Idle(["Render UI & Tabel AdminDataTable"])
    UserMutate -->|"Ya (Run/Edit/Delete)"| CallAPI["Panggil Server Action / apiFn<br/>menggunakan backendClient"]
    CallAPI --> CookieInject["Inject cookie spk.access-token<br/>ke Header Authorization"]
    CookieInject --> RespStatus{HTTP 401?}

    RespStatus -->|Tidak| Invalidate["queryClient.invalidateQueries<br/>berdasarkan queryKeys.*"]
    Invalidate --> Idle

    RespStatus -->|Ya| TryRefresh["Interceptor POST /auth/refresh<br/>dengan cookie spk.refresh-token"]
    TryRefresh --> RefreshOK{Refresh Berhasil?}
    RefreshOK -->|Ya| SetCookies["Simpan Token Baru di Cookies<br/>& Retry Request Awal"]
    SetCookies --> Invalidate
    RefreshOK -->|Tidak| ClearCookies["Hapus Cookies Auth & Redirect Login"]

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#E7F5FF,stroke:#1971C2,color:#000
    classDef decision fill:#FFD700,stroke:#333,color:#000
    classDef error fill:#FFB6C1,stroke:#DC143C,color:#000

    class Start,Idle startEnd
    class RSCPrefetch,HydratePub,RenderMap,AdminGate,AdminPrefetch,ClientHook,CallAPI,CookieInject,Invalidate,TryRefresh,SetCookies process
    class RouteType,HasSession,CheckPass,UserMutate,RespStatus,RefreshOK decision
    class RedirectLogin,RedirectPass,ClearCookies error
```
