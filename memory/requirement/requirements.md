# User Management System - Business Requirements Document (BRD)

## 1. Project Overview

### 1.1 Purpose
Build a comprehensive user management system with Spring Security integration, providing authentication, authorization, user management, role management, profile management, and permission management capabilities.

### 1.2 Scope
- **Authentication**: User registration, login, logout, password reset, email verification
- **User Management**: Full CRUD operations for users
- **Role Management**: Full CRUD operations for roles with permission assignment
- **Profile Management**: User self-service profile and password management
- **Permission Management**: Permission listing and selection

### 1.3 Constraints
> [!IMPORTANT]
> The `common` module is a **git submodule** and **MUST NOT** be modified. All new code must be placed in the `user` and `security` modules.
> **Soft Delete**: All delete operations are soft deletes (`deleted_at`). Restoration is DB-manual only (no API).

---

## 2. Functional Requirements

### 2.1 Authentication Module (`/auth/*`)

| API | Method | Description | Auth Required |
|-----|--------|-------------|---------------|
| `/auth/register` | POST | User registration (sends verification email) | No |
| `/auth/login` | POST | User login (returns JWT, allowed even if unverified) | No |
| `/auth/logout` | POST | User logout (invalidate token) | Yes |
| `/auth/send-reset-code` | POST | Send password reset verification code | No |
| `/auth/verify-reset-code` | POST | Verify reset code and set new password | No |
| `/auth/verify-email` | GET | Verify email address via token | No |

#### 2.1.1 Register (`POST /auth/register`)
**Request:**
```json
{
  "account": "string (3-50 chars, required)",
  "password": "string (8-100 chars, required)",
  "confirm_password": "string (must match password)",
  "email": "string (valid email, required)",
  "phone": "string (optional)",
  "work_id": "string (optional)",
  "department_id": "number (optional)"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 1,
    "account": "string",
    "email": "string",
    "phone": "string",
    "status": "inactive",
    "work_id": "string",
    "department_id": 1,
    "created_at": "2026-01-26T12:00:00",
    "updated_at": "2026-01-26T12:00:00",
  }
}
```
**Notes:**
- Registration success automatically triggers an asynchronous email with verification link.
- Default status is `inactive` (unverified), but **login is allowed**.

#### 2.1.2 Login (`POST /auth/login`)
**Request:**
```json
{
  "account": "string (account or email)",
  "password": "string"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 1,
    "account": "string",
    "email": "string",
    "phone": "string",
    "status": "active",
    "work_id": "string",
    "department_id": 1,
    "created_at": "2026-01-26T12:00:00",
    "updated_at": "2026-01-26T12:00:00",
    "jwt_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires": 3600
  }
}
```

#### 2.1.3 Logout (`POST /auth/logout`)
**Request:** JWT token in Authorization header
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.1.4 Send Reset Code (`POST /auth/send-reset-code`)
**Request:**
```json
{
  "email": "string (valid email)"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.1.5 Verify Reset Code (`POST /auth/verify-reset-code`)
**Request:**
```json
{
  "email": "string",
  "code": "string (6 digits)",
  "new_password": "string",
  "confirm_password": "string"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.1.6 Verify Email (`GET /auth/verify-email`)
**Query Params:** `?email=<user_email>&token=<verification_token>`
- **Logic**:
    - Verifies token and updates status to `active`.
    - **Redirects** to `frontend.verify.callback_url` with JWT token.
    - Example: `https://frontend.com/callback?jwt=eyJ...`
**Response:** `302 Found` (Redirect)

---

### 2.2 Permission Module (`/permission/*`)

| API | Method | Description | Auth Required |
|-----|--------|-------------|---------------|
| `/permission` | GET | List all permissions (paginated) | Yes (read_permission) |
| `/permission/select` | GET | List permissions for dropdown | Yes (read_permission) |

#### 2.2.1 List Permissions (`GET /permission`)
**Query Params:** `?page=1&size=10&keyword=` (max size: 100, max page: 10000)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    { "id": 1, "module": "user", "code": "create_user", "name": "新增使用者" },
    { "id": 2, "module": "user", "code": "read_user", "name": "查看使用者" }
  ],
  "total_count": 100,
  "total_page": 10,
  "page_num": 1,
  "page_count": 10
}
```

#### 2.2.2 Select Permissions (`GET /permission/select`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    { "id": 1, "code": "create_user", "name": "新增使用者" },
    { "id": 2, "code": "read_user", "name": "查看使用者" }
  ]
}
```

---

### 2.3 Profile Module (`/profile/*`)

