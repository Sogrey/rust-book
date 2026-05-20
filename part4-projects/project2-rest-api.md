# 项目 2：RESTful API 服务 —— 任务管理系统

> **学习目标**：通过开发一个完整的 RESTful API 服务，掌握 Rust Web 开发、数据库集成、身份验证、中间件和测试部署的全流程。
> **预计篇幅**：~60 页
> **技术栈**：Actix-web（Web 框架）、SQLx（数据库）、JWT（认证）、serde_json（序列化）

---

## 1. 项目概述

### 1.1 需求分析

构建一个 **任务管理系统 API**（Task Manager API），支持用户的任务增删改查和基本的用户认证。

**核心功能**：
- 用户注册与登录（JWT 认证）
- 任务的 CRUD 操作
- 任务分类与状态管理
- 分页查询与搜索
- 错误处理中间件
- 请求日志中间件

**API 端点设计**：

```
POST   /api/auth/register    # 用户注册
POST   /api/auth/login       # 用户登录

GET    /api/tasks            # 获取任务列表（分页）
POST   /api/tasks            # 创建任务
GET    /api/tasks/:id        # 获取单个任务
PUT    /api/tasks/:id        # 更新任务
DELETE /api/tasks/:id        # 删除任务

GET    /api/categories       # 获取分类列表
POST   /api/categories       # 创建分类
```

### 1.2 项目结构

```
task-api/
├── Cargo.toml
├── .env                    # 环境变量
├── migrations/
│   ├── 001_create_users.sql
│   ├── 002_create_categories.sql
│   └── 003_create_tasks.sql
├── src/
│   ├── main.rs             # 服务器启动
│   ├── config.rs           # 配置管理
│   ├── db.rs               # 数据库连接
│   ├── error.rs            # 统一错误处理
│   ├── models/
│   │   ├── mod.rs
│   │   ├── user.rs         # 用户模型
│   │   ├── task.rs         # 任务模型
│   │   └── category.rs     # 分类模型
│   ├── handlers/
│   │   ├── mod.rs
│   │   ├── auth.rs         # 认证处理器
│   │   ├── tasks.rs        # 任务处理器
│   │   └── categories.rs   # 分类处理器
│   ├── middleware/
│   │   ├── mod.rs
│   │   ├── auth.rs         # JWT 认证中间件
│   │   └── logger.rs       # 日志中间件
│   └── utils/
│       ├── mod.rs
│       └── jwt.rs          # JWT 工具
└── tests/
    ├── api_tests.rs
    └── common/
        └── mod.rs
```

---

## 2. 项目初始化

### 2.1 创建项目

```bash
cargo new task-api
cd task-api
```

### 2.2 配置依赖

```toml
# Cargo.toml
[package]
name = "task-api"
version = "0.1.0"
edition = "2021"

[dependencies]
# Web 框架
actix-web = "4.4"
actix-rt = "2.9"
actix-cors = "0.6"

# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# 数据库
sqlx = { version = "0.7", features = [
    "runtime-tokio-native-tls",
    "postgres",
    "chrono",
    "uuid"
] }

# 认证
jsonwebtoken = "9.2"
bcrypt = "0.15"
argon2 = "0.5"

# 工具
chrono = { version = "0.4", features = ["serde"] }
uuid = { version = "1.6", features = ["v4", "serde"] }
dotenv = "0.15"
env_logger = "0.10"
log = "0.4"
validator = { version = "0.18", features = ["derive"] }
thiserror = "1.0"
anyhow = "1.0"

[dev-dependencies]
actix-http = "3.4"
reqwest = { version = "0.11", features = ["json"] }
```

### 2.3 环境变量配置

```bash
# .env
DATABASE_URL=postgres://user:password@localhost/task_api
JWT_SECRET=your-secret-key-change-this
JWT_EXPIRATION_HOURS=24
SERVER_HOST=127.0.0.1
SERVER_PORT=8080
RUST_LOG=info
```

---

## 3. 核心实现

### 3.1 配置管理（`config.rs`）

