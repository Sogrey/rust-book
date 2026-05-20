# 附录 B：Cargo.toml 配置详解

## B.1 Package 元信息

```toml
[package]
name = "my-crate"           # crate 名称（必须）
version = "0.1.0"           # 语义化版本号（必须）
edition = "2021"            # Rust Edition（必须）
authors = ["Name <email>"]  # 作者列表
description = "..."         # 简短描述
documentation = "..."       # 文档 URL
homepage = "..."            # 主页 URL
repository = "..."          # 仓库 URL
readme = "README.md"        # README 文件
license = "MIT"             # 许可证标识符
license-file = "LICENSE"    # 许可证文件
keywords = ["cli", "tool"]  # 搜索关键词
categories = ["command-line-utilities"]  # crates.io 分类
rust-version = "1.70.0"     # 最低 Rust 版本
include = ["src/**", "README.md"]  # 发布包含的文件
exclude = ["tests/**", "benches/**"]  # 发布排除的文件
publish = true              # 是否允许发布
workspace = "..."           # workspace 路径
```

## B.2 依赖声明

```toml
[dependencies]
# 基本依赖
serde = "1.0"

# 指定版本范围
tokio = ">=1.0, <2.0"

# 带特性
clap = { version = "4.0", features = ["derive"] }

# 可选依赖
my-feature = { version = "0.1", optional = true }

# 本地路径依赖
local-crate = { path = "../local-crate" }

# Git 依赖
git-crate = { git = "https://github.com/user/repo", tag = "v1.0" }

# 禁用默认特性
log = { version = "0.4", default-features = false }

[dev-dependencies]
# 仅测试时使用
assert_cmd = "2.0"
tempfile = "3.0"

[build-dependencies]
# 构建脚本依赖
cc = "1.0"
```

## B.3 Feature Flags

```toml
[features]
default = ["serde", "logging"]  # 默认启用的特性
full = ["serde", "logging", "async"]
async = ["tokio"]
logging = ["log"]

# 依赖的特性绑定
[dependencies]
tokio = { version = "1.0", optional = true }
log = { version = "0.4", optional = true }
```

## B.4 目标配置

```toml
# 库目标
[lib]
name = "my_lib"
path = "src/lib.rs"
crate-type = ["lib"]  # lib, cdylib, staticlib, bin, proc-macro

# 二进制目标
[[bin]]
name = "my-cli"
path = "src/bin/cli.rs"
required-features = ["full"]

# 示例
[[example]]
name = "basic"
path = "examples/basic.rs"

# 基准测试
[[bench]]
name = "my_bench"
harness = false

# 测试
[[test]]
name = "integration"
path = "tests/integration.rs"
```

## B.5 Profile 配置

```toml
[profile.dev]
opt-level = 0           # 0-3
debug = true
split-debuginfo = "..."
debug-assertions = true
overflow-checks = true
lto = false
panic = "unwind"
incremental = true
codegen-units = 256

[profile.release]
opt-level = 3
debug = false
lto = true
panic = "abort"         # 减小二进制体积
codegen-units = 1        # 更好的优化
strip = true             # 去掉符号
split-debuginfo = "..."
incremental = false

[profile.test]
opt-level = 0
debug = true

[profile.bench]
opt-level = 3
```

## B.6 Workspace 配置

```toml
[workspace]
members = ["core", "cli", "server"]
resolver = "2"

[workspace.package]
version = "0.1.0"
edition = "2021"
authors = ["Team"]
license = "MIT"

[workspace.dependencies]
serde = "1.0"
tokio = "1.0"
```

## B.7 Cargo 配置文件

`.cargo/config.toml`:

```toml
# 镜像源
[source.crates-io]
replace-with = 'ustc'

[source.ustc]
registry = "sparse+https://mirrors.ustc.edu.cn/crates.io-index/"

# 编译器配置
[build]
target = "x86_64-pc-windows-msvc"
rustflags = ["-C", "target-cpu=native"]

# 网络代理
[http]
proxy = "http://127.0.0.1:7890"
```
