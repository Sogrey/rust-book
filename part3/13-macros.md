# 第 13 章：宏系统

> **学习目标**：理解 Rust 的宏系统，掌握声明式宏（`macro_rules!`）和过程宏的编写方法，了解常用宏的使用场景，能够编写自定义宏来简化重复代码。

---

## 13.1 什么是宏

**宏（Macro）是代码的代码**——它在编译时展开，生成新的代码片段。与普通函数不同：

| 对比 | 函数 | 宏 |
|------|------|------|
| 展开时机 | 运行时 | 编译时 |
| 参数数量 | 固定或可变参数 | 可变，支持模式匹配 |
| 类型检查 | 有 | 展开后才有 |
| 能力范围 | 有限 | 几乎无限（生成任意代码） |

宏是 Rust 元编程能力的核心。

---

## 13.2 声明式宏（macro_rules!）

### 13.2.1 基本语法

```rust
macro_rules! my_macro {
    // 模式 => 展开代码
    (模式1) => { 代码1 };
    (模式2) => { 代码2 };
    // ...
}
```

### 13.2.2 第一个宏：`say_hello`

```rust
macro_rules! say_hello {
    () => {
        println!("Hello from macro!");
    };
}

fn main() {
    say_hello!();  // 展开为 println!("Hello from macro!");
}
```

### 13.2.3 带参数的宏

```rust
macro_rules! greet {
    ($name:expr) => {
        println!("Hello, {}!", $name);
    };
}

fn main() {
    greet!("Rust");   // Hello, Rust!
    greet!(42);        // Hello, 42!
}
```

### 13.2.4 捕获符（Capture）

声明式宏的强大之处在于**模式匹配**和**捕获符**：

| 捕获符 | 匹配内容 | 示例 |
|--------|---------|------|
| `$x:expr` | 表达式 | `1 + 2`, `foo()` |
| `$x:stmt` | 语句 | `let x = 5;` |
| `$x:block` | 代码块 | `{ ... }` |
| `$x:pat` | 模式 | `Some(x)`, `1..=5` |
| `$x:ident` | 标识符 | 变量名、函数名 |
| `$x:ty` | 类型 | `i32`, `Vec<T>` |
| `$x:path` | 路径 | `std::collections::HashMap` |
| `$x:literal` | 字面量 | `"hello"`, `42`, `b'x'` |
| `$x:meta` | 元信息 | `#[...]` 中的内容 |
| `$x:tt` | 单个语法树令牌 | 最通用的匹配 |

### 13.2.5 多模式匹配

```rust
macro_rules! my_vec {
    // 情况1：没有参数
    () => {
        Vec::new()
    };
    // 情况2：一个或多个元素
    ($($x:expr),*) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}

fn main() {
    let v1: Vec<i32> = my_vec!();        // []
    let v2 = my_vec!(1, 2, 3);        // [1, 2, 3]
    let v3 = my_vec!(1, 2, 3, 4, 5); // [1, 2, 3, 4, 5]
}
```

### 13.2.6 重复模式（`$(...)*` 和 `$(...)+`）

重复模式是编写灵活宏的关键：

```rust
macro_rules! add_all {
    // 匹配一个或多个表达式，用逗号分隔
    ($($x:expr),*) => {
        {
            let mut sum = 0;
            $(
                sum += $x;
            )*
            sum
        }
    };
}

fn main() {
    let result = add_all!(1, 2, 3, 4, 5);
    println!("和: {}", result);  // 15
}
```

**重复操作符**：
- `*`：零次或多次
- `+`：一次或多次
- `?`：零次或一次

### 13.2.7 宏的递归

宏可以调用自身，实现递归展开：

```rust
macro_rules! count {
    // 基准情况
    () => { 0 };
    // 递归情况：每多一个 $head，计数加1
    ($head:tt $($tail:tt)*) => {
        1 + count!($($tail)*)
    };
}

fn main() {
    let c1 = count!(a);        // 1
    let c2 = count!(a b);      // 2
    let c3 = count!(a b c d);  // 4
    println!("{}, {}, {}", c1, c2, c3);
}
```

---

## 13.3 常用标准库宏

### 13.3.1 `vec!`

```rust
fn main() {
    // vec! 使用声明式宏实现
    let v = vec![1, 2, 3];
    let v_with_capacity = vec![0; 5];  // [0, 0, 0, 0, 0]
}
```

### 13.3.2 `println!` 和 `format!`

