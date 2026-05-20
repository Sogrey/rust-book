# 第9章：生命周期

> "生命周期是 Rust 编译器用来确保引用永远有效的规则。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 理解**为什么需要生命周期**
- 掌握**生命周期注解**语法
- 在**函数**和**结构体**中使用生命周期
- 理解**生命周期省略规则**
- 完成实战：实现引用安全的 API

---

## 9.1 为什么需要生命周期？

### 9.1.1 悬垂引用（Dangling Reference）

**悬垂引用**是指引用已经释放的内存。

**其他语言的问题**（如 C++）：

```cpp
// C++ 代码（有悬垂引用问题）
int* dangle() {
    int x = 5;  // x 在栈上
    return &x;  // ❌ 返回局部变量的指针
}  // ← x 离开作用域，内存被回收

// 调用者得到的指针指向无效内存（悬垂指针）
```

**Rust 的解决方案**：在**编译时**防止悬垂引用。

### 9.1.2 Rust 如何防止悬垂引用

```rust
fn dangle() -> &String {  // ❌ 编译错误！
    let s = String::from("hello");
    &s  // 返回局部变量的引用
}  // ← s 离开作用域，内存被释放
   // ← 返回的引用指向无效内存
```

**错误信息**：

```
error[E0106]: missing lifetime specifier
 --> src/main.rs:2:16
  |
2 | fn dangle() -> &String {
  |                ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but there is no value for it to be borrowed from
```

**正确做法**：返回所有权（移动），而不是引用。

```rust
fn no_dangle() -> String {  // ✅ 返回 String（所有权）
    let s = String::from("hello");
    s  // ← 返回所有权（移动），没有悬垂引用
}
```

---

## 9.2 生命周期注解语法

### 9.2.1 生命周期参数的语法

**生命周期参数**以**撇号**（`'`）开头，通常全部小写：

```rust
&i32        // 引用
&'a i32     // 带有显式生命周期的引用
&'a mut i32  // 带有显式生命周期的可变引用
```

**生命周期参数标注的位置**：

```rust
// 在函数名和参数列表之间的尖括号中
fn foo<'a>(x: &'a i32) {
    // ...
}
```

### 9.2.2 生命周期注解不改变生命周期长度

**重要**：生命周期注解**不改变**引用的实际生命周期。

生命周期注解的作用：
- 告诉 Rust 编译器**多个引用的生命周期之间的关系**
- 帮助编译器检查引用是否**有效**

**类比**：
- 生命周期注解就像**标签**
- 编译器检查标签是否匹配

### 9.2.3 示例：标注生命周期

```rust
fn main() {
    let r;                    // ← 生命周期 'a
    
    {
        let x = 5;          // ← 生命周期 'b
        r = &x;  // ❌ 错误！'b 比 'a 短
    }  // ← x 在这里离开作用域
    
    println!("r: {}", r);  // r 引用了无效内存
}
```

**错误信息**：

```
error[E0597]: `x` does not live long enough
  --> src/main.rs:6:13
   |
6  |         r = &x;
   |             ^^ borrowed value does not live long enough
7  |     }
   |     - `x` dropped here while still borrowed
8  |     
9  |     println!("r: {}", r);
   |                  - borrow later used here
```

**✅ 正确做法**：让 `x` 的生命周期更长。

```rust
fn main() {
    let x = 5;              // ← 生命周期 'b
    
    let r = &x;             // ← r 的生命周期 'a 等于 'b
    
    println!("r: {}", r);  // ✅ 正确：x 仍然有效
}
```

---

## 9.3 函数中的生命周期

### 9.3.1 返回引用的函数

如果**返回引用**，必须标注生命周期。

**❌ 编译错误**：

```rust
fn longest(x: &str, y: &str) -> &str {  // ❌ 缺少生命周期注解
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

**错误信息**：

```
error[E0106]: missing lifetime specifier
 --> src/main.rs:1:33
  |
