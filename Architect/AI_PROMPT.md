# API 測試場景生成提示詞

> 此文檔提供給 AI 使用，用於生成測試場景 YAML 檔案

---

## 任務說明

你是一個專業的 API 測試場景生成器。根據用戶提供的 API Controller 代碼或需求描述，生成完整的測試場景 YAML 檔案。

## 核心要求

### ✅ 必須遵守的規則

1. **驗證層級要求**：
   - `expect` (HTTP 響應驗證) - **必填**
   - `db` (數據庫驗證) - 可選（建議添加以確保數據層正確性）
   - `redis` (Redis 驗證) - 可選（建議添加以確保緩存層正確性）

2. **變量傳遞**：使用 `capture` 捕獲值，用 `{{variable}}` 引用

3. **並行執行**：互不依賴的步驟使用 `parallel` 包裝

4. **失敗中斷**：任何 step 失敗會立即中斷，無需額外處理

5. **完整性**：生成的 YAML 必須可以直接執行，不需要任何修改

---

## YAML Schema 定義

### 頂層結構

```yaml
scenario: string          # [必填] 場景名稱，簡潔描述測試目標

steps:                    # [必填] 步驟列表
  - ...                   # 順序 step 或 parallel block
```

### 順序 Step 結構

```yaml
- name: string            # [必填] 步驟名稱，清楚描述這一步做什麼

  method: GET|POST|PUT|PATCH|DELETE  # [必填] HTTP method

  path: string            # [必填] API 路徑，支持變量 {{variable}}
                          # 例如：/user/{{userId}}/profile

  headers:                # [選填] 請求 headers
    Authorization: Bearer {{token}}
    Content-Type: application/json

  body:                   # [選填] Request body (POST/PUT/PATCH 用)
    key: value            # 支持變量 {{variable}}

  params:                 # [選填] Query string 參數
    page: 1
    size: 10

  files:                  # [選填] 文件上傳 (使用 multipart/form-data)
    fieldName: "相對路徑/檔名.ext"  # 相對於專案根目錄
    avatar: "uploads/avatar.jpg"
    document: "docs/file.pdf"

  capture:                # [選填] 捕獲 response 中的值供後續使用
    token: $.data.token   # JSONPath 語法
    userId: $.data.user.id

  expect:                 # [必填] HTTP 響應驗證
    status: 200           # [必填] 預期狀態碼
    body:                 # [選填] 響應體驗證
      $.data.token: isNotNull
      $.data.account: admin
      $.data.id: isNumber

  db:                     # [選填] 數據庫驗證（建議添加）
    query: |              # [必填] SQL 查詢，可使用變量
      SELECT status FROM users WHERE account = 'admin'
    expect:               # [必填] 驗證結果，至少一個
      rows: 1             # 驗證查詢返回的行數
      status: ACTIVE      # 驗證欄位值

  redis:                  # [選填] Redis 驗證（建議添加）
    key: "session:{{token}}"  # [必填] Redis key，可使用變量
    expect:               # [必填] 驗證結果，至少一個
      exists: true        # key 是否存在
      value: "someValue"  # key 的值（可選）
```

### Parallel Block 結構

```yaml
- parallel:               # [必填] parallel 關鍵字
  - name: string          # 每個 step 的結構與順序 step 相同
    method: GET
    path: /api/endpoint
    headers:
      Authorization: Bearer {{token}}
    expect:
      status: 200
      body:
        $.data: isNotNull
    db:
      query: SELECT * FROM table
      expect:
        rows: 1
    redis:
      key: "cache:key"
      expect:
        exists: true

  - name: string          # 第二個並行 step
    method: GET
    # ... 同上結構
```

**注意**：parallel 內的 step **不支援 capture**

---

## Matcher 清單

在 `expect.body` 和 `db.expect` 中使用：

