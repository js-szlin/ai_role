# 文件上传快速参考

## 基本用法

```yaml
- name: 上传头像
  method: POST
  path: /user/avatar
  files:
    avatar: "uploads/avatar.jpg"  # 字段名: 文件路径
  body:
    description: "我的头像"       # 其他表单字段
  expect:
    status: 200
```

## 上传多个文件

```yaml
files:
  document: "docs/resume.pdf"
  photo: "uploads/photo.jpg"
```

## 重要提示

- ✅ 文件路径相对于项目根目录
- ✅ 自动使用 multipart/form-data
- ✅ 无需设置 Content-Type
- ✅ 支持所有文件类型
- ✅ body 字段作为表单字段发送

## 安装依赖

```bash
npm install
```

查看详细文档：[FILE_UPLOAD.md](FILE_UPLOAD.md)
