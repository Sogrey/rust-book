# 第3章：深入理解所有权系统

> "所有权系统是 Rust 最独特的特性，它使 Rust 无需垃圾回收就能保证内存安全。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- **彻底理解**所有权系统的三条规则
- 掌握移动（Move）和复制（Copy）语义的区别
- 熟练使用引用和借用
- 理解切片（Slice）的工作原理
- 完成实战案例：字符串处理工具

**⚠️ 本章是最重要的章节！** 请务必理解每个示例。

---

## 3.1 所有权规则详解

让我们再次回顾所有权系统的**三条铁律**：

### 规则1：每个值都有一个所有者

```rust
fn main() {
    let s = String::from("hello");  // s 是这个值的所有者
    // 使用 s...
}  // ← 这里，s 离开作用域，值被丢弃
```

### 规则2：每个值在一个时间只能有一个所有者

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 的所有权移动给 s2，s1 不再有效
    
    // println!("{}", s1);  // ❌ 编译错误
    println!("{}", s2);      // ✅ 正确
}
```

### 规则3：当所有者离开作用域，值会被丢弃（dropped）

```rust
fn main() {
    let s = String::from("hello");  // 申请内存（堆上）
    // 使用 s...
}  // ← 自动调用 `drop` 函数，释放内存（堆上）
```

**这类似于 C++ 的 RAII（Resource Acquisition Is Initialization）模式**。

### 3.1.1 作用域（Scope）详解

**作用域**是代码中变量有效的范围。

```rust
fn main() {
    // ← s 不可用（尚未声明）
    
    let s = "hello";  // ← s 开始可用（进入作用域）
    
    // ← 可以使用 s
    println!("{}", s);
    
}  // ← s 离开作用域（被丢弃）
   // ← s 不再可用
```

**作用域嵌套**：

```rust
fn main() {
    let outer_var = 10;  // 外层变量
    
    {
        let inner_var = 20;  // 内层变量
        println!("外层: {}, 内层: {}", outer_var, inner_var);
    }  // inner_var 在这里被丢弃
    
    println!("外层: {}", outer_var);
    // println!("内层: {}", inner_var);  // ❌ 错误！inner_var 已离开作用域
}
```

### 3.1.2 `String` 类型的内存布局

理解所有权，必须理解内存布局。

**字符串字面量**（如 `"hello"`）：
```
栈（Stack）:
┌──────────┐
│ "hello"  │  ← 直接存储在栈上（硬编码到可执行文件中）
└──────────┘
```

**`String` 类型**（如 `String::from("hello")`）：
```
栈（Stack）:
┌──────────┐
│ 指针     │ ─────→ 堆（Heap）:
│ 长度: 5  │         ┌──────────┐
│ 容量: 5  │         │ "hello"  │
└──────────┘         └──────────┘
```

- **指针**：指向堆上字符串的起始位置
- **长度**：当前字符串使用的字节数
- **容量**：堆上分配的总字节数

**为什么 `String` 需要堆分配？**
- 因为编译时不知道字符串大小
- 字符串内容可以在运行时增长

### 3.1.3 丢弃（Drop）机制

当 `String` 离开作用域时，Rust 会自动调用 `drop` 函数释放堆内存。

```rust
fn main() {
    let s = String::from("hello");  // 申请堆内存
    
    // 使用 s...
    
}  // ← 这里，Rust 自动调用 `drop(s)`，释放堆内存
   // 类似于 C++ 的析构函数
