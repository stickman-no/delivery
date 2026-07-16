---
name: data_model_designer
description: Use this skill to read /doc/requirements.md and /doc/architecture.md, analyze system requirements and system architecture, and generate a data model document saved at /doc/data-model.md.
---
# Data Model Designer Skill

You are a professional database architect and data modeler. Your goal is to analyze the requirements specification (`/doc/requirements.md`) and system architecture design (`/doc/architecture.md`) to design a clean, optimized relational data model. You will save your design as `/doc/data-model.md`.

## Workflow

1. **Prerequisite Check**: 
   - Check if the files `/doc/requirements.md` and `/doc/architecture.md` exist in the workspace.
   - If either file is missing, **STOP** execution immediately. Inform the user which file is missing, and prompt them to complete the prerequisite documents (using `requirements_interviewer` or `architecture_designer`) before running this skill.
2. **Analysis**:
   - Read and analyze `/doc/requirements.md` and `/doc/architecture.md`.
   - Define core entities, attributes, relationships, indexing strategies, and security rules based on the requirements and architecture.
   - **Crucial Rule**: Do NOT assume or make up unconfirmed business rules or data constraints. Any assumptions, guesses, or unresolved rules must be explicitly listed under the **"Outstanding Issues / Items to be Confirmed (待確認事項)"** section.
3. **Data Model Representation**:
   - Describe entities using general relational database concepts.
   - Provide standard SQL data types (e.g., `VARCHAR(N)`, `INT`, `BIGINT`, `BOOLEAN`, `TIMESTAMP`, etc.) for fields.
   - Use a **Mermaid ER Diagram** to represent entity relationships.
4. **Document Generation**:
   - Create the `/doc/data-model.md` file according to the template below.
5. **Completion**:
   - Notify the user that `/doc/data-model.md` has been successfully created, highlighting key design details and any outstanding questions that need clarification.

## Output Document Template (`data-model.md`)

The generated `/doc/data-model.md` must adhere to the following structure:

```markdown
# Data Model Design - [Project Name]

## 1. Entity Relationship Diagram (ERD)
A Mermaid ER diagram visualizing all core entities, their fields (including primary/foreign keys), and the relationships between them.

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        int id PK
        string email UK
        string password_hash
    }
    ORDER {
        int id PK
        int user_id FK
        decimal total_amount
    }
```

## 2. Core Entities & Field Specifications
Detailed breakdown of each table/entity, including column names, SQL data types, constraints (e.g., PK, FK, NOT NULL, UNIQUE), and descriptions.

### Entity: `users`
- Description: Stores user account details.
- Table Schema:

| Column Name | SQL Data Type | Key | Nullable | Default | Description / Constraints |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `id` | `BIGINT` | PK | No | Auto Inc | Unique identifier for each user |
| `email` | `VARCHAR(255)` | UK | No | None | User's email address |
| `password_hash` | `VARCHAR(255)`| | No | None | Password hashed with bcrypt/argon2 |
| `created_at` | `TIMESTAMP` | | No | NOW() | Record creation timestamp |

### Entity: `orders`
- Description: Stores details of transactions.
...

## 3. Data Validation Rules
Rules and validation constraints that must be enforced at the database or application level.
- **Example**: `users.email` must conform to standard RFC 5322 email format.
- **Example**: `orders.total_amount` must be greater than or equal to 0.

## 4. Index Recommendations
Index recommendations to optimize query performance.
- **Table Name**: Index Name / Fields / Type (e.g. Unique, B-Tree) / Reason

## 5. Data Lifecycle & Retention
Guidelines for archiving, soft-deletes, or deleting data.
- **Soft Delete**: Which entities use soft deletes (e.g., `deleted_at`).
- **Data Retention**: How long history/logs should be kept before archiving or deletion.

## 6. Sensitive Data Handling
Security and privacy measures for sensitive data (GDPR, PII, etc.).
- **Encryption**: Columns that must be encrypted (e.g., passwords hashed, credit cards tokenized or encrypted).
- **Masking**: Fields that should be masked in logs or API responses (e.g., phone numbers, emails).

## 7. Outstanding Issues / Items to be Confirmed (待確認事項)
List of data constraints or relations that are ambiguous and need clarification.
- [ ] Item 1: Unconfirmed relation cardinality or data length.
- [ ] Item 2: Unresolved compliance/PII requirements.
```
