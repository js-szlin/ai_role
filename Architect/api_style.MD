# API設計規範

## 📋 基本原則

### 1. Request & Response 命名規則
- **欄位命名**: 使用 snake_case (例：`user_id`, `created_at`)
- **陣列命名**: 使用 `xx_arr` 格式，不使用複數 (例：`user_arr`, `role_arr`)
- **時間格式**: 統一使用 `YYYY-MM-DD HH:mm:ss` 格式

### 2. 國際化 (i18n) 規範
- **message欄位**: 使用下劃線命名，支持i18n翻譯
- **成功訊息**: 一般使用 `success`
- **錯誤訊息**: 使用具體錯誤鍵值 (例：`login_failed`, `validation_error`)

## 🔄 Response 標準格式

### 統一Response結構
```json
{
  "status": "ok|error",
  "message": "success|error_key",
  "data": {} // 實際數據內容
}
```

### 狀態規範
| 狀態值 | 說明 | 使用場景 |
|--------|------|----------|
| `"ok"` | 請求成功 | 所有成功的API回應 |
| `"error"` | 請求失敗 | 所有失敗的API回應 |

### Message 規範
| 類型 | 格式 | 範例 | 說明 |
|------|------|------|------|
| 成功 | `"success"` | `"success"` | 統一成功訊息 |
| 錯誤 | snake_case | `"login_failed"`, `"validation_error"` | 支持i18n的錯誤鍵值 |

## 📊 常用Response模式

### 1. 基本成功回應
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 123,
    "account": "user123",
    "name": "張小明"
  }
}
```

### 2. 登入成功回應 (含JWT)
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "jwt_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "refresh_token_string",
    "expired_at": "2024-01-15 10:00:00",
    "expire_time": 3600,
    "user": {
      "id": 123,
      "account": "user123",
      "email": "user@example.com",
      "role_arr": ["user", "admin"]
    }
  }
}
```

### 3. 分頁查詢回應
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    {
      "id": 1,
      "name": "admin",
      "description": "admin",
      "is_admin": true,
      "can_delete": true,
      "created_at": "2025-12-22 23:46:27"
    }
  ],
  "total_count": 100,
  "total_page": 10,
  "page_num": 1,
  "page_count": 10
}
```

**分頁欄位說明**:
| 欄位 | 類型 | 說明 |
|------|------|------|
| `total_count` | Integer | 總筆數 |
| `total_page` | Integer | 總頁數 |
| `page_num` | Integer | 當前頁碼 (從1開始) |
| `page_count` | Integer | 每頁筆數 |

### 4. 錯誤回應格式

#### 參數驗證錯誤
```json
{
  "status": "error",
  "message": "validation_failed",
  "data": {
    "account": "length must be between 4 and 20",
    "password": "密碼格式不符合要求",
    "email": "must be a well-formed email address"
  }
}
```

#### 業務邏輯錯誤
```json
{
  "status": "error",
  "message": "account_already_exists",
  "data": null
}
```

#### 系統錯誤
```json
{
  "status": "error",
  "message": "internal_server_error",
  "data": {
    "error_code": "DB_CONNECTION_FAILED",
    "trace_id": "abc-123-def"
  }
}
```

## 📝 Request 格式規範

### 1. HTTP方法使用
| 方法 | 用途 | 範例 |
|------|------|------|
| GET | 查詢資料 | 獲取用戶列表、用戶詳情 |
| POST | 創建資料 | 註冊、登入、創建文章 |
| PUT | 完整更新 | 更新用戶完整資料 |
| PATCH | 部分更新 | 更新密碼、啟用/停用 |
| DELETE | 刪除資料 | 刪除用戶、文章 |

### 2. Content-Type 規範
```http
Content-Type: application/json
```
所有POST/PUT/PATCH請求必須使用JSON格式。

### 3. Request Body範例
```json
{
  "account": "user123",
  "password": "password123",
  "confirm_password": "password123",
  "name": "張小明",
  "email": "user@example.com",
  "phone": "0912345678",
  "role_arr": ["user"]
}
```

## 🔍 常見錯誤代碼

| 錯誤代碼 | HTTP狀態 | 說明 | data內容 |
|----------|----------|------|----------|
| `validation_failed` | 400 | 參數驗證失敗 | 具體驗證錯誤 |
| `account_already_exists` | 400 | 帳號已存在 | null |
| `email_already_exists` | 400 | 郵箱已存在 | null |
| `password_confirmation_mismatch` | 400 | 密碼確認不一致 | null |
| `unauthorized` | 401 | 未認證 | null |
| `forbidden` | 403 | 權限不足 | null |
| `not_found` | 404 | 資源不存在 | null |
| `internal_server_error` | 500 | 系統錯誤 | 錯誤詳情 |

## 🚀 API文件撰寫模板

參考 `apidocs/api-example.md` 格式，每個API文件應包含：

### 必要章節
1. **📋 基本信息** - 端點、權限、功能描述
2. **🎯 業務需求與規則** - 核心功能、驗證規則、業務邏輯
3. **🔧 API規格** - Request/Response格式、參數說明
4. **錯誤處理** - 完整的錯誤情況和回應
5. **🔒 安全與權限** - 認證要求、安全機制
6. **CURL請求範例** - 實際可執行的測試範例
7. **🚀 測試與驗收** - 測試場景、驗收標準

### 文件結構範本
```markdown
# {API名稱} API需求規格