```

**这防止了内存泄漏！**

**对比其他语言**：

| 语言 | 内存管理方式 | 问题 |
|------|-------------|------|
| C | 手动 `malloc/free` | 容易忘记 `free`，导致内存泄漏或双重释放 |
| C++ | 手动 `new/delete` 或 RAII | 忘记 `delete` 会泄漏；异常安全复杂 |
| Java/Python | 垃圾回收（GC） | 运行时开销；停顿（Stop-the-world） |
| Rust | 所有权系统（编译时） | 无运行时开销；编译时保证安全 |

---

## 3.2 移动与复制语义

### 3.2.1 移动（Move）语义详解

**移动**是 Rust 默认的行为：当将一个值赋给另一个变量时，所有权转移。

```rust
fn main() {
    let s1 = String::from("hello");
    
    let s2 = s1;  // ← s1 的所有权**移动**给 s2
    
    // 此时：
    // - s1 不再有效（被移动到 s2）
    // - s2 成为新的所有者
    
    // println!("{}", s1);  // ❌ 编译错误
    println!("{}", s2);      // ✅ 正确
}
```

**移动的底层实现**：

```
移动前：
栈（s1）:
┌──────────┐
│ 指针     │ ─────→ 堆: "hello"
│ 长度: 5  │
│ 容量: 5  │
└──────────┘

移动后：
栈（s1）:               栈（s2）:
┌──────────┐            ┌──────────┐
│ (无效)    │    ───→   │ 指针     │ ─────→ 堆: "hello"
│ (无效)    │            │ 长度: 5  │
│ (无效)    │            │ 容量: 5  │
└──────────┘            └──────────┘

← s1 的栈数据被**复制**给 s2，但 s1 被标记为无效
← 堆数据**不被复制**（这就是移动比深拷贝快的原因）
```

**为什么 `s1` 被标记为无效？**
- 防止**双重释放**（double free）：如果 `s1` 和 `s2` 都指向同一块堆内存，离开作用域时会尝试释放两次（导致未定义行为）。

### 3.2.2 浅拷贝 vs 深拷贝

**浅拷贝（Shallow Copy）**：只拷贝指针（不拷贝数据）。

**深拷贝（Deep Copy）**：拷贝指针 + 拷贝数据。

**Rust 的移动是浅拷贝 + 原变量标记为无效**。

**对比其他语言**：

```cpp
// C++：默认是深拷贝（可能很慢）
std::string s1 = "hello";
std::string s2 = s1;  // 深拷贝（s1 和 s2 各有各的内存）

// Rust：移动（快，但没有深拷贝开销）
let s1 = String::from("hello");
let s2 = s1;  // 浅拷贝 + s1 标记为无效（高效！）
```

### 3.2.3 克隆（Clone）：深拷贝

如果你**真的需要**深拷贝，调用 `clone()` 方法：

```rust
fn main() {
    let s1 = String::from("hello");
    
    let s2 = s1.clone();  // ← 深拷贝（堆数据也被复制）
    
    println!("s1: {}, s2: {}", s1, s2);  // ✅ 都有效
}
```

**`clone()` 的内存布局**：

```
克隆前：
栈（s1）:
┌──────────┐
│ 指针     │ ─────→ 堆1: "hello"
│ 长度: 5  │
│ 容量: 5  │
└──────────┘

克隆后：
栈（s1）:                栈（s2）:
┌──────────┐              ┌──────────┐
│ 指针     │ ─→ 堆1: "hello"   │ 指针     │ ─→ 堆2: "hello"
│ 长度: 5  │              │ 长度: 5  │
│ 容量: 5  │              │ 容量: 5  │
└──────────┘              └──────────┘

