# 第5章：包、Crate 与模块系统

> "模块系统让你能够组织代码，控制封装和隐私。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 理解包（Package）与 Crate 的概念
- 使用模块（Module）组织代码
- 掌握路径（Path）和 `use` 关键字
- 控制封装性（pub）
- 使用外部 Crate
- 完成实战：构建第一个库 Crate

---

## 5.1 包与 Crate 的概念

### 5.1.1 什么是 Crate？

**Crate** 是 Rust 的**编译单元**。每个 Crate 会产生一个**二进制可执行文件**或**库**。

**两种 Crate**：
- **二进制 Crate**（Binary Crate）：生成可执行文件（必须有 `main` 函数）
- **库 Crate**（Library Crate）：生成库（供其他项目使用，没有 `main` 函数）

### 5.1.2 什么是包（Package）？

**包（Package）** 是**一个或多个 Crate 的集合**，提供一组功能。一个包包含：
- 一个 `Cargo.toml` 文件（描述如何构建这些 Crates）
- 最多**一个**库 Crate
- 任意数量的**二进制 Crate**

### 5.1.3 使用 Cargo 创建包

```bash
# 创建二进制包（默认）
cargo new my_project
# 生成：
# my_project/
# ├── Cargo.toml
# └── src/
#     └── main.rs  ← 二进制 crate 的根文件

# 创建库包
cargo new my_library --lib
# 生成：
# my_library/
# ├── Cargo.toml
# └── src/
#     └── lib.rs  ← 库 crate 的根文件
```

### 5.1.4 Crate 根文件（Crate Root）

**Crate 根文件**是 Rust 编译器开始的地方。

- **二进制 Crate**：`src/main.rs`
- **库 Crate**：`src/lib.rs`

**示例**：`src/main.rs` 内容：

```rust
fn main() {
    println!("Hello, world!");
}
```

这就是一个最简单的 Crate（名为 `my_project`）。

### 5.1.5 一个包包含多个二进制 Crate

你可以在 `src/bin` 目录下放置多个二进制 Crate：

```
my_project/
├── Cargo.toml
└── src/
    ├── main.rs        ← 默认二进制 crate
    └── bin/          ← 其他二进制 crates
        ├── another.rs
        └── third.rs
```

运行特定二进制 Crate：

```bash
cargo run --bin another
```

---

## 5.2 模块系统与路径

当你的项目变大时，需要将代码分割成多个文件和组织成模块。

### 5.2.1 定义模块

使用 `mod` 关键字定义模块。

**在 `src/lib.rs` 中定义模块**：

```rust
// src/lib.rs

mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}
        fn seat_at_table() {}
    }
    
    mod serving {
        fn take_order() {}
        fn serve_order() {}
        fn take_payment() {}
    }
}
```

**模块树（Module Tree）**：

```
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

### 5.2.2 路径（Paths）

为了调用模块中的函数，你需要知道**路径**。

**路径的两种形式**：
1. **绝对路径（Absolute Path）**：从 crate 根开始（使用 `crate::`）
2. **相对路径（Relative Path）**：从当前模块开始（使用 `self`、`super` 或标识符）

**示例**：

```rust
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {
            println!("添加到等待列表");
        }
    }
}

pub fn eat_at_restaurant() {
    // 绝对路径
    crate::front_of_house::hosting::add_to_waitlist();
    
    // 相对路径
    front_of_house::hosting::add_to_waitlist();
}
```

### 5.2.3 编译错误：私有性（Privacy）

如果你尝试编译上述代码，会得到错误：

```
error[E0603]: function `add_to_waitlist` is private
```

**原因**：Rust 默认**所有项（函数、结构体、枚举等）都是私有的**！

### 5.2.4 使用 `pub` 使项公开

使用 `pub` 关键字使项公开。

```rust
mod front_of_house {
    pub mod hosting {  // ← 模块设为公开
        pub fn add_to_waitlist() {  // ← 函数设为公开
            println!("添加到等待列表");
        }
    }
}

pub fn eat_at_restaurant() {
    // 现在可以调用了
    crate::front_of_house::hosting::add_to_waitlist();
}
```

**封装性规则**：
- 如果你不想让外部代码知道某个实现细节，就保持私有
- 如果你想要外部代码能够调用或访问，就设为 `pub`

### 5.2.5 `super` 关键字

使用 `super` 访问父模块中的项（类似文件系统中的 `..`）。

```rust
mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::deliver_order();  // ← 调用父模块的函数
    }
    
    fn cook_order() {}
}