```rust
// src/config.rs
use dotenv::dotenv;
use std::env;

#[derive(Debug, Clone)]
pub struct AppConfig {
    pub database_url: String,
    pub jwt_secret: String,
    pub jwt_expiration_hours: i64,
    pub server_host: String,
    pub server_port: u16,
}

impl AppConfig {
    pub fn from_env() -> Self {
        dotenv().ok();

        Self {
            database_url: env::var("DATABASE_URL")
                .expect("DATABASE_URL must be set"),
            jwt_secret: env::var("JWT_SECRET")
                .expect("JWT_SECRET must be set"),
            jwt_expiration_hours: env::var("JWT_EXPIRATION_HOURS")
                .unwrap_or_else(|_| "24".to_string())
                .parse()
                .unwrap_or(24),
            server_host: env::var("SERVER_HOST")
                .unwrap_or_else(|_| "127.0.0.1".to_string()),
            server_port: env::var("SERVER_PORT")
                .unwrap_or_else(|_| "8080".to_string())
                .parse()
                .unwrap_or(8080),
        }
    }
}

/// 应用状态
pub struct AppState {
    pub pool: sqlx::PgPool,
    pub config: AppConfig,
}
```

### 3.2 数据库连接（`db.rs`）

```rust
// src/db.rs
use sqlx::postgres::PgPoolOptions;
use sqlx::PgPool;

pub async fn init_pool(database_url: &str) -> Result<PgPool, sqlx::Error> {
    PgPoolOptions::new()
        .max_connections(5)
        .connect(database_url)
        .await
}

/// 运行数据库迁移（简化版）
pub async fn run_migrations(pool: &PgPool) -> Result<(), Box<dyn std::error::Error>> {
    sqlx::raw_sql(
        r#"
        CREATE TABLE IF NOT EXISTS users (
            id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
            username VARCHAR(50) UNIQUE NOT NULL,
            email VARCHAR(100) UNIQUE NOT NULL,
            password_hash VARCHAR(255) NOT NULL,
            created_at TIMESTAMPTZ DEFAULT NOW(),
            updated_at TIMESTAMPTZ DEFAULT NOW()
        );

        CREATE TABLE IF NOT EXISTS categories (
            id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
            user_id UUID NOT NULL REFERENCES users(id),
            name VARCHAR(100) NOT NULL,
            color VARCHAR(7) DEFAULT '#3B82F6',
            created_at TIMESTAMPTZ DEFAULT NOW()
        );

        CREATE TABLE IF NOT EXISTS tasks (
            id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
            user_id UUID NOT NULL REFERENCES users(id),
            category_id UUID REFERENCES categories(id),
            title VARCHAR(255) NOT NULL,
            description TEXT,
            status VARCHAR(20) DEFAULT 'pending',
            priority VARCHAR(20) DEFAULT 'medium',
            due_date DATE,
            created_at TIMESTAMPTZ DEFAULT NOW(),
            updated_at TIMESTAMPTZ DEFAULT NOW()
        );

        CREATE INDEX IF NOT EXISTS idx_tasks_user_id ON tasks(user_id);
        CREATE INDEX IF NOT EXISTS idx_tasks_status ON tasks(status);
        CREATE INDEX IF NOT EXISTS idx_categories_user_id ON categories(user_id);
        "#
    )
    .execute(pool)
    .await?;

    Ok(())
}
```

### 3.3 错误处理（`error.rs`）

