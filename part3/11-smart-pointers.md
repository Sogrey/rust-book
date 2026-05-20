# 第 11 章：智能指针

> **学习目标**：理解 Rust 中智能指针的概念、类型和应用场景，掌握 `Box<T>`、`Rc<T>`、`Arc<T>`、`RefCell<T>` 的使用方法，以及内部可变性的原理。

---

## 11.1 什么是指针与智能指针

在深入之前，我们先理清几个概念。

### 11.1.1 普通引用 vs 智能指针

**普通引用（`&T` 和 `&mut T`）**：
- 只是借用数据，不拥有数据
- 没有运行时开销（零成本抽象）
- 遵循借用规则（一个可变引用或多个不可变引用）

**智能指针**：
- 拥有它们所指向的数据
- 实现了 `Deref` 和 `Drop` trait
- 通常在堆上分配数据
- 有额外的元数据和运行时开销

### 11.1.2 智能指针的两大 Trait

所有智能指针都实现了两个关键 trait：

```rust
// Deref：允许像引用一样使用智能指针
trait Deref {
    type Target;
    fn deref(&self) -> &Self::Target;
}

// Drop：在智能指针离开作用域时自动清理资源
trait Drop {
    fn drop(&mut self);
}
```

这意味着你可以对智能指针使用 `*` 操作符解引用，且 Rust 会在适当的时候自动调用 `drop` 方法释放资源。

### 11.1.3 Rust 标准库中的智能指针

| 智能指针 | 特点 | 典型场景 |
|---------|------|---------|
| `Box<T>` | 堆分配，单一所有权 | 递归类型、大型数据、trait 对象 |
| `Rc<T>` | 引用计数，单线程共享 | 图结构、树结构、多个所有者 |
| `Arc<T>` | 原子引用计数，多线程共享 | 多线程数据共享 |
| `RefCell<T>` | 运行时借用检查，内部可变性 | 需要修改不可变引用指向的数据 |
| `Cow<T>` | 写时复制 | 可能修改也可能只读的场景 |
| `Cell<T>` | Copy 类型的内部可变性 | 简单类型的内部可变性 |
| `Mutex<T>` | 互斥锁，线程安全 | 多线程共享可变状态 |
| `Weak<T>` | 弱引用，不增加引用计数 | 打破循环引用 |

---

## 11.2 Box\<T\>：堆分配

### 11.2.1 为什么需要 Box

默认情况下，Rust 的所有数据都在栈上分配。栈分配速度快，但有以下限制：

1. **栈空间有限**：大型数据可能超过栈大小
2. **编译时必须知道大小**：递归类型无法在栈上分配
3. **数据转移开销**：栈上的大型数据每次转移都要拷贝

`Box<T>` 将数据放在堆上，栈上只保留一个指向堆数据的指针。

### 11.2.2 基本用法

```rust
fn main() {
    // 在堆上分配一个 i32
    let b = Box::new(5);
    println!("b = {}", b);  // 自动解引用，打印 5

    // Box 离开作用域时自动释放堆内存
    // 不需要手动 free/malloc
}
```

`Box<T>` 的内存布局：

```
栈上                堆上
┌─────────┐        ┌─────────┐
│ b       │───────>│   5     │
│ (指针)  │        │ (i32)   │
└─────────┘        └─────────┘
```

### 11.2.3 使用场景一：递归类型

Rust 在编译时必须知道类型的大小，但递归类型的大小无法确定。

```rust
// 错误！递归类型大小不确定
// enum List {
//     Cons(i32, List),
//     Nil,
// }

// 正确：使用 Box 将递归部分放到堆上
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use List::{Cons, Nil};

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("列表创建成功");
}
```

`Box<List>` 的大小是固定的（一个指针），编译器可以确定其大小。

### 11.2.4 使用场景二：大型数据转移

```rust
#[derive(Debug)]
struct LargeData {
    data: [u8; 10000],  // 10KB 的数据
}

fn process(data: LargeData) {
    println!("处理数据，大小: {} 字节", std::mem::size_of_val(&data));
}

fn main() {
    // 不使用 Box：每次传递都拷贝 10KB
    let data = LargeData { data: [0; 10000] };
    process(data);  // 拷贝 10KB

    // 使用 Box：只拷贝 8 字节的指针
    let boxed_data = Box::new(LargeData { data: [0; 10000] });
    process(*boxed_data);  // 解引用传递
}
```

