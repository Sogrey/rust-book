# 第8章：泛型与 Trait

> "泛型让你编写灵活的代码，Trait 让你定义共享的行为。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 使用**泛型**编写可复用的代码
- 定义和实现 **Trait**（类似其他语言的接口）
- 使用 **Trait 对象**实现多态
- 掌握常用标准库 Trait
- 完成实战：实现通用数据结构

---

## 8.1 泛型数据类型

### 8.1.1 什么是泛型？

**泛型（Generics）** 允许你编写**参数化类型**的代码，类似于：
- C++ 的模板（Template）
- Java 的泛型（Generics）
- C# 的泛型（Generics）
- Python 的 `TypeVar`（类型提示）

**不使用泛型（重复代码）**：

```rust
fn largest_i32(list: &[i32]) -> i32 {
    let mut largest = list[0];
    
    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    
    largest
}

fn largest_char(list: &[char]) -> char {
    let mut largest = list[0];
    
    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    
    largest
}
```

**使用泛型（消除重复）**：

```rust
fn largest<T: PartialOrd + Copy>(list: &[T]) -> T {
    let mut largest = list[0];
    
    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    
    largest
}

fn main() {
    let numbers = vec![34, 50, 25, 100, 65];
    let result = largest(&numbers);
    println!("最大的数字是 {}", result);
    
    let chars = vec!['y', 'm', 'a', 'q'];
    let result = largest(&chars);
    println!("最大的字符是 {}", result);
}
```

### 8.1.2 在函数中使用泛型

**语法**：在函数名后添加 `<T>`，其中 `T` 是类型参数。

```rust
fn largest<T>(list: &[T]) -> T {
    // ...
}
```

**多个类型参数**：

```rust
fn combine<T, U>(a: T, b: U) -> (T, U) {
    (a, b)
}
```

### 8.1.3 Trait 约束（Trait Bounds）

上面的 `largest` 函数不能直接编译，因为不是所有类型都能用 `>` 比较。

**需要使用 Trait 约束**：

```rust
fn largest<T: PartialOrd + Copy>(list: &[T]) -> T {
    //          ↑ Trait 约束：T 必须实现 PartialOrd 和 Copy
    let mut largest = list[0];
    
    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    
    largest
}
```

**`PartialOrd`**：允许部分排序（可以使用 `>` 运算符）
**`Copy`**：允许栈复制（因为返回值需要复制）

### 8.1.4 在结构体中使用泛型

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer_point = Point { x: 5, y: 10 };
    let float_point = Point { x: 1.0, y: 4.0 };
    
    println!("整数点: ({}, {})", integer_point.x, integer_point.y);
    println!("浮点数点: ({}, {})", float_point.x, float_point.y);
}
```

**多个泛型参数**：

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

fn main() {
    let mixed_point = Point { x: 5, y: 4.0 };
    println!("混合点: ({}, {})", mixed_point.x, mixed_point.y);
}
```

### 8.1.5 在枚举中使用泛型

Rust 标准库的 `Option` 和 `Result` 就是泛型枚举：

```rust
enum Option<T> {
    Some(T),
    None,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

**自定义泛型枚举**：

```rust
enum MyResult<T, E> {
    Success(T),
    Error(E),
}

fn main() {
    let s: MyResult<i32, String> = MyResult::Success(42);
    let e: MyResult<i32, String> = MyResult::Error("错误".to_string());
}
```

### 8.1.6 泛型代码的性能

**重要**：Rust 的泛型是**单态化（Monomorphization）**的，没有运行时开销！

**示例**：

```rust
fn main() {
    let integer = Some(5);
    let float = Some(5.0);
}
```

**编译时**，Rust 会生成具体类型的版本：

```rust
// 这是编译器生成的（你不需要写）
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}
```

**所以**：泛型代码的性能 = 手写具体类型代码的性能！

---

## 8.2 Trait：定义共享行为

### 8.2.1 什么是 Trait？

**Trait**（特征）定义了某种类型必须提供的行为。类似于：
- Java 的接口（Interface）
- C++ 的纯虚函数（Pure Virtual Function）
- Python 的抽象基类（ABC）
- Go 的接口（Interface）

### 8.2.2 定义 Trait

使用 `trait` 关键字定义 trait。

```rust
// 定义 Summary trait
trait Summary {
    fn summarize(&self) -> String;  // 方法签名（没有函数体）
}
```

### 8.2.3 为类型实现 Trait

使用 `impl Trait for Type` 语法。

```rust
struct NewsArticle {
    headline: String,
    location: String,
    author: String,
    content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}, by {} ({})", self.headline, self.author, self.location)
    }
}

