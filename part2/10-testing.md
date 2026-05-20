# 第10章：自动化测试

> "测试是确保代码按预期运行的重要手段。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 编写**单元测试**和**集成测试**
- 使用 `assert!`、`assert_eq!`、`assert_ne!` 宏
- 使用 `#[should_panic]` 测试 panic 情况
- 将测试结果作为 `Result<T, E>` 返回
- 控制测试运行（并行、显示输出）
- 掌握测试驱动开发（TDD）实践

---

## 10.1 编写测试

### 10.1.1 测试函数结构

Rust 的测试是**函数**，使用以下属性标注：
- `#[test]`：标记函数为测试函数
- `#[cfg(test)]`：标记测试模块（只在 `cargo test` 时编译）

**基本结构**：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() {
        assert_eq!(2 + 2, 4);
    }
}
```

### 10.1.2 创建测试

使用 `cargo new` 创建项目时，Rust 会自动生成测试模块。

**创建项目**：

```bash
cargo new adder
cd adder
```

**生成的 `src/lib.rs`**：

```rust
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(add(2, 2), 4);
    }
}
```

### 10.1.3 运行测试

使用 `cargo test` 运行所有测试：

```bash
cargo test
```

**输出示例**：

```
running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

### 10.1.4 测试失败

当断言失败时，测试会**panic**。

**示例**：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_fails() {
        assert_eq!(2 + 2, 5);  // ❌ 失败
    }
}
```

**输出**：

```
running 1 test
test tests::it_fails ... FAILED

failures:

---- tests::it_fails stdout ----
thread 'tests::it_fails' panicked at 'assertion failed: `(left == right)`
  left: `4`,
 right: `5`', src/lib.rs:15:9
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

---

## 10.2 断言（Assertions）

### 10.2.1 `assert!` 宏

`assert!` 检查**布尔条件**是否为真。

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn larger_can_hold_smailer() {
        let larger = Rectangle { width: 8, height: 7 };
        let smaller = Rectangle { width: 5, height: 1 };
        
        assert!(larger.can_hold(&smaller));  // 必须为 true
    }
}
```

**如果条件为 false**，测试会 panic 并打印错误信息。

### 10.2.2 `assert_eq!` 和 `assert_ne!` 宏

**`assert_eq!`**：检查两个值是否**相等**。
**`assert_ne!`**：检查两个值是否**不相等**。

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() {
        assert_eq!(2 + 2, 4);  // 相等
        assert_ne!(2 + 2, 5);  // 不相等
    }
}
```

**自定义错误信息**：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn greeting_contains_name() {
        let result = greeting("Carol");
        assert!(
            result.contains(" Carol"),
            "Greeting did not contain name, value was `{}`",  // ← 自定义错误信息
            result
        );
    }
}
```

---

## 10.3 测试 Panic：`#[should_panic]`

### 10.3.1 测试是否发生 Panic

使用 `#[should_panic]` 属性测试代码是否**按预期 panic**。

```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {}.", value);
        }
        
        Guess { value }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic]
    fn greater_than_100() {
        Guess::new(200);  // 应该 panic
    }
}
```

### 10.3.2 精确匹配 Panic 消息

使用 `expected` 参数精确匹配 panic 消息：

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic(expected = "Guess value must be between 1 and 100")]  // ← 匹配部分消息
    fn greater_than_100() {
        Guess::new(200);
    }
}
```

---

## 10.4 将 `Result` 作为测试结果

### 10.4.1 使用 `Result<T, E>` 作为返回类型

测试函数可以返回 `Result<T, E>`，这样你可以使用 `?` 运算符。

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() -> Result<(), String> {
        let result = 2 + 2;
        
        if result == 4 {
            Ok(())  // 测试通过
        } else {
            Err(String::from("two plus two does not equal four"))  // 测试失败
        }
    }
}
```

**限制**：
- 返回 `Result` 的测试**不能使用** `#[should_panic]`。

---

## 10.5 控制测试运行

### 10.5.1 并行运行测试

