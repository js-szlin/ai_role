# 文件上传功能

## 功能说明

支持在测试场景中上传文件，文件路径相对于项目根目录。

## 使用方式

### 基本语法

```yaml
- name: 上传文件
  method: POST
  path: /api/upload
  files:
    fieldName: "相对路径/文件名.ext"
```

### 上传单个文件

```yaml
- name: 上传用户头像
  method: POST
  path: /user/avatar
  headers:
    Authorization: Bearer {{token}}
  files:
    avatar: "uploads/avatar.jpg"  # 文件字段名: 文件路径
  body:  # 可选：其他表单字段
    description: "我的头像"
    category: "profile"
  expect:
    status: 200
    body:
      $.data.url: isNotNull
```

### 上传多个文件

```yaml
- name: 上传多个文档
  method: POST
  path: /documents/upload
  headers:
    Authorization: Bearer {{token}}
  files:
    document: "docs/resume.pdf"        # 第一个文件
    attachment: "docs/certificate.jpg" # 第二个文件
    photo: "uploads/profile.png"       # 第三个文件
  body:
    title: "我的文档"
    description: "简历和证书"
  expect:
    status: 200
```

### 只上传文件（无其他字段）

```yaml
- name: 纯文件上传
  method: POST
  path: /upload
  files:
    file: "uploads/data.csv"
  expect:
    status: 200
```

## 技术细节

### Content-Type

当指定 `files` 字段时，框架会自动：
1. 使用 `multipart/form-data` 编码
2. 设置正确的 `Content-Type` header（包含 boundary）
3. 读取文件并创建文件流

**无需手动设置 Content-Type！**

### 文件路径

- **相对路径**：相对于项目根目录
- **示例**：
  ```
  项目根目录/
    ├── scenarios/
    ├── uploads/
    │   └── avatar.jpg  ← files: { avatar: "uploads/avatar.jpg" }
    └── docs/
        └── resume.pdf  ← files: { document: "docs/resume.pdf" }
  ```

### 表单字段

`body` 中的字段会作为普通表单字段发送：

```yaml
files:
  avatar: "uploads/avatar.jpg"
body:
  userId: "123"        # 表单字段
  description: "头像"  # 表单字段
```

等效于：
```
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary...

------WebKitFormBoundary...
Content-Disposition: form-data; name="avatar"; filename="avatar.jpg"
Content-Type: image/jpeg

[文件内容]
------WebKitFormBoundary...
Content-Disposition: form-data; name="userId"

123
------WebKitFormBoundary...
Content-Disposition: form-data; name="description"

头像
------WebKitFormBoundary...
```

## 完整示例

```yaml
scenario: 用户资料更新

steps:
  # 1. 登入获取 token
  - name: 登入
    method: POST
    path: /auth/login
    body:
      account: admin
      password: "123456"
    capture:
      token: $.data.token
      userId: $.data.userId
    expect:
      status: 200

  # 2. 上传头像
  - name: 上传头像
    method: POST
    path: /user/{{userId}}/avatar
    headers:
      Authorization: Bearer {{token}}
    files:
      avatar: "uploads/avatar.jpg"
    body:
      description: "更新头像"
    expect:
      status: 200
      body:
        $.data.avatarUrl: isNotNull
    db:
      query: SELECT avatar_url FROM users WHERE id = {{userId}}
      expect:
        rows: 1

  # 3. 上传多个文档
  - name: 上传证件照片
    method: POST
    path: /user/{{userId}}/documents
    headers:
      Authorization: Bearer {{token}}
    files:
      idCardFront: "docs/id-front.jpg"
      idCardBack: "docs/id-back.jpg"
    body:
      documentType: "ID_CARD"
      verified: "false"
    expect:
      status: 200
      body:
        $.data.documents: isNotNull
    db:
      query: SELECT COUNT(*) as count FROM user_documents WHERE user_id = {{userId}}
      expect:
        count: 2
```

## 报告中的显示

上传文件的请求会在报告中显示文件信息：

```markdown
#### 📡 HTTP Request/Response

**Request:**
```json
{
  "method": "POST",
  "url": "/user/avatar",
  "headers": {
    "Authorization": "Bearer eyJhbGci...",
    "Content-Type": "multipart/form-data; boundary=----WebKit..."
  },
  "body": {
    "description": "我的头像"
  },
  "files": {
    "avatar": "uploads/avatar.jpg"
  }
}
```

**Response:**
```json
{
  "status": 200,
  "body": {
    "success": true,
    "data": {
      "url": "https://cdn.example.com/avatars/123.jpg"
    }
  }
}
```
```

## 错误处理

### 文件不存在

```yaml
files:
  avatar: "uploads/notfound.jpg"
```

**报告显示：**
```
- ❌ 錯誤: 文件不存在: uploads/notfound.jpg

#### 📡 HTTP Request/Response

**Request:**
{
  "files": {
    "avatar": "uploads/notfound.jpg"
  }
}

**Response:**
❌ **請求失敗**: 文件不存在: uploads/notfound.jpg
```

### 路径错误

确保路径是相对于项目根目录：

```
✅ 正确：files: { avatar: "uploads/avatar.jpg" }
❌ 错误：files: { avatar: "/Users/xxx/uploads/avatar.jpg" }
❌ 错误：files: { avatar: "../uploads/avatar.jpg" }
```

## 注意事项

1. **文件大小限制**
   - 取决于服务器配置
   - 超大文件可能导致超时

2. **文件类型**
   - 框架不检查文件类型
   - 服务器端应该验证文件类型

3. **安全性**
   - 不要在 YAML 中硬编码敏感文件路径
   - 测试文件应该是专门的测试数据

4. **性能**
   - 文件上传会增加请求时间
   - 大文件上传建议单独测试

5. **变量替换**
   - 文件路径支持变量替换
   ```yaml
   files:
     avatar: "uploads/{{fileName}}"  # 支持变量
   ```

## 支持的文件类型

所有文件类型都支持：
- 图片：`.jpg`, `.png`, `.gif`, `.svg`, etc.
- 文档：`.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, etc.
- 压缩文件：`.zip`, `.tar`, `.gz`, etc.
- 数据文件：`.csv`, `.json`, `.xml`, etc.
- 其他：任何文件类型

## 调试技巧

### 验证文件是否存在

```bash
# 在项目根目录执行
ls -lh uploads/avatar.jpg
```

### 查看完整请求

报告中会显示完整的请求信息，包括：
- 文件字段名
- 文件路径
- 其他表单字段
- Content-Type header

### 测试上传

可以先用 curl 测试：
```bash
curl -X POST http://localhost:8080/upload \
  -F "avatar=@uploads/avatar.jpg" \
  -F "description=test"
```

## 常见问题

### Q: 可以上传二进制文件吗？
A: 可以。所有文件都以二进制流形式上传。

### Q: 文件路径可以用绝对路径吗？
A: 不建议。请使用相对于项目根目录的相对路径。

### Q: 可以同时上传和发送 JSON body 吗？
A: 不行。使用 `files` 时会切换到 `multipart/form-data`，`body` 会作为表单字段发送，不是 JSON。

### Q: 如何上传很大的文件？
A: 可以在 `connections.js` 中增加 axios 的 `maxContentLength` 和 `maxBodyLength` 配置。

### Q: 上传失败怎么办？
A: 查看报告中的错误信息：
- 文件不存在：检查路径
- 请求超时：增加 timeout 或减小文件大小
- 服务器拒绝：检查文件类型和大小限制