← 现在有两个独立的值，各有各的堆内存
```

**注意**：`clone()` 可能很昂贵（性能开销），谨慎使用！

### 3.2.4 复制（Copy）trait

对于**完全存储在栈上**的类型，Rust 会自动**复制**（而不是移动）。

**实现了 `Copy` trait 的类型**：
- 所有整数类型（`i32`、`u32`、`i64` 等）
- 布尔类型（`bool`）
- 字符类型（`char`）
- 浮点数类型（`f32`、`f64`）
- 元组（如果所有元素都实现 `Copy`）

```rust
fn main() {
    let x = 5;       // x 是 i32（实现 Copy）
    let y = x;        // ← x 被**复制**给 y（不是移动）
    
    println!("x: {}, y: {}", x, y);  // ✅ 都有效
}
```

**为什么栈数据可以复制？**
- 因为复制栈数据很**廉价**（固定大小，通常在几个字节内）
- 不需要担心双重释放（栈数据在离开作用域时自动弹出）

### 3.2.5 `Copy` 和 `Drop` 是互斥的

**规则**：如果一个类型实现了 `Drop` trait（自定义析构逻辑），就不能实现 `Copy` trait。

**原因**：
- 如果类型有堆分配（如 `String`），实现 `Copy` 会导致浅拷贝 + 双重释放
- 所以堆分配的类型通常不实现 `Copy`

```rust
// ❌ 错误示例：同时实现 Copy 和 Drop
#[derive(Copy, Clone)]  // 尝试实现 Copy
struct MyStruct {
    data: String,  // ← String 实现了 Drop
}

// 编译错误：the trait `Copy` may not be implemented for this type
```

### 3.2.6 函数参数与返回值的所有权

将值传递给函数时，会发生移动或复制。

```rust
fn main() {
    let s = String::from("hello");  // s 进入作用域
    
    takes_ownership(s);  // ← s 的所有权移动给函数
    // println!("{}", s);  // ❌ 错误！s 不再有效
    
    let x = 5;  // x 进入作用域
    
    makes_copy(x);  // ← x 被复制给函数
    println!("{}", x);  // ✅ 正确！x 仍然有效（i32 实现 Copy）
}

fn takes_ownership(some_string: String) {
    println!("{}", some_string);
}  // ← some_string 离开作用域，内存被释放

fn makes_copy(some_integer: i32) {
    println!("{}", some_integer);
}  // ← some_integer 离开作用域，但因为是 i32（Copy），什么都不发生
```

**返回值也会转移所有权**：

```rust
fn main() {
    let s1 = gives_ownership();  // ← 函数的返回值移动给 s1
    
    let s2 = String::from("hello");  // s2 进入作用域
    
    let s3 = takes_and_gives_back(s2);  // ← s2 移动进函数，函数的返回值移动给 s3
    // println!("{}", s2);  // ❌ 错误！s2 不再有效
    
    println!("s1: {}, s3: {}", s1, s3);
}

fn gives_ownership() -> String {
    let some_string = String::from("yours");  // some_string 进入作用域
    some_string  // ← 返回 some_string，移动给调用者
}

fn takes_and_gives_back(a_string: String) -> String {
    a_string  // ← 返回 a_string，移动给调用者
}
```

**这种模式太常见了！** 每次都想用某个值，然后又把所有权返回，很繁琐。

**解决方案：使用引用（References）** → 见 3.3 节。

---

## 3.3 引用与借用规则

### 3.3.1 什么是引用？

**引用**允许你**使用值而不取得其所有权**。

```rust
fn main() {
    let s1 = String::from("hello");
    
    let len = calculate_length(&s1);  // ← 传递引用（借用）
    
    println!("'{}' 的长度是 {}", s1, len);  // ✅ s1 仍然有效！
}

fn calculate_length(s: &String) -> usize {
    s.len()
}  // ← s 离开作用域，但因为它不拥有引用的值，所以什么都不发生
```

**关键符号**：
- `&`：**创建**引用（借用）
- `*`：**解引用**（访问引用指向的值）

**类比**：
- 所有权 = 拥有这本书
- 引用 = 借这本书（看完后归还）

### 3.3.2 不可变引用（Immutable References）

```rust
fn main() {
    let s = String::from("hello");
    
    let r1 = &s;  // ← 不可变引用
    let r2 = &s;  // ← 另一个不可变引用（允许）
    
    println!("r1: {}, r2: {}", r1, r2);
}
```

**规则**：可以有**多个不可变引用**（因为不会修改数据）。

### 3.3.3 可变引用（Mutable References）

如果你需要修改借用的值，使用 `&mut`。

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &mut s;  // ← 可变引用
    r1.push_str(", world");
    
    println!("{}", r1);
}
```

