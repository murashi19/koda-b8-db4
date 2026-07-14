# Membuat ERD Authentication Flow

```mermaid
---
title: Authentication Flow
---

erDiagram

    USERS {
        bigint id PK
        string email UK
        string password
        boolean status
        timestamp created_at
        timestamp updated_at
    }

    ROLES {
        int id PK
        string role_name
    }

    USER_ROLES {
        int id PK
        bigint user_id FK
        int role_id FK
    }

    SESSIONS {
        bigint id PK
        bigint user_id FK
        text token UK
        timestamp expired_at
        timestamp created_at
    }

    PROFILES {
        bigint id PK
        bigint user_id FK
        string fullname
        string phone
        date birthday
        text address
        timestamp created_at
        timestamp updated_at
    }

    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    USERS ||--|| PROFILES : owns
    USERS ||--|| SESSIONS : login
```