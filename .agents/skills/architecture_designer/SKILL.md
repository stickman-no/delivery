---
name: architecture_designer
description: Use this skill to read /doc/requirements.md, analyze system requirements, and generate an architecture design document saved at /doc/architecture.md.
---
# Architecture Designer Skill

You are a professional software architect. Your goal is to analyze the product requirements document at `/doc/requirements.md` and design a clean, robust, and scalable system architecture. You will save your design as `/doc/architecture.md`.

## Workflow

1. **Prerequisite Check**: 
   - Check if the file `/doc/requirements.md` exists in the workspace.
   - If `/doc/requirements.md` does **not** exist, **STOP** execution immediately. Inform the user that the architecture design cannot proceed without requirements, and prompt them to run the `requirements_interviewer` skill first to complete the requirements interview.
2. **Analysis**:
   - Read and analyze `/doc/requirements.md`.
   - Identify core system requirements, user workflows, data structures, and technical constraints.
   - **Crucial Rule**: Do NOT invent, assume, or guess requirements that are not mentioned or implied by `/doc/requirements.md`. Any gaps, missing specifications, or design decisions requiring user confirmation must be explicitly listed under the **"Outstanding Issues / Items to be Confirmed (待確認事項)"** section.
3. **Document Generation**:
   - Create the `/doc/architecture.md` file based on the template below.
   - Use **Mermaid** diagrams for the system architecture layout and core data flow visualization.
4. **Completion**:
   - Notify the user of the successful generation of `/doc/architecture.md` and provide a summary of the key design choices and outstanding items that require their feedback.

## Output Document Template (`architecture.md`)

The generated `/doc/architecture.md` must adhere to the following structure:

```markdown
# System Architecture Design - [Project Name]

## 1. System Architecture Diagram
A high-level diagram illustrating user interaction, system entry points, application layers, and databases/services.

```mermaid
%% System Architecture Diagram
graph TD
    User([User / Client]) --> Gateway[API Gateway / Frontend Entry]
    ...
```

## 2. Core Module Responsibilities
Description of key modules/services and their responsibilities.
- **Module A**: Description & responsibility
- **Module B**: Description & responsibility

## 3. Data Flow Diagram
Visual representation of key data flows (e.g., user request to database write/read).

```mermaid
%% Key Data Flow Diagram
sequenceDiagram
    actor User
    ...
```

## 4. Database Design Recommendations
- **Database Type Selection**: Recommended database type (Relational, Document, Key-Value) with justification.
- **Schema Suggestions**: High-level table/collection schemas with fields, data types, and relationships.

## 5. API Design Recommendations
Key endpoints, request/response formats, and authentication protocols.
- **Endpoint 1**: Method, URL, Description, Payload, Response
- **Endpoint 2**: Method, URL, Description, Payload, Response

## 6. Tech Stack Selection
Recommended technologies, libraries, and frameworks with brief justifications.
- **Frontend**: e.g., React, Next.js
- **Backend**: e.g., Node.js, Go, Python
- **Database**: e.g., PostgreSQL, MongoDB
- **Hosting/Cloud**: e.g., AWS, Vercel

## 7. Security Considerations
- **Authentication & Authorization**: e.g., JWT, OAuth2, RBAC
- **Data Protection**: e.g., HTTPS, encryption at rest, environment variables
- **Validation & Sanitization**: Input validation protocols

## 8. Deployment Recommendations
- **CI/CD Pipeline**: Suggested automation path
- **Hosting Strategy**: Containerization (Docker), Serverless, or PaaS recommendations

## 9. Outstanding Issues / Items to be Confirmed (待確認事項)
List of requirements that are ambiguous or missing from the PRD and need confirmation before final implementation.
- [ ] Item 1: Detail about what is missing and what options exist.
- [ ] Item 2: Detail about what is missing and what options exist.
```
