# Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ TODOS : owns
    TODOS |o--o{ TODOS : "parent of"

    USERS {
        bigint id PK
        varchar(50) username UK "not null"
        varchar(255) email UK "not null"
        varchar(255) password_hash "not null"
        timestamptz created_at "not null"
    }

    TODOS {
        bigint id PK
        bigint user_id FK "not null"
        bigint parent_id FK "null for top-level todos"
        varchar(255) title "not null"
        text description "nullable"
        boolean completed "not null, default false"
        timestamptz created_at "not null"
        timestamptz updated_at "not null"
    }
```

## Relationships

| Relationship | Cardinality | On delete |
| :--- | :--- | :--- |
| `users` to `todos` | One user has zero or more todos | Cascade |
| `todos` to `todos` | One todo has zero or more subtasks; each todo has at most one parent | Cascade |