## 📋 基本信息
| 項目 | 內容 |
|------|------|
| **端點** | {METHOD} {PATH} |
| **權限要求** | {認證需求} |
| **功能描述** | {簡短描述} |

## 🎯 業務需求與規則
- 核心功能說明
- 驗證規則表格
- 業務邏輯說明

## 🔧 API規格
### 請求格式
### 請求參數
### 成功響應
### 錯誤處理

## 🔒 安全與權限
## CURL請求範例  
## 🚀 測試與驗收
```

## 💡 最佳實踐

1. **一致性**: 所有API使用相同的Response格式
2. **可預測性**: 錯誤代碼和HTTP狀態碼保持一致
3. **國際化**: message欄位使用i18n鍵值
4. **陣列命名**: 統一使用 `xx_arr` 格式
5. **時間格式**: 統一使用 `YYYY-MM-DD HH:mm:ss`
6. **詳細文檔**: 參考api-example.md的詳細程度
7. **測試導向**: 包含完整的測試場景和驗收標準

自檢項目

### 參數驗證
- [ ] 所有欄位的必填性
- [ ] 長度/範圍限制
- [ ] 格式要求（email, phone, date 等）
- [ ] 唯一性檢查（是否排除自身）
- [ ] 大小寫敏感性

### 特殊值處理
- [ ] null 的語義
- [ ] 空字串 "" 的語義
- [ ] 空白字元的處理（trim?）
- [ ] 空陣列 [] 的語義

### 關聯資料
- [ ] 是否檢查關聯資料存在性
- [ ] 刪除時的級聯處理
- [ ] 更新時的關聯處理（覆蓋 vs 增量）
- [ ] 是否允許操作使用中的資料

### 軟刪除
- [ ] 查詢是否過濾已刪除資料
- [ ] 唯一性是否包含已刪除資料
- [ ] 能否重複刪除

### 冪等性
- [ ] 重複呼叫的行為
- [ ] 已存在時如何處理
- [ ] 不存在時如何處理

### 權限
- [ ] 需要什麼權限
- [ ] 無權限時返回 401 還是 403
- [ ] 是否有特殊角色限制

### 錯誤處理
- [ ] 列出所有可能的錯誤碼
- [ ] 提供錯誤響應範例
- [ ] 錯誤訊息是否有足夠資訊

### 業務邏輯
- [ ] 特殊的業務規則
- [ ] 邊界情況處理
- [ ] 立即生效 vs 延遲生效
- [ ] 事務保證

### 分頁（如適用）
- [ ] page/size 預設值和範圍
- [ ] 超出總頁數的行為
- [ ] 總數計算邏輯

### 搜尋（如適用）
- [ ] 模糊 vs 精確匹配
- [ ] 大小寫敏感性
- [ ] 特殊字元處理
- [ ] 多條件邏輯（AND/OR）

### 檔案上傳（如適用）
- [ ] 檔案大小限制
- [ ] 允許的格式
- [ ] 是否重新產生檔案 (圖片適用)
- [ ] 檔名處理
- [ ] 舊檔案處理