fn deliver_order() {
    println!("送餐");
}
```

### 5.2.6 将模块分割到不同文件

当模块变大时，可以将其分割到单独的文件中。

**原始结构**（所有代码在 `src/lib.rs`）：

```rust
// src/lib.rs
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}
```

**重构**：将 `hosting` 模块放到单独的文件。

**步骤1**：创建 `src/front_of_house/hosting.rs`

```rust
// src/front_of_house/hosting.rs

pub fn add_to_waitlist() {
    println!("添加到等待列表");
}
```

**步骤2**：在 `src/front_of_house.rs` 中声明模块

```rust
// src/front_of_house.rs

pub mod hosting;  // ← 声明 hosting 模块（Rust 会查找 hosting.rs 或 hosting/mod.rs）
```

**步骤3**：在 `src/lib.rs` 中声明 `front_of_house` 模块

```rust
// src/lib.rs

pub mod front_of_house;  // ← Rust 会查找 front_of_house.rs 或 front_of_house/mod.rs
```

**文件结构**：

```
src/
├── lib.rs
└── front_of_house/
    ├── mod.rs  （Rust 2018 之后推荐直接使用模块名作为文件名，不再使用 `mod.rs`）
    └── hosting.rs
```

**Rust 2018 之后的模块文件规则**：

- **传统方式**（Rust 2015）：使用 `mod.rs`
  ```
  front_of_house/
  ├── mod.rs
  └── hosting.rs
  ```

- **新方式**（Rust 2018+）：直接使用模块名作为文件名
  ```
  front_of_house/
  ├── hosting.rs
  └── other_module.rs
  ```
  并在 `src/front_of_house.rs` 中声明子模块。

---

## 5.3 使用 `use` 关键字

使用**绝对路径**或**相对路径**调用函数会很冗长。可以使用 `use` 关键字将路径引入作用域。

### 5.3.1 基本用法

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("添加到等待列表");
        }
    }
}

use crate::front_of_house::hosting;  // ← 引入 hosting 模块

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();  // ← 现在可以直接使用 hosting::
}
```

### 5.3.2 `use` 与函数：`use ... as`

```rust
use std::fmt;
use std::io;

fn function1() -> fmt::Result {
    // ...
}

fn function2() -> io::Result<()> {
    // ...
}
```

**使用 `as` 重命名**：

```rust
use std::fmt::Result;
use std::io::Result as IoResult;  // ← 重命名

fn function1() -> Result {
    // ...
}

fn function2() -> IoResult<()> {  // ← 使用新名字
    // ...
}
```

### 5.3.3 重新导出（Re-exporting）

使用 `pub use` 不仅将项引入当前作用域，还使其对外部代码可用。

```rust
// src/lib.rs

mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {
            println!("添加到等待列表");
        }
    }
}

pub use crate::front_of_house::hosting;  // ← 重新导出

// 现在外部代码可以：
// use my_library::hosting;
// hosting::add_to_waitlist();
```

**用途**：提供友好的公共 API，同时隐藏内部实现结构。

### 5.3.4 使用外部包（External Packages）

在 `Cargo.toml` 中添加依赖：

```toml
[dependencies]
rand = "0.8"
```

然后在代码中使用 `use` 引入：

```rust
use rand::Rng;

fn main() {
    let mut rng = rand::thread_rng();
    let n: u8 = rng.gen_range(0..10);
    println!("随机数: {}", n);
}
```

### 5.3.5 嵌套路径

如果 `use` 多个相同前缀的路径，可以使用嵌套路径。

```rust
// 冗长
use std::cmp::Ordering;
use std::fmt;

// 简洁（使用嵌套）
use std::{cmp::Ordering, fmt};

// 更简洁（如果有一个共同前缀）
use std::io;
use std::io::Write;

// 可以写成：
use std::io::{self, Write};  // ← self 表示 std::io 本身
```

---

## 5.4 使用外部 Crate

### 5.4.1 添加依赖

在 `Cargo.toml` 的 `[dependencies]` 部分添加：

