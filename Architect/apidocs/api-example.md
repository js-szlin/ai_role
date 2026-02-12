# Upload Avatar API 需求規格

## 📋 基本信息
| 項目       | 內容                   |
|----------|----------------------|
| **端點**   | POST /profile/avatar |
| **權限要求** | Needs Auth (JWT)     |
| **功能描述** | 上傳頭像圖片               |

## 🎯 業務需求與規則

### 核心功能
- 上傳圖片 (Multipart)
- 處理圖片 (壓縮/去EXIF/轉JPEG)
- 更新 Avatar URL

### 欄位驗證
| 欄位     | 必填 | 驗證規則               | 說明  |
|--------|----|--------------------|-----|
| avatar | ✅ | Max 3MB, jpg/png | 圖片檔 |

### 業務規則
1. **安全性**: 重新編碼為 JPG，移除 EXIF，防止惡意代碼。
2. **檔名**: UUID 重命名。
3. **舊檔**: 上傳成功後刪除舊頭像。
4. **URL**: 回傳完整 URL。

## 🔧 API 規格

### 請求格式
```http
POST /profile/avatar
Authorization: Bearer <jwt_token>
Content-Type: multipart/form-data

form-data: avatar=@myphoto.jpg
```

### 成功響應
**200 OK**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "avatar_url": "http://.../uuid.jpg"
  }
}
```

### 錯誤處理
| 狀態碼 | 錯誤代碼                  | 說明       | 觸發條件            |
|-----|-----------------------|----------|-----------------|
| 400 | `validation_failed`   | 參數錯誤     | 未上傳檔案           |
| 400 | `invalid_file_format` | 格式錯誤     | 非圖片或不支援格式       |
| 400 | `file_too_large`      | 檔案過大     | > 3MB           |
| 401 | `unauthorized`        | 未授權      | Token 無效         |
| 500 | `upload_failed`       | 上傳失敗     | IO 錯或圖片損毀        |
| 500 | `internal_server_error`      | 系統錯誤     | 內部錯誤            |

**錯誤響應範例**
400 - 檔案過大
```json
{
  "status": "error",
  "message": "file_too_large",
  "data": null
}
```

## 🚀 測試與驗收

### 單元測試（ProfileService）
1. **格式錯誤**: 驗證拋出 BadRequestException（invalid_file_format）
2. **檔案過大**: 驗證拋出 BadRequestException（file_too_large）
3. **成功上傳**: 驗證圖片轉 JPG、移除 EXIF、生成 UUID 檔名、刪除舊檔

### 整合測試（ProfileController）
1. **上傳成功**: 上傳合規圖片，驗證返回 200 OK 並回傳完整頭像 URL
2. **格式不符**: 上傳非圖片檔案，驗證返回 400 且 message 為 `invalid_file_format`
3. **檔案過大**: 上傳超過 3MB 檔案，驗證返回 400 且 message 為 `file_too_large`

### 驗收標準
- 圖片正確儲存且可訪問（UUID 檔名）
- 舊圖已刪除
- 圖片已轉為 JPG 且無 EXIF
- 非圖片檔案被阻擋
