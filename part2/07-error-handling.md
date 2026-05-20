# 第7章：错误处理

> "错误是不可避免的，但如何处理错误决定了程序的健壮性。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 区分**可恢复错误**和**不可恢复错误**
- 使用 `Result<T, E>` 处理可恢复错误
- 使用 `panic!` 处理不可恢复错误
- 创建自定义错误类型
- 掌握错误处理的最佳实践

---

## 7.1 Rust 的错误处理哲学

### 7.1.1 两种错误

Rust 将错误分为两类：

| 类型 | 说明 | 使用 | 示例 |
|------|------|------|------|
| **可恢复错误** | 程序可以部分恢复并继续 | `Result<T, E>` | 文件未找到、网络超时 |
| **不可恢复错误** | 程序无法恢复，应该崩溃 | `panic!` 宏 | 数组越界、断言失败 |

**对比其他语言**：

| 语言 | 错误处理方式 | 问题 |
|------|---------------|------|
| C | 返回错误码 | 容易被忽略 |
| C++ | 异常（Exception） | 不知道函数是否会抛出异常 |
| Java | 受检异常（Checked Exception） | 繁琐 |
| Python | 异常（Exception） | 运行时才知道 |
| **Rust** | `Result<T, E>` + `panic!` | **编译时强制处理错误** |

### 7.1.2 为什么 Rust 这样设计？

1. **显式错误处理**：`Result` 强制你处理可能的错误
2. **类型安全**：编译器确保你不会忘记处理错误
3. **性能**：没有异常的开销（栈展开）
4. **清晰**：从函数签名就能看出哪些操作可能失败

---

## 7.2 不可恢复错误：`panic!`

### 7.2.1 使用 `panic!` 宏

当程序遇到**无法恢复**的错误时，可以使用 `panic!` 宏来崩溃。

```rust
fn main() {
    panic!("crash and burn!");  // ← 程序崩溃，打印错误信息
}
```

**输出**：
```
thread 'main' panicked at 'crash and burn!', src/main.rs:2:5
note: run with `RUST_BACKTRACE=1` 环境变量来显示 backtrace
```

### 7.2.2 什么时候使用 `panic!`？

**使用 `panic!` 的场景**：
1. **示例、原型代码、测试**：不想处理错误时
2. **你控制不了的外部代码**：比如调用了会 panic 的第三方库
3. **验证过的输入**：你确定不会失败的情况

**不使用 `panic!` 的场景**：
1. **可恢复的错误**：比如文件未找到、网络错误
2. **用户输入错误**：应该提示用户重新输入
3. **预期会失败的操作**：应该使用 `Result`

### 7.2.3 `panic!` 的底层：栈展开（Unwinding）

当 `panic!` 发生时，Rust 默认会：

1. **栈展开（Unwinding）**：
   - 从 panic 的地方开始
   - 向上遍历调用栈
   - 每个函数的局部变量会被清理（调用 `drop`）
   - 类似 C++ 的异常展开

2. **或者直接中止（Abort）**：
   - 不清理，直接停止程序
   - 由操作系统来清理资源
   - 二进制文件更小

**配置 panic 行为**：

在 `Cargo.toml` 中：

```toml
[profile.release]
panic = 'abort'  # 在 release 模式下直接中止（不展开）
```

### 7.2.4 使用 `BACKTRACE` 调试

当程序 panic 时，可以设置 `RUST_BACKTRACE` 环境变量来查看调用栈。

**Linux/macOS**：

```bash
RUST_BACKTRACE=1 cargo run
```

**Windows（PowerShell）**：

```powershell
$env:RUST_BACKTRACE=1
cargo run
```

**输出示例**：

```
thread 'main' panicked at 'index out of bounds: the len is 5 but the index is 10', src/main.rs:4:5
stack backtrace:
   0: rust_begin_unwind
   1: core::panicking::panic_fmt
   2: core::panicking::panic_bounds_check
   3: main
```

---

## 7.3 可恢复错误：`Result<T, E>`

### 7.3.1 `Result` 枚举

**`Result`** 是 Rust 标准库定义的枚举：

```rust
enum Result<T, E> {
    Ok(T),   // 操作成功（包裹成功值）
    Err(E),  // 操作失败（包裹错误值）
}
```

**使用 `Result`**：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt");  // 返回 Result<File, io::Error>
    
    match f {
        Ok(file) => println!("文件打开成功: {:?}", file),
        Err(error) => println!("打开文件失败: {:?}", error),
    }
}
```

### 7.3.2 使用 `match` 处理 `Result`

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt");
    
    let f = match f {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("创建文件失败: {:?}", e),
            },
            other_error => panic!("打开文件失败: {:?}", other_error),
        },
    };
}
```