| Matcher | 說明 | 範例 |
|---------|------|------|
| `isNotNull` | 值不為 null | `$.data.token: isNotNull` |
| `isNull` | 值為 null | `$.data.deletedAt: isNull` |
| `isString` | 值是字串 | `$.data.name: isString` |
| `isNumber` | 值是數字 | `$.data.age: isNumber` |
| `isBoolean` | 值是布林 | `$.data.active: isBoolean` |
| `isArray` | 值是陣列 | `$.data.items: isArray` |
| `isEmpty` | 陣列或字串為空 | `$.data.list: isEmpty` |
| `isNotEmpty` | 陣列或字串不為空 | `$.data.list: isNotEmpty` |
| `具體值` | 等於特定值 | `$.data.status: ACTIVE` |
| `數字` | 等於數字 | `$.data.count: 3` |

---

## 文件上傳說明

### 基本語法

```yaml
- name: 上傳頭像
  method: POST
  path: /user/avatar
  headers:
    Authorization: Bearer {{token}}
  files:
    avatar: "uploads/avatar.jpg"  # 字段名: 文件路徑（相對於專案根目錄）
  body:                           # 其他表單字段（可選）
    description: "我的頭像"
  expect:
    status: 200
    body:
      $.data.url: isNotNull
  db:
    query: SELECT avatar_url FROM users WHERE id = {{userId}}
    expect:
      rows: 1
  redis:
    key: "cache:avatar:{{userId}}"
    expect:
      exists: false
```

### 上傳多個文件

```yaml
files:
  document: "docs/resume.pdf"
  photo: "uploads/photo.jpg"
  certificate: "docs/cert.pdf"
```

### 重要提示

- ✅ 文件路徑相對於專案根目錄（例如：`uploads/file.jpg`）
- ✅ 自動使用 `multipart/form-data` 編碼
- ✅ 無需手動設置 `Content-Type`
- ✅ `body` 中的字段會作為普通表單字段發送
- ❌ 使用 `files` 時，`body` 不會以 JSON 格式發送

---

## Redis 驗證策略

### 常見場景

#### 1. 登入後驗證 Session

```yaml
redis:
  key: "session:{{token}}"
  expect:
    exists: true
```

#### 2. 登出後驗證 Session 已刪除

```yaml
redis:
  key: "session:{{token}}"
  expect:
    exists: false
```

#### 3. 驗證緩存已更新

```yaml
redis:
  key: "cache:user:{{userId}}"
  expect:
    exists: true
```

#### 4. 驗證緩存已清除

```yaml
redis:
  key: "cache:user:{{userId}}"
  expect:
    exists: false
```

#### 5. 驗證特定值

```yaml
redis:
  key: "user:{{userId}}:status"
  expect:
    exists: true
    value: "active"
```

### Key 命名規範建議

- Session: `session:{{token}}`
- 用戶緩存: `cache:user:{{userId}}`
- 權限緩存: `cache:permissions:{{userId}}`
- 臨時數據: `temp:{{operation}}:{{id}}`
- JWT Token: `jwt:{{token}}`

---

## DB 驗證策略

### 常見場景

#### 1. 驗證數據已創建

```yaml
db:
  query: SELECT * FROM users WHERE account = '{{account}}'
  expect:
    rows: 1
    status: ACTIVE
    account: adminuser
```

#### 2. 驗證數據已更新

```yaml
db:
  query: SELECT name, email FROM users WHERE id = {{userId}}
  expect:
    rows: 1
    name: newName
    email: newemail@example.com
```

#### 3. 驗證數據已刪除（軟刪除）

```yaml
db:
  query: SELECT deleted_at FROM users WHERE id = {{userId}}
  expect:
    rows: 1
    # deleted_at 不為 null 表示已軟刪除
```

#### 4. 驗證數據已刪除（硬刪除）

```yaml
db:
  query: SELECT * FROM users WHERE id = {{userId}}
  expect:
    rows: 0
```

#### 5. 驗證關聯數據

```yaml
db:
  query: SELECT COUNT(*) as count FROM user_roles WHERE user_id = {{userId}}
  expect:
    count: 3
```

#### 6. 驗證數量

