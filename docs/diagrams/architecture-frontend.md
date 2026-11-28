# Architecture Diagram — Detail Frontend (`frontend/`)

[← Kembali ke Highlight & Router](../diagrams.md)

Arsitektur detail **Next.js 16 (App Router / RSC)** dengan pemisahan `app/` (tipis: metadata, layout, boundary, re-export) dan `features/` (logika domain).

```mermaid
graph TB
    Browser(["Browser (React 19 + Tailwind 4)"])

    subgraph AppRouter["app/ (Thin Routing Layer)"]
        RootLayout["layout.tsx<br/>QueryProvider · ThemeProvider"]
        PublicPage["(main)/page.tsx<br/>re-export features/home"]
        AdminLayout["(main)/admin/layout.tsx<br/>Auth Gate (GET /auth/me)"]
        AdminPages["(main)/admin/*<br/>buildings, assessments, weights, dss, invitations"]
        AuthPages["(auth)/auth/*<br/>login, register, change-password"]
        BFFRoute["api/auth/me/route.ts<br/>BFF Proxy"]
    end

    subgraph Features["features/ (Domain Logic)"]
        HomeFeat["home/ · map/ · tour/"]
        AuthFeat["auth/ (loginAction, logoutAction,<br/>registrationAction, changePasswordAction)"]
        AdminFeat["dashboard/ · buildings/ · assessments/<br/>weights/ · dss/ · invitations/"]
    end

    subgraph ClientLayer["State & UI"]
        TQ["TanStack Query<br/>lib/queryKeys.ts (staleTime: Infinity)"]
        Zustand["Zustand Stores<br/>selectedBuilding · filter"]
        UI["MapLibre GL · AdminDataTable<T> · shadcn/ui<br/>React Hook Form + Zod"]
    end

    subgraph APILayer["lib/api/"]
        BackendClient["server.ts — backendClient<br/>(server-only, httpOnly cookies, 401 refresh-retry)"]
        BFFClient["client.ts — bffClient<br/>(baseURL /api)"]
        PublicClient["public.ts — publicClient<br/>(NEXT_PUBLIC_NEST_API_URL)"]
    end

    BE[("NestJS Backend<br/>NEST_API_URL")]

    Browser --> RootLayout
    RootLayout --> PublicPage & AdminLayout & AuthPages
    AdminLayout --> AdminPages
    PublicPage --> HomeFeat
    AdminPages --> AdminFeat
    AuthPages --> AuthFeat

    HomeFeat & AdminFeat --> TQ & Zustand & UI
    TQ --> BackendClient & BFFClient & PublicClient
    AuthFeat --> BackendClient
    BFFClient --> BFFRoute
    BFFRoute --> BackendClient
    BackendClient & PublicClient -->|"REST JSON"| BE

    classDef actor fill:#FFE66D,stroke:#F08C00,color:#000
    classDef app fill:#E7F5FF,stroke:#1971C2,color:#000
    classDef feat fill:#EDF2FF,stroke:#3B5BDB,color:#000
    classDef state fill:#F3F0FF,stroke:#6741D9,color:#000
    classDef api fill:#FFF3BF,stroke:#E67700,color:#000

    class Browser actor
    class RootLayout,PublicPage,AdminLayout,AdminPages,AuthPages,BFFRoute app
    class HomeFeat,AuthFeat,AdminFeat feat
    class TQ,Zustand,UI state
    class BackendClient,BFFClient,PublicClient api
```