```toml
[dependencies]
rand = "0.8"          # 兼容 0.8.x
serde = "1.0"         # 兼容 1.0.x
serde_json = "1.0"
```

### 5.4.2 使用 `cargo doc --open` 查看文档

```bash
# 生成并打开所有依赖的文档
cargo doc --open
```

### 5.4.3 常用外部 Crate

| Crate | 用途 |
|-------|------|
| `rand` | 随机数生成 |
| `serde` | 序列化和反序列化 |
| `serde_json` | JSON 支持 |
| `chrono` | 日期和时间 |
| `reqwest` | HTTP 客户端 |
| `tokio` | 异步运行时 |
| `clap` | 命令行参数解析 |

### 5.4.4 示例：使用 `rand` Crate

```rust
use rand::Rng;

fn main() {
    // 生成随机整数
    let secret_number = rand::thread_rng().gen_range(1..101);
    println!("秘密数字: {}", secret_number);
    
    // 生成随机浮点数
    let float: f64 = rand::thread_rng().gen();
    println!("随机浮点数: {}", float);
}
```

**运行**：

```bash
# 首先添加依赖
cargo add rand

# 编译并运行
cargo run
```

---

## 5.5 实战：构建第一个库 Crate

让我们构建一个实用的库 Crate：**温度转换库**。

### 5.5.1 创建库 Crate

```bash
cargo new temperature_converter --lib
cd temperature_converter
```

### 5.5.2 设计 API

我们的库提供以下功能：

```rust
pub fn celsius_to_fahrenheit(c: f64) -> f64;
pub fn fahrenheit_to_celsius(f: f64) -> f64;
pub fn celsius_to_kelvin(c: f64) -> f64;
pub fn kelvin_to_celsius(k: f64) -> f64;
pub fn fahrenheit_to_kelvin(f: f64) -> f64;
pub fn kelvin_to_fahrenheit(k: f64) -> f64;
```

### 5.5.3 实现库

**`src/lib.rs`**：

```rust
//! 温度转换库
//! 
//! 提供摄氏、华氏、开尔文之间的转换函数。

/// 摄氏度转华氏度
/// 
/// # 示例
/// ```
/// let f = temperature_converter::celsius_to_fahrenheit(0.0);
/// assert_eq!(f, 32.0);
/// ```
pub fn celsius_to_fahrenheit(celsius: f64) -> f64 {
    celsius * 9.0 / 5.0 + 32.0
}

/// 华氏度转摄氏度
pub fn fahrenheit_to_celsius(fahrenheit: f64) -> f64 {
    (fahrenheit - 32.0) * 5.0 / 9.0
}

/// 摄氏度转开尔文
pub fn celsius_to_kelvin(celsius: f64) -> f64 {
    celsius + 273.15
}

/// 开尔文转摄氏度
pub fn kelvin_to_celsius(kelvin: f64) -> f64 {
    kelvin - 273.15
}

/// 华氏度转开尔文
pub fn fahrenheit_to_kelvin(fahrenheit: f64) -> f64 {
    celsius_to_kelvin(fahrenheit_to_celsius(fahrenheit))
}

/// 开尔文转华氏度
pub fn kelvin_to_fahrenheit(kelvin: f64) -> f64 {
    celsius_to_fahrenheit(kelvin_to_celsius(kelvin))
}

// 私有函数（不导出）
fn private_helper() {
    // 辅助函数（外部无法访问）
}
```

### 5.5.4 添加测试

```rust
// src/lib.rs（继续）

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_celsius_to_fahrenheit() {
        let result = celsius_to_fahrenheit(0.0);
        assert_eq!(result, 32.0);
    }

    #[test]
    fn test_fahrenheit_to_celsius() {
        let result = fahrenheit_to_celsius(32.0);
        assert_eq!(result, 0.0);
    }

    #[test]
    fn test_celsius_to_kelvin() {
        let result = celsius_to_kelvin(0.0);
        assert_eq!(result, 273.15);
    }
}
```

**运行测试**：

```bash
cargo test
```

### 5.5.5 使用我们的库

**创建二进制 Crate 来使用库**：

```bash
cargo new temperature_cli
cd temperature_cli
```

**修改 `Cargo.toml`**：

```toml
[dependencies]
temperature_converter = { path = "../temperature_converter" }
```

**`src/main.rs`**：

```rust
use temperature_converter::*;
use std::io;