```rust
fn main() {
    // println! 支持格式化
    println!("Hello {}!", "World");
    println!("数字: {0}, 重复: {0}", 42);
    println!("命名参数: {name}", name = "Rust");
    println!("二进制: {:b}", 42);  // 101010
    println!("十六进制: {:x}", 42); // 2a
    println!("调试: {:?}", vec![1, 2, 3]);
    println!("美化: {:#?}", vec![1, 2, 3]);
}
```

### 13.3.3 `eprintln!`（错误输出）

```rust
fn main() {
    eprintln!("这是错误信息，输出到 stderr");
}
```

### 13.3.4 `panic!`

```rust
fn divide(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("除数不能为零！");
    }
    a / b
}

fn main() {
    divide(10, 0);  // 线程 panic
}
```

### 13.3.5 `assert!`、`assert_eq!`、`assert_ne!`

```rust
fn main() {
    // assert!: 条件为 false 时 panic
    assert!(5 > 3);
    assert!(false, "这不应该发生！");

    // assert_eq!: 相等时通过
    assert_eq!(2 + 2, 4);

    // assert_ne!: 不相等时通过
    assert_ne!(2 + 2, 5);
}
```

### 13.3.6 `dbg!`（调试输出）

```rust
fn main() {
    let x = 5;
    let y = dbg!(x * 2);  // 打印: [文件名:行号] x * 2 = 10

    let vec = dbg!(vec![1, 2, 3]);  // 打印: vec = [1, 2, 3]
}
```

### 13.3.7 `todo!` 和 `unimplemented!`

```rust
fn process(data: &str) {
    // todo!: 标记为待实现
    todo!("实现 process 函数");
}

fn unsupported_op() -> i32 {
    // unimplemented!: 标记为不支持
    unimplemented!("该操作不支持");
}
```

### 13.3.8 `cfg!`（条件编译）

```rust
fn main() {
    if cfg!(debug_assertions) {
        println!("调试模式");
    } else {
        println!("发布模式");
    }
}
```

---

## 13.4 实战：编写实用宏

### 13.4.1 哈希表字面量宏

```rust
use std::collections::HashMap;

macro_rules! hashmap {
    // 空哈希表
    () => {
        HashMap::new()
    };
    // 键值对
    ($($k:expr => $v:expr),* $(,)?) => {
        {
            let mut map = HashMap::new();
            $(
                map.insert($k, $v);
            )*
            map
        }
    };
}

fn main() {
    let map = hashmap!(
        "name" => "Alice",
        "age" => "30",
        "city" => "Beijing",
    );

    println!("{:?}", map);
}
```

### 13.4.2 测试用例生成宏

```rust
macro_rules! test_case {
    ($name:ident: $input:expr => $expected:expr) => {
        #[test]
        fn $name() {
            assert_eq!($input, $expected);
        }
    };
}

// 展开为多个 #[test] 函数
test_case!(test_add: add(2, 3) => 5);
test_case!(test_sub: sub(5, 3) => 2);
test_case!(test_mul: mul(3, 4) => 12);

// 需要预先定义这些函数
fn add(a: i32, b: i32) -> i32 { a + b }
fn sub(a: i32, b: i32) -> i32 { a - b }
fn mul(a: i32, b: i32) -> i32 { a * b }
```

### 13.4.3 自动生成 Getter/Setter

```rust
macro_rules! property {
    ($field:ident : $type:ty) => {
        fn $field(&self) -> &$type {
            &self.$field
        }

        fn $field##_mut(&mut self) -> &mut $type {
            &mut self.$field
        }
    };
}

struct Person {
    name: String,
    age: u8,
}

impl Person {
    property!(name: String);
    property!(age: u8);
}

fn main() {
    let mut p = Person {
        name: "Alice".to_string(),
        age: 30,
    };

    println!("姓名: {}", p.name());
    println!("年龄: {}", p.age());
}
```

---

## 13.5 过程宏简介

声明式宏功能有限，过程宏允许你像编译器插件一样操作 Rust 语法树。

有三种过程宏：
1. **自定义派生宏**（`#[derive(...)]`）
2. **属性宏**（`#[...]`）
3. **函数宏**（`my_macro!()`）

### 13.5.1 创建过程宏项目

```bash
# 过程宏必须在独立的 crate 中定义
cargo new my_macros --lib
```

`Cargo.toml` 需要指定：

```toml
[lib]
proc-macro = true  # 声明这是过程宏 crate
```

### 13.5.2 自定义派生宏