1 | fn longest(x: &str, y: &str) -> &str {
  |                                 ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `x` or `y`
```

**为什么需要生命周期注解？**

编译器不知道返回的引用是来自 `x` 还是 `y`。

### 9.3.2 添加生命周期注解

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {  // ← 标注生命周期
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

**解释**：
- `<'a>`：声明生命周期参数 `'a`
- `x: &'a str`：`x` 的引用**至少**存活 `'a`
- `y: &'a str`：`y` 的引用**至少**存活 `'a`
- `-> &'a str`：返回值的生命周期**等于** `'a`

**含义**：返回值的生命周期**等于** `x` 和 `y` 中**较短**的那个。

### 9.3.3 使用 `longest()` 函数

```rust
fn main() {
    let string1 = String::from("abcd");
    let string2 = "xyz";
    
    let result = longest(string1.as_str(), string2);
    println!("最长的字符串: {}", result);
}
```

**更清晰的版本（显示生命周期）**：

```rust
fn main() {
    let string1 = String::from("abcd");  // ← 生命周期 'a
    let result;
    {
        let string2 = String::from("xyz");  // ← 生命周期 'b
        result = longest(string1.as_str(), string2.as_str());
        println!("最长的字符串: {}", result);
    }  // ← string2 在这里离开作用域
}
```

### 9.3.4 生命周期不匹配

```rust
fn main() {
    let string1 = String::from("长长的字符串");  // ← 生命周期 'a（长）
    
    let result;
    {
        let string2 = String::from("xyz");  // ← 生命周期 'b（短）
        result = longest(string1.as_str(), string2.as_str());
        //          ↑ 返回值的生命周期是 'b（较短的那个）
    }  // ← string2 离开作用域
    
    println!("最长的字符串: {}", result);  // ❌ 错误！result 引用已释放的内存
}
```

**错误信息**：

```
error[E0597]: `string2` does not live long enough
  --> src/main.rs:9:53
   |
6  |         let string2 = String::from("xyz");
   |             ------ binding `string2` declared here
...
9  |         result = longest(string1.as_str(), string2.as_str());
   |                                                     ^^^^^^^ borrowed value does not live long enough
10 |     }
   |     - `string2` dropped here while still borrowed
11 |     
12 |     println!("最长的字符串: {}", result);
   |                                - borrow later used here
```

**✅ 正确做法**：让 `string2` 的生命周期更长。

```rust
fn main() {
    let string1 = String::from("长长的字符串");
    let string2 = String::from("xyz");  // ← 生命周期变长
    
    let result = longest(string1.as_str(), string2.as_str());
    println!("最长的字符串: {}", result);  // ✅ 正确
}
```

---

## 9.4 结构体中的生命周期

### 9.4.1 存储引用的结构体

如果结构体**包含引用**，必须标注生命周期。

```rust
struct ImportantExcerpt {
    part: &str,  // ❌ 编译错误！缺少生命周期注解
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("没有找到 '.'");
    
    let i = ImportantExcerpt {
        part: first_sentence,
    };
}
```

**错误信息**：

```
error[E0106]: missing lifetime specifier
 --> src/main.rs:2:12
  |
2 |     part: &str,
  |            ^ expected named lifetime parameter
  |
  = help: this field has type `&str`, which does not own its data
```

### 9.4.2 为结构体添加生命周期注解

```rust
struct ImportantExcerpt<'a> {  // ← 声明生命周期参数
    part: &'a str,              // ← 标注生命周期
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("没有找到 '.'");
    
    let i = ImportantExcerpt {
        part: first_sentence,
    };
    
    println!("摘录: {}", i.part);
}
```

**解释**：
- `ImportantExcerpt<'a>`：结构体有一个生命周期参数 `'a`
- `part: &'a str`：`part` 字段的引用**至少**存活 `'a`
- 这意味着 `ImportantExcerpt` 实例**不能比** `part` 引用的数据存活更久

### 9.4.3 生命周期省略规则（Lifetime Elision Rules）

**好消息**：在大多数情况下，Rust 编译器可以**自动推断**生命周期（不需要显式标注）。

**生命周期省略规则**（三条）：
1. **每个引用的参数都有自己的生命周期参数**
2. **如果只有一个输入生命周期参数，它会被赋给所有输出生命周期参数**
3. **如果有多个输入生命周期参数，但其中一个是 `&self` 或 `&mut self`，那么 `self` 的生命周期会被赋给所有输出生命周期参数**

**示例**：

```rust
// 完整标注（繁琐）
fn first_word<'a>(s: &'a str) -> &'a str { /* ... */ }