### 11.2.5 使用场景三：Trait 对象

当需要存储不同类型但实现了相同 trait 的值时：

```rust
trait Draw {
    fn draw(&self);
}

struct Circle { radius: f64 }
struct Square { side: f64 }

impl Draw for Circle {
    fn draw(&self) {
        println!("绘制圆形，半径: {}", self.radius);
    }
}

impl Draw for Square {
    fn draw(&self) {
        println!("绘制正方形，边长: {}", self.side);
    }
}

fn main() {
    // Box<dyn Draw> 是动态大小的 trait 对象
    let shapes: Vec<Box<dyn Draw>> = vec![
        Box::new(Circle { radius: 3.0 }),
        Box::new(Square { side: 2.0 }),
    ];

    for shape in &shapes {
        shape.draw();
    }
}
```

### 11.2.6 Box 与 Deref 强制转换

`Box<T>` 实现了 `Deref<Target = T>`，所以可以像引用一样使用：

```rust
fn hello(name: &str) {
    println!("Hello, {}!", name);
}

fn main() {
    let name = Box::new(String::from("Rust"));
    // Box<String> -> &String -> &str（Deref 强制转换）
    hello(&name);
}
```

---

## 11.3 Deref Trait

### 11.3.1 自定义 Deref

```rust
use std::ops::Deref;

struct MyBox<T>(T);

impl<T> MyBox<T> {
    fn new(x: T) -> MyBox<T> {
        MyBox(x)
    }
}

impl<T> Deref for MyBox<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

fn main() {
    let x = MyBox::new(String::from("hello"));
    // *x 调用 deref()，得到 &String
    println!("{}", *x);  // hello

    // Deref 强制转换
    // MyBox<String> -> &String -> &str
    fn greet(name: &str) {
        println!("Hi, {}", name);
    }
    greet(&x);  // 自动转换
}
```

### 11.3.2 Deref 强制转换的规则

Rust 会在以下情况下自动进行 Deref 强制转换：

1. 从 `&T` 到 `&U`（当 `T: Deref<Target=U>` 时）
2. 从 `&mut T` 到 `&mut U`（当 `T: DerefMut<Target=U>` 时）
3. 从 `&mut T` 到 `&U`（当 `T: Deref<Target=U>` 时）

注意：不能从 `&T` 到 `&mut U`（不可变不能变为可变）。

### 11.3.3 Deref 与 DerefMut

```rust
use std::ops::{Deref, DerefMut};

struct Counter {
    value: i32,
}

impl Deref for Counter {
    type Target = i32;

    fn deref(&self) -> &Self::Target {
        &self.value
    }
}

impl DerefMut for Counter {
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.value
    }
}

fn main() {
    let mut counter = Counter { value: 0 };

    // 读取：调用 Deref::deref
    println!("当前值: {}", *counter);  // 0

    // 修改：调用 DerefMut::deref_mut
    *counter += 1;
    println!("递增后: {}", *counter);  // 1
}
```

---

## 11.4 Drop Trait

### 11.4.1 自动资源清理

```rust
struct Connection {
    name: String,
}

impl Drop for Connection {
    fn drop(&mut self) {
        println!("关闭连接: {}", self.name);
    }
}

fn main() {
    let conn1 = Connection {
        name: String::from("database"),
    };
    let conn2 = Connection {
        name: String::from("cache"),
    };

    println!("连接已建立");

    // 离开作用域时自动调用 Drop
    // 先 drop conn2（后创建的先销毁）
    // 再 drop conn1
}
```

输出：
```
连接已建立
关闭连接: cache
关闭连接: database
```

### 11.4.2 手动调用 drop

有时你需要在变量离开作用域之前提前释放资源：

