# 第4章：结构体与枚举

> "结构体让你创建自定义类型，枚举让你定义可能值的集合。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 定义和使用结构体（Struct）
- 为结构体实现方法（Method）
- 定义和使用枚举（Enum）
- 使用模式匹配（Match）
- 理解 `Option` 和 `Result` 枚举
- 完成实战练习：命令行计算器

---

## 4.1 定义和使用结构体

### 4.1.1 什么是结构体？

**结构体（Struct）** 是一种自定义数据类型，允许你将多个相关的值组合在一起。

**类比**：
- C 的结构体
- Python 的类（只有属性，没有方法）
- JavaScript 的对象

### 4.1.2 定义结构体

使用 `struct` 关键字定义结构体。

```rust
// 定义 User 结构体
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}
```

**命名规范**：结构体名称使用 **PascalCase**（每个单词首字母大写）。

### 4.1.3 创建结构体实例

```rust
fn main() {
    // 创建 User 实例
    let user1 = User {
        username: String::from("rustacean"),
        email: String::from("rust@example.com"),
        sign_in_count: 1,
        active: true,
    };
    
    println!("用户名: {}", user1.username);
    println!("邮箱: {}", user1.email);
}
```

**访问字段**：使用点号（`.`）。

### 4.1.4 可变性

```rust
fn main() {
    let mut user1 = User {
        username: String::from("rustacean"),
        email: String::from("rust@example.com"),
        sign_in_count: 1,
        active: true,
    };
    
    // 修改字段（需要结构体实例是可变的）
    user1.email = String::from("new_email@example.com");
    
    println!("新邮箱: {}", user1.email);
}
```

**注意**：不能只将某个字段标记为 `mut`，整个实例必须是 `mut`。

### 4.1.5 字段初始化简写

如果变量名和字段名相同，可以使用**字段初始化简写**。

```rust
fn build_user(username: String, email: String) -> User {
    User {
        username,  // ← 等同于 username: username,
        email,      // ← 等同于 email: email,
        sign_in_count: 1,
        active: true,
    }
}
```

### 4.1.6 结构体更新语法

使用 `..` 语法从其他实例复制字段。

```rust
fn main() {
    let user1 = User {
        username: String::from("user1"),
        email: String::from("user1@example.com"),
        sign_in_count: 1,
        active: true,
    };
    
    // 从 user1 复制其他字段，只修改 email
    let user2 = User {
        email: String::from("user2@example.com"),
        ..user1  // ← 剩余字段从 user1 复制
    };
    
    println!("user2 邮箱: {}", user2.email);
    println!("user2 用户名: {}", user2.username);
}
```

**⚠️ 注意**：这会发生**移动**（如果字段是堆分配的）。

```rust
fn main() {
    let user1 = User {
        username: String::from("user1"),
        email: String::from("user1@example.com"),
        sign_in_count: 1,
        active: true,
    };
    
    let user2 = User {
        email: String::from("user2@example.com"),
        ..user1
    };
    
    // println!("user1 用户名: {}", user1.username);  // ❌ 错误！username 被移动了
    println!("user1 邮箱: {}", user1.email);  // ❌ 错误！email 也被移动了
}
```

> **注意**：`..user1` 会移动所有未显式设置的字段。上面只显式设置了 `email`，所以 `username`、`sign_in_count`、`active` 都通过 `..user1` 从 `user1` 移动到了 `user2`。由于 `email` 也属于 `User` 的 `String` 字段（堆分配），它同样会被移动——在此例中 `email` 被显式赋予新值，所以 `user1.email` 的所有权被转移，`user1.email` 不再有效。

**解决方案**：实现 `Clone` trait（见后面章节）。

### 4.1.7 元组结构体

**元组结构体**是类似元组的结构体（有类型，但没有字段名）。

```rust
struct Color(i32, i32, i32);  // RGB 颜色
struct Point(i32, i32, i32);  // 3D 坐标

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
    
    println!("黑色: ({}, {}, {})", black.0, black.1, black.2);
    println!("原点: ({}, {}, {})", origin.0, origin.1, origin.2);
}
```