struct Tweet {
    username: String,
    content: String,
    reply: bool,
    retweet: bool,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}

fn main() {
    let tweet = Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("当然，你喜欢数字 1"),
        reply: false,
        retweet: false,
    };
    
    println!("新推文: {}", tweet.summarize());
}
```

### 8.2.4 默认实现

Trait 的方法可以有**默认实现**。

```rust
trait Summary {
    fn summarize(&self) -> String {
        String::from("(阅读更多...)")  // 默认实现
    }
}

// 使用默认实现
impl Summary for NewsArticle {}  // 不需要提供 summarize 方法

fn main() {
    let article = NewsArticle {
        headline: String::from("标题"),
        location: String::from("纽约"),
        author: String::from("作者"),
        content: String::from("内容"),
    };
    
    println!("文章: {}", article.summarize());  // 输出: (阅读更多...)
}
```

**覆盖默认实现**：

```rust
impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)  // 覆盖默认实现
    }
}
```

### 8.2.5 Trait 作为参数

**接受实现特定 Trait 的类型**：

```rust
// 方法1：impl Trait 语法（简洁）
fn notify(item: &impl Summary) {
    println!("突发新闻！{}", item.summarize());
}

// 方法2：Trait Bound 语法（更灵活）
fn notify<T: Summary>(item: &T) {
    println!("突发新闻！{}", item.summarize());
}
```

**两种语法的区别**：
- `impl Trait`：简洁，适合简单情况
- `Trait Bound`：可以指定多个泛型参数

### 8.2.6 多个 Trait Bound

```rust
// 使用 + 指定多个 trait bound
fn notify<T: Summary + Display>(item: &T) {
    // ...
}

// 使用 where 子句（更清晰）
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{
    // ...
}
```

### 8.2.7 返回实现 Trait 的类型

```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("当然，你喜欢数字 1"),
        reply: false,
        retweet: false,
    }
}
```

**限制**：只能返回**一种具体类型**。

```rust
// ❌ 错误：返回了两种类型
fn returns_summarizable(switch: bool) -> impl Summary {
    if switch {
        NewsArticle { /* ... */ }
    } else {
        Tweet { /* ... */ }
    }
    // 编译错误：返回类型不一致
}
```

---

## 8.3 Trait 对象

### 8.3.1 什么是 Trait 对象？

**Trait 对象**（Trait Object）允许你在运行时处理**不同类型的值**，只要它们实现了相同的 trait。

**语法**：`&dyn Trait` 或 `Box<dyn Trait>`

### 8.3.2 使用 Trait 对象

```rust
trait Draw {
    fn draw(&self);
}

struct Button {
    width: u32,
    height: u32,
    label: String,
}

impl Draw for Button {
    fn draw(&self) {
        println!("绘制按钮: {}", self.label);
    }
}

struct TextField {
    width: u32,
    height: u32,
    placeholder: String,
}

impl Draw for TextField {
    fn draw(&self) {
        println!("绘制文本框: {}", self.placeholder);
    }
}

// 使用 trait 对象
fn draw_all(shapes: &[&dyn Draw]) {
    for shape in shapes {
        shape.draw();
    }
}

fn main() {
    let button = Button {
        width: 50,
        height: 30,
        label: String::from("确定"),
    };
    
    let text_field = TextField {
        width: 200,
        height: 30,
        placeholder: String::from("请输入..."),
    };
    
    let shapes: Vec<&dyn Draw> = vec![&button, &text_field];
    draw_all(&shapes);
}
```

### 8.3.3 `Box<dyn Trait>` vs `&dyn Trait`

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| `&dyn Trait` | Trait 对象的引用 | 借用 trait 对象 |
| `Box<dyn Trait>` | 堆分配的 trait 对象 | 拥有 trait 对象 |

```rust
// 使用 Box<dyn Trait>（拥有所有权）
fn create_drawables() -> Vec<Box<dyn Draw>> {
    vec![
        Box::new(Button { /* ... */ }),
        Box::new(TextField { /* ... */ }),
    ]
}
```

### 8.3.4 对象安全性（Object Safety）

不是所有 trait 都可以作为 trait 对象。**对象安全性**规则：

**必须满足**：
1. 方法不接受 `self` 作为参数类型
2. 方法不返回 `Self`
3. 方法不使用泛型类型参数

**示例：不对象安全的 trait**

```rust
trait NotObjectSafe {
    fn new() -> Self;  // ❌ 返回 Self，不能作为 trait 对象
}
```

---

## 8.4 常用标准库 Trait

### 8.4.1 `Display` trait

用于**用户友好的格式化**。

```rust
use std::fmt;