```rust
// lib.rs
use proc_macro::TokenStream;
use quote::{quote, ToTokens};
use syn;

#[proc_macro_derive(MyDebug)]
pub fn my_debug_derive(input: TokenStream) -> TokenStream {
    // 1. 解析输入
    let input = syn::parse_macro_input!(input as syn::DeriveInput);

    // 2. 获取结构体名称
    let name = &input.ident;

    // 3. 生成代码
    let expanded = quote! {
        impl MyDebug for #name {
            fn my_fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
                write!(f, "{} {{ ... }}", stringify!(#name))
            }
        }
    };

    // 4. 返回 TokenStream
    expanded.into()
}

// 需要预定义 trait
trait MyDebug {
    fn my_fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result;
}
```

使用：

```rust
use my_macros::MyDebug;

#[derive(MyDebug)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p = Point { x: 1, y: 2 };
    // println!("{}", p.my_fmt(...));  // 需要实现 Display
}
```

---

## 13.6 过程宏工具链

编写过程宏需要两个 crate：

| Crate | 作用 |
|-------|------|
| `syn` | 解析 Rust 代码为语法树 |
| `quote` | 将语法树重新生成为 Rust 代码 |

### 13.6.1 依赖配置

```toml
[dependencies]
syn = { version = "2.0", features = ["full"] }
quote = "1.0"
proc-macro2 = "1.0"
```

### 13.6.2 属性宏示例

属性宏可以修改函数、结构体等：

```rust
// 实现一个 #[log_calls] 属性宏
#[proc_macro_attribute]
pub fn log_calls(_attr: TokenStream, item: TokenStream) -> TokenStream {
    let input = syn::parse_macro_input!(item as syn::ItemFn);

    let fn_name = &input.sig.ident;
    let fn_block = &input.block;
    let fn_inputs = &input.sig.inputs;
    let fn_output = &input.sig.output;
    let fn_vis = &input.vis;

    let expanded = quote! {
        #fn_vis fn #fn_name(#fn_inputs) #fn_output {
            println!("进入函数: {}", stringify!(#fn_name));
            #fn_block
        }
    };

    expanded.into()
}
```

使用：

```rust
#[log_calls]
fn greet(name: &str) {
    println!("Hello, {}!", name);
}

fn main() {
    greet("World");
    // 输出:
    // 进入函数: greet
    // Hello, World!
}
```

---

## 13.7 宏的最佳实践

### 13.7.1 何时使用宏

**适合使用宏的场景**：
- 需要可变数量参数（`println!`、`vec!`）
- 需要重复生成相似代码（大量的 impl）
- 需要领域特定语言（DSL）
- 编译时计算（const 宏）

**不适合使用宏的场景**：
- 可以用函数实现 → 用函数（更清晰）
- 可以用泛型实现 → 用泛型（类型安全）
- 可以用 trait 实现 → 用 trait（可组合）

### 13.7.2 宏的调试

```rust
// 1. 使用 cargo-expand 查看宏展开
// cargo install cargo-expand
// cargo expand

// 2. 在宏内部打印调试信息
macro_rules! debug_print {
    ($($x:expr),*) => {
        {
            $(
                eprintln!("{} = {:?}", stringify!($x), $x);
            )*
        }
    };
}

fn main() {
    let x = 5;
    let y = 10;
    debug_print!(x, y, x + y);
    // 输出:
    // x = 5
    // y = 10
    // x + y = 15
}
```

### 13.7.3 避免宏的陷阱

1. **重复计算问题**：

```rust
// 危险！宏参数可能被计算多次
macro_rules! double {
    ($x:expr) => {
        $x * 2
    };
}

fn main() {
    let mut i = 0;
    let result = double!({
        i += 1;
        i
    });
    // i 被增加了两次！
    println!("{}", result);  // 可能输出 4 而不是 2
}
```

**修复**：在宏内部使用 `let` 绑定：

```rust
macro_rules! double_fixed {
    ($x:expr) => {
        {
            let value = $x;
            value * 2
        }
    };
}
```

2. **宏的卫生性（Hygiene）**

Rust 的宏是**卫生的**（hygienic）：宏内部定义的变量不会与外部变量冲突。

```rust
macro_rules! define_x {
    () => {
        let x = 100;
        println!("宏内部 x = {}", x);
    };
}

fn main() {
    let x = 5;
    define_x!();
    println!("外部 x = {}", x);  // 5，没有被宏影响
}
```

---

## 13.8 宏模式进阶

### 13.8.1 可选参数