**用途**：当你想给元组一个名字，但不想给每个元素起名字时。

### 4.1.8 单元结构体

**单元结构体**没有任何字段。

```rust
struct AlwaysEqual;  // 单元结构体

fn main() {
    let subject = AlwaysEqual;
}
```

**用途**：
- 实现 trait（不需要数据）
- 类似 `()` 类型

### 4.1.9 使用 `dbg!` 宏调试

`dbg!` 宏可以打印表达式的值和类型。

```rust
fn main() {
    let user = User {
        username: String::from("rustacean"),
        email: String::from("rust@example.com"),
        sign_in_count: 1,
        active: true,
    };
    
    dbg!(&user.username);  // 打印文件名、行号、表达式和值
}
```

**输出**：
```
[src/main.rs:15] &user.username = "rustacean"
```

---

## 4.2 方法语法

### 4.2.1 定义方法

**方法**是定义在结构体（或枚举、trait 对象）上的函数。

使用 `impl` 块定义方法。

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

// 为 Rectangle 实现方法
impl Rectangle {
    // 方法：计算面积
    fn area(&self) -> u32 {
        self.width * self.height
    }
    
    // 方法：判断是否能包含另一个矩形
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

fn main() {
    let rect = Rectangle {
        width: 30,
        height: 50,
    };
    
    println!("面积: {}", rect.area());  // 调用方法
}
```

**关键点**：
- 第一个参数是 `&self`（或 `&mut self`、`self`）
- `&self` 是 `self: &Self` 的简写
- 使用点号调用方法（如 `rect.area()`）

### 4.2.2 关联函数（Associated Functions）

**关联函数**是不以 `self` 作为第一个参数的函数。它们类似于静态方法。

```rust
impl Rectangle {
    // 关联函数：创建一个正方形
    fn square(size: u32) -> Rectangle {
        Rectangle {
            width: size,
            height: size,
        }
    }
}

fn main() {
    // 使用 :: 调用关联函数
    let square = Rectangle::square(10);
    println!("正方形面积: {}", square.area());
}
```

**常用场景**：
- 构造函数（如 `String::from()`）
- 工厂方法

### 4.2.3 多个 `impl` 块

你可以为同一个结构体定义多个 `impl` 块。

```rust
impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

**用途**：将相关的方法分组（提高代码可读性）。

---

## 4.3 枚举与模式匹配

### 4.3.1 定义枚举

**枚举（Enum）** 允许你定义一个类型，它可以是几种可能值的集合。

```rust
enum IpAddrKind {
    V4,  // 变体（Variant）
    V6,
}
```

**使用枚举**：

```rust
fn main() {
    let four = IpAddrKind::V4;
    let six = IpAddrKind::V6;
    
    route(four);
    route(six);
}

fn route(ip_kind: IpAddrKind) {
    match ip_kind {
        IpAddrKind::V4 => println!("IPv4"),
        IpAddrKind::V6 => println!("IPv6"),
    }
}
```

### 4.3.2 枚举的变体可以有关联数据

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),  // 关联一个元组
    V6(String),             // 关联一个 String
}

fn main() {
    let home = IpAddr::V4(127, 0, 0, 1);
    let loopback = IpAddr::V6(String::from("::1"));
}
```

**这比结构体更灵活**！

### 4.3.3 复杂的枚举示例

```rust
enum Message {
    Quit,                        // 没有关联数据
    Move { x: i32, y: i32 },  // 关联一个匿名结构体
    Write(String),               // 关联一个 String
    ChangeColor(i32, i32, i32), // 关联一个元组
}
```

**为枚举定义方法**：

```rust
impl Message {
    fn call(&self) {
        // 方法体
    }
}

