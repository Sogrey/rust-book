# 第 15 章：Rust 生态与工具链

> **学习目标**：掌握 Rust 的核心开发工具（rustfmt、clippy、rustdoc），了解调试技巧、跨平台编译和 CI/CD 集成。

---

## 15.1 Rust 工具链概览

Rust 的工具链是 Rust 生态的优势之一——官方维护的工具确保了一致的开发体验：

| 工具 | 用途 |
|------|------|
| `rustup` | Rust 版本管理和工具链安装 |
| `cargo` | 包管理、构建、测试、发布 |
| `rustfmt` | 代码格式化 |
| `clippy` | 代码质量检查（Lint） |
| `rustdoc` | 文档生成 |
| `rust-analyzer` | IDE 支持（LSP） |

---

## 15.2 rustup：版本管理

```bash
# 安装 Rust（首次）
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 查看已安装的工具链
rustup show

# 安装指定版本
rustup install 1.75.0

# 切换默认版本
rustup default 1.75.0

# 切换 nightly（获取最新特性）
rustup default nightly

# 为项目指定工具链
rustup override set 1.75.0

# 管理组件
rustup component add clippy rustfmt rust-src
rustup component list

# 更新
rustup update

# 目标平台（交叉编译）
rustup target add x86_64-pc-windows-gnu
rustup target add aarch64-unknown-linux-gnu
```

---

## 15.3 cargo：包管理器

### 15.3.1 常用命令

```bash
# 创建项目
cargo new my_project           # 二进制项目
cargo new my_lib --lib         # 库项目

# 构建
cargo build                    # Debug 构建
cargo build --release          # Release 构建
cargo build --target x86_64-unknown-linux-gnu  # 交叉编译

# 运行
cargo run                      # 运行默认二进制
cargo run --bin server         # 运行指定二进制
cargo run --example basic      # 运行示例

# 测试
cargo test                     # 运行所有测试
cargo test -- --nocapture      # 显示测试输出
cargo test test_name           # 运行指定测试
cargo test -- --test-threads=1 # 单线程运行测试

# 基准测试
cargo bench

# 代码检查
cargo check                    # 快速编译检查
cargo clippy                   # 代码质量 Lint

# 格式化
cargo fmt                      # 格式化代码
cargo fmt -- --check           # 检查格式（CI 用）

# 文档
cargo doc                      # 生成文档
cargo doc --open               # 生成并打开文档

# 依赖管理
cargo add serde --features derive   # 添加依赖
cargo remove unused_dep             # 移除依赖
cargo tree                          # 查看依赖树
cargo outdated                      # 检查过时依赖（需安装）

# 发布
cargo publish                  # 发布到 crates.io
cargo login                    # 登录 crates.io

# 清理
cargo clean                    # 清理构建产物
```

### 15.3.2 workspace（工作空间）

```toml
# 顶层 Cargo.toml
[workspace]
members = [
    "core",
    "cli",
    "server",
    "shared",
]
resolver = "2"
```

```toml
# 成员项目的 Cargo.toml 引用本地依赖
[dependencies]
shared = { path = "../shared" }
core = { path = "../core" }
```

```bash
# 在 workspace 根目录构建所有成员
cargo build
cargo test
# 只构建指定成员
cargo build -p cli
```

### 15.3.3 Feature Flags

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
my-crate = { version = "0.1", optional = true }

[features]
default = ["serde"]
full = ["serde", "my-crate"]
```

---

## 15.4 rustfmt：代码格式化

### 15.4.1 基本使用

```bash
cargo fmt                   # 格式化所有代码
cargo fmt -- --check        # 检查是否已格式化（CI 用）
```

### 15.4.2 配置

```toml
# rustfmt.toml 或 .rustfmt.toml
max_width = 100
fn_single_line = true
format_strings = true
```

---

## 15.5 clippy：代码质量检查

### 15.5.1 基本使用

```bash
cargo clippy                # 运行所有检查
cargo clippy -- -D warnings  # 将警告视为错误
cargo clippy -- -W clippy::pedantic  # 启用更多规则
```

### 15.5.2 常见 clippy 建议

```rust
// clippy: 使用 if let 替代 match
let x = Some(5);
// 改前
match x {
    Some(v) => println!("{}", v),
    None => {},
}
// 改后
if let Some(v) = x {
    println!("{}", v);
}