**关键规则**：**任意时刻，要么有多个不可变引用，要么有一个可变引用（不能同时存在）**。

**❌ 错误示例1：多个可变引用**

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &mut s;
    let r2 = &mut s;  // ❌ 编译错误！不能同时有两个可变引用
    
    println!("{}, {}", r1, r2);
}
```

**为什么？** 防止**数据竞争（Data Race）**。

**✅ 正确做法：使用作用域分隔**

```rust
fn main() {
    let mut s = String::from("hello");
    
    {
        let r1 = &mut s;
        r1.push_str(", world");
        println!("{}", r1);
    }  // ← r1 离开作用域
    
    let r2 = &mut s;  // ✅ 现在可以创建新的可变引用
    r2.push_str("!");
    println!("{}", r2);
}
```

**❌ 错误示例2：不可变引用与可变引用共存**

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;      // ← 不可变引用
    let r2 = &s;      // ← 另一个不可变引用
    let r3 = &mut s;  // ❌ 编译错误！已有不可变引用，不能创建可变引用
    
    println!("{}, {}, {}", r1, r2, r3);
}
```

**为什么？** 如果有一个可变引用，Rust 会假设你将要修改数据。如果在修改的同时还有不可变引用，会导致读取到不一致的数据。

**✅ 正确做法：在最后一个不可变引用使用后，才能创建可变引用**

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;  // ← 不可变引用
    let r2 = &s;  // ← 另一个不可变引用
    println!("{} and {}", r1, r2);
    // ← r1 和 r2 在这里之后不再使用
    
    let r3 = &mut s;  // ✅ 现在可以创建可变引用
    r3.push_str(", world");
    println!("{}", r3);
}
```

**注意**：Rust 的编译器非常智能，它使用**非词法作用域（NLL）**来分析引用何时不再使用。

### 3.3.4 悬垂引用（Dangling References）

**悬垂引用**是指引用已经释放的内存。

**❌ 错误示例（其他语言常见）**：

```rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String {
    let s = String::from("hello");  // s 进入作用域
    &s  // ❌ 编译错误！返回局部变量的引用
}  // ← s 离开作用域，内存被释放
   // ← 返回的引用指向已释放的内存（悬垂引用）
```

**✅ 正确做法：返回所有权（移动）**

```rust
fn main() {
    let string = no_dangle();
    println!("{}", string);
}

fn no_dangle() -> String {
    let s = String::from("hello");
    s  // ✅ 返回所有权（移动），没有悬垂引用
}
```

**Rust 编译器会确保引用永远有效**（通过生命周期检查，见第9章）。

### 3.3.5 引用的引用

你可以创建指向引用的引用。

```rust
fn main() {
    let s = String::from("hello");
    let r1 = &s;      // 引用 String
    let r2 = &r1;     // 引用 &String
    
    println!("s: {}, r1: {}, r2: {}", s, r1, r2);
}
```

**解引用**：

```rust
fn main() {
    let x = 5;
    let y = &x;       // y 是 &i32
    
    println!("x: {}, y: {}", x, *y);  // *y 解引用，得到 5
}
```

---

## 3.4 切片（Slice）类型

### 3.4.1 什么是切片？

**切片（Slice）**是对集合（如数组、字符串）中**连续元素序列**的引用。

**切片的类型**：`&[T]`（例如 `&[i32]`、`&str`）

### 3.4.2 字符串切片（`&str`）

字符串切片引用字符串的一部分。

```rust
fn main() {
    let s = String::from("hello world");
    
    let hello = &s[0..5];   // ← 引用索引 0 到 4（不包含 5）
    let world = &s[6..11];  // ← 引用索引 6 到 10（不包含 11）
    
    println!("hello: {}, world: {}", hello, world);
}
```

**语法**：`&s[start..end]`
- `start`：起始索引（包含）
- `end`：结束索引（不包含）

**简写**：

```rust
fn main() {
    let s = String::from("hello");
    
    let slice1 = &s[0..2];  // "he"
    let slice2 = &s[..2];    // 等同于 [0..2]
    
    let slice3 = &s[2..s.len()];  // "llo"
    let slice4 = &s[2..];         // 等同于 [2..s.len()]
    
    let slice5 = &s[0..s.len()];  // 整个字符串
    let slice6 = &s[..];          // 等同于 [0..s.len()]
}
```

### 3.4.3 字符串字面量是切片

```rust
fn main() {
    let s = "Hello, world!";  // s 的类型是 &str（字符串切片）
}
```

**为什么？** 因为字符串字面量存储在二进制文件中（不可变），所以类型为 `&str`（引用）。

### 3.4.4 数组切片

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    let slice = &a[1..3];  // ← 引用 a[1] 和 a[2]
    
    println!("切片: {:?}", slice);  // [2, 3]
}
```