struct Point {
    x: i32,
    y: i32,
}

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

fn main() {
    let p = Point { x: 3, y: 4 };
    println!("点: {}", p);  // 使用 Display trait
}
```

### 8.4.2 `Debug` trait

用于**调试友好的格式化**（包括类型名、字段名）。

```rust
#[derive(Debug)]  // ← 自动生成 Debug 实现
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p = Point { x: 3, y: 4 };
    println!("点: {:?}", p);  // 使用 Debug trait
    println!("点: {:#?}", p);  // 美化输出
}
```

### 8.4.3 `PartialEq` 和 `Eq` trait

用于**比较相等性**。

```rust
#[derive(PartialEq, Eq)]  // ← 自动生成 PartialEq 和 Eq 实现
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 3, y: 4 };
    let p2 = Point { x: 3, y: 4 };
    let p3 = Point { x: 5, y: 6 };
    
    println!("p1 == p2: {}", p1 == p2);  // true
    println!("p1 == p3: {}", p1 == p3);  // false
}
```

### 8.4.4 `PartialOrd` 和 `Ord` trait

用于**比较大小**。

```rust
#[derive(PartialOrd, Ord, PartialEq, Eq)]  // ← 自动生成比较 trait
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 3, y: 4 };
    let p2 = Point { x: 5, y: 6 };
    
    println!("p1 < p2: {}", p1 < p2);  // true
    println!("最大: {:?}", p1.max(p2));  // p2
}
```

### 8.4.5 `Clone` 和 `Copy` trait

用于**复制**。

```rust
#[derive(Clone, Copy)]  // ← 自动生成 Clone 和 Copy 实现
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 3, y: 4 };
    let p2 = p1;  // Copy（因为实现了 Copy trait）
    
    println!("p1: ({}, {}), p2: ({}, {})", p1.x, p1.y, p2.x, p2.y);
}
```

### 8.4.6 `Default` trait

用于**默认值**。

```rust
#[derive(Default)]  // ← 自动生成 Default 实现
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p: Point = Default::default();  // 使用默认值
    println!("p: ({}, {})", p.x, p.y);  // (0, 0)
    
    let p = Point {
        x: 5,
        ..Default::default()  // 使用默认值填充其他字段
    };
    println!("p: ({}, {})", p.x, p.y);  // (5, 0)
}
```

---

## 8.5 实战：实现通用数据结构

让我们应用本章学到的知识，实现一个**通用链表**。

### 8.5.1 需求分析

实现单向链表，支持：
- 在头部插入元素
- 在尾部插入元素
- 删除元素
- 遍历链表

### 8.5.2 定义链表节点

```rust
// 链表节点
struct Node<T> {
    value: T,
    next: Option<Box<Node<T>>>,  // 使用 Box 在堆上分配
}

impl<T> Node<T> {
    fn new(value: T) -> Self {
        Node {
            value,
            next: None,
        }
    }
}
```

### 8.5.3 定义链表

```rust
// 链表
struct LinkedList<T> {
    head: Option<Box<Node<T>>>,
}

impl<T> LinkedList<T> {
    // 创建空链表
    fn new() -> Self {
        LinkedList { head: None }
    }
    
    // 在头部插入元素
    fn push_front(&mut self, value: T) {
        let mut new_node = Box::new(Node::new(value));
        new_node.next = self.head.take();  // 取走当前的 head
        self.head = Some(new_node);
    }
    
    // 遍历链表
    fn iter(&self) -> LinkedListIter<T> {
        LinkedListIter {
            current: self.head.as_ref().map(|node| node.as_ref()),
        }
    }
}
```

### 8.5.4 实现迭代器

```rust
// 链表迭代器
struct LinkedListIter<'a, T> {
    current: Option<&'a Node<T>>,
}