| API | Method | Description | Auth Required |
|-----|--------|-------------|---------------|
| `/profile` | GET | Get current user profile | Yes |
| `/profile` | PUT | Update current user profile | Yes |
| `/profile/password` | PUT | Change current user password | Yes |
| `/profile/avatar` | POST | Upload avatar image | Yes |

#### 2.3.1 Get Profile (`GET /profile`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 1,
    "account": "string",
    "email": "string",
    "phone": "string",
    "status": "active",
    "work_id": "string",
    "avatar_url": "https://example.com/avatars/user1.jpg",
    "department_id": 1,
    "created_at": "2026-01-26T12:00:00",
    "updated_at": "2026-01-26T12:00:00",
    "role_arr": [
      { "id": 1, "name": "Admin", "is_admin": true },
      { "id": 2, "name": "User", "is_admin": false }
    ],
    "permission_arr": ["modify_user", "read_user", "delete_user"]
  }
}
```

#### 2.3.2 Update Profile (`PUT /profile`)
**Request:**
```json
{
  "email": "string (optional)",
  "phone": "string (optional)",
  "work_id": "string (optional)"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.3.3 Change Password (`PUT /profile/password`)
**Request:**
```json
{
  "current_password": "string",
  "new_password": "string",
  "confirm_password": "string"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.3.4 Upload Avatar (`POST /profile/avatar`)
**Request:** `multipart/form-data` with `avatar` field
- **Constraints**:
    - Formats: `jpg`, `jpeg`, `png`
    - Max Size: `3MB`
- **Storage**: Local filesystem (`${upload.dir}/avatar`).
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "avatar_url": "https://example.com/avatars/user1.jpg"
  }
}
```

---

### 2.4 User Management Module (`/user/*`)

| API | Method | Description | Auth Required |
|-----|--------|-------------|---------------|
| `/user` | GET | List all users (paginated) | Yes (read_user) |
| `/user/{id}` | GET | Get user by ID | Yes (read_user) |
| `/user/select` | GET | List users for dropdown | Yes (read_user) |
| `/user` | POST | Create new user | Yes (modify_user) |
| `/user/{id}` | PUT | Update user | Yes (modify_user) |
| `/user/{id}/status` | PUT | Update user status | Yes (update_user_status) |
| `/user/{id}` | DELETE | Soft delete user | Yes (delete_user) |

#### 2.4.1 List Users (`GET /user`)
**Query Params:** `?page=1&size=10&keyword=&role_id=&status=` (max size: 100, max page: 10000)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    {
      "id": 1,
      "account": "string",
      "email": "string",
      "phone": "string",
      "status": "active",
      "work_id": "string",
      "department_id": 1,
      "created_at": "2026-01-26T12:00:00",
      "updated_at": "2026-01-26T12:00:00"
    }
  ],
  "total_count": 100,
  "total_page": 10,
  "page_num": 1,
  "page_count": 10
}
```

#### 2.4.2 Get User (`GET /user/{id}`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 1,
    "account": "string",
    "email": "string",
    "phone": "string",
    "status": "active",
    "work_id": "string",
    "avatar_url": "https://example.com/avatars/user1.jpg",
    "department_id": 1,
    "created_at": "2026-01-26T12:00:00",
    "updated_at": "2026-01-26T12:00:00",
    "role_arr": [
      { "id": 1, "name": "Admin", "is_admin": true }
    ]
  }
}
```