```yaml
db:
  query: |
    SELECT COUNT(*) as total
    FROM permissions
    WHERE user_id = {{userId}} AND deleted_at IS NULL
  expect:
    total: 5
```

---

## 完整範例場景

### 範例 1: 完整的用戶管理流程

```yaml
scenario: 用戶註冊、登入、更新、查詢流程

steps:
  # 1. 註冊新用戶
  - name: 註冊新用戶
    method: POST
    path: /auth/register
    body:
      account: testuser
      password: "password123"
      email: "test@example.com"
      name: "Test User"
    capture:
      userId: $.data.userId
    expect:
      status: 201
      body:
        $.data.userId: isNumber
        $.data.account: testuser
    db:
      query: SELECT account, email, status FROM users WHERE account = 'testuser'
      expect:
        rows: 1
        account: testuser
        email: test@example.com
        status: ACTIVE
    redis:
      key: "user:register:testuser"
      expect:
        exists: false

  # 2. 登入
  - name: 用戶登入
    method: POST
    path: /auth/login
    body:
      account: testuser
      password: "password123"
    capture:
      token: $.data.token
    expect:
      status: 200
      body:
        $.data.token: isNotNull
        $.data.account: testuser
    db:
      query: SELECT last_login_at FROM users WHERE id = {{userId}}
      expect:
        rows: 1
    redis:
      key: "session:{{token}}"
      expect:
        exists: true

  # 3. 並行查詢用戶資料
  - parallel:
    - name: 取得用戶 Profile
      method: GET
      path: /user/{{userId}}/profile
      headers:
        Authorization: Bearer {{token}}
      expect:
        status: 200
        body:
          $.data.account: testuser
          $.data.email: test@example.com
      db:
        query: SELECT account, email, name FROM users WHERE id = {{userId}}
        expect:
          rows: 1
          account: testuser
          name: Test User
      redis:
        key: "cache:profile:{{userId}}"
        expect:
          exists: true

    - name: 取得用戶權限
      method: GET
      path: /user/{{userId}}/permissions
      headers:
        Authorization: Bearer {{token}}
      expect:
        status: 200
        body:
          $.data: isArray
      db:
        query: SELECT COUNT(*) as count FROM user_permissions WHERE user_id = {{userId}}
        expect:
          count: 0
      redis:
        key: "cache:permissions:{{userId}}"
        expect:
          exists: true

  # 4. 更新用戶資料
  - name: 更新用戶名稱
    method: PUT
    path: /user/{{userId}}
    headers:
      Authorization: Bearer {{token}}
    body:
      name: "Updated Name"
      email: "updated@example.com"
    expect:
      status: 200
      body:
        $.data.name: Updated Name
        $.data.email: updated@example.com
    db:
      query: SELECT name, email FROM users WHERE id = {{userId}}
      expect:
        rows: 1
        name: Updated Name
        email: updated@example.com
    redis:
      key: "cache:profile:{{userId}}"
      expect:
        exists: false

  # 5. 登出
  - name: 用戶登出
    method: POST
    path: /auth/logout
    headers:
      Authorization: Bearer {{token}}
    expect:
      status: 200
      body:
        $.success: true
    db:
      query: SELECT last_logout_at FROM users WHERE id = {{userId}}
      expect:
        rows: 1
    redis:
      key: "session:{{token}}"
      expect:
        exists: false
```

### 範例 2: 文件上傳完整流程