fn main() {
    let m = Message::Write(String::from("hello"));
    m.call();
}
```

### 4.3.4 `match` 控制流运算符

`match` 允许你将值与一系列模式比较，并执行匹配的模式对应的代码。

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}

fn main() {
    let coin = Coin::Penny;
    println!("分值: {}", value_in_cents(coin));
}
```

**关键点**：
- `match` 是**穷尽的**（必须覆盖所有变体）
- 每个分支返回一个值（逗号分隔）

### 4.3.5 绑定值的模式

```rust
#[derive(Debug)]
enum UsState {
    Alabama,
    Alaska,
    // ... 其他州
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter(state) => {  // ← state 绑定到 UsState 值
            println!("来自 {:?} 州的 25 分硬币", state);
            25
        },
    }
}

fn main() {
    let coin = Coin::Quarter(UsState::Alaska);
    println!("分值: {}", value_in_cents(coin));
}
```

**输出**：
```
来自 Alaska 州的 25 分硬币
分值: 25
```

### 4.3.6 `match` 绑定

使用 `@` 绑定值的同时测试它。

```rust
fn main() {
    let msg = Message::Hello { id: 5 };
    
    match msg {
        Message::Hello { id: id_variable @ 3..=7 } => {
            println!("在范围内: {}", id_variable);
        },
        Message::Hello { id: 10..=12 } => {
            println!("另一个范围内");
        },
        Message::Hello { id } => {
            println!("其他值: {}", id);
        },
    }
}
```

### 4.3.7 `_` 占位符

如果不需要处理所有变体，可以使用 `_` 通配符。

```rust
fn main() {
    let some_u8_value = 0u8;
    
    match some_u8_value {
        1 => println!("一"),
        3 => println!("三"),
        5 => println!("五"),
        7 => println!("七"),
        _ => (),  // ← 其他值，什么都不做
    }
}
```

### 4.3.8 `if let` 语法（简洁控制流）

当你只关心一个变体时，可以使用 `if let`。

```rust
// 使用 match
match some_value {
    Some(3) => println!("三！"),
    _ => (),
}

// 使用 if let（更简洁）
if let Some(3) = some_value {
    println!("三！");
}
```

**`if let` 语法**：`if let PATTERN = EXPRESSION { ... }`

---

## 4.4 `Option` 与 `Result` 枚举

### 4.4.1 `Option` 枚举

**`Option`** 是 Rust 标准库定义的枚举，用于表示一个值可能存在或不存在。

```rust
enum Option<T> {
    None,    // 值不存在
    Some(T), // 值存在（包裹在 Some 中）
}
```

**为什么需要 `Option`？**
- 在其他语言中，空指针（null）是导致崩溃的常见原因
- Rust 没有 null，而是使用 `Option<T>` 来表示可能不存在的值

**使用 `Option`**：

```rust
fn main() {
    let some_number = Some(5);      // Option<i32>
    let some_string = Some("a string");  // Option<&str>
    let absent_number: Option<i32> = None;  // 必须显式标注类型
}
```

**从 `Option` 中取值**：

```rust
fn main() {
    let x: Option<i32> = Some(5);
    
    // 方法1：使用 match
    match x {
        Some(val) => println!("值: {}", val),
        None => println!("没有值"),
    }
    
    // 方法2：使用 if let
    if let Some(val) = x {
        println!("值: {}", val);
    }
    
    // 方法3：使用 unwrap()（如果有值就返回，否则 panic）
    let val = x.unwrap();
    println!("值: {}", val);
    
    // 方法4：使用 unwrap_or(default)（如果有值就返回，否则返回默认值）
    let y: Option<i32> = None;
    let val = y.unwrap_or(0);
    println!("值: {}", val);  // 输出: 0
}
```

### 4.4.2 `Option` 的常用方法