**说明**：
- 如果文件不存在（`ErrorKind::NotFound`），尝试创建
- 如果其他错误，直接 panic

### 7.3.3 使用 `unwrap()` 和 `expect()`

如果**确定** `Result` 是 `Ok`，可以使用 `unwrap()` 或 `expect()`。

**`unwrap()`**：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt").unwrap();  // 如果是 Err，直接 panic
}
```

**`expect()`**（推荐，可以提供更好的错误信息）：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt")
        .expect("无法打开 hello.txt 文件");  // 如果是 Err，panic 并打印自定义消息
}
```

**输出（如果文件不存在）**：

```
thread 'main' panicked at '无法打开 hello.txt 文件: Os { code: 2, kind: NotFound, message: "No such file or directory" }', src/main.rs:5:37
```

### 7.3.4 使用 `?` 运算符（错误传播）

**`?` 运算符**是处理 `Result` 的简写。

**不使用 `?` 运算符**：

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let f = File::open("hello.txt");
    
    let mut f = match f {
        Ok(file) => file,
        Err(e) => return Err(e),  // ← 如果错误，提前返回
    };
    
    let mut s = String::new();
    
    match f.read_to_string(&mut s) {
        Ok(_) => Ok(s),
        Err(e) => Err(e),
    }
}
```

**使用 `?` 运算符（更简洁）**：

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut f = File::open("hello.txt")?;  // ← 如果 Err，提前返回
    let mut s = String::new();
    f.read_to_string(&mut s)?;  // ← 如果 Err，提前返回
    Ok(s)
}
```

**更简洁的写法（链式调用）**：

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut s = String::new();
    File::open("hello.txt")?.read_to_string(&mut s)?;
    Ok(s)
}
```

**甚至更简洁（使用标准库函数）**：

```rust
use std::fs;
use std::io;

fn read_username_from_file() -> Result<String, io::Error> {
    fs::read_to_string("hello.txt")  // ← 标准库已经有这个函数了！
}
```

### 7.3.5 `?` 运算符的原理

**`?` 运算符做了什么？**

```rust
// 这行代码：
let mut f = File::open("hello.txt")?;

// 展开后等同于：
let mut f = match File::open("hello.txt") {
    Ok(file) => file,
    Err(e) => return Err(e),
};
```

**`?` 运算符只能用于返回 `Result` 的函数**：

```rust
use std::fs::File;

// ❌ 错误：main 函数返回 ()，不是 Result
fn main() {
    let f = File::open("hello.txt")?;  // 编译错误！
}
```

**✅ 正确做法**：让 `main` 返回 `Result`：

```rust
use std::error::Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
    let f = File::open("hello.txt")?;  // ✅ 正确
    Ok(())
}
```

**说明**：`Box<dyn Error>` 是** trait 对象**，表示"任何类型的错误"。

---

## 7.4 自定义错误类型

### 7.4.1 为什么需要自定义错误类型？

当你的函数可能返回多种错误时，使用标准库的 `io::Error` 不够灵活。

**解决方案**：定义自己的错误类型。

### 7.4.2 创建自定义错误类型

**方法1：使用枚举**

```rust
#[derive(Debug)]
enum MyError {
    NotFound(String),
    PermissionDenied(String),
    Other(String),
}

// 实现 std::fmt::Display trait（用于打印）
impl std::fmt::Display for MyError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            MyError::NotFound(msg) => write!(f, "未找到: {}", msg),
            MyError::PermissionDenied(msg) => write!(f, "权限拒绝: {}", msg),
            MyError::Other(msg) => write!(f, "其他错误: {}", msg),
        }
    }
}

// 实现 std::error::Error trait
impl std::error::Error for MyError {}

// 使用自定义错误类型
fn my_function() -> Result<(), MyError> {
    // ...
    Err(MyError::NotFound("文件不存在".to_string()))
}
```

**方法2：使用 `thiserror` crate（推荐）**

在 `Cargo.toml` 中添加：

```toml
[dependencies]
thiserror = "1.0"
```

使用 `thiserror` 简化自定义错误类型：

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum MyError {
    #[error("未找到: {0}")]
    NotFound(String),
    
    #[error("权限拒绝: {0}")]
    PermissionDenied(String),
    
    #[error("IO 错误: {0}")]
    Io(#[from] std::io::Error),  // ← 自动实现 From<std::io::Error>
}

// 现在，std::io::Error 会自动转换为 MyError::Io
fn my_function() -> Result<(), MyError> {
    let _f = std::fs::File::open("hello.txt")?;  // ← std::io::Error 自动转换
    Ok(())
}
```