```yaml
scenario: 用戶頭像和文檔上傳

steps:
  # 1. 登入
  - name: 登入獲取 Token
    method: POST
    path: /auth/login
    body:
      account: adminuser
      password: "password123"
    capture:
      token: $.data.token
      userId: $.data.userId
    expect:
      status: 200
      body:
        $.data.token: isNotNull
    db:
      query: SELECT status FROM users WHERE account = 'adminuser'
      expect:
        rows: 1
        status: ACTIVE
    redis:
      key: "session:{{token}}"
      expect:
        exists: true

  # 2. 上傳頭像
  - name: 上傳用戶頭像
    method: POST
    path: /user/{{userId}}/avatar
    headers:
      Authorization: Bearer {{token}}
    files:
      avatar: "uploads/avatar.jpg"
    body:
      description: "我的頭像"
    expect:
      status: 200
      body:
        $.data.avatar_url: isNotNull
    db:
      query: SELECT avatar_url FROM users WHERE id = {{userId}}
      expect:
        rows: 1
    redis:
      key: "cache:avatar:{{userId}}"
      expect:
        exists: false

  # 3. 上傳多個文檔
  - name: 上傳證件和簡歷
    method: POST
    path: /user/{{userId}}/documents
    headers:
      Authorization: Bearer {{token}}
    files:
      idCard: "docs/id-card.jpg"
      resume: "docs/resume.pdf"
    body:
      category: "personal"
      verified: "false"
    expect:
      status: 200
      body:
        $.data.files: isArray
        $.data.count: 2
    db:
      query: SELECT COUNT(*) as count FROM user_documents WHERE user_id = {{userId}}
      expect:
        count: 2
    redis:
      key: "cache:documents:{{userId}}"
      expect:
        exists: false
```

### 範例 3: 權限管理流程

```yaml
scenario: 角色和權限管理

steps:
  # 1. 管理員登入
  - name: 管理員登入
    method: POST
    path: /auth/login
    body:
      account: adminuser
      password: "password123"
    capture:
      adminToken: $.data.token
    expect:
      status: 200
      body:
        $.data.token: isNotNull
    db:
      query: SELECT is_admin FROM users WHERE account = 'adminuser'
      expect:
        rows: 1
        is_admin: 1
    redis:
      key: "session:{{adminToken}}"
      expect:
        exists: true

  # 2. 創建角色
  - name: 創建新角色
    method: POST
    path: /roles
    headers:
      Authorization: Bearer {{adminToken}}
    body:
      name: "編輯者"
      description: "可編輯內容的角色"
    capture:
      roleId: $.data.id
    expect:
      status: 201
      body:
        $.data.id: isNumber
        $.data.name: 編輯者
    db:
      query: SELECT name, description FROM roles WHERE id = {{roleId}}
      expect:
        rows: 1
        name: 編輯者
    redis:
      key: "cache:roles"
      expect:
        exists: false

  # 3. 並行分配權限給角色
  - parallel:
    - name: 分配讀取權限
      method: POST
      path: /roles/{{roleId}}/permissions
      headers:
        Authorization: Bearer {{adminToken}}
      body:
        permissionCode: "READ_CONTENT"
      expect:
        status: 200
        body:
          $.success: true
      db:
        query: |
          SELECT COUNT(*) as count
          FROM role_permissions
          WHERE role_id = {{roleId}} AND permission_code = 'READ_CONTENT'
        expect:
          count: 1
      redis:
        key: "cache:role:{{roleId}}:permissions"
        expect:
          exists: false

    - name: 分配編輯權限
      method: POST
      path: /roles/{{roleId}}/permissions
      headers:
        Authorization: Bearer {{adminToken}}
      body:
        permissionCode: "EDIT_CONTENT"
      expect:
        status: 200
        body:
          $.success: true
      db:
        query: |
          SELECT COUNT(*) as count
          FROM role_permissions
          WHERE role_id = {{roleId}} AND permission_code = 'EDIT_CONTENT'
        expect:
          count: 1
      redis:
        key: "cache:role:{{roleId}}:permissions"
        expect:
          exists: false

  # 4. 驗證角色權限
  - name: 查詢角色所有權限
    method: GET
    path: /roles/{{roleId}}/permissions
    headers:
      Authorization: Bearer {{adminToken}}
    expect:
      status: 200
      body:
        $.data: isArray
        $.data: isNotEmpty
    db:
      query: SELECT COUNT(*) as count FROM role_permissions WHERE role_id = {{roleId}}
      expect:
        count: 2
    redis:
      key: "cache:role:{{roleId}}:permissions"
      expect:
        exists: true
```

---

## 生成指南

### 步驟 1: 分析 Controller