```rust
// src/error.rs
use actix_web::{HttpResponse, ResponseError};
use std::fmt;

#[derive(Debug)]
pub enum AppError {
    NotFound(String),
    BadRequest(String),
    Unauthorized(String),
    Forbidden(String),
    Conflict(String),
    DatabaseError(String),
    InternalError(String),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AppError::NotFound(msg) => write!(f, "未找到: {}", msg),
            AppError::BadRequest(msg) => write!(f, "请求错误: {}", msg),
            AppError::Unauthorized(msg) => write!(f, "未授权: {}", msg),
            AppError::Forbidden(msg) => write!(f, "禁止访问: {}", msg),
            AppError::Conflict(msg) => write!(f, "冲突: {}", msg),
            AppError::DatabaseError(msg) => write!(f, "数据库错误: {}", msg),
            AppError::InternalError(msg) => write!(f, "内部错误: {}", msg),
        }
    }
}

impl ResponseError for AppError {
    fn error_response(&self) -> HttpResponse {
        let status = match self {
            AppError::NotFound(_) => actix_web::http::StatusCode::NOT_FOUND,
            AppError::BadRequest(_) => actix_web::http::StatusCode::BAD_REQUEST,
            AppError::Unauthorized(_) => actix_web::http::StatusCode::UNAUTHORIZED,
            AppError::Forbidden(_) => actix_web::http::StatusCode::FORBIDDEN,
            AppError::Conflict(_) => actix_web::http::StatusCode::CONFLICT,
            AppError::DatabaseError(_) | AppError::InternalError(_) => {
                actix_web::http::StatusCode::INTERNAL_SERVER_ERROR
            }
        };

        let body = serde_json::json!({
            "error": self.to_string(),
            "code": status.as_u16(),
        });

        HttpResponse::build(status).json(body)
    }
}

// 从其他错误类型转换
impl From<sqlx::Error> for AppError {
    fn from(err: sqlx::Error) -> Self {
        match err {
            sqlx::Error::RowNotFound => AppError::NotFound("资源不存在".into()),
            sqlx::Error::Database(ref db_err) => {
                let msg = db_err.message();
                if msg.contains("unique") || msg.contains("duplicate") {
                    AppError::Conflict("数据已存在".into())
                } else {
                    AppError::DatabaseError(err.to_string())
                }
            }
            _ => AppError::DatabaseError(err.to_string()),
        }
    }
}
```

### 3.4 数据模型（`models/`）

```rust
// src/models/user.rs
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};
use sqlx::FromRow;
use uuid::Uuid;

#[derive(Debug, Serialize, Deserialize, FromRow)]
pub struct User {
    pub id: Uuid,
    pub username: String,
    pub email: String,
    #[serde(skip_serializing)]
    pub password_hash: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, Deserialize, validator::Validate)]
pub struct RegisterRequest {
    #[validate(length(min = 3, max = 50))]
    pub username: String,
    #[validate(email)]
    pub email: String,
    #[validate(length(min = 6, max = 100))]
    pub password: String,
}

#[derive(Debug, Deserialize)]
pub struct LoginRequest {
    pub username: String,
    pub password: String,
}

#[derive(Debug, Serialize)]
pub struct AuthResponse {
    pub token: String,
    pub user: UserInfo,
}

#[derive(Debug, Serialize, FromRow)]
pub struct UserInfo {
    pub id: Uuid,
    pub username: String,
    pub email: String,
}
```

```rust
// src/models/task.rs
use chrono::{DateTime, NaiveDate, Utc};
use serde::{Deserialize, Serialize};
use sqlx::FromRow;
use uuid::Uuid;

#[derive(Debug, Serialize, FromRow)]
pub struct Task {
    pub id: Uuid,
    pub user_id: Uuid,
    pub category_id: Option<Uuid>,
    pub title: String,
    pub description: Option<String>,
    pub status: String,
    pub priority: String,
    pub due_date: Option<NaiveDate>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, Deserialize, validator::Validate)]
pub struct CreateTaskRequest {
    #[validate(length(min = 1, max = 255))]
    pub title: String,
    pub description: Option<String>,
    pub category_id: Option<Uuid>,
    pub status: Option<String>,
    pub priority: Option<String>,
    pub due_date: Option<NaiveDate>,
}

#[derive(Debug, Deserialize, validator::Validate)]
pub struct UpdateTaskRequest {
    #[validate(length(min = 1, max = 255))]
    pub title: Option<String>,
    pub description: Option<String>,
    pub category_id: Option<Option<Uuid>>,
    pub status: Option<String>,
    pub priority: Option<String>,
    pub due_date: Option<Option<NaiveDate>>,
}

#[derive(Debug, Deserialize)]
pub struct TaskQuery {
    pub status: Option<String>,
    pub priority: Option<String>,
    pub category_id: Option<Uuid>,
    pub search: Option<String>,
    pub page: Option<i32>,
    pub per_page: Option<i32>,
}

#[derive(Debug, Serialize)]
pub struct TaskListResponse {
    pub tasks: Vec<Task>,
    pub total: i64,
    pub page: i32,
    pub per_page: i32,
}
```

