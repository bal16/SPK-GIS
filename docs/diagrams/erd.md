# Entity Relationship Diagram (ERD)

[← Kembali ke Highlight & Router](../diagrams.md)

Sumber: [backend/prisma/schema.prisma](../../backend/prisma/schema.prisma)

```mermaid
erDiagram
    users {
        string id PK
        string name UK
        string email UK
        string password
        boolean is_admin
        boolean must_change_password
        string token
        datetime created_at
        datetime updated_at
    }

    invitation_tokens {
        string id PK
        string token UK
        string email
        string role
        datetime expires_at
        datetime used_at
        datetime created_at
    }

    buildings {
        string id PK
        string code UK
        string name
        float latitude
        float longitude
        float score
        int priority
        datetime created_at
        datetime updated_at
    }

    assessments {
        string id PK
        string building_id FK
        int age
        int structure
        int architecture
        int mep
        int utility
        int damage
        datetime last_maintenance
        datetime created_at
        datetime updated_at
    }

    saw_runs {
        string id PK
        datetime run_date
        float avg_score
        int total_buildings
        json snapshot_weights
        datetime executedAt
    }

    saw_run_details {
        string id PK
        string run_id FK
        string building_id FK
        string assessment_id FK
        float score
        int priority
        json detail
    }

    weight_configs {
        string key PK
        string name
        string type
        float value
        string sub_weight_from FK
    }

    buildings ||--o{ assessments : "has many (onDelete Cascade)"
    buildings ||--o{ saw_run_details : "evaluated in (onDelete Cascade)"
    assessments ||--o{ saw_run_details : "used in (onDelete Cascade)"
    saw_runs ||--o{ saw_run_details : "contains (onDelete Cascade)"
    weight_configs ||--o{ weight_configs : "WeightHierarchy (sub_weight_from)"
```