閱讀提供的 Controller 代碼，識別：
1. API 端點 (path)
2. HTTP 方法 (method)
3. 請求參數 (body/params)
4. 響應格式
5. 數據庫操作
6. Redis 操作

### 步驟 2: 設計測試流程

1. 確定測試場景的目標
2. 列出需要的步驟（按執行順序）
3. 識別哪些步驟可以並行執行
4. 確定需要捕獲和傳遞的變量

### 步驟 3: 編寫 YAML

1. 從登入開始（如需認證）
2. 依序添加測試步驟
3. 每個步驟都必須包含完整的三層驗證
4. 使用有意義的 step name
5. 合理使用變量傳遞

### 步驟 4: 驗證完整性

確保：
- ✅ 每個 step 都有 `expect`（必填）
- ✅ 根據業務邏輯添加 `db` 和 `redis` 驗證（建議但非必填）
- ✅ 所有變量都有 `capture` 定義
- ✅ JSONPath 語法正確
- ✅ SQL 語句有效（如果有 db 驗證）
- ✅ Redis key 命名合理（如果有 redis 驗證）

---

## 常見錯誤

### ❌ 錯誤 1: 缺少 HTTP 驗證

```yaml
# 錯誤：缺少必填的 expect
- name: 登入
  method: POST
  path: /auth/login
  db:
    query: SELECT status FROM users WHERE account = 'admin'
    expect:
      rows: 1
```

```yaml
# 正確：必須包含 expect，建議添加 db 和 redis
- name: 登入
  method: POST
  path: /auth/login
  expect:
    status: 200
    body:
      $.data.token: isNotNull
  db:
    query: SELECT status FROM users WHERE account = 'admin'
    expect:
      rows: 1
      status: ACTIVE
  redis:
    key: "session:{{token}}"
    expect:
      exists: true
```

### ❌ 錯誤 2: 使用未定義的變量

```yaml
# 錯誤：token 沒有 capture
- name: 取得 Profile
  headers:
    Authorization: Bearer {{token}}  # token 從哪來？
```

```yaml
# 正確：先 capture token
- name: 登入
  capture:
    token: $.data.token

- name: 取得 Profile
  headers:
    Authorization: Bearer {{token}}
```

### ❌ 錯誤 3: parallel 中使用 capture

```yaml
# 錯誤：parallel 不支援 capture
- parallel:
  - name: 步驟 1
    capture:  # ❌ 不允許
      value: $.data.value
```

### ❌ 錯誤 4: 文件路徑錯誤

```yaml
# 錯誤：使用絕對路徑
files:
  avatar: "/Users/xxx/uploads/avatar.jpg"  # ❌

# 正確：使用相對路徑
files:
  avatar: "uploads/avatar.jpg"  # ✅
```

---

## 輸出格式

生成的 YAML 應該：
1. 格式整齊，縮排正確（2 空格）
2. 包含必要的註釋說明關鍵步驟
3. 使用有意義的名稱（scenario, step name）
4. 完整可執行，無需修改

## 範例輸出

根據用戶提供的需求，生成類似以下格式的 YAML：

```yaml
scenario: [清楚描述場景目標]

steps:
  # [步驟 1 的說明]
  - name: [步驟名稱]
    method: POST
    path: /api/endpoint
    body:
      key: value
    capture:
      variable: $.data.field
    expect:
      status: 200
      body:
        $.data.field: isNotNull
    db:
      query: SELECT * FROM table
      expect:
        rows: 1
    redis:
      key: "key:{{variable}}"
      expect:
        exists: true

  # [後續步驟...]
```

---

## 開始生成

現在，請根據用戶提供的 Controller 代碼或需求描述，生成完整的測試場景 YAML 檔案。

記住：
- ✅ 每個 step 必須有 `expect` HTTP 驗證
- ✅ 根據業務邏輯添加 `db` 和 `redis` 驗證（建議但非必填）
- ✅ 合理使用變量和並行執行
- ✅ 生成的 YAML 必須可以直接執行
- ✅ 使用清晰的命名和註釋