```rust
// src/models/category.rs
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};
use sqlx::FromRow;
use uuid::Uuid;

#[derive(Debug, Serialize, FromRow)]
pub struct Category {
    pub id: Uuid,
    pub user_id: Uuid,
    pub name: String,
    pub color: String,
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, Deserialize, validator::Validate)]
pub struct CreateCategoryRequest {
    #[validate(length(min = 1, max = 100))]
    pub name: String,
    pub color: Option<String>,
}
```

### 3.5 JWT 认证工具（`utils/jwt.rs`）

```rust
// src/utils/jwt.rs
use chrono::{Duration, Utc};
use jsonwebtoken::{decode, encode, DecodingKey, EncodingKey, Header, Validation};
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Claims {
    pub sub: Uuid,       // 用户 ID
    pub username: String,
    pub exp: i64,        // 过期时间
    pub iat: i64,        // 签发时间
}

pub fn create_token(
    user_id: Uuid,
    username: &str,
    secret: &str,
    expiration_hours: i64,
) -> Result<String, jsonwebtoken::errors::Error> {
    let now = Utc::now();
    let claims = Claims {
        sub: user_id,
        username: username.to_string(),
        iat: now.timestamp(),
        exp: (now + Duration::hours(expiration_hours)).timestamp(),
    };

    encode(
        &Header::default(),
        &claims,
        &EncodingKey::from_secret(secret.as_bytes()),
    )
}

pub fn verify_token(
    token: &str,
    secret: &str,
) -> Result<Claims, jsonwebtoken::errors::Error> {
    let token_data = decode::<Claims>(
        token,
        &DecodingKey::from_secret(secret.as_bytes()),
        &Validation::default(),
    )?;

    Ok(token_data.claims)
}

/// 从 Authorization 请求头中提取 token
pub fn extract_token(header: &str) -> Option<&str> {
    header.strip_prefix("Bearer ")
}
```

### 3.6 认证中间件（`middleware/auth.rs`）

```rust
// src/middleware/auth.rs
use actix_web::{
    dev::{ServiceRequest, ServiceResponse},
    Error, HttpMessage,
};
use actix_web::body::MessageBody;
use actix_web::middleware::Next;
use crate::error::AppError;
use crate::utils::jwt;
use uuid::Uuid;

/// JWT 认证中间件
pub async fn auth_middleware(
    req: ServiceRequest,
    next: Next<MessageBody>,
) -> Result<ServiceResponse<MessageBody>, Error> {
    // 从请求头获取 token
    let auth_header = req
        .headers()
        .get("Authorization")
        .and_then(|h| h.to_str().ok())
        .ok_or_else(|| AppError::Unauthorized("缺少认证头".into()))?;

    let token = jwt::extract_token(auth_header)
        .ok_or_else(|| AppError::Unauthorized("无效的认证格式".into()))?;

    // 验证 token
    let secret = req.app_data::<crate::config::AppState>()
        .map(|s| s.config.jwt_secret.clone())
        .ok_or_else(|| AppError::InternalError("配置错误".into()))?;

    let claims = jwt::verify_token(token, &secret)
        .map_err(|_| AppError::Unauthorized("无效或过期的 token".into()))?;

    // 将用户信息存入请求扩展
    req.extensions_mut().insert(AuthUser {
        user_id: claims.sub,
        username: claims.username,
    });

    next.call(req).await
}

/// 认证用户信息（存入请求扩展）
#[derive(Debug, Clone)]
pub struct AuthUser {
    pub user_id: Uuid,
    pub username: String,
}
```

### 3.7 请求处理器（`handlers/`）