fn main() {
    println!("=== 温度转换器 ===");
    println!("1. 摄氏度转华氏度");
    println!("2. 华氏度转摄氏度");
    println!("3. 摄氏度转开尔文");
    
    let mut choice = String::new();
    io::stdin().read_line(&mut choice).expect("读取失败");
    
    let choice: u32 = choice.trim().parse().expect("请输入数字");
    
    match choice {
        1 => convert_c_to_f(),
        2 => convert_f_to_c(),
        3 => convert_c_to_k(),
        _ => println!("无效选择"),
    }
}

fn convert_c_to_f() {
    println!("请输入摄氏度：");
    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("读取失败");
    
    let celsius: f64 = input.trim().parse().expect("请输入数字");
    let fahrenheit = celsius_to_fahrenheit(celsius);
    
    println!("{}°C = {}°F", celsius, fahrenheit);
}

fn convert_f_to_c() {
    println!("请输入华氏度：");
    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("读取失败");
    
    let fahrenheit: f64 = input.trim().parse().expect("请输入数字");
    let celsius = fahrenheit_to_celsius(fahrenheit);
    
    println!("{}°F = {}°C", fahrenheit, celsius);
}

fn convert_c_to_k() {
    println!("请输入摄氏度：");
    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("读取失败");
    
    let celsius: f64 = input.trim().parse().expect("请输入数字");
    let kelvin = celsius_to_kelvin(celsius);
    
    println!("{}°C = {}K", celsius, kelvin);
}
```

### 5.5.6 发布到 crates.io

**步骤1**：登录 crates.io

```bash
cargo login
```

**步骤2**：确保 `Cargo.toml` 包含必要元数据

```toml
[package]
name = "temperature_converter"
version = "0.1.0"
edition = "2021"
description = "温度转换库：提供摄氏、华氏、开尔文之间的转换函数"
license = "MIT"
repository = "https://github.com/你的用户名/temperature_converter"

[dependencies]
```

**步骤3**：发布

```bash
cargo publish
```

---

## 5.6 本章小结

在本章中，我们学习了 Rust 的模块系统：

1. **包与 Crate**：包是一个或多个 Crate 的集合；Crate 是编译单元
2. **模块系统**：使用 `mod` 定义模块，组织代码
3. **路径**：绝对路径（`crate::`）和相对路径（`self`、`super`）
4. **封装性**：默认私有，使用 `pub` 使项公开
5. **`use` 关键字**：将路径引入作用域
6. **外部 Crate**：在 `Cargo.toml` 中添加依赖
7. **实战**：构建并测试温度转换库

**关键要点**：
- 模块系统让你能够组织代码并控制封装
- 路径用于查找项（类似文件系统路径）
- `use` 可以简化路径的使用
- 将代码分割成多个文件，提高可维护性

**下一步**：
恭喜你完成了第一部分！现在你应该对 Rust 的基础有了扎实的理解。在第二部分中，我们将学习集合类型、错误处理、泛型和 trait，进一步提升你的 Rust 技能。

---

## 5.7 练习题

### 练习 1：模块组织

创建一个库 Crate，包含以下功能：
- `math` 模块：提供加减乘除函数
- `string` 模块：提供字符串处理函数

将每个模块放到单独的文件中。

### 练习 2：使用外部 Crate

创建一个二进制项目，使用 `rand` Crate 生成随机数，并猜数字游戏。

### 练习 3：`use` 与路径

以下代码有什么问题？如何修复？

```rust
mod my_module {
    fn my_function() {
        println!("Hello");
    }
}

fn main() {
    my_module::my_function();
}
```

### 练习 4：重新导出

修改练习 1 中的库，使用 `pub use` 重新导出 `math` 和 `string` 模块，使外部代码可以更方便地使用。

---

## 5.8 扩展阅读

- [Rust Book: Packages and Crates](https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html)
- [Rust Book: Defining Modules](https://doc.rust-lang.org/book/ch07-02-defining-modules-to-control-scope-and-privacy.html)
- [Rust By Example: Modules](https://doc.rust-lang.org/rust-by-example/mod.html)

---

**第一部分完成！** 🎉

**下一步 →** [第6章：集合数据类型](../part2/06-collections.md)（第二部分开始）