```rust
struct FileResource {
    name: String,
}

impl Drop for FileResource {
    fn drop(&mut self) {
        println!("释放文件资源: {}", self.name);
    }
}

fn main() {
    let file1 = FileResource {
        name: String::from("config.txt"),
    };
    let file2 = FileResource {
        name: String::from("data.txt"),
    };

    println!("开始处理文件1");
    drop(file1);  // 手动调用，提前释放
    println!("文件1 已释放");

    // 这里仍然可以使用 file2
    println!("继续处理文件2");

    // file2 离开作用域时自动 drop
}
```

注意：调用 `drop()` 后，变量的所有权被转移，不能再使用。这是故意的设计——Rust 不允许你使用已释放的资源。

### 11.4.3 Drop 与 Copy

实现了 `Copy` trait 的类型不能实现 `Drop` trait。因为 `Copy` 类型在赋值时只是按位拷贝，Rust 无法追踪何时需要调用 `drop`。

---

## 11.5 Rc\<T\>：引用计数（单线程共享）

### 11.5.1 为什么需要 Rc

Rust 的所有权规则要求每个值只有一个所有者。但有些场景需要多个所有者共享同一份数据：

- 图结构中的节点可能被多个节点引用
- GUI 中的控件树，父控件和子控件互相引用
- 多个列表共享同一个尾部

`Rc<T>`（Reference Counted）通过引用计数来允许多个所有者。

### 11.5.2 基本用法

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(String::from("共享数据"));

    // clone 不拷贝数据，只增加引用计数
    let b = Rc::clone(&a);
    let c = Rc::clone(&a);

    println!("a 的引用计数: {}", Rc::strong_count(&a));  // 3
    println!("b 的引用计数: {}", Rc::strong_count(&b));  // 3
    println!("c 的引用计数: {}", Rc::strong_count(&c));  // 3

    // 三个变量指向同一份数据
    println!("a: {}", a);  // 共享数据
    println!("b: {}", b);  // 共享数据
    println!("c: {}", c);  // 共享数据

    // drop b
    drop(b);
    println!("drop b 后引用计数: {}", Rc::strong_count(&a));  // 2
}
```

### 11.5.3 Rc 的内存布局

```
栈上                          堆上
┌─────────┐                  ┌──────────────────┐
│ a (Rc)  │──┐               │ strong_count: 3  │
└─────────┘  │               │ weak_count: 0    │
┌─────────┐  ├──>           │ data: "共享数据"  │
│ b (Rc)  │──┤               └──────────────────┘
└─────────┘  │
┌─────────┐  │
│ c (Rc)  │──┘
└─────────┘
```

### 11.5.4 不可变共享

`Rc<T>` 只允许不可变借用。如果你需要修改共享数据，需要结合 `RefCell<T>`（后面介绍）。

```rust
use std::rc::Rc;

fn main() {
    let data = Rc::new(vec![1, 2, 3]);
    let shared1 = Rc::clone(&data);
    let shared2 = Rc::clone(&data);

    // 可以读取
    println!("{:?}", shared1);  // [1, 2, 3]

    // 不能修改！Rc 只提供不可变引用
    // shared1.push(4);  // 编译错误
}
```

### 11.5.5 实战：共享列表尾部

```rust
use std::rc::Rc;

enum List {
    Cons(i32, Rc<List>),
    Nil,
}

use List::{Cons, Nil};

fn main() {
    // 创建列表 [3, 2, 1]
    let a = Rc::new(Cons(1, Rc::new(Nil)));
    let b = Cons(2, Rc::clone(&a));
    let c = Cons(3, Rc::clone(&a));

    // b 和 c 共享 a 的尾部
    println!("b: ");
    print_list(&b);

    println!("c: ");
    print_list(&c);

    // 引用计数
    // a 的计数为 3：a 本身 + b 中 + c 中
    println!("a 引用计数: {}", Rc::strong_count(&a));  // 3
}