```rust
// src/handlers/auth.rs
use actix_web::{web, HttpRequest, HttpResponse};
use crate::error::AppError;
use crate::models::user::*;
use crate::utils::jwt;
use crate::config::AppState;
use sqlx::PgPool;

/// 用户注册
pub async fn register(
    state: web::Data<AppState>,
    body: web::Json<RegisterRequest>,
) -> Result<HttpResponse, AppError> {
    // 验证请求
    body.validate()
        .map_err(|e| AppError::BadRequest(format!("{}", e)))?;

    // 检查用户名是否已存在
    let exists = sqlx::query_scalar::<_, bool>(
        "SELECT EXISTS(SELECT 1 FROM users WHERE username = $1)"
    )
    .bind(&body.username)
    .fetch_one(&state.pool)
    .await?;

    if exists {
        return Err(AppError::Conflict("用户名已存在".into()));
    }

    // 密码哈希
    let password_hash = bcrypt::hash(&body.password, bcrypt::DEFAULT_COST)
        .map_err(|e| AppError::InternalError(format!("密码哈希失败: {}", e)))?;

    // 创建用户
    let user = sqlx::query_as::<_, UserInfo>(
        r#"
        INSERT INTO users (username, email, password_hash)
        VALUES ($1, $2, $3)
        RETURNING id, username, email
        "#
    )
    .bind(&body.username)
    .bind(&body.email)
    .bind(&password_hash)
    .fetch_one(&state.pool)
    .await?;

    // 生成 token
    let token = jwt::create_token(
        user.id,
        &user.username,
        &state.config.jwt_secret,
        state.config.jwt_expiration_hours,
    )
    .map_err(|e| AppError::InternalError(format!("Token 生成失败: {}", e)))?;

    Ok(HttpResponse::Created().json(AuthResponse { token, user }))
}

/// 用户登录
pub async fn login(
    state: web::Data<AppState>,
    body: web::Json<LoginRequest>,
) -> Result<HttpResponse, AppError> {
    // 查找用户
    let user = sqlx::query_as::<_, User>(
        "SELECT * FROM users WHERE username = $1"
    )
    .bind(&body.username)
    .fetch_optional(&state.pool)
    .await?
    .ok_or_else(|| AppError::Unauthorized("用户名或密码错误".into()))?;

    // 验证密码
    let valid = bcrypt::verify(&body.password, &user.password_hash)
        .map_err(|e| AppError::InternalError(format!("密码验证失败: {}", e)))?;

    if !valid {
        return Err(AppError::Unauthorized("用户名或密码错误".into()));
    }

    // 生成 token
    let token = jwt::create_token(
        user.id,
        &user.username,
        &state.config.jwt_secret,
        state.config.jwt_expiration_hours,
    )
    .map_err(|e| AppError::InternalError(format!("Token 生成失败: {}", e)))?;

    let user_info = UserInfo {
        id: user.id,
        username: user.username,
        email: user.email,
    };

    Ok(HttpResponse::Ok().json(AuthResponse {
        token,
        user: user_info,
    }))
}
```