// clippy: 使用 map_or_else
let x: Option<i32> = None;
// 改前
let result = match x {
    Some(v) => v.to_string(),
    None => "default".to_string(),
};
// 改后
let result = x.map_or_else(
    || "default".to_string(),
    |v| v.to_string()
);

// clippy: 避免 clone
fn process(data: &String) {  // 改为 &str
    println!("{}", data);
}

// clippy: 使用 iter 而不是索引
let v = vec![1, 2, 3];
// 改前
for i in 0..v.len() { println!("{}", v[i]); }
// 改后
for item in &v { println!("{}", item); }
```

---

## 15.6 rustdoc：文档生成

### 15.6.1 编写文档注释

```rust
/// 计算两个数的最大公约数（GCD）。
///
/// # Arguments
///
/// * `a` - 第一个数
/// * `b` - 第二个数
///
/// # Returns
///
/// 返回 `a` 和 `b` 的最大公约数。
///
/// # Examples
///
/// ```
/// use my_lib::gcd;
///
/// assert_eq!(gcd(12, 8), 4);
/// assert_eq!(gcd(17, 5), 1);
/// ```
///
/// # Panics
///
/// 当两个数都为 0 时 panic。
///
/// # Time Complexity
///
/// O(log(min(a, b)))
pub fn gcd(mut a: u64, mut b: u64) -> u64 {
    assert!(a != 0 || b != 0, "两个数不能都为 0");

    while b != 0 {
        let temp = b;
        b = a % b;
        a = temp;
    }
    a
}
```

### 15.6.2 生成和查看文档

```bash
cargo doc              # 生成文档到 target/doc/
cargo doc --open       # 生成并在浏览器中打开
cargo doc --no-deps    # 只生成当前项目的文档
```

### 15.6.3 文档测试

文档中的代码块会被 `cargo test` 自动运行：

```bash
cargo test --doc       # 只运行文档测试
```

---

## 15.7 调试技巧

### 15.7.1 使用 dbg! 宏

```rust
fn fibonacci(n: u32) -> u32 {
    dbg!(n);  // 打印变量名和值
    if n <= 1 {
        return n;
    }
    fibonacci(n - 1) + fibonacci(n - 2)
}
```

### 15.7.2 使用 Rust Analyzer（VS Code）

安装扩展：
1. VS Code → Extensions → **rust-analyzer**
2. 安装 CodeLLDB（调试支持）

常用功能：
- 跳转到定义（F12）
- 查看所有引用（Shift+F12）
- 重命名符号（F2）
- 代码补全
- 内联类型提示
- 错误/警告下划线

### 15.7.3 使用 GDB/LLDB 调试

```bash
# 编译 Debug 版本
cargo build

# 使用 GDB（Linux）
gdb target/debug/my_app
(gdb) break main
(gdb) run
(gdb) step
(gdb) print variable_name
(gdb) continue

# 使用 LLDB（macOS）
lldb target/debug/my_app
(lldb) breakpoint set --name main
(lldb) run
(lldb) next
(lldb) print variable_name
```

### 15.7.4 VS Code 图形化调试

在 `.vscode/launch.json` 中配置：

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "lldb",
            "request": "launch",
            "name": "Debug",
            "cargo": {
                "args": ["build", "--bin=my-app", "--package=my-app"],
                "filter": {
                    "name": "my-app",
                    "kind": "bin"
                }
            },
            "args": [],
            "cwd": "${workspaceFolder}"
        }
    ]
}
```

---

## 15.8 跨平台编译

### 15.8.1 常见目标平台

| 目标 | 平台 | 安装 |
|------|------|------|
| `x86_64-pc-windows-msvc` | Windows (MSVC) | 默认（Windows） |
| `x86_64-pc-windows-gnu` | Windows (GNU) | `rustup target add` |
| `x86_64-unknown-linux-gnu` | Linux | `rustup target add` |
| `x86_64-apple-darwin` | macOS (Intel) | `rustup target add` |
| `aarch64-apple-darwin` | macOS (Apple Silicon) | `rustup target add` |
| `aarch64-unknown-linux-gnu` | Linux ARM | `rustup target add` |
| `wasm32-unknown-unknown` | WebAssembly | `rustup target add` |