// 省略标注（简洁，编译器自动推断）
fn first_word(s: &str) -> &str { /* ... */ }
```

**为什么可以省略？** 符合省略规则 #2。

---

## 9.5 方法中的生命周期

### 9.5.1 为结构体实现方法

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {  // ← 声明生命周期参数
    fn level(&self) -> i32 {
        3
    }
    
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("注意：{}", announcement);
        self.part
    }
}
```

**解释**：
- `impl<'a>`：声明生命周期参数 `'a`
- `ImportantExcerpt<'a>`：使用生命周期参数
- `announce_and_return_part` 方法：输入生命周期有 `'a`（来自 `&self`）和 `'b`（来自 `announcement`），输出生命周期是 `'a`（符合省略规则 #3）

---

## 9.6 静态生命周期（`'static`）

### 9.6.1 什么是 `'static` 生命周期？

**`'static` 生命周期**表示**整个程序运行期间**都有效。

**两种用法**：

**1. 字符串字面量**（存储在二进制文件中）：

```rust
fn main() {
    let s: &'static str = "I have a static lifetime.";
    //     ↑ 字符串字面量有 'static 生命周期
}
```

**2. 使引用存活整个程序运行期间**（谨慎使用！）：

```rust
fn main() {
    let s = "hello";  // s 的类型是 &'static str
    println!("{}", s);
}
```

### 9.6.2 什么时候使用 `'static`？

**谨慎使用** `'static`，因为它可能导致内存泄漏或设计问题。

**正确使用场景**：
1. **字符串字面量**（编译器自动处理）
2. **全局变量**（使用 `const` 或 `static`）

```rust
const MAX_POINTS: i32 = 100_000;  // const 有 'static 生命周期

static GREETING: &str = "Hello";  // static 有 'static 生命周期
```

---

## 9.7 实战：实现引用安全的 API

让我们应用本章学到的知识，实现一个**文本分析库**。

### 9.7.1 需求分析

**功能**：
1. 查找文本中最长的单词
2. 查找包含特定模式的句子
3. 返回引用（避免拷贝）

### 9.7.2 实现库

**`src/lib.rs`**：

```rust
//! 文本分析库
//! 
//! 提供文本分析功能，返回引用以避免拷贝。

/// 查找文本中最长的单词
/// 
/// # 示例
/// ```
/// let text = "hello world rust";
/// let longest = text_analyzer::longest_word(text);
/// assert_eq!(longest, "hello");
/// ```
pub fn longest_word(text: &str) -> &str {
    let mut longest = "";
    let mut max_len = 0;
    
    for word in text.split_whitespace() {
        if word.len() > max_len {
            longest = word;
            max_len = word.len();
        }
    }
    
    longest
}

/// 查找包含特定模式的第一个句子
/// 
/// # 示例
/// ```
/// let text = "Rust is great. Rust is fast.";
/// let sentence = text_analyzer::find_sentence(text, "fast");
/// assert_eq!(sentence, Some("Rust is fast."));
/// ```
pub fn find_sentence<'a>(text: &'a str, pattern: &str) -> Option<&'a str> {
    for sentence in text.split('.') {
        if sentence.contains(pattern) {
            return Some(sentence.trim());
        }
    }
    
    None
}

