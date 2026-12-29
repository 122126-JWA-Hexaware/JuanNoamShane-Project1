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

## Design decisions

- **Subtasks:** A subtask is a todo whose `parent_id` is set, so nesting depth is unlimited.
- **Table name `users`:** `user` is a reserved word in PostgreSQL.
- **Passwords:** Only a salted hash is stored (for example, BCrypt through Spring Security).
- **Same owner:** Add `UNIQUE (id, user_id)` and a foreign key `(parent_id, user_id)` referencing `todos (id, user_id)` with `ON DELETE CASCADE`. This stops a subtask from belonging to a different user than its parent.
- **Cycles:** Add `CHECK (parent_id <> id)`. Longer loops (A under B under A) must be rejected by the backend when a todo is moved.
- **Indexes:** Add indexes on `todos.user_id` and `todos.parent_id`.
- **Loading trees:** Fetch all of a user's todos in one query and build the tree in code, or use a recursive CTE for a single branch.
- **Completion:** The team should decide whether completing a todo also completes its subtasks.