```rust
fn main() {
    let some_number = Some(5);
    
    // map：转换 Some 中的值
    let squared = some_number.map(|n| n * n);
    println!("{:?}", squared);  // Some(25)
    
    // and_then：链式调用（返回 Option）
    let result = some_number.and_then(|n| {
        if n > 0 {
            Some(n.to_string())
        } else {
            None
        }
    });
    println!("{:?}", result);  // Some("5")
    
    // or：提供备选 Option
    let fallback = None.or(Some(10));
    println!("{:?}", fallback);  // Some(10)
}
```

### 4.4.3 `Result` 枚举

**`Result`** 是 Rust 标准库定义的枚举，用于表示可能失败的操作。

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
    let f = File::open("hello.txt");
    
    match f {
        Ok(file) => println!("文件打开成功: {:?}", file),
        Err(error) => println!("打开文件失败: {:?}", error),
    }
}
```

### 4.4.4 错误处理与 `?` 运算符

**`?` 运算符**是处理 `Result` 的简写。

```rust
use std::fs::File;
use std::io::{self, Read};

// 不使用 ? 运算符
fn read_username_from_file() -> Result<String, io::Error> {
    let f = File::open("hello.txt");
    
    let mut f = match f {
        Ok(file) => file,
        Err(e) => return Err(e),
    };
    
    let mut s = String::new();
    
    match f.read_to_string(&mut s) {
        Ok(_) => Ok(s),
        Err(e) => Err(e),
    }
}

// 使用 ? 运算符（更简洁）
fn read_username_from_file_v2() -> Result<String, io::Error> {
    let mut f = File::open("hello.txt")?;  // ← 如果出错，提前返回 Err
    let mut s = String::new();
    f.read_to_string(&mut s)?;  // ← 如果出错，提前返回 Err
    Ok(s)
}

// 更简洁的写法（链式调用）
fn read_username_from_file_v3() -> Result<String, io::Error> {
    let mut s = String::new();
    File::open("hello.txt")?.read_to_string(&mut s)?;
    Ok(s)
}
```

**`?` 运算符的作用**：
- 如果 `Result` 是 `Ok`，解包并返回里面的值
- 如果 `Result` 是 `Err`，提前返回错误

---

## 4.5 实战练习：命令行计算器

让我们应用本章学到的知识，编写一个命令行计算器。

### 4.5.1 需求分析

计算器需要支持：
- 加法（`add`）
- 减法（`sub`）
- 乘法（`mul`）
- 除法（`div`）

**使用示例**：
```
calculator add 5 3
→ 8

calculator div 10 0
→ 错误：不能除以零
```

### 4.5.2 版本1：基础实现

```rust
use std::env;

#[derive(Debug)]
enum Operation {
    Add,
    Subtract,
    Multiply,
    Divide,
}

fn main() {
    let args: Vec<String> = env::args().collect();
    
    if args.len() != 4 {
        println!("使用方法: {} <操作> <数字1> <数字2>", args[0]);
        println!("操作: add, sub, mul, div");
        return;
    }
    
    let operation = &args[1];
    let num1: f64 = args[2].parse().expect("第一个数字无效");
    let num2: f64 = args[3].parse().expect("第二个数字无效");
    
    let result = match operation.as_str() {
        "add" => Some(num1 + num2),
        "sub" => Some(num1 - num2),
        "mul" => Some(num1 * num2),
        "div" => {
            if num2 == 0.0 {
                println!("错误：不能除以零！");
                None
            } else {
                Some(num1 / num2)
            }
        },
        _ => {
            println!("未知操作：{}", operation);
            None
        },
    };
    
    if let Some(val) = result {
        println!("结果: {}", val);
    }
}
```

### 4.5.3 版本2：使用结构体和方法

```rust
use std::env;

#[derive(Debug)]
struct Calculator {
    num1: f64,
    num2: f64,
}

impl Calculator {
    fn new(num1: f64, num2: f64) -> Calculator {
        Calculator { num1, num2 }
    }
    
    fn add(&self) -> f64 {
        self.num1 + self.num2
    }
    
    fn subtract(&self) -> f64 {
        self.num1 - self.num2
    }
    
    fn multiply(&self) -> f64 {
        self.num1 * self.num2
    }
    