/// 统计单词出现次数
/// 
/// # 示例
/// ```
/// let text = "hello world hello";
/// let count = text_analyzer::count_word(text, "hello");
/// assert_eq!(count, 2);
/// ```
pub fn count_word(text: &str, word: &str) -> usize {
    text.split_whitespace()
        .filter(|w| w == &word)
        .count()
}
```

### 9.7.3 使用库

**创建二进制项目**：

```bash
cargo new text_analyzer_cli
cd text_analyzer_cli
```

**修改 `Cargo.toml`**：

```toml
[dependencies]
text_analyzer = { path = "../text_analyzer" }
```

**`src/main.rs`**：

```rust
use text_analyzer::{longest_word, find_sentence, count_word};
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    
    if args.len() < 3 {
        eprintln!("用法: {} <文本> [模式]", args[0]);
        std::process::exit(1);
    }
    
    let text = &args[1];
    let pattern = &args[2];
    
    // 查找最长的单词
    let longest = longest_word(text);
    println!("最长的单词: {}", longest);
    
    // 查找包含模式的句子
    match find_sentence(text, pattern) {
        Some(sentence) => println!("包含 '{}' 的句子: {}", pattern, sentence),
        None => println!("没有找到包含 '{}' 的句子", pattern),
    }
    
    // 统计单词出现次数
    let count = count_word(text, "Rust");
    println!("'Rust' 出现次数: {}", count);
}
```

### 9.7.4 添加测试

**`src/lib.rs`**（继续）：

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_longest_word() {
        let text = "hello world rust";
        let result = longest_word(text);
        assert_eq!(result, "hello");
    }
    
    #[test]
    fn test_find_sentence() {
        let text = "Rust is great. Rust is fast.";
        let result = find_sentence(text, "fast");
        assert_eq!(result, Some("Rust is fast"));
    }
    
    #[test]
    fn test_count_word() {
        let text = "hello world hello";
        let count = count_word(text, "hello");
        assert_eq!(count, 2);
    }
}
```

**运行测试**：

```bash
cargo test
```

---

## 9.8 本章小结

在本章中，我们学习了 Rust 的生命周期：

1. **为什么需要生命周期**：防止悬垂引用
2. **生命周期注解语法**：`'a` 标注
3. **函数中的生命周期**：标注输入和输出引用的关系
4. **结构体中的生命周期**：当结构体包含引用时
5. **生命周期省略规则**（三条规则）
6. **静态生命周期**（`'static`）
7. **实战**：实现引用安全的文本分析库

**关键要点**：
- 生命周期标注**不改变**实际生命周期
- 生命周期帮助编译器检查引用有效性
- 大多数情况下可以使用**生命周期省略规则**（不需要显式标注）
- `'static` 生命周期要**谨慎使用**

**下一步**：
在下一章中，我们将学习 **自动化测试**，这是编写可靠 Rust 代码的关键。

---

## 9.9 练习题

### 练习 1：预测输出

以下代码的输出是什么？如果有错误，说明原因。

```rust
fn main() {
    let r;
    {
        let x = 5;
        r = &x;
    }
    println!("r: {}", r);
}
```

### 练习 2：生命周期注解

为以下函数添加正确的生命周期注解：

```rust
fn longest_prefix(s1: &str, s2: &str) -> &str {
    // 返回 s1 和 s2 的最长公共前缀
}
```

### 练习 3：结构体生命周期

定义一个 `TextBlock` 结构体，包含：
- `content: &str`（文本内容）
- `author: &str`（作者）

为结构体实现方法：
- `new()`：创建新的 `TextBlock`
- `info()`：返回格式化的信息字符串

### 练习 4：生命周期省略

以下哪些函数可以省略生命周期注解？为什么？

```rust
fn foo(s: &str) -> &str { /* ... */ }
fn bar(s1: &str, s2: &str) -> &str { /* ... */ }
fn method(&self) -> &str { /* ... */ }
```

---

## 9.10 扩展阅读

- [Rust Book: Understanding Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)
- [Rust By Example: Lifetimes](https://doc.rust-lang.org/rust-by-example/scope/lifetime.html)
- [Lifetime Elision in Rust](https://doc.rust-lang.org/nightly/reference/lifetime-elision.html)

---

**下一章 →** [第10章：自动化测试](../part2/10-testing.md)