```rust
macro_rules! setup {
    // 只有名称
    ($name:ident) => {
        setup!($name, "default");
    };
    // 名称和配置
    ($name:ident, $config:expr) => {
        println!("设置 {} 使用配置: {}", stringify!($name), $config);
    };
}

fn main() {
    setup!(server);                // 使用默认配置
    setup!(server, "production");  // 使用指定配置
}
```

### 13.8.2 捕获剩余部分

```rust
macro_rules! first_and_rest {
    ($first:expr, $($rest:expr),*) => {
        println!("第一个: {}, 其余: {}", $first, vec![$($rest),*].len());
    };
}

fn main() {
    first_and_rest!(1, 2, 3, 4, 5);
    // 输出: 第一个: 1, 其余: 4
}
```

---

## 13.9 实战：实现一个简单的 DSL

使用宏创建领域特定语言：

```rust
macro_rules! calculator {
    // 加法
    ($x:expr + $y:expr) => {
        $x + $y
    };
    // 减法
    ($x:expr - $y:expr) => {
        $x - $y
    };
    // 乘法
    ($x:expr * $y:expr) => {
        $x * $y
    };
    // 除法
    ($x:expr / $y:expr) => {
        $x / $y
    };
    // 括号
    (($($inner:tt)*)) => {
        calculator!($($inner)*)
    };
}

fn main() {
    let result = calculator!(2 + 3 * 4);  // 14
    println!("结果: {}", result);
}
```

更复杂的表达式解析需要过程宏（使用 `syn`）。

---

## 13.10 宏性能分析

| 操作 | 速度 | 说明 |
|------|------|------|
| 函数调用 | 最快 | 编译时确定，无运行时开销 |
| 声明式宏展开 | 编译时开销 | 增加编译时间，不影响运行时 |
| 过程宏展开 | 编译时开销大 | 复杂的过程宏显著增加编译时间 |

**建议**：
- 简单代码生成 → 用声明式宏
- 复杂语法转换 → 用过程宏
- 性能关键代码 → 避免宏展开产生的冗余代码

---

## 13.11 练习题

### 练习 1（基础）：声明式宏

使用 `macro_rules!` 编写一个 `my_vec!` 宏，功能与标准库的 `vec!` 相同，支持 `my_vec![1, 2, 3]` 和 `my_vec![0; 5]` 两种语法。

**提示**：使用 `$($x:expr),*` 和 `$x:expr; $n:expr` 两种重复模式。

---

### 练习 2（基础）：宏中的重复模式

编写一个 `hashmap!` 宏，支持通过 `key => value` 的语法创建 `HashMap`：
```rust
let map = hashmap!["a" => 1, "b" => 2];
```

**提示**：使用 `$( $key:expr => $value:expr ),*`。

---

### 练习 3（进阶）：过程宏入门

为结构体 `#[derive(Display)]` 实现一个简单的派生宏，自动生成 `std::fmt::Display` 的实现（打印所有字段名和值）。

**提示**：需要创建独立的 proc-macro crate，使用 `syn` + `quote` 库。

---

### 练习 4（进阶）：编写断言宏

编写一个 `assert_near!` 宏，判断两个浮点数的差值是否小于某个 epsilon（如 `1e-6`）。

**提示**：使用 `$left:expr, $right:expr, $eps:expr` 三个捕获。

---

### 练习 5（综合）：DSL 解析宏

设计一个"领域特定语言"宏，支持类 JSON 的语法创建 Rust 数据结构：
```rust
let data = json!({
    "name": "Alice",
    "age": 30,
    "active": true
});
```

**提示**：参考 `serde_json::json!` 宏的实现思路，递归处理不同数据类型。

---

## 13.12 本章小结

| 概念 | 要点 |
|------|------|
| 声明式宏 | 使用 `macro_rules!` 定义，基于模式匹配 |
| 过程宏 | 操作 Rust 语法树，功能更强大 |
| 捕获符 | `$x:expr`, `$x:ident`, `$x:ty` 等 |
| 重复模式 | `$()*` 或 `$()+` 表示重复 |
| 常用标准宏 | `vec!`, `println!`, `assert!`, `dbg!` 等 |
| 宏卫生性 | Rust 宏不会意外捕获/污染变量 |
| 最佳实践 | 优先用函数/泛型，必要时才用宏 |

宏是 Rust 强大表达力的重要来源。掌握宏系统，你就能编写出简洁、可维护、高性能的 Rust 代码。

---

**下一章**：我们将进入实战项目部分，综合运用所学知识，开发完整的 Rust 应用程序。