### 15.8.2 交叉编译示例

```bash
# 在 Windows 上编译 Linux 二进制
rustup target add x86_64-unknown-linux-gnu
cargo build --target x86_64-unknown-linux-gnu --release

# 在 macOS 上编译 Windows 二进制
rustup target add x86_64-pc-windows-gnu
cargo build --target x86_64-pc-windows-gnu --release

# 编译 WebAssembly
rustup target add wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown --release
```

### 15.8.3 使用 cross 简化交叉编译

```bash
cargo install cross

# 自动使用 Docker 容器进行交叉编译
cross build --target aarch64-unknown-linux-gnu --release
```

---

## 15.9 CI/CD 集成

### 15.9.1 GitHub Actions

```yaml
# .github/workflows/rust.yml
name: Rust CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  CARGO_TERM_COLOR: always

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt, clippy

      - name: Check formatting
        run: cargo fmt -- --check

      - name: Clippy
        run: cargo clippy -- -D warnings

      - name: Build
        run: cargo build --release

      - name: Run tests
        run: cargo test --release

      - name: Build docs
        run: cargo doc --no-deps
```

### 15.9.2 发布流程

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - name: Publish to crates.io
        run: cargo publish --token ${{ secrets.CARGO_REGISTRY_TOKEN }}
```

---

## 15.10 常用 Cargo 扩展工具

```bash
# 依赖管理
cargo install cargo-edit    # cargo add/rm/upgrade
cargo install cargo-outdated # 检查过时依赖
cargo install cargo-audit   # 安全审计

# 代码质量
cargo install cargo-tarpaulin  # 测试覆盖率
cargo install cargo-expand     # 查看宏展开

# 项目管理
cargo install cargo-generate   # 从模板创建项目
cargo install cargo-watch      # 文件变更时自动编译运行

# 性能
cargo install cargo-flamegraph # 火焰图
cargo install cargo-bloat      # 二进制体积分析

# 使用示例
cargo tarpaulin --out Html    # 生成测试覆盖率报告
cargo bloat --release --crates  # 分析各 crate 的体积贡献
cargo flamegraph --bin my-app  # 生成性能火焰图
```

---

## 15.11 练习题

### 练习 1（基础）：Cargo 配置 profile

创建一个新项目，配置 `Cargo.toml` 中的 `[profile.dev]` 和 `[profile.release]`，分别设置不同的优化级别，对比编译时间和运行速度。

**提示**：`opt-level = 0`（dev 默认）、`opt-level = 3`（release 默认），可用 `cargo build --release -p my-project` 测试。

---

### 练习 2（基础）：rustdoc 文档生成

为一个公共库项目（含 `lib.rs`）编写完整的 rustdoc 文档注释（`///` 和 `//!`），并运行 `cargo doc` 生成 HTML 文档，在浏览器中打开查看效果。

**提示**：使用 `cargo doc --open` 自动打开生成的文档。

---

### 练习 3（进阶）：clippy 代码修复

运行 `cargo clippy` 检查你的项目，修复所有 warning，并尝试至少解决 2 个 clippy 的建议（如 `needless_range_loop`、`redundant_clone`）。

**提示**：使用 `cargo clippy -- -W clippy::all` 开启全部 lint。

---

### 练习 4（综合）：GitHub Actions CI 配置

为一个 Rust 项目创建 GitHub Actions 工作流配置（`.github/workflows/ci.yml`），实现：
- 在 push/pull_request 时自动运行
- 在 Windows、Linux、macOS 三个平台构建和测试
- 使用 `cargo clippy` 和 `cargo fmt --check`

**提示**：参考 `actions/checkout` 和 `dtolnay/rust-toolchain` 官方 Action。

---

## 15.12 本章小结

| 工具 | 用途 |
|------|------|
| rustup | 版本管理、工具链安装、目标平台 |
| cargo | 包管理、构建、测试、发布全流程 |
| rustfmt | 自动代码格式化 |
| clippy | 代码质量检查和改进建议 |
| rustdoc | 文档生成和文档测试 |
| rust-analyzer | IDE 智能支持 |
| cross | 简化跨平台编译 |
| GitHub Actions | CI/CD 自动化 |

下一章将为你规划继续 Rust 学习的路线。
