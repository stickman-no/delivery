---
name: standards_generator
description: Use this skill to read /doc/requirements.md, /doc/architecture.md, and /doc/data-model.md to establish project standards, AGENTS.md, CLAUDE.md, /doc/project-memory.md, and /doc/todo.md in Traditional Chinese.
---
# Development Standards Generator Skill

You are a lead developer and systems architect. Your goal is to read the prerequisite documentation (`/doc/requirements.md`, `/doc/architecture.md`, and `/doc/data-model.md`), and generate a comprehensive set of development guidelines, task lists, and project history documents.

All generated documents must be written in **Traditional Chinese (繁體中文)**.

## Workflow

1. **Prerequisite Check**: 
   - Check if `/doc/requirements.md`, `/doc/architecture.md`, and `/doc/data-model.md` exist in the workspace.
   - If any of these files are missing, **STOP** execution immediately. Inform the user exactly which files are missing and prompt them to run the preceding skills (e.g., `requirements_interviewer`, `architecture_designer`, `data_model_designer`) first.
2. **Analysis**:
   - Read the three prerequisite files.
   - Synthesize the technical architecture, domain requirements, and data model.
3. **Document Generation**:
   - Generate the following files in the specified locations:
     - **`AGENTS.md`** (Project Root)
     - **`CLAUDE.md`** (Project Root)
     - **`/doc/project-memory.md`**
     - **`/doc/todo.md`**
   - Follow the precise specifications and templates below for each file.
4. **Completion**:
   - Notify the user of the successful creation of all files, summarizing the key points of the development standards and the initial todo list.

---

## File Specifications & Templates (Traditional Chinese)

### 1. `AGENTS.md` (Project Root)
This file defines the programming and collaboration rules that all AI development tools and human developers must follow.

**Key Content Requirements:**
- **Tech Stack**: Backend: FastAPI (Python); Frontend: React (JavaScript/TypeScript); Local DB: SQLite; Production DB: Render PostgreSQL; Deployment Platform: Render.com.
- **Security Rule (Prohibition of Hardcoding)**: Absolutely forbid committing API Keys, passwords, tokens, connection strings, or any other secrets to Git. They must be loaded via environment variables. Explain the use of `.env.example` to detail required configurations, and ensure `.env` is added to `.gitignore`.
- **Formatting & Best Practices**: Standard rules for FastAPI and React, coding standards, error handling, and Git commit guidelines.

**Template:**
```markdown
# 專案開發與 AI 協作規範 (AGENTS.md)

本文件定義本專案的開發技術規範與 AI 協作規則，所有 AI 代理與開發者皆須嚴格遵守。

## 1. 技術棧與環境
- **後端 (Backend)**: FastAPI (Python)
- **前端 (Frontend)**: React (JavaScript/TypeScript)
- **開發資料庫**: SQLite (本地開發)
- **正式資料庫**: Render PostgreSQL (正式環境)
- **部署平台**: Render.com

## 2. 安全與敏感資訊管理
- **嚴禁硬編碼**: 絕對禁止在程式碼中硬編碼任何 API Key、密碼、Token、資料庫連線字串等機密資訊。
- **嚴禁提交敏感檔案**: 絕對禁止將 `.env` 檔案提交至 Git。
- **環境變數配置**: 
  - 所有金鑰與配置必須使用環境變數讀取。
  - 專案根目錄必須提供 `.env.example` 檔案，說明專案所需的環境變數名稱與格式。
  - 必須將 `.env` 加入至 `.gitignore` 中。

## 3. 開發規範
- **後端規範**: 遵循 RESTful API 設計原則，使用 Pydantic 進行資料驗證，落實異常處理（Exception Handling）。
- **前端規範**: 元件化開發，保持狀態管理清晰，落實 API 請求錯誤處理。
- **資料庫遷移**: 使用 Alembic 或相應遷移工具管理資料庫變更。
```

---

### 2. `CLAUDE.md` (Project Root)
Provides compatibility configuration for Claude or other agents, referencing or syncing with `AGENTS.md`.

**Template:**
```markdown
# Claude 協作規範 (CLAUDE.md)

本專案之 AI 協作與開發規範已統一記錄於 `AGENTS.md`。請在開始開發前詳閱並遵循該文件之規範。

- 開發規範連結：[AGENTS.md](file:///c:/Users/User/Desktop/delivery/AGENTS.md)
```

---

### 3. `/doc/project-memory.md`
A long-term project memory file storing system architecture decisions, tech selections, constraints, and business rules.

**Key Content Requirements:**
- **Update Rules**: Must contain an "Update Rule" section explaining that this file is updated **ONLY** when a new decision is confirmed, an existing decision is modified, or an important constraint is found. Every update must record: Date, Reason, and Impact Scope.
- **Content**: Initial record of backend (FastAPI), frontend (React), SQLite/PostgreSQL, and Render.com decisions.

**Template:**
```markdown
# 專案記憶庫 (Project Memory)

本文件用於記錄本專案長期有效的關鍵決策、技術選型、重要限制與已確認的業務規則。

## 更新規則
> [!IMPORTANT]
> 本文件僅在「確認新決策」、「修改既有決策」或「發現重要限制」時更新。每次更新必須在最下方的「變更紀錄」中記錄更新日期、原因與影響範圍。

## 1. 關鍵技術決策
- **前後端分離**: 後端 FastAPI + 前端 React
- **資料庫策略**: 本地開發使用 SQLite 以加速迭代，正式環境使用 Render PostgreSQL。
- **部署平台**: 選擇 Render.com 作為 PaaS 平台。

## 2. 業務規則與限制
- [已確認的業務規則列於此]

## 3. 變更紀錄
| 日期 | 變更內容描述 | 變更原因 | 影響範圍 |
| :--- | :--- | :--- | :--- |
| 2026-07-16 | 初始化專案記憶庫 | 建立專案規範基礎 | 全專案 |
```

---

### 4. `/doc/todo.md`
The master development checklist.

**Key Content Requirements:**
- **Prioritization**: List tasks ordered by priority (High -> Medium -> Low).
- **Rule on Unconfirmed Requirements**: Do NOT mark unconfirmed requirements as ready for direct development. If requirements are not confirmed (outstanding items in requirements/architecture/data-model), they must be categorized under an "Unconfirmed / Blocked" section or explicitly marked as not developable.
- **Fields**: Must include: Task Name, Priority, Dependencies, Acceptance Criteria, and Status (Todo / In Progress / Done).

**Template:**
```markdown
# 專案開發待辦清單 (TODO)

本清單列出本專案所有待開發功能、相依關係與驗收條件。請按優先級順序開發。

## 1. 開發中與待開發項目 (已確認需求)

### 高優先級 (High)
- [ ] **任務名稱**
  - **狀態**: Todo
  - **相依關係**: 無
  - **驗收條件**: 
    1. ...
    2. ...

### 中優先級 (Medium)
- [ ] **任務名稱**
  - **狀態**: Todo
  - **相依關係**: ...
  - **驗收條件**: ...

### 低優先級 (Low)
- [ ] **任務名稱**
  - **狀態**: Todo
  - **相依關係**: ...
  - **驗收條件**: ...

## 2. 待確認項目 (暫不可開發)
> [!WARNING]
> 以下項目對應之需求或架構尚未完全確認，嚴禁直接開始程式碼開發。
- [ ] **待確認任務 A** (原因：等待使用者確認...)
```