默认情况下，`cargo test` 会**并行运行**所有测试。

**为什么可以并行？**
- 测试之间**不互相依赖**
- 测试**不共享状态**（如文件、环境变量）

### 10.5.2 顺序运行测试

如果测试需要共享状态，可以使用 `--test-threads` 参数：

```bash
cargo test -- --test-threads=1
```

### 10.5.3 显示标准输出

默认情况下，Rust 会**隐藏**测试中的 `println!` 输出。

**显示输出**：使用 `--show-output` 参数：

```bash
cargo test -- --show-output
```

### 10.5.4 按名称运行测试

**运行单个测试**：

```bash
cargo test it_works  # 运行名称包含 "it_works" 的测试
```

**运行多个测试（使用过滤）**：

```bash
cargo test add  # 运行所有名称包含 "add" 的测试
```

### 10.5.5 忽略测试

使用 `#[ignore]` 属性忽略耗时测试：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn expensive_test() {
        // 耗时测试...
    }
    
    #[test]
    #[ignore]
    fn very_expensive_test() {
        // 非常耗时的测试...
    }
}
```

**运行被忽略的测试**：

```bash
cargo test -- --ignored
```

---

## 10.6 测试组织

Rust 将测试分为两大类：
1. **单元测试（Unit Tests）**：测试小片段代码（如函数）
2. **集成测试（Integration Tests）**：测试库的**公共 API**

### 10.6.1 单元测试

**位置**：放在 `src` 目录下，与源代码在同一个文件中。

**约定**：创建 `#[cfg(test)] mod tests` 模块。

**示例**：

```rust
// src/lib.rs

pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;  // 导入父模块的所有项

    #[test]
    fn it_works() {
        assert_eq!(add(2, 2), 4);
    }
}
```

**为什么可以测试私有函数？**
- Rust 的**单元测试**可以访问私有函数（因为它们在同一个模块中）。

```rust
// src/lib.rs

fn private_function() -> bool {
    true
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_private_function() {
        assert!(private_function());  // ✅ 可以测试私有函数
    }
}
```

### 10.6.2 集成测试

**位置**：放在 `tests` 目录下（与 `src` 同级）。

**示例**：

```bash
my_project/
├── Cargo.toml
├── src/
│   └── lib.rs
└── tests/              ← 集成测试目录
    └── integration_test.rs
```

**`tests/integration_test.rs`**：

```rust
use my_project::add;  // ← 只能使用公共 API

#[test]
fn it_adds_two_and_two() {
    assert_eq!(add(2, 2), 4);
}
```

**运行集成测试**：

```bash
cargo test  # 会运行单元测试和集成测试
```

### 10.6.3 共享集成测试代码

如果多个集成测试需要共享代码，可以创建 `tests/common/mod.rs`。

**目录结构**：

```
tests/
├── common/
│   └── mod.rs   ← 共享代码
├── test1.rs
└── test2.rs
```

**`tests/common/mod.rs`**：

```rust
pub fn setup() {
    // 共享的 setup 代码...
}
```

**在测试中使用**：

```rust
// tests/test1.rs
mod common;  // ← 引入共享模块

#[test]
fn test1() {
    common::setup();
    // 测试...
}
```

---

## 10.7 实战：为温度转换库添加测试

让我们为第5章创建的温度转换库添加完整的测试。

### 10.7.1 更新 `src/lib.rs`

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

    #[test]
    fn test_kelvin_to_celsius() {
        let result = kelvin_to_celsius(273.15);
        assert_eq!(result, 0.0);
    }

    #[test]
    fn test_fahrenheit_to_kelvin() {
        let result = fahrenheit_to_kelvin(32.0);
        assert_eq!(result, 273.15);
    }

    #[test]
    fn test_kelvin_to_fahrenheit() {
        let result = kelvin_to_fahrenheit(273.15);
        assert_eq!(result, 32.0);
    }

    #[test]
    fn test_conversion_consistency() {
        // 转换应该是一致的
        let c = 100.0;
        let f = celsius_to_fahrenheit(c);
        let c_back = fahrenheit_to_celsius(f);
        assert_eq!(c, c_back);
    }
}
```

### 10.7.2 运行测试

```bash
cargo test
```

**输出**：

```
running 7 tests
test tests::test_celsius_to_fahrenheit ... ok
test tests::test_fahrenheit_to_celsius ... ok
test tests::test_celsius_to_kelvin ... ok
test tests::test_kelvin_to_celsius ... ok
test tests::test_fahrenheit_to_kelvin ... ok
test tests::test_kelvin_to_fahrenheit ... ok
test tests::test_conversion_consistency ... ok