### 7.4.3 使用 `anyhow` crate 简化错误处理（推荐）

如果你不想定义自定义错误类型，可以使用 `anyhow`。

在 `Cargo.toml` 中添加：

```toml
[dependencies]
anyhow = "1.0"
```

使用 `anyhow`：

```rust
use anyhow::{Context, Result};

fn main() -> Result<()> {
    // anyhow::Result<T> 是 Result<T, anyhow::Error> 的别名
    
    let content = std::fs::read_to_string("hello.txt")
        .with_context(|| "无法读取 hello.txt")?;  // ← 添加上下文信息
    
    println!("文件内容: {}", content);
    Ok(())
}
```

**`anyhow` 的优点**：
- 不需要定义自定义错误类型
- 自动链式错误上下文
- 错误信息非常清晰

---

## 7.5 最佳实践

### 7.5.1 什么时候使用 `panic!`？

**使用 `panic!` 的场景**：

```rust
// 1. 示例、原型代码
fn prototype() {
    let f = File::open("hello.txt").unwrap();  // 原型代码，不想处理错误
}

// 2. 测试
#[test]
fn test_something() {
    let result = do_something();
    assert_eq!(result, 42);  // 如果失败，直接 panic
}

// 3. 你确定不会失败的情况
fn divide(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("除数不能为 0");  // 你已经验证过输入
    }
    a / b
}
```

**不使用 `panic!` 的场景**：

```rust
// ❌ 不好：使用 panic! 处理可恢复错误
fn read_file(filename: &str) -> String {
    let mut file = File::open(filename).unwrap();  // 如果文件不存在，程序崩溃
    let mut contents = String::new();
    file.read_to_string(&mut contents).unwrap();
    contents
}

// ✅ 好：使用 Result 处理可恢复错误
fn read_file(filename: &str) -> Result<String, io::Error> {
    let mut file = File::open(filename)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

### 7.5.2 使用 `Result` 的场景

**使用 `Result` 的场景**：

1. **文件操作**：文件可能不存在
2. **网络请求**：网络可能超时
3. **用户输入**：输入可能无效
4. **解析操作**：字符串可能不合法

```rust
// 示例：解析用户输入
fn parse_age(input: &str) -> Result<u8, String> {
    match input.trim().parse::<u8>() {
        Ok(age) => {
            if age <= 120 {
                Ok(age)
            } else {
                Err("年龄不能超过 120".to_string())
            }
        },
        Err(_) => Err("无效的年龄".to_string()),
    }
}

fn main() {
    let input = "30";
    
    match parse_age(input) {
        Ok(age) => println!("年龄: {}", age),
        Err(err) => println!("错误: {}", err),
    }
}
```

### 7.5.3 指导原则

**指导原则**：

1. **如果函数可能失败，返回 `Result`**
2. **如果失败是灾难性的，使用 `panic!`**
3. **使用 `?` 运算符简化错误传播**
4. **提供有用的错误信息**
5. **使用 `thiserror` 或 `anyhow` 简化错误处理**

---

## 7.6 实战练习：文件处理工具

让我们应用本章学到的知识，编写一个文件处理工具。

### 7.6.1 需求分析

**功能需求**：
1. 读取文件内容
2. 统计文件行数、单词数、字符数
3. 支持多个文件
4. 良好的错误处理

**使用示例**：

```bash
# 统计单个文件
file_stats hello.txt

# 统计多个文件
file_stats file1.txt file2.txt
```

### 7.6.2 实现代码

```rust
use std::env;
use std::fs;
use std::io;
use std::process;

fn main() {
    let args: Vec<String> = env::args().collect();
    
    if args.len() < 2 {
        eprintln!("用法: {} <文件> [文件2] [文件3] ...", args[0]);
        process::exit(1);
    }
    
    for filename in &args[1..] {
        match file_stats(filename) {
            Ok((lines, words, chars)) => {
                println!("{}: {} 行, {} 单词, {} 字符", filename, lines, words, chars);
            },
            Err(err) => {
                eprintln!("错误: 无法处理文件 '{}': {}", filename, err);
            },
        }
    }
}