    fn divide(&self) -> Option<f64> {
        if self.num2 == 0.0 {
            None
        } else {
            Some(self.num1 / self.num2)
        }
    }
}

fn main() {
    let args: Vec<String> = env::args().collect();
    
    if args.len() != 4 {
        eprintln!("使用方法: {} <操作> <数字1> <数字2>", args[0]);
        eprintln!("操作: add, sub, mul, div");
        std::process::exit(1);
    }
    
    let operation = &args[1];
    let num1: f64 = match args[2].parse() {
        Ok(n) => n,
        Err(_) => {
            eprintln!("错误：第一个参数不是有效的数字");
            std::process::exit(1);
        },
    };
    let num2: f64 = match args[3].parse() {
        Ok(n) => n,
        Err(_) => {
            eprintln!("错误：第二个参数不是有效的数字");
            std::process::exit(1);
        },
    };
    
    let calc = Calculator::new(num1, num2);
    
    let result = match operation.as_str() {
        "add" => Some(calc.add()),
        "sub" => Some(calc.subtract()),
        "mul" => Some(calc.multiply()),
        "div" => calc.divide(),
        _ => {
            eprintln!("错误：未知操作 '{}'", operation);
            std::process::exit(1);
        },
    };
    
    match result {
        Some(val) => println!("结果: {}", val),
        None => eprintln!("错误：不能除以零！"),
    }
}
```

### 4.5.4 练习任务

**任务1**：扩展计算器，支持幂运算（`pow`）和开平方（`sqrt`）。

**提示**：使用 `powf()` 和 `sqrt()` 方法。

**任务2**：添加历史记录功能，保存每次计算的结果。

**任务3**：使用 `Result` 和 `?` 运算符改进错误处理。

---

## 4.6 本章小结

在本章中，我们学习了：

1. **结构体（Struct）**：自定义数据类型，组合多个相关值
2. **方法语法**：使用 `impl` 块为结构体定义方法
3. **枚举（Enum）**：定义可能值的集合
4. **模式匹配（Match）**：穷尽地处理枚举的变体
5. **`Option` 枚举**：表示可能存在或不存在的值
6. **`Result` 枚举**：表示可能失败的操作
7. **`?` 运算符**：简化错误处理的语法糖
8. **实战练习**：命令行计算器

**关键要点**：
- 结构体用于组合数据，枚举用于定义可能值的集合
- `match` 是穷尽的，必须处理所有变体
- `Option` 和 `Result` 是 Rust 错误处理的核心
- `?` 运算符可以简化错误处理

**下一步**：
在下一章中，我们将学习**包、Crate 与模块系统**，了解如何组织 Rust 代码。

---

## 4.7 练习题

### 练习 1：结构体基础

定义一个 `Rectangle` 结构体，包含 `width` 和 `height` 字段。为其实现方法：
1. `area()`：计算面积
2. `perimeter()`：计算周长
3. `is_square()`：判断是否正方形

### 练习 2：枚举与模式匹配

定义一个 `TrafficLight` 枚举，包含 `Red`、`Yellow`、`Green` 三个变体。编写一个函数，根据交通灯的颜色返回等待时间（秒）。

### 练习 3：`Option` 练习

编写一个函数，接受 `Option<i32>`，如果值存在且大于 10，返回该值的平方；否则返回 `None`。

### 练习 4：计算器扩展

在命令行计算器的基础上，添加以下功能：
1. 支持幂运算（`pow`）
2. 支持开平方（`sqrt`）
3. 使用 `Result` 进行错误处理

---

## 4.8 扩展阅读

- [Rust Book: Structs](https://doc.rust-lang.org/book/ch05-00-structs.html)
- [Rust Book: Enums and Pattern Matching](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [Rust By Example: Structs](https://doc.rust-lang.org/rust-by-example/custom_types/structs.html)

---

**下一章 →** [第5章：包、Crate 与模块系统](05-packages-modules.md)
