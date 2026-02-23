# 項目代碼開發規範 (2026 修訂版)

本規範定義了項目的架構標準、編碼風格與開發流程。所有開發人員必須嚴格遵守，以確保代碼的一致性、可維護性與高品質文檔。

---

## 🏗️ 1. 架構核心原則 (CQRS Lite)

項目採用寫入 (Command) 與讀取 (Query) 分離的扁平化模塊架構。

### 模組獨立性
- **Mapper**: 每個業務模組必須擁有獨立的 MyBatis Mapper，**嚴禁跨模組共用 Mapper**。
- **Constant**: 每個業務模組必須擁有獨立的 `Constant.java` (如 `UserConstant.java`)。

### 職責分工
- **寫入 (Command)**: `Controller` -> `CommandService` -> `Repo` -> `Mapper`。負責業務邏輯、校驗與狀態變更。
- **讀取 (Query)**: `Controller` -> `QueryMapper` -> `ReadModel`。負責分頁、Join 與資料展示，**直接繞過 Service 層**。

---

## 🔄 2. MapStruct 映射規範 (服務誰就放哪)

項目採用 MapStruct 進行 DTO 轉換，Mapper 的存放位置遵循「服務目標對象」原則：

1. **Request Mapper** (Request -> DTO):
   - **存放位置**: `controller/converter/`。
   - **職責**: 服務於 Request 的轉換。
2. **DTO Mapper** (DTO -> Model 或其他):
   - **存放位置**: `command/converter/`。
   - **職責**: 服務於 DTO 的數據流轉。
3. **原則**: Mapper 介面應與其映射的**目標對象 (Target Object)** 位於同一個包 (Package) 中。

---

## 📂 3. 目錄與包結構 (Package Organization)

採用扁平化模塊設計，目錄結構如下：
```
{module}/src/main/java/com/justxtar/{module}/
├── command/              # 寫入職責
│   ├── service/         # 接口與實作 (impl/)
│   ├── model/          # 數據庫模型
│   ├── converter/      # MapStruct的映射
│   ├── repo/           # 數據倉庫 (Interface 與 impl/)
│   └── mapper/          # MyBatis Mapper 介面 (XML 位於 resources)
├── query/                # 讀取職責
│   ├── readmodel/       # 查詢專用模型
│   └── mapper/          # QueryMapper 介面 (XML 位於 resources)
└── controller/           # 接口層
    ├── request/         # 請求 DTO
    ├── converter/       # MapStruct的映射
    ├── response/        # 響應 DTO (由 Controller 轉換)
    └── swagger/         # 自定義 Swagger 響應註解
```

---

## 📝 3. 命名與編碼規範

### 類別命名
- **Controller**: `XxxController`
- **Command Service**: `XxxCommand` / `XxxCommandImpl`
- **Repository**: `XxxRepo` / `XxxRepoImpl`
- **Mapper**: `XxxMapper` (寫入) / `XxxQueryMapper` (讀取)
- **converter**: `XxxConverter`
- **Model**: `XxxModel` (數據庫) / `XxxReadModel` (查詢) / `XxxResponse` (輸出)

### JSON 與 欄位
- **Java 欄位**: 使用 `camelCase`。
- **JSON 欄位**: 使用 `snake_case`。在 Response/Request 類別上標註 `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` 或使用 `@JsonProperty`。

---

## 🛡️ 4. 業務校驗與數據處理

### 校驗分佈
- **格式校驗**: 使用 JSR-303 註解 (如 `@NotBlank`, `@Email`, 自定義 `@PasswordMatch`) 標註於 Request 物件。
- **邏輯校驗**: 在 `CommandImpl` 中進行唯一性檢查 (如 `existsByAccount`) 與關聯檢查。

### 數據清理 (軟刪除)
- 刪除操作必須是**軟刪除** (更新 `deleted_at`)。
- 關聯表 (如 `user_role`) 在更新時應採用「先全刪、後增」的覆蓋模式。

---

## 📖 5. Swagger 高品質文檔規範

- 每個 API 必須使用**自定義響應註解** (如 `@CreateUserApiResponse`)。
- 註解內必須包含 `@ExampleObject`，展示完整的成功與失敗 JSON 範例。
- `implementation` 直接指向具體的 DTO (如 `UserResponse.class`)，封裝結構由範例補足。

---

## 🧪 6. 測試執行策略

### 測試位置
- **單元測試**: 位於各業務模組 `src/test/java`，繼承 `BaseTestWithSql`。
- **整合測試**: 位於 `main` 模塊 `src/test/java`，繼承 `MainApiWithSql`。

### 測試原則
- **單一資料源**: 全項目所有測試 (單元測試與整合測試) 統一使用 `database/src/main/resources/test-data.sql` 作為初始數據。
- **不 Mock Mapper**: 測試應與真實 H2 數據庫交互，驗證 SQL 正確性。
- **覆蓋業務邊界**: 必須包含唯一性衝突、權限不足、資料不存在等異常案例。

---

## 🚀 7. 開發工具與提交

- **Maven**: 必須使用專案根目錄下的 `./mvnw`。
- **Git Commit**: 使用標籤開頭：`[feat]`, `[fix]`, `[docs]`, `[style]`, `[test]`, `[refactor]`。
