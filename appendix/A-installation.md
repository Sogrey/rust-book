# 附录 A：安装与配置详细指南

## A.1 Windows 安装

### 方法一：rustup-init.exe（推荐）

1. 访问 https://rustup.rs/
2. 下载 `rustup-init.exe`
3. 运行安装程序，按提示操作
4. 选择默认安装（选项 1）

### 方法二：命令行安装

```powershell
# PowerShell
Invoke-WebRequest -Uri https://win.rustup.rs -OutFile rustup-init.exe
.\rustup-init.exe -y
```

### 验证安装

```bash
rustc --version
cargo --version
rustup --version
```

## A.2 macOS 安装

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

## A.3 Linux 安装

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Ubuntu/Debian 安装依赖：
```bash
sudo apt install build-essential
```

## A.4 环境变量

```bash
# Cargo bin 目录（添加到 PATH）
export PATH="$HOME/.cargo/bin:$PATH"

# Rust 编译缓存
export RUSTUP_HOME="$HOME/.rustup"

# 自定义目标目录
export CARGO_TARGET_DIR="$HOME/target"
```

## A.5 代理配置

```bash
# 设置下载镜像（中国用户推荐）
# ~/.cargo/config.toml
[source.crates-io]
replace-with = 'ustc'

[source.ustc]
registry = "sparse+https://mirrors.ustc.edu.cn/crates.io-index/"
```

## A.6 常用 IDE

- **VS Code**：安装 rust-analyzer 扩展（最推荐）
- **IntelliJ IDEA**：安装 Rust 插件
- **Vim/Neovim**：安装 rust-analyzer + coc.nvim
- **Zed**：内置 Rust 支持
