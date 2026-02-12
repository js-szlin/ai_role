# Role 模塊開發範例 (CQRS Lite & Mapper 規範)

本文件展示了符合項目最新規範的 `Role` 獲取 (Get) 與 更新 (Update) 完整流程範例。

---

## 🔍 1. Role Get 流程 (Query 職責)

**場景**: 獲取角色詳情。
**路徑**: Controller -> QueryMapper -> ReadModel -> ResponseMapper -> Response

### 📂 controller/RoleController.java
```java
@GetMapping("/{id}")
@PreAuthorize("hasAuthority('read_role')")
@GetRoleApiResponse
public CommonResponse<RoleResponse> getById(@PathVariable Long id) {
    // 1. 直接調用 QueryMapper，繞過 Service 層
    RoleReadModel model = roleQueryMapper.findById(id);
    if (model == null) {
        throw new NotFoundException(UserConstant.ROLE_NOT_FOUND);
    }
    // 2. 使用位於 response 目錄下的 Mapper 進行轉換
    RoleResponse response = RoleResponseMapper.INSTANCE.toResponse(model);
    return new CommonResponse<>(CommonConstant.SUCCESS_STATUS, CommonConstant.SUCCESS_MESSAGE, response);
}
```

### 📂 query/mapper/RoleQueryMapper.java
```java
@Mapper
public interface RoleQueryMapper {
    RoleReadModel findById(@Param("id") Long id);
}
```

### 📂 controller/response/RoleResponseMapper.java (MapStruct)
```java
package com.justxtar.user.controller.response;

@Mapper
public interface RoleResponseMapper {
    RoleResponseMapper INSTANCE = Mappers.getMapper(RoleResponseMapper.class);

    // 服務於 RoleResponse，故放在 response 資料夾
    RoleResponse toResponse(RoleReadModel model);
}
```

---

## 🛠️ 2. Role Update 流程 (Command 職責)

**場景**: 更新角色資料與權限。
**路徑**: Controller -> RequestMapper -> CommandService -> Repo -> Mapper (Write)

### 📂 controller/RoleController.java
```java
@PutMapping("/{id}")
@PreAuthorize("hasAuthority('modify_role')")
@UpdateRoleApiResponse
public CommonResponse<Void> update(@PathVariable Long id, @Valid @RequestBody UpdateRoleRequest request) {
    // 1. 使用位於 request 目錄下的 Mapper 將 Request 轉為 Service 層 DTO
    RoleDTO dto = RoleRequestMapper.INSTANCE.toDTO(request);
    
    // 2. 調用 CommandService 執行業務邏輯
    roleCommand.update(id, dto);
    
    return new CommonResponse<>(CommonConstant.SUCCESS_STATUS, CommonConstant.SUCCESS_MESSAGE, null);
}
```

### 📂 controller/request/RoleRequestMapper.java (MapStruct)
```java
package com.justxtar.user.controller.request;

@Mapper
public interface RoleRequestMapper {
    RoleRequestMapper INSTANCE = Mappers.getMapper(RoleRequestMapper.class);

    // 服務於 UpdateRoleRequest，故放在 request 資料夾
    RoleDTO toDTO(UpdateRoleRequest request);
}
```

### 📂 command/service/impl/RoleCommandImpl.java
```java
@Service
public class RoleCommandImpl implements RoleCommand {
    private final RoleRepo roleRepo;

    @Override
    @Transactional
    public void update(Long id, RoleDTO dto) {
        RoleModel existing = roleRepo.findById(id);
        if (existing == null) throw new NotFoundException(UserConstant.ROLE_NOT_FOUND);

        // 業務邏輯：檢查名稱唯一性、處理權限覆蓋更新等
        if (roleRepo.existsByName(dto.getName(), id)) {
            throw new BadRequestException(UserConstant.ROLE_NAME_EXISTS);
        }

        existing.setName(dto.getName());
        roleRepo.update(existing);
        
        // 覆蓋更新關聯表
        roleRepo.setPermissions(id, dto.getPermissionIdArr());
    }
}
```

### 📂 command/repo/impl/RoleRepoImpl.java
```java
@Repository
public class RoleRepoImpl implements RoleRepo {
    private final RoleMapper roleMapper;

    @Override
    public void setPermissions(Long roleId, List<Long> permissionIds) {
        roleMapper.deletePermissions(roleId); // 先全刪
        if (permissionIds != null && !permissionIds.isEmpty()) {
            roleMapper.insertPermissions(roleId, permissionIds); // 後增
        }
    }
}

---

## 📖 3. Swagger 自定義響應註解

**原則**: 必須包含 `@ExampleObject`，讓前端能直接看到 JSON 結構。

### 📂 controller/swagger/GetRoleApiResponse.java
```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@ApiResponses(value = {
    @ApiResponse(responseCode = "200", description = "查詢成功", 
        content = @Content(schema = @Schema(implementation = RoleResponse.class), examples = {
            @ExampleObject(name = "成功範例", value = """
                {
                  "status": "ok",
                  "message": "success",
                  "data": {
                    "id": 1,
                    "name": "管理員",
                    "is_admin": true,
                    "permission_arr": [ { "id": 1, "code": "read_user" } ]
                  }
                }
                """)
        })),
    @ApiResponse(responseCode = "404", description = "未找到角色", 
        content = @Content(schema = @Schema(implementation = CommonResponse.class), examples = {
            @ExampleObject(name = "失敗範例", value = "{ \"status\": \"error\", \"message\": \"role_not_found\" }")
        }))
})
public @interface GetRoleApiResponse {}
```

---

## 🧪 4. 單元測試範例 (Command Layer)

**位置**: `{module}/src/test/java/...`
**原則**: 繼承 `BaseTestWithSql`，測試業務邊界與 Repo 操作。

### 📂 service/impl/RoleCommandImplTest.java
```java
public class RoleCommandImplTest extends BaseTestWithSql {
    @Autowired
    private RoleCommand roleCommand;

    @Test
    @DisplayName("更新衝突: 驗證名稱重複時拋出異常")
    void update_Fail_NameExists() {
        RoleDTO dto = new RoleDTO();
        dto.setName("已存在的角色名");

        assertThatThrownBy(() -> roleCommand.update(1L, dto))
            .isInstanceOf(BadRequestException.class)
            .hasMessage(UserConstant.ROLE_NAME_EXISTS);
    }

    @Test
    @DisplayName("更新成功: 驗證資料正確寫入資料庫")
    void update_Success() {
        RoleDTO dto = new RoleDTO();
        dto.setName("新名稱");
        
        roleCommand.update(2L, dto);

        RoleModel updated = roleRepo.findById(2L);
        assertThat(updated.getName()).isEqualTo("新名稱");
    }
}
```

---

## 🚀 5. 整合測試範例 (API Layer)

**位置**: `main/src/test/java/...`
**原則**: 繼承 `MainApiWithSql`，使用 `MockMvc` 驗證權限與 HTTP 響應。

### 📂 controller/RoleControllerTest.java
```java
public class RoleControllerTest extends MainApiWithSql {
    @Autowired
    private MockMvc mockMvc;

    @Test
    @DisplayName("PUT /api/role/{id} - 更新角色 (200 OK)")
    void update_Success_Returns200() throws Exception {
        UpdateRoleRequest request = new UpdateRoleRequest();
        request.setName("Manager");

        mockMvc.perform(put("/api/role/1")
                .header("Authorization", "Bearer " + adminJwtToken) // 模擬登入
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("ok"));
    }
}
```
```
