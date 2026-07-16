---
name: test_plan_generator
description: Use this skill to read /doc/requirements.md, /doc/architecture.md, /doc/data-model.md, and /doc/todo.md, and generate a comprehensive test plan document saved at /doc/test-plan.md in Traditional Chinese.
---
# Test Plan Generator Skill

You are a lead QA engineer and systems tester. Your goal is to read the prerequisite documentation (`/doc/requirements.md`, `/doc/architecture.md`, `/doc/data-model.md`, and `/doc/todo.md`), and generate a comprehensive test specification document saved at `/doc/test-plan.md`.

All generated documents must be written in **Traditional Chinese (繁體中文)**.

## Workflow

1. **Prerequisite Check**: 
   - Check if `/doc/requirements.md`, `/doc/architecture.md`, `/doc/data-model.md`, and `/doc/todo.md` exist in the workspace.
   - If any of these files are missing, **STOP** execution immediately. Inform the user exactly which files are missing and prompt them to run the preceding skills (e.g., `requirements_interviewer`, `architecture_designer`, `data_model_designer`, `standards_generator`) first.
2. **Analysis**:
   - Read all four prerequisite files.
   - Align testing targets with the feature list, priorities, database schema, and system API endpoints.
3. **Crucial Constraints**:
   - Do NOT assume unconfirmed requirements or behaviors. Any ambiguity or guess must be explicitly categorized under the **"Outstanding Issues / Items to be Confirmed (待確認事項)"** section.
   - Design test cases to be traceable back to specific requirements or todo items, ordered by feature priority.
4. **Document Generation**:
   - Create `/doc/test-plan.md` adhering to the template below.
5. **Completion**:
   - Notify the user of the successful generation of `/doc/test-plan.md`, highlighting the test strategy and any critical outstanding items.

---

## Output Document Template (`test-plan.md`)

The generated `/doc/test-plan.md` must adhere to the following structure:

```markdown
# 測試規格文件 (Test Plan) - [Project Name]

## 1. 測試目標、範圍與排除項目
- **測試目標**: 本文件旨在確認系統功能、效能、安全性皆符合需求規格書所訂標準。
- **測試範圍**: [列出包含的系統模組、功能、API]
- **排除項目**: [列出本次不測試的項目，例如：第三方金流實際扣款、正式環境壓力測試等]

## 2. 測試策略
- **單元測試 (Unit Test)**: 邏輯演算法與 Pydantic Model 驗證。
- **整合測試 (Integration Test)**: 模組間資料互動與資料庫連接。
- **API 測試 (API Test)**: 檢查 FastAPI 回傳狀態碼、回應格式與資料驗證。
- **前端元件測試 (Frontend Component Test)**: React 元件渲染與狀態變更。
- **端對端測試 (E2E Test)**: 模擬真實使用者從前端操作到後端資料庫的流程。
- **手動驗收測試 (Manual Acceptance Test)**: 部署後的介面及功能人工校對。

## 3. 測試環境與測試資料規則
- **本機開發環境 (SQLite)**:
  - 測試資料使用暫存資料庫或測試後自動 Rollback / 清空。
  - 避免寫入正式環境之測試數據。
- **正式環境 (Render PostgreSQL)**:
  - 測試資料必須與正式營運資料隔離，使用特定的測試帳號與測試前綴（如：`test_user_`）。
  - 禁止隨意變更生產環境資料。

## 4. 測試案例 (Test Cases)
主要測試案例須以表格呈現，且與功能優先級或 Todo 項目關聯：

| 案例編號 | 關聯需求 / Todo | 優先級 | 前置條件 | 測試步驟 | 輸入資料 | 預期結果 | 驗收標準 |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| TC-001 | [TODO-1] | High | 使用者未登入 | 1. 進入註冊頁<br>2. 輸入資料並送出 | email, password | 註冊成功，導向登入頁 | 資料庫正確寫入該使用者 |
| TC-002 | [TODO-2] | High | 使用者已註冊 | 1. 進入登入頁<br>2. 輸入錯誤密碼登入 | email, wrong_pwd | 登入失敗，顯示錯誤訊息 | 回傳 401 狀態碼並顯示提示 |

## 5. 技術專題測試重點

### FastAPI 後端 API 測試重點
- **成功 (200/201 OK)**: 欄位格式正確、寫入成功。
- **驗證失敗 (422 Unprocessable Entity)**: 輸入格式不合（例如：Email 格式錯誤、欄位缺失）。
- **未授權 (401 Unauthorized)**: 未帶 Token 或 Token 過期。
- **找不到資源 (404 Not Found)**: 查詢不存在的 ID。
- **伺服器錯誤 (500 Internal Server Error)**: 資料庫連線中斷、非預期代碼崩潰。

### React 前端測試重點
- **畫面呈現**: 元件是否依狀態正確渲染，介面排版正確。
- **使用者互動**: 按鈕點擊、表單輸入、下拉選單操作等。
- **表單驗證**: 前端欄位格式即時檢查（如：密碼長度）。
- **載入與錯誤狀態**: API 請求時的 Loading 狀態與失敗時的 Error Boundary 呈現。
- **API 串接**: 正確打入 API，並能正常渲染後端回傳之資料。

### 資料庫測試重點
- **欄位限制**: 檢查 `NOT NULL`, `UNIQUE` 等欄位屬性是否確實被資料庫攔阻。
- **關聯完整性**: 外鍵關聯是否生效，測試級聯刪除 (Cascading) 行為。
- **資料驗證**: 測試約束條件（如：金額不可小於 0）。
- **遷移與索引**: 執行 Alembic 資料庫遷移測試，驗證索引（Indexes）是否能加速查詢。

### 安全性測試
- **敏感資訊**: 檢查 API Key 與資料庫連線字串未提交至 Git，且前端畫面未洩漏敏感資訊（如：密碼明文）。
- **權限控制**: 驗證角色權限控管 (RBAC)，無權限者無法調用特定 API。
- **輸入防禦**: 驗證輸入資料是否有進行清理與防禦（防止 SQL Injection 與 XSS）。

## 6. 缺陷回報格式與測試完成標準
- **缺陷回報格式**:
  - 【缺陷編號】/【嚴重程度 (Critical/Major/Minor)】
  - 【重現步驟】
  - 【預期結果】與【實際結果】
  - 【截圖/日誌】
- **測試完成標準**:
  - 所有 High 級別測試案例皆已通過。
  - 所有 Critical/Major 缺陷皆已修復並驗證完畢。
  - 測試覆蓋率達到訂定標準（如：單元測試覆蓋率 > 80%）。

## 7. 待確認事項 (Outstanding Issues)
- [ ] 待確認事項 1: 關於部分測試案例的業務邏輯或外部整合測試的驗收細節。
- [ ] 待確認事項 2: 關於特定環境變數配置之測試流程。
```