test result: ok. 7 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

### 10.7.3 使用 `cargo doc` 生成文档

```bash
cargo doc --open
```

**文档测试**：
- Rust 会自动测试文档中的代码示例（```` ``` ```` 块）。
- 这确保文档示例始终是最新的。

---

## 10.8 测试驱动开发（TDD）

### 10.8.1 TDD 流程

**TDD（Test-Driven Development）** 的流程：
1. **写一个失败的测试**
2. **写最少的代码使测试通过**
3. **重构代码**（保持测试通过）

### 10.8.2 TDD 示例：实现 `add` 函数

**步骤1：写失败的测试**

```rust
// src/lib.rs

#[cfg(test)]
mod tests {
    #[test]
    fn test_add() {
        assert_eq!(add(2, 2), 4);  // ← 测试失败（add 尚未实现）
    }
}
```

**步骤2：写最少的代码使测试通过**

```rust
// src/lib.rs

pub fn add(a: i32, b: i32) -> i32 {
    a + b  // ← 最简单实现
}
```

**步骤3：重构（如果需要）**

```rust
// 当前实现已经很好，不需要重构
```

### 10.8.3 TDD 的好处

1. **确保测试覆盖**
2. **避免过度设计**
3. **提供活的文档**

---

## 10.9 本章小结

在本章中，我们学习了 Rust 的自动化测试：

1. **编写测试**：`#[test]` 属性、`#[cfg(test)]` 模块
2. **断言**：`assert!`、`assert_eq!`、`assert_ne!`
3. **测试 Panic**：`#[should_panic]` 属性
4. **将 `Result` 作为测试结果**：返回 `Result<T, E>`
5. **控制测试运行**：并行、显示输出、按名称过滤、忽略测试
6. **测试组织**：单元测试 vs 集成测试
7. **TDD 实践**：测试驱动开发流程

**关键要点**：
- Rust 内置了强大的测试框架（不需要第三方库）
- 单元测试可以测试私有函数
- 集成测试只能测试公共 API
- 使用 `cargo test` 运行所有测试

**恭喜你完成了第二部分！** 🎉

**下一步**：
在第三部分中，我们将学习 Rust 的**高级特性**（智能指针、并发编程、宏系统）。

---

## 10.10 练习题

### 练习 1：编写测试

为以下函数编写测试：

```rust
/// 计算矩形的面积
pub fn area(width: u32, height: u32) -> u32 {
    width * height
}
```

### 练习 2：测试 Panic

修改 `Guess::new()` 函数，使其在接受无效值时 panic。然后编写测试验证 panic。

### 练习 3：集成测试

为温度转换库创建集成测试（在 `tests/` 目录下）。

### 练习 4：TDD 实践

使用 TDD 流程实现以下函数：

```rust
/// 计算斐波那契数列的第 n 项
pub fn fibonacci(n: u32) -> u32 {
    // 你的实现
}
```

---

## 10.11 扩展阅读

- [Rust Book: Automated Testing](https://doc.rust-lang.org/book/ch11-00-testing.html)
- [Rust By Example: Tests](https://doc.rust-lang.org/rust-by-example/testing.html)
- [cargo test 文档](https://doc.rust-lang.org/cargo/commands/cargo-test.html)

---

**第二部分完成！** 🎉

**下一步 →** [第11章：智能指针](../part3/11-smart-pointers.md)（第三部分开始）
