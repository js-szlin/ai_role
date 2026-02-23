# AI 測試場景生成 - 全面場景設計版

> 使用此提示詞，讓 AI 根據 API 規格書設計多樣化的業務場景並生成 YAML 測試檔案。

---

## 📋 提示詞（複製使用）

```
請深入分析我提供的 API 規格文件（apidocs），設計並生成「盡可能多」且「涵蓋完整業務邏輯」的測試場景。

# 任務要求：

1. 場景設計：
   - 包含 正向路徑（Happy Path）：完整的成功流程。
   - 包含 異常路徑（Sad Path）：驗證錯誤處理、參數非法等。
   - 包含 權限校驗（Security Path）：測試越權訪問、無效 Token 等。
   - 包含 業務邊界（Boundary Path）：測試狀態機轉移、關聯數據約束等。

2. 檔案格式：
   - 「一個檔案代表一個場景」，請為每個場景生成獨立的 YAML 程式碼塊。
   - 檔名建議格式：`{序號}-{場景描述}.yaml`。

3. 驗證規範：
   - expect (HTTP 響應驗證) - **必填**。
   - db (數據庫驗證) - **必填**（用於確認數據持久化或狀態變更）。
   - redis (Redis 驗證) - **建議**（用於確認快取失效或 Session 狀態）。

4. 語法要求：
   - 使用 capture 捕獲變量，用 {{variable}} 引用。
   - 互不依賴的步驟用 parallel 包裝。
   - 檔案上傳使用 files 字段。

# YAML 結構範例：

scenario: 場景名稱

steps:
  - name: 步驟名稱
    method: POST/GET/PUT/DELETE
    path: /api/v1/resource
    headers:
      Authorization: Bearer {{token}}
    body:
      key: value
    capture:
      variableName: $.path.to.data
    expect:
      status: 200
      body:
        $.code: 0
    db:
      query: SELECT * FROM table WHERE id = {{id}}
      expect:
        rows: 1
    redis:
      key: "cache:key"
      expect:
        exists: true

現在，請根據以下 API 文件設計場景：

[在此貼上或引用 apidocs 內容]
```

---

## 🎯 執行指南

1. **分析文件**：AI 會先掃描所有 API 的關聯性（例如：登入 -> 取得 Token -> 建立資源）。
2. **設計場景**：不僅限於單一 API，應包含多步驟的「流程」。
3. **產出 YAML**：每個場景一個 YAML，確保測試粒度清晰。

---

## 💡 提示

- 如果場景太少，可以要求 AI：「請針對『異常處理』和『權限邊界』再額外設計 5 個場景」。
- 確保 API 路徑與文件完全一致。
- 資料庫驗證的 Table Name 應參考系統的 schema 定義。