impl<'a, T> Iterator for LinkedListIter<'a, T> {
    type Item = &'a T;
    
    fn next(&mut self) -> Option<Self::Item> {
        match self.current.take() {
            Some(node) => {
                self.current = node.next.as_ref().map(|n| n.as_ref());
                Some(&node.value)
            },
            None => None,
        }
    }
}

// 为 LinkedList 实现 IntoIterator（允许 for 循环）
impl<T> IntoIterator for LinkedList<T> {
    type Item = T;
    type IntoIter = LinkedListIntoIter<T>;
    
    fn into_iter(self) -> Self::IntoIter {
        LinkedListIntoIter {
            current: self.head,
        }
    }
}

// 消费型迭代器（获取所有权）
struct LinkedListIntoIter<T> {
    current: Option<Box<Node<T>>>,
}

impl<T> Iterator for LinkedListIntoIter<T> {
    type Item = T;
    
    fn next(&mut self) -> Option<Self::Item> {
        match self.current.take() {
            Some(node) => {
                self.current = node.next;
                Some(node.value)
            },
            None => None,
        }
    }
}
```

### 8.5.5 使用链表

```rust
fn main() {
    let mut list = LinkedList::new();
    
    // 插入元素
    list.push_front(3);
    list.push_front(2);
    list.push_front(1);
    
    // 使用迭代器遍历
    println!("链表元素:");
    for value in &list {
        println!("{}", value);
    }
    
    // 使用 into_iter 获取所有权
    println!("\n消费链表:");
    for value in list {
        println!("{}", value);
    }
}
```

### 8.5.6 练习任务

**任务1**：扩展链表，支持：
- `push_back()`：在尾部插入元素
- `pop_front()`：删除头部元素
- `pop_back()`：删除尾部元素

**任务2**：为链表实现 `Display` trait，格式化输出。

**任务3**：实现双向链表（每个节点有 `prev` 和 `next` 指针）。

---

## 8.6 本章小结

在本章中，我们学习了 Rust 的泛型和 Trait：

1. **泛型数据类型**：编写可复用的代码（`Point<T>`）
2. **Trait**：定义共享的行为（`trait Summary`）
3. **Trait 约束**：限制泛型类型必须实现特定 trait（`<T: Trait>`）
4. **Trait 对象**：运行时多态（`&dyn Trait`、`Box<dyn Trait>`）
5. **常用标准库 Trait**：`Display`、`Debug`、`PartialEq`、`Ord`、`Clone`、`Default`
6. **实战**：实现通用链表数据结构

**关键要点**：
- 泛型提供代码复用，没有运行时开销（单态化）
- Trait 定义共享行为，类似其他语言的接口
- Trait 对象允许运行时多态
- 使用 `#[derive(...)]` 自动生成常用 trait 实现

**下一步**：
在下一章中，我们将学习 Rust 最令人困惑的概念之一：**生命周期**（Lifetimes）。

---

## 8.7 练习题

### 练习 1：泛型函数

编写一个泛型函数 `reverse`，接受一个 `Vec<T>`，返回反转后的 `Vec<T>`。

**提示**：使用 `Clone` trait bound。

### 练习 2：自定义 Trait

定义一个 `Drawable` trait，包含 `draw()` 方法。为 `Circle`、`Square`、`Triangle` 实现该 trait。

### 练习 3：Trait 对象

使用 Trait 对象，创建一个 `Vec<Box<dyn Drawable>>`，存储多种图形并调用 `draw()` 方法。

### 练习 4：通用数据结构

实现一个**栈（Stack）** 数据结构，支持：
- `push()`：压入元素
- `pop()`：弹出元素
- `peek()`：查看栈顶元素（不弹出）
- `is_empty()`：判断是否为空

---

## 8.8 扩展阅读

- [Rust Book: Generic Types](https://doc.rust-lang.org/book/ch10-00-generics.html)
- [Rust Book: Traits](https://doc.rust-lang.org/book/ch10-02-traits.html)
- [Rust By Example: Generics](https://doc.rust-lang.org/rust-by-example/generics.html)
- [Rust By Example: Traits](https://doc.rust-lang.org/rust-by-example/trait.html)

---

**下一章 →** [第9章：生命周期](../part2/09-lifetimes.md)