```rust
// src/handlers/tasks.rs
use actix_web::{web, HttpResponse};
use crate::error::AppError;
use crate::middleware::auth::AuthUser;
use crate::models::task::*;
use crate::config::AppState;

/// 获取任务列表（分页）
pub async fn list_tasks(
    state: web::Data<AppState>,
    auth: AuthUser,
    query: web::Query<TaskQuery>,
) -> Result<HttpResponse, AppError> {
    let page = query.page.unwrap_or(1).max(1);
    let per_page = query.per_page.unwrap_or(20).min(100);
    let offset = (page - 1) * per_page;

    // 构建动态查询
    let mut conditions = vec![format!("user_id = '{}'", auth.user_id)];
    let mut bind_values: Vec<String> = Vec::new();

    if let Some(ref status) = query.status {
        conditions.push(format!("status = '{}'", status));
    }
    if let Some(ref priority) = query.priority {
        conditions.push(format!("priority = '{}'", priority));
    }
    if let Some(ref cat_id) = query.category_id {
        conditions.push(format!("category_id = '{}'", cat_id));
    }
    if let Some(ref search) = query.search {
        conditions.push(format!(
            "(title ILIKE '%{}%' OR description ILIKE '%{}%')",
            search, search
        ));
    }

    let where_clause = conditions.join(" AND ");

    let tasks = sqlx::query_as::<_, Task>(&format!(
        "SELECT * FROM tasks WHERE {} ORDER BY created_at DESC LIMIT {} OFFSET {}",
        where_clause, per_page, offset
    ))
    .fetch_all(&state.pool)
    .await?;

    let total: i64 = sqlx::query_scalar(&format!(
        "SELECT COUNT(*) FROM tasks WHERE {}",
        where_clause
    ))
    .fetch_one(&state.pool)
    .await?;

    Ok(HttpResponse::Ok().json(TaskListResponse {
        tasks,
        total,
        page,
        per_page,
    }))
}

/// 创建任务
pub async fn create_task(
    state: web::Data<AppState>,
    auth: AuthUser,
    body: web::Json<CreateTaskRequest>,
) -> Result<HttpResponse, AppError> {
    body.validate()
        .map_err(|e| AppError::BadRequest(format!("{}", e)))?;

    let task = sqlx::query_as::<_, Task>(
        r#"
        INSERT INTO tasks (user_id, title, description, category_id, status, priority, due_date)
        VALUES ($1, $2, $3, $4, $5, $6, $7)
        RETURNING *
        "#
    )
    .bind(auth.user_id)
    .bind(&body.title)
    .bind(&body.description)
    .bind(&body.category_id)
    .bind(&body.status.as_deref().unwrap_or("pending"))
    .bind(&body.priority.as_deref().unwrap_or("medium"))
    .bind(&body.due_date)
    .fetch_one(&state.pool)
    .await?;

    Ok(HttpResponse::Created().json(task))
}

/// 获取单个任务
pub async fn get_task(
    state: web::Data<AppState>,
    auth: AuthUser,
    path: web::Path<uuid::Uuid>,
) -> Result<HttpResponse, AppError> {
    let task = sqlx::query_as::<_, Task>(
        "SELECT * FROM tasks WHERE id = $1 AND user_id = $2"
    )
    .bind(*path)
    .bind(auth.user_id)
    .fetch_optional(&state.pool)
    .await?
    .ok_or_else(|| AppError::NotFound("任务不存在".into()))?;

    Ok(HttpResponse::Ok().json(task))
}

/// 更新任务
pub async fn update_task(
    state: web::Data<AppState>,
    auth: AuthUser,
    path: web::Path<uuid::Uuid>,
    body: web::Json<UpdateTaskRequest>,
) -> Result<HttpResponse, AppError> {
    // 先检查任务是否存在
    let existing = sqlx::query_as::<_, Task>(
        "SELECT * FROM tasks WHERE id = $1 AND user_id = $2"
    )
    .bind(*path)
    .bind(auth.user_id)
    .fetch_optional(&state.pool)
    .await?
    .ok_or_else(|| AppError::NotFound("任务不存在".into()))?;

    // 合并更新
    let title = body.title.as_deref().unwrap_or(&existing.title);
    let description = body.description.as_ref().or(&existing.description);
    let category_id = match &body.category_id {
        Some(Some(id)) => Some(Some(*id)),
        Some(None) => None,
        None => existing.category_id.as_ref().map(Some),
    };
    let status = body.status.as_deref().unwrap_or(&existing.status);
    let priority = body.priority.as_deref().unwrap_or(&existing.priority);
    let due_date = match &body.due_date {
        Some(Some(d)) => Some(Some(*d)),
        Some(None) => None,
        None => existing.due_date.as_ref().map(Some),
    };

    let task = sqlx::query_as::<_, Task>(
        r#"
        UPDATE tasks SET title = $1, description = $2, category_id = $3,
        status = $4, priority = $5, due_date = $6, updated_at = NOW()
        WHERE id = $7 RETURNING *
        "#
    )
    .bind(title)
    .bind(description)
    .bind(category_id)
    .bind(status)
    .bind(priority)
    .bind(due_date)
    .bind(*path)
    .fetch_one(&state.pool)
    .await?;

    Ok(HttpResponse::Ok().json(task))
}

/// 删除任务
pub async fn delete_task(
    state: web::Data<AppState>,
    auth: AuthUser,
    path: web::Path<uuid::Uuid>,
) -> Result<HttpResponse, AppError> {
    let result = sqlx::query(
        "DELETE FROM tasks WHERE id = $1 AND user_id = $2"
    )
    .bind(*path)
    .bind(auth.user_id)
    .execute(&state.pool)
    .await?;

    if result.rows_affected() == 0 {
        return Err(AppError::NotFound("任务不存在".into()));
    }

    Ok(HttpResponse::NoContent().finish())
}
```