#### 2.4.3 Select Users (`GET /user/select`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    { "id": 1, "account": "admin" },
    { "id": 2, "account": "user1" }
  ]
}
```

#### 2.4.4 Create User (`POST /user`)
**Request:**
```json
{
  "account": "string",
  "email": "string",
  "password": "string",
  "phone": "string (optional)",
  "work_id": "string (optional)",
  "department_id": "number (optional)",
  "role_ids": [1, 2],
  "status": "active | inactive | suspend"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.4.5 Update User (`PUT /user/{id}`)
**Request:**
```json
{
  "email": "string (optional)",
  "phone": "string (optional)",
  "work_id": "string (optional)",
  "department_id": "number (optional)",
  "role_ids": [1, 2]
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.4.6 Update User Status (`PUT /user/{id}/status`)
**Request:**
```json
{
  "status": "active | inactive | suspend"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.4.7 Delete User (`DELETE /user/{id}`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

---

### 2.5 Role Management Module (`/role/*`)

| API | Method | Description | Auth Required |
|-----|--------|-------------|---------------|
| `/role` | GET | List all roles (paginated) | Yes (read_role) |
| `/role/{id}` | GET | Get role by ID | Yes (read_role) |
| `/role/select` | GET | List roles for dropdown | Yes (read_role) |
| `/role` | POST | Create new role | Yes (modify_role) |
| `/role/{id}` | PUT | Update role | Yes (modify_role) |
| `/role/{id}` | DELETE | Soft delete role | Yes (delete_role) |

#### 2.5.1 List Roles (`GET /role`)
**Query Params:** `?page=1&size=10&keyword=` (max size: 100, max page: 10000)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    {
      "id": 1,
      "name": "Admin",
      "is_admin": true,
      "description": "Administrator role",
      "created_at": "2026-01-26T12:00:00",
      "updated_at": "2026-01-26T12:00:00"
    }
  ],
  "total_count": 10,
  "total_page": 1,
  "page_num": 1,
  "page_count": 10
}
```

#### 2.5.2 Get Role (`GET /role/{id}`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 1,
    "name": "Admin",
    "is_admin": true,
    "description": "Administrator role",
    "created_at": "2026-01-26T12:00:00",
    "updated_at": "2026-01-26T12:00:00",
    "permission_arr": [
      { "id": 1, "code": "modify_user", "name": "新增/編輯使用者" },
      { "id": 2, "code": "read_user", "name": "查看使用者" }
    ]
  }
}
```

#### 2.5.3 Select Roles (`GET /role/select`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    { "id": 1, "name": "Admin" },
    { "id": 2, "name": "User" }
  ]
}
```

#### 2.5.4 Create Role (`POST /role`)
**Request:**
```json
{
  "name": "string",
  "description": "string (optional)",
  "is_admin": false,
  "permission_ids": [1, 2, 3]
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.5.5 Update Role (`PUT /role/{id}`)
**Request:**
```json
{
  "name": "string (optional)",
  "description": "string (optional)",
  "is_admin": false,
  "permission_ids": [1, 2, 3]
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.5.6 Delete Role (`DELETE /role/{id}`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

---

### 2.6 Department Management Module (`/department/*`)

| API | Method | Description | Auth Required |
|-----|--------|-------------|---------------|
| `/department` | GET | List all departments (paginated) | Yes (read_department) |
| `/department/{id}` | GET | Get department by ID | Yes (read_department) |
| `/department/select` | GET | List departments for dropdown | Yes (read_department) |
| `/department` | POST | Create new department | Yes (modify_department) |
| `/department/{id}` | PUT | Update department | Yes (modify_department) |
| `/department/{id}` | DELETE | Soft delete department | Yes (delete_department) |

#### 2.6.1 List Departments (`GET /department`)
**Query Params:** `?page=1&size=10&keyword=` (max size: 100, max page: 10000)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    {
      "id": 1,
      "name": "Engineering",
      "created_at": "2026-01-26T12:00:00",
      "updated_at": "2026-01-26T12:00:00"
    }
  ],
  "total_count": 10,
  "total_page": 1,
  "page_num": 1,
  "page_count": 10
}
```

#### 2.6.2 Get Department (`GET /department/{id}`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": {
    "id": 1,
    "name": "Engineering",
    "created_at": "2026-01-26T12:00:00",
    "updated_at": "2026-01-26T12:00:00"
  }
}
```

#### 2.6.3 Select Departments (`GET /department/select`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": [
    { "id": 1, "name": "Engineering" },
    { "id": 2, "name": "Marketing" }
  ]
}
```

#### 2.6.4 Create Department (`POST /department`)
**Request:**
```json
{
  "name": "string (required)"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.6.5 Update Department (`PUT /department/{id}`)
**Request:**
```json
{
  "name": "string"
}
```
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

#### 2.6.6 Delete Department (`DELETE /department/{id}`)
**Response:**
```json
{
  "status": "ok",
  "message": "success",
  "data": null
}
```

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram
```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : belongs_to
    ROLE ||--o{ ROLE_PERMISSION : has
    PERMISSION ||--o{ ROLE_PERMISSION : belongs_to
    DEPARTMENT ||--o{ USER : has

    USER {
        bigint id PK
        varchar account UK
        varchar password
        varchar email UK
        varchar phone
        varchar status "active/inactive/suspend"
        varchar work_id
        bigint department_id FK "Ref: DEPARTMENT.id"
        varchar avatar_url
        varchar reset_code "6-digit code"
        datetime reset_code_expires_at
        varchar email_verification_token
        datetime email_verification_token_expires_at
        datetime created_at
        datetime updated_at
        datetime deleted_at "soft delete"
    }

    DEPARTMENT {
        bigint id PK
        varchar name
        datetime created_at
        datetime updated_at
        datetime deleted_at "soft delete"
    }

    ROLE {
        bigint id PK
        varchar name UK
        boolean is_admin
        varchar description
        datetime created_at
        datetime updated_at
        datetime deleted_at "soft delete"
    }

    PERMISSION {
        bigint id PK
        varchar module "module name"
        varchar code UK "action_module format"
        varchar name "human readable name"
        datetime created_at
        datetime updated_at
    }

    USER_ROLE {
        bigint id PK
        bigint user_id FK "Ref: USER.id"
        bigint role_id FK "Ref: ROLE.id"
    }

    ROLE_PERMISSION {
        bigint id PK
        bigint role_id FK "Ref: ROLE.id"
        bigint permission_id FK "Ref: PERMISSION.id"
    }
```

### 3.2 Tables Summary

| Table | Description |
|-------|-------------|
| `user` | Core user account with avatar_url, reset_code, email_verification_token and soft delete |
| `department` | Department/Organization unit with soft delete |
| `role` | User roles with is_admin flag and soft delete |
| `permission` | System permissions (module, code, name) |
| `user_role` | Many-to-many user-role mapping with id |
| `role_permission` | Many-to-many role-permission mapping with id |

### 3.3 Status Values
| Status | Description |
|--------|-------------|
| `active` | User is active and verified |
| `inactive` | User is inactive (unverified) but **can login** |
| `suspend` | User is suspended (temporarily disabled) |

### 3.3.1 User Status State Machine
```mermaid
stateDiagram-v2
    [*] --> inactive : Register
    inactive --> active : Email Verified
    inactive --> active : Admin Update
    active --> suspend : Admin Suspend
    suspend --> active : Admin Reactivate
    active --> inactive : Admin Deactivate
    
    note right of inactive
        Can Login (Unverified)
    end note
    
    note right of active
        Can Login (Verified)
    end note
    
    note right of suspend
        Cannot Login
    end note
```

### 3.4 Permission Code Format
Permission codes use underscore-separated format: `{action}_{module}`

**Examples:**
| Module | Code | Name |
|--------|------|------|
| user | modify_user | 新增/更新使用者 |
| user | read_user | 查看使用者 |
| user | delete_user | 刪除使用者 |
| user | update_user_status | 更新角色狀態 |
| role | modify_role | 新增/更新角色 |
| role | read_role | 查看角色 |
| role | delete_role | 刪除角色 |
| department | modify_department | 新增/更新部門 |
| department | read_department | 查看部門 |
| department | delete_department | 刪除部門 |
| permission | read_permission | 查看權限 |

---

## 4. Security Requirements

### 4.1 Authentication
- **JWT-based authentication** using existing `JwtUtil` from common module
- Single access token (no refresh token)
- Token expiration: default 3600 seconds (1 hour), max 86400 seconds (24 hours). Configurable via `security.jwt.expiration-time`.
- **Token blacklist via Redis** for logout functionality
- **Reset Code Security**:
    - Valid for 600 seconds (10 mins).
- **Email Verification**:
    - Triggered on Registration.
    - Non-blocking: Users can login without verifying email.
    - Token validity: 1600 seconds (1 hour).

### 4.2 Password Security
- Minimum 8 characters
- Must contain lowercase letters and numbers only
- BCrypt password hashing (Spring Security default)
- Password reset via email verification code

### 4.3 Authorization
- **Simple RBAC** - Role-Based Access Control
- `is_admin` flag on role determines admin access
    - Managed via Role Create/Update APIs.
    - **Admin Bypass**: Users with any `is_admin = true` role **bypass all permission checks** (have full access).
- **Permission Aggregation**:
    - A user's `permission_arr` is the **union** of permissions from all their assigned roles.
- Method-level security with `@PreAuthorize` annotations

### 4.4 API Security
- All admin endpoints require role with `is_admin = true`
- Profile endpoints accessible to authenticated users
- CORS configuration for frontend access
- **Standard Error Response Format**:
```json
{
  "status": "error",
  "message": "Error description",
  "data": null
}
```

---

## 5. Non-Functional Requirements

### 5.1 Performance
- API response time < 200ms for simple operations
- Pagination for list operations (default 10 items/page, max 100 items/page, max 10000 pages)

### 5.2 Soft Delete
- User and Role tables use soft delete (`deleted_at` column)
- Query filters automatically exclude soft-deleted records
- **No Restoration API**: Data recovery must be performed directly in the database.

### 5.3 Logging & Auditing
- Utilize existing logging infrastructure from common module
- Log all authentication events

### 5.4 Documentation
- OpenAPI/Swagger documentation using springdoc-openapi

---

## 6. Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| Framework | Spring Boot | 4.0.1 |
| Security | Spring Security | 6.4.2 |
| Database | MySQL | 8.0 |
| ORM | MyBatis | 3.5.14 |
| JWT | jjwt | 0.12.6 |
| Mapping | MapStruct | 1.6.3 |
| API Docs | springdoc-openapi | 2.3.0 |
| Java | JDK | 25 |

---