/// 统计文件的行数、单词数、字符数
fn file_stats(filename: &str) -> Result<(usize, usize, usize), io::Error> {
    // 读取文件内容
    let contents = fs::read_to_string(filename)?;  // 使用 ? 运算符
    
    // 统计行数
    let lines = contents.lines().count();
    
    // 统计单词数
    let words = contents
        .split_whitespace()
        .count();
    
    // 统计字符数（包括换行符）
    let chars = contents.chars().count();
    
    Ok((lines, words, chars))
}
```

### 7.6.3 使用 `anyhow` 改进

在 `Cargo.toml` 中添加：

```toml
[dependencies]
anyhow = "1.0"
```

使用 `anyhow` 重写：

```rust
use anyhow::{Context, Result};
use std::env;
use std::fs;

fn main() -> Result<()> {
    let args: Vec<String> = env::args().collect();
    
    if args.len() < 2 {
        eprintln!("用法: {} <文件> [文件2] [文件3] ...", args[0]);
        std::process::exit(1);
    }
    
    for filename in &args[1..] {
        match file_stats(filename) {
            Ok((lines, words, chars)) => {
                println!("{}: {} 行, {} 单词, {} 字符", filename, lines, words, chars);
            },
            Err(err) => {
                eprintln!("错误: 无法处理文件 '{}': {}", filename, err);
            },
        }
    }
    
    Ok(())
}

/// 统计文件的行数、单词数、字符数
fn file_stats(filename: &str) -> Result<(usize, usize, usize)> {
    // 读取文件内容（添加上下文信息）
    let contents = fs::read_to_string(filename)
        .with_context(|| format!("无法读取文件 '{}'", filename))?;
    
    // 统计行数
    let lines = contents.lines().count();
    
    // 统计单词数
    let words = contents
        .split_whitespace()
        .count();
    
    // 统计字符数
    let chars = contents.chars().count();
    
    Ok((lines, words, chars))
}
```

### 7.6.4 练习任务

**任务1**：扩展文件处理工具，支持以下功能：
- 递归统计目录下的所有文件
- 输出汇总统计（所有文件的总行数、总单词数、总字符数）

**任务2**：添加错误处理，当文件不存在时，提示用户创建新文件。

**任务3**：使用 `structopt` 或 `clap` crate 解析命令行参数（支持 `--help`、`--version` 等）。

---

## 7.7 本章小结

在本章中，我们学习了 Rust 的错误处理：

1. **两种错误**：可恢复错误（`Result`）和不可恢复错误（`panic!`）
2. **`panic!` 宏**：用于不可恢复错误，程序会崩溃
3. **`Result<T, E>` 枚举**：用于可恢复错误
4. **`?` 运算符**：简化错误传播
5. **自定义错误类型**：使用枚举或 `thiserror` crate
6. **`anyhow` crate**：简化错误处理
7. **最佳实践**：什么时候使用 `panic!`，什么时候使用 `Result`
8. **实战练习**：文件处理工具

**关键要点**：
- Rust 强制你处理可能的错误（通过 `Result`）
- `?` 运算符可以大大简化错误传播代码
- 使用 `thiserror` 定义自定义错误类型
- 使用 `anyhow` 快速原型开发

**下一步**：
在下一章中，我们将学习**泛型与 Trait**，这是 Rust 最强大的特性之一。

---

## 7.8 练习题

### 练习 1：预测输出

以下代码的输出是什么？如果有错误，说明原因。

```rust
fn main() {
    let result: Result<i32, &str> = Ok(5);
    let value = result.unwrap();
    println!("{}", value);
}
```

### 练习 2：错误处理

编写一个函数，接受字符串，尝试解析为 `i32`，如果失败返回自定义错误。

**函数签名**：

```rust
fn parse_number(input: &str) -> Result<i32, String> {
    // 你的代码
}
```

### 练习 3：`?` 运算符

修复以下代码，使其编译通过：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt")?;
    println!("文件打开成功");
}
```

### 练习 4：自定义错误类型

定义一个自定义错误类型，包含以下变体：
- `InvalidInput`（无效输入）
- `IoError`（IO 错误）
- `ParseError`（解析错误）

实现 `std::fmt::Display` 和 `std::error::Error` trait。

---

## 7.9 扩展阅读

- [Rust Book: Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
- [Rust By Example: Error Handling](https://doc.rust-lang.org/rust-by-example/error.html)
- [thiserror crate](https://docs.rs/thiserror/latest/thiserror/)
- [anyhow crate](https://docs.rs/anyhow/latest/anyhow/)

---

**下一章 →** [第8章：泛型与 Trait](../part2/08-generics-traits.md)