fn print_list(list: &List) {
    match list {
        Cons(val, tail) => {
            print!("{} -> ", val);
            print_list(tail);
        }
        Nil => println!("Nil"),
    }
}
```

> **重要**：`Rc<T>` 不是线程安全的。如果你需要在多个线程间共享数据，请使用 `Arc<T>`。

---

## 11.6 RefCell\<T\> 与内部可变性

### 11.6.1 借用规则回顾

Rust 的借用规则在**编译时**检查：
- 在任意时刻，你可以拥有要么一个可变引用，要么任意数量的不可变引用
- 引用必须始终有效

但有些场景需要在编译时合法（只有不可变引用）的情况下，在运行时修改数据。

### 11.6.2 内部可变性模式

`RefCell<T>` 将借用检查从**编译时**推迟到**运行时**：

```rust
use std::cell::RefCell;

fn main() {
    // RefCell 允许通过不可变引用修改内部数据
    let data = RefCell::new(vec![1, 2, 3]);

    // borrow() 获取不可变引用（运行时检查）
    let r1 = data.borrow();
    let r2 = data.borrow();  // 多个不可变引用 OK
    println!("r1: {:?}, r2: {:?}", r1, r2);
    // r1, r2 离开作用域后释放

    // borrow_mut() 获取可变引用（运行时检查）
    let mut w = data.borrow_mut();
    w.push(4);  // 修改数据
    println!("修改后: {:?}", data.borrow());  // [1, 2, 3, 4]
}
```

### 11.6.3 运行时违反借用规则会 panic

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(42);

    let r = data.borrow();  // 不可变借用
    // let mut w = data.borrow_mut();  // 运行时 panic!
    // 已经有不可变借用，不能再可变借用

    println!("r = {}", r);
    // r 离开作用域后，可变借用才可用
    let mut w = data.borrow_mut();  // OK
    *w = 100;
    println!("修改后 = {}", data.borrow());
}
```

### 11.6.4 RefCell 常用方法

```rust
use std::cell::RefCell;

fn main() {
    let cell = RefCell::new(String::from("hello"));

    // borrow() -> Ref<T>：不可变借用
    // borrow_mut() -> RefMut<T>：可变借用
    // try_borrow() -> Result<Ref<T>>：不 panic 版本
    // try_borrow_mut() -> Result<RefMut<T>>：不 panic 版本
    // replace(value) -> T：替换内部值，返回旧值
    // swap(&other) -> T：与另一个 RefCell 交换值
    // into_inner() -> T：消费 RefCell，返回内部值

    let old = cell.replace(String::from("world"));
    println!("旧值: {}", old);  // hello
    println!("新值: {}", cell.borrow());  // world
}
```

### 11.6.5 Rc + RefCell：多所有者 + 可变性

这是 Rust 中实现「多个所有者共享可变数据」的经典组合：

```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
struct Node {
    value: i32,
    // 用 Rc 允许共享，用 RefCell 允许修改
    children: RefCell<Vec<Rc<Node>>>,
    parent: RefCell<Weak<Node>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        children: RefCell::new(vec![]),
        parent: RefCell::new(Weak::new()),
    });

    let branch = Rc::new(Node {
        value: 5,
        children: RefCell::new(vec![Rc::clone(&leaf)]),
        parent: RefCell::new(Weak::new()),
    });

    // 设置父节点（使用 Weak 避免循环引用）
    *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

    println!("leaf 的父节点值: {:?}", leaf.parent.borrow().upgrade().unwrap().value);
    println!("branch 的子节点: {:?}", branch.children.borrow());
}
```

### 11.6.6 Cell\<T\>：Copy 类型的内部可变性

对于实现了 `Copy` 的类型，`Cell<T>` 比 `RefCell<T>` 更简单：

```rust
use std::cell::Cell;

fn main() {
    let counter = Cell::new(0);

    counter.set(1);           // 直接设置
    println!("值: {}", counter.get());  // 1

    counter.set(counter.get() + 1);
    println!("值: {}", counter.get());  // 2

    // Cell::get() 返回值的拷贝，不是引用
    let copy = counter.get();
    copy + 10;  // 不影响原始值
}
```

`Cell<T>` vs `RefCell<T>` 的区别：

| 特性 | `Cell<T>` | `RefCell<T>` |
|------|-----------|---------------|
| 类型要求 | `T: Copy` | 任意类型 |
| 获取方式 | `get()` 返回拷贝 | `borrow()` 返回引用 |
| 修改方式 | `set(value)` | `borrow_mut()` |
| 运行时检查 | 无 | 有（panic） |