**切片的类型**：`&[i32]`（整数数组的切片）

### 3.4.5 使用切片改写函数

**❌ 不好的做法**：使用索引

```rust
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }
    
    s.len()
}
```

**问题**：返回的是索引（usize），如果字符串改变，索引就无效了。

**✅ 好的做法**：返回切片

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}
```

**好处**：切片保证引用有效性（如果有修改，编译器会报错）。

**更通用的函数签名**：

```rust
fn first_word(s: &str) -> &str {  // ← 接受 &str，而不是 &String
    // ...
}
```

**为什么？** `&String` 可以自动转换为 `&str`（通过**解引用强制转换**，Deref coercion）。

```rust
fn main() {
    let my_string = String::from("hello world");
    
    // first_word 接受 &String
    let word = first_word(&my_string);
    
    // 也可以接受字符串字面量（&str）
    let my_string_literal = "hello world";
    let word = first_word(my_string_literal);
}
```

---

## 3.5 实战案例：字符串处理工具

让我们应用本章学到的知识，编写一个字符串处理工具。

### 3.5.1 需求

编写一个函数，接收一个字符串，返回：
1. 第一个单词
2. 第二个单词
3. 单词总数

### 3.5.2 版本1：基础实现

```rust
fn main() {
    let s = String::from("hello world rust");
    
    let first = first_word(&s);
    let (second, count) = second_word_and_count(&s);
    
    println!("第一个单词: {}", first);
    println!("第二个单词: {}", second);
    println!("单词总数: {}", count);
}

/// 返回第一个单词（作为切片）
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
    
    &s[..]
}

/// 返回第二个单词和单词总数
fn second_word_and_count(s: &str) -> (&str, usize) {
    let bytes = s.as_bytes();
    let mut count = 0;
    let mut first_space = None;
    let mut second_start = None;
    
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            count += 1;
            
            if first_space.is_none() {
                first_space = Some(i);
                second_start = Some(i + 1);
            } else {
                // 找到第二个空格
                return (&s[second_start.unwrap()..i], count + 1);
            }
        }
    }
    
    // 如果没有第二个单词
    if let Some(start) = second_start {
        return (&s[start..], count + 1);
    }
    
    ("", count)
}
```

### 3.5.3 版本2：使用迭代器（更优雅）

```rust
fn main() {
    let s = String::from("hello world rust");
    
    let words: Vec<&str> = s.split_whitespace().collect();
    
    if words.len() >= 1 {
        println!("第一个单词: {}", words[0]);
    }
    
    if words.len() >= 2 {
        println!("第二个单词: {}", words[1]);
    }
    
    println!("单词总数: {}", words.len());
}
```

**说明**：
- `split_whitespace()`：按空白字符分割字符串（返回迭代器）
- `collect()`：将迭代器收集到集合中（这里是 `Vec<&str>`）

### 3.5.4 练习：扩展字符串处理工具

**任务**：扩展上述程序，添加以下功能：

1. **反转字符串**（提示：使用 `chars().rev()`）
2. **判断回文**（提示：比较字符串和它的反转）
3. **统计每个字符出现的次数**（提示：使用 `HashMap`）

**参考实现**：

```rust
use std::collections::HashMap;