### 3.8 应用启动（`main.rs`）

```rust
// src/main.rs
mod config;
mod db;
mod error;
mod handlers;
mod middleware;
mod models;
mod utils;

use actix_web::{web, App, HttpServer, middleware as actix_middleware};
use middleware::auth::auth_middleware;

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    // 初始化日志
    env_logger::init_from_env(env_logger::Env::new().default_filter_or("info"));

    // 加载配置
    let config = config::AppConfig::from_env();

    log::info!("连接数据库...");

    // 初始化数据库连接池
    let pool = db::init_pool(&config.database_url)
        .await
        .expect("数据库连接失败");

    // 运行迁移
    db::run_migrations(&pool)
        .await
        .expect("数据库迁移失败");

    log::info!("数据库迁移完成");

    let state = web::Data::new(config::AppState {
        pool: pool.clone(),
        config: config.clone(),
    });

    let bind_addr = format!("{}:{}", config.server_host, config.server_port);
    log::info!("服务器启动于 http://{}", bind_addr);

    HttpServer::new(move || {
        App::new()
            .app_data(state.clone())
            // 全局中间件
            .wrap(actix_middleware::Logger::default())
            .wrap(actix_middleware::Compress::default())
            .wrap(actix_cors::Cors::permissive())
            // 公开端点
            .route("/api/auth/register", web::post().to(handlers::auth::register))
            .route("/api/auth/login", web::post().to(handlers::auth::login))
            // 受保护端点
            .service(
                web::scope("/api")
                    .wrap(auth_middleware)
                    .route("/tasks", web::get().to(handlers::tasks::list_tasks))
                    .route("/tasks", web::post().to(handlers::tasks::create_task))
                    .route("/tasks/{id}", web::get().to(handlers::tasks::get_task))
                    .route("/tasks/{id}", web::put().to(handlers::tasks::update_task))
                    .route("/tasks/{id}", web::delete().to(handlers::tasks::delete_task))
            )
            // 健康检查
            .route("/health", web::get().to(|| async {
                actix_web::HttpResponse::Ok().json(serde_json::json!({
                    "status": "ok"
                }))
            }))
    })
    .bind(&bind_addr)?
    .run()
    .await
}
```

---

## 4. API 测试

### 4.1 注册与登录

```bash
# 注册
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "email": "alice@example.com", "password": "123456"}'

# 登录
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "123456"}'
```

### 4.2 任务管理

```bash
TOKEN="你的JWT令牌"

# 创建任务
curl -X POST http://localhost:8080/api/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "学习 Rust", "priority": "high"}'

# 获取任务列表
curl http://localhost:8080/api/tasks \
  -H "Authorization: Bearer $TOKEN"

# 获取单个任务
curl http://localhost:8080/api/tasks/{id} \
  -H "Authorization: Bearer $TOKEN"

# 更新任务
curl -X PUT http://localhost:8080/api/tasks/{id} \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "completed"}'

# 删除任务
curl -X DELETE http://localhost:8080/api/tasks/{id} \
  -H "Authorization: Bearer $TOKEN"
```

---

## 5. 部署

### 5.1 Docker 部署

```dockerfile
# Dockerfile
FROM rust:1.75 AS builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
RUN cargo build --release && rm -rf src
COPY . .
RUN touch src/main.rs && cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y libssl3 ca-certificates
COPY --from=builder /app/target/release/task-api /usr/local/bin/
EXPOSE 8080
CMD ["task-api"]
```

### 5.2 docker-compose.yml

```yaml
version: '3.8'
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: task_api
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://user:password@db/task_api
      JWT_SECRET: production-secret-key
    depends_on:
      - db

volumes:
  pgdata:
```

---

## 6. 项目总结

| 知识点 | 应用场景 |
|--------|---------|
| Actix-web | HTTP 服务、路由、中间件 |
| SQLx | 异步数据库操作、编译时 SQL 检查 |
| JWT | 无状态认证、Token 生成与验证 |
| 中间件 | 认证、日志、CORS |
| 错误处理 | 统一错误响应格式 |
| Docker | 容器化部署 |
| serde | JSON 序列化/反序列化 |
| validator | 请求参数验证 |