---

## 11.7 Weak\<T\>：弱引用

### 11.7.1 循环引用问题

`Rc<T>` 会造成循环引用，导致内存泄漏：

```rust
use std::rc::Rc;
use std::cell::RefCell;

// 危险！循环引用示例
struct Node {
    next: RefCell<Option<Rc<Node>>>,
}

fn main() {
    let a = Rc::new(Node { next: RefCell::new(None) });
    let b = Rc::new(Node { next: RefCell::new(Some(Rc::clone(&a))) });

    // a -> b -> a 形成循环
    *a.next.borrow_mut() = Some(Rc::clone(&b));

    // a 和 b 的引用计数都是 2，永远不会降到 0
    // 内存泄漏！
    println!("a 引用计数: {}", Rc::strong_count(&a));  // 2
    println!("b 引用计数: {}", Rc::strong_count(&b));  // 2
}
```

### 11.7.2 使用 Weak 打破循环

`Weak<T>` 是 `Rc<T>` 的弱引用版本，它**不增加**强引用计数：

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let root = Rc::new(Node {
        value: 1,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    let child = Rc::new(Node {
        value: 2,
        parent: RefCell::new(Rc::downgrade(&root)),  // 弱引用
        children: RefCell::new(vec![]),
    });

    root.children.borrow_mut().push(Rc::clone(&child));

    // root 的强引用计数：root 本身(1) + children 中的 clone(1) = 2
    // 但 parent 用的是 Weak，不增加计数
    println!("root 引用计数: {}", Rc::strong_count(&root));  // 1
    println!("child 引用计数: {}", Rc::strong_count(&child));  // 2

    // 通过 Weak 访问数据（可能已被释放）
    if let Some(parent) = root.parent.borrow().upgrade() {
        println!("root 的父节点: {:?}", parent.value);
    } else {
        println!("root 没有父节点");
    }
}
```

### 11.7.3 Weak 的关键方法

```rust
use std::rc::{Rc, Weak};

fn main() {
    let strong = Rc::new(String::from("data"));

    // 创建弱引用
    let weak: Weak<String> = Rc::downgrade(&strong);

    // upgrade() 尝试获取 Rc（如果强引用计数 > 0）
    if let Some(shared) = weak.upgrade() {
        println!("数据: {}", shared);  // data
    } else {
        println!("数据已被释放");
    }

    // weak_count() 获取弱引用计数
    println!("弱引用计数: {}", Rc::weak_count(&strong));  // 1

    drop(strong);  // 释放强引用

    // 此时 upgrade() 返回 None
    assert!(weak.upgrade().is_none());
    println!("数据已释放，弱引用无法访问");
}
```

---

## 11.8 Cow\<T\>：克隆时写入

`Cow<T>`（Clone on Write）是一个枚举，可以持有借用数据或拥有的数据：

```rust
use std::borrow::Cow;

fn process_word(word: &str) -> Cow<str> {
    if word.contains("bad") {
        // 需要修改时，克隆一份数据
        Cow::Owned(word.replace("bad", "good"))
    } else {
        // 不需要修改时，使用借用（零拷贝）
        Cow::Borrowed(word)
    }
}

fn main() {
    let w1 = process_word("hello world");
    let w2 = process_word("this is bad news");

    println!("w1: {} (类型: {})", w1, if matches!(w1, Cow::Borrowed(_)) { "借用" } else { "拥有" });
    println!("w2: {} (类型: {})", w2, if matches!(w2, Cow::Borrowed(_)) { "借用" } else { "拥有" });
}
```

`Cow<T>` 在性能敏感的场景非常有用——只有真正需要修改时才分配内存。

---

## 11.9 实战：实现双向链表

将本章学到的知识综合运用，实现一个完整的双向链表：

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node<T> {
    value: T,
    prev: RefCell<Weak<Node<T>>>,
    next: RefCell<Option<Rc<Node<T>>>>,
}

#[derive(Debug)]
struct LinkedList<T> {
    head: RefCell<Option<Rc<Node<T>>>>,
    tail: RefCell<Weak<Node<T>>>,
}

impl<T> LinkedList<T> {
    fn new() -> Self {
        LinkedList {
            head: RefCell::new(None),
            tail: RefCell::new(Weak::new()),
        }
    }

    fn push_back(&self, value: T) {
        let new_node = Rc::new(Node {
            value,
            prev: RefCell::new(Weak::new()),
            next: RefCell::new(None),
        });

        match self.tail.borrow().upgrade() {
            Some(old_tail) => {
                // 链表非空：将新节点追加到尾部
                old_tail.next.borrow_mut() = Some(Rc::clone(&new_node));
                *new_node.prev.borrow_mut() = Rc::downgrade(&old_tail);
            }
            None => {
                // 链表为空：设置头节点
                *self.head.borrow_mut() = Some(Rc::clone(&new_node));
            }
        }

        *self.tail.borrow_mut() = Rc::downgrade(&new_node);
    }

    fn push_front(&self, value: T) {
        let new_node = Rc::new(Node {
            value,
            prev: RefCell::new(Weak::new()),
            next: RefCell::new(None),
        });

        match self.head.borrow().clone() {
            Some(old_head) => {
                // 链表非空：将新节点插入到头部
                *new_node.next.borrow_mut() = Some(Rc::clone(&old_head));
                *old_head.prev.borrow_mut() = Rc::downgrade(&new_node);
                *self.head.borrow_mut() = Some(new_node);
            }
            None => {
                // 链表为空
                *self.head.borrow_mut() = Some(new_node);
                *self.tail.borrow_mut() = Rc::downgrade(
                    self.head.borrow().as_ref().unwrap()
                );
            }
        }
    }

    fn iter(&self) -> LinkedListIter<'_, T> {
        LinkedListIter {
            current: self.head.borrow().clone(),
            _marker: std::marker::PhantomData,
        }
    }
}

struct LinkedListIter<'a, T> {
    current: Option<Rc<Node<T>>>,
    _marker: std::marker::PhantomData<&'a T>,
}

impl<'a, T: Clone> Iterator for LinkedListIter<'a, T> {
    type Item = T;

    fn next(&mut self) -> Option<Self::Item> {
        self.current.take().map(|node| {
            self.current = node.next.borrow().clone();
            node.value.clone()
        })
    }
}

impl<T: std::fmt::Display> LinkedList<T> {
    fn print(&self) {
        print!("链表: ");
        for item in self.iter() {
            print!("{} <-> ", item);
        }
        println!("Nil");
    }
}

fn main() {
    let list = LinkedList::new();

    list.push_back(1);
    list.push_back(2);
    list.push_back(3);
    list.print();  // 链表: 1 <-> 2 <-> 3 <-> Nil

    list.push_front(0);
    list.push_front(-1);
    list.print();  // 链表: -1 <-> 0 <-> 1 <-> 2 <-> 3 <-> Nil

    // 遍历求和
    let sum: i32 = list.iter().sum();
    println!("总和: {}", sum);  // 5
}
```

---

## 11.10 智能指针选择指南

面对一个问题时，如何选择合适的智能指针？

```
需要堆分配？
├── 是 ── 单一所有者？ ──── Box<T>
│         └── 多所有者 ─── 单线程？ ──── Rc<T>
│                         └── 多线程？ ──── Arc<T>
└── 否 ── 需要内部可变性？ ─── Copy 类型？ ──── Cell<T>
                              └── 非 Copy？ ──── RefCell<T>
                                              └── 多线程？ ──── Mutex<T>
```

**快速参考**：

| 需求 | 选择 |
|------|------|
| 在堆上放数据，单一所有者 | `Box<T>` |
| 多处共享只读数据（单线程） | `Rc<T>` |
| 多处共享只读数据（多线程） | `Arc<T>` |
| 在持有不可变引用时修改数据 | `RefCell<T>` |
| 修改 `Copy` 类型的内部数据 | `Cell<T>` |
| 线程安全地共享可变数据 | `Arc<Mutex<T>>` |
| 可能修改也可能不修改（性能优化） | `Cow<T>` |
| 打破 `Rc` 循环引用 | `Weak<T>` |

---

## 11.11 常见陷阱与最佳实践

### 11.11.1 避免过度使用 RefCell

```rust
// 不推荐：到处使用 RefCell
struct BadExample {
    field1: RefCell<i32>,
    field2: RefCell<String>,
}

// 推荐：优先使用 Rust 的所有权和借用系统
struct GoodExample {
    field1: i32,
    field2: String,
}
```

`RefCell` 是在你确信编译器无法静态验证借用安全时使用的**逃生舱**，不是默认选择。

### 11.11.2 注意 RefCell 的 panic

```rust
use std::cell::RefCell;

fn process(data: &RefCell<Vec<i32>>) {
    // 推荐：使用 try_borrow 避免 panic
    match data.try_borrow_mut() {
        Ok(mut vec) => vec.push(42),
        Err(_) => eprintln!("数据正被借用，无法修改"),
    }
}
```

### 11.11.3 Rc/Arc 不是银弹

共享所有权虽然方便，但会让数据流更难追踪。优先考虑以下替代方案：

1. **转移所有权**（move）——最简单
2. **不可变借用**（`&T`）——零开销
3. **可变借用**（`&mut T`）——编译时保证安全
4. **生命周期标注**——明确引用的有效期
5. **最后才考虑** Rc/Arc ——增加运行时开销和复杂度

---

## 11.12 练习题

### 练习 1（基础）：Box<T> 与解引用

使用 `Box<T>` 在堆上分配一个 `i32` 和一个 `String`，通过解引用操作符 `*` 修改值并打印。

**提示**：`Box<T>` 实现了 `Deref`，可以像普通引用一样使用。

---

### 练习 2（基础）：Rc<T> 引用计数

创建一个 `Rc<i32>`，使用 `Rc::clone` 创建三个所有者，打印引用计数，并观察 `strong_count` 的变化。

**提示**：使用 `Rc::strong_count()` 查看当前引用计数。

---

### 练习 3（进阶）：RefCell<T> 内部可变性

定义一个包含 `RefCell<i32>` 的结构体，实现一个方法修改内部值。使用 `try_borrow_mut()` 避免 panic。

**提示**：`RefCell` 的借用检查发生在运行时，使用 `try_*` 系列方法可以优雅处理借用冲突。

---

### 练习 4（进阶）：实现单链表

使用 `Box<T>` 实现一个简单的单链表，支持：
- 在头部插入元素（`push_front`）
- 遍历并打印所有元素

**提示**：定义 `Node<T>` 结构体，包含一个 `value: T` 和 `next: Option<Box<Node<T>>>`。

---

### 练习 5（综合）：Rc<RefCell<T>> 组合

使用 `Rc<RefCell<Vec<i32>>>` 实现多个所有者共享并修改同一个 `Vec`：
1. 创建初始向量，用 `Rc::new(RefCell::new(vec![1, 2, 3]))` 包裹
2. 克隆出两个所有者
3. 分别向向量中添加不同元素
4. 打印最终向量，验证修改对所有所有者可见

**提示**：`Rc` 提供多所有权，`RefCell` 提供内部可变性，两者结合实现"多处共享 + 可修改"。

---

## 11.13 本章小结

| 概念 | 要点 |
|------|------|
| `Box<T>` | 堆分配，单一所有权，最小开销 |
| `Deref` / `DerefMut` | 让智能指针像引用一样使用，支持自动类型转换 |
| `Drop` | 自动资源清理，离开作用域或手动 `drop()` |
| `Rc<T>` | 引用计数，单线程多所有者共享 |
| `RefCell<T>` | 运行时借用检查，内部可变性 |
| `Cell<T>` | Copy 类型的内部可变性 |
| `Weak<T>` | 弱引用，不增加引用计数，打破循环引用 |
| `Cow<T>` | 写时复制，避免不必要的内存分配 |
| `Rc<RefCell<T>>` | 多所有者 + 可变性的经典组合 |

下一章我们将学习 Rust 的并发编程，了解如何在安全的前提下利用多线程提升程序性能。