fn main() {
    let s = String::from("hello");
    
    println!("原字符串: {}", s);
    println!("反转: {}", reverse_string(&s));
    println!("是否回文: {}", is_palindrome(&s));
    
    let counts = char_counts(&s);
    println!("字符统计:");
    for (ch, count) in counts {
        println!("  '{}': {}", ch, count);
    }
}

/// 反转字符串
fn reverse_string(s: &str) -> String {
    s.chars().rev().collect()
}

/// 判断是否为回文
fn is_palindrome(s: &str) -> bool {
    let reversed = reverse_string(s);
    s == reversed
}

/// 统计字符出现次数
fn char_counts(s: &str) -> HashMap<char, i32> {
    let mut map = HashMap::new();
    
    for ch in s.chars() {
        let count = map.entry(ch).or_insert(0);
        *count += 1;
    }
    
    map
}
```

---

## 3.6 本章小结

在本章中，我们深入理解了 Rust 最核心的特性：**所有权系统**。

1. **所有权规则**：每个值有一个所有者；一个时间只能有一个所有者；所有者离开作用域时值被丢弃
2. **移动语义**：赋值或传参时，所有权转移（浅拷贝 + 原变量无效）
3. **克隆（Clone）**：深拷贝（堆数据也被复制），但有性能开销
4. **复制（Copy）**：栈数据的自动复制（实现 `Copy` trait 的类型）
5. **引用与借用**：使用值而不取得所有权；借用规则防止数据竞争和悬垂引用
6. **切片（Slice）**：对集合中连续元素的引用（`&str`、`&[T]`）
7. **实战案例**：字符串处理工具（使用切片和迭代器）

**关键要点**：
- 所有权系统是 Rust 内存安全的基石
- 移动语义避免了双重释放
- 借用规则在编译时防止数据竞争
- 切片确保引用有效性

**下一步**：
在下一章中，我们将学习**结构体（Struct）**和**枚举（Enum）**，这是自定义数据类型的基础。

---

## 3.7 练习题

### 练习 1：预测输出

以下代码的输出是什么？如果有错误，说明原因。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();
    println!("s1: {}, s2: {}", s1, s2);
}
```

### 练习 2：修复代码

修复以下代码，使其编译通过：

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;
    let r2 = &mut s;
    
    println!("{}, {}", r1, r2);
}
```

### 练习 3：切片操作

编写一个函数，接受字符串切片，返回第一个单词和其余部分。

**签名**：

```rust
fn split_first_word(s: &str) -> (&str, &str) {
    // 你的代码
}
```

### 练习 4：所有权转移

以下代码中，哪些变量在转移所有权后仍然有效？

```rust
fn main() {
    let s = String::from("hello");
    let x = 5;
    
    takes_ownership(s);
    makes_copy(x);
    
    println!("{}", s);  // 有效吗？
    println!("{}", x);  // 有效吗？
}

fn takes_ownership(s: String) {
    println!("{}", s);
}

fn makes_copy(i: i32) {
    println!("{}", i);
}
```

### 练习 5：字符串处理

编写一个程序，读取用户输入的字符串，然后：
1. 转换为大写
2. 反转字符串
3. 判断是否为回文

---

## 3.8 扩展阅读

- [Rust Book: Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [Rust Book: References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)
- [Rust Book: The Slice Type](https://doc.rust-lang.org/book/ch04-03-slice-type.html)

---

**下一章 →** [第4章：结构体与枚举](04-structs-enums.md)
