# 第6章：集合数据类型

> "集合类型让你能够存储多个值。" —— The Rust Programming Language

## 章节目标

通过本章学习，你将能够：
- 使用 **Vector** 存储动态数组
- 熟练操作 **String** 和字符串切片
- 使用 **HashMap** 存储键值对
- 完成实战项目：**CLI 待办事项列表**

---

## 6.1 Vector（动态数组）

### 6.1.1 什么是 Vector？

**Vector**（发音：维克托）是 Rust 标准库提供的**动态数组**，可以存储**相同类型**的多个值。

**特点**：
- 内存连续（在堆上分配）
- 可以动态增长或缩小
- 只能存储相同类型的值

**类比**：
- C++ 的 `std::vector`
- Java 的 `ArrayList`
- Python 的 `list`
- JavaScript 的 `Array`

### 6.1.2 创建 Vector

**方法1：使用 `Vec::new()`**

```rust
fn main() {
    let v: Vec<i32> = Vec::new();  // 创建一个空的 i32 类型的 Vector
    println!("{:?}", v);  // 输出: []
}
```

**方法2：使用 `vec!` 宏（更常用）**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];  // 创建并初始化
    println!("{:?}", v);  // 输出: [1, 2, 3, 4, 5]
}
```

**类型推断**：Rust 可以推断出 `v` 的类型是 `Vec<i32>`。

### 6.1.3 更新 Vector

使用 `push()` 方法向 Vector 末尾添加元素（需要 `mut`）：

```rust
fn main() {
    let mut v = Vec::new();  // 可变 Vector
    
    v.push(5);   // 添加元素
    v.push(6);
    v.push(7);
    v.push(8);
    
    println!("{:?}", v);  // 输出: [5, 6, 7, 8]
}
```

### 6.1.4 读取 Vector 的元素

**方法1：使用索引**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    let third = v[2];  // 索引从 0 开始，第三个元素是 v[2]
    println!("第三个元素: {}", third);  // 输出: 3
}
```

**⚠️ 越界访问**：

```rust
fn main() {
    let v = vec![1, 2, 3];
    
    let does_not_exist = v[100];  // ❌ 运行时 panic!
    // 错误信息: index out of bounds: the len is 3 but the index is 100
}
```

**方法2：使用 `get()` 方法（返回 `Option<&T>`）**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    let third = v.get(2);  // 返回 Option<&i32>
    println!("第三个元素: {:?}", third);  // 输出: Some(3)
    
    let does_not_exist = v.get(100);  // 返回 None，不会 panic!
    println!("{:?}", does_not_exist);  // 输出: None
}
```

**对比**：
- `v[索引]`：越界会 **panic**（适合你确定索引有效时）
- `v.get(索引)`：越界返回 `None`（适合不确定时）

### 6.1.5 遍历 Vector

**方法1：使用 `for` 循环（不可变引用）**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    for i in &v {
        println!("{}", i);
    }
}
```

**方法2：使用 `for` 循环（可变引用）**

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4, 5];
    
    for i in &mut v {
        *i += 10;  // 解引用并修改
    }
    
    println!("{:?}", v);  // 输出: [11, 12, 13, 14, 15]
}
```

**说明**：`*i` 是解引用操作（获取 `i` 指向的值）。

### 6.1.6 Vector 的内存分配

当 Vector 的当前容量不足时，Rust 会：
1. 分配一块更大的内存
2. 将旧元素复制过去
3. 释放旧内存

**这类似于 C++ 的 `std::vector` 的行为**。

**使用 `with_capacity()` 预分配内存**：

```rust
fn main() {
    let mut v = Vec::with_capacity(10);  // 预分配容纳 10 个元素的内存
    
    for i in 0..10 {
        v.push(i);  // 不会触发重新分配
    }
    
    println!("容量: {}, 长度: {}", v.capacity(), v.len());
}
```

### 6.1.7 存储不同类型的元素（使用枚举）

Vector 只能存储相同类型，但你可以使用**枚举**来存储不同类型：

```rust
#[derive(Debug)]
enum SpreadsheetCell {
    Int(i32),
    Float(f64),
    Text(String),
}

fn main() {
    let row = vec![
        SpreadsheetCell::Int(3),
        SpreadsheetCell::Text(String::from("blue")),
        SpreadsheetCell::Float(10.12),
    ];
    
    println!("{:?}", row);
}
```

**这是 Rust 的常用模式**！

---

## 6.2 String（字符串）

### 6.2.1 Rust 中的字符串类型

Rust 有两种主要的字符串类型：

| 类型 | 描述 | 可变性 |
|------|------|--------|
| `str`（字符串切片） | 固定大小的字符串视图 | 不可变 |
| `String` | 可增长的、可变的字符串 | 可变（使用 `mut`） |

**类比**：
- `str` 类似于 C++ 的 `const char*` 或 Python 的 `bytes`
- `String` 类似于 C++ 的 `std::string` 或 Python 的 `str`

### 6.2.2 创建 `String`

**方法1：使用 `String::new()`**

```rust
fn main() {
    let s = String::new();  // 创建空字符串
    println!("字符串: {}", s);
}
```

**方法2：使用 `to_string()` 方法**

```rust
fn main() {
    let s = "hello".to_string();  // 从字符串字面量创建
    println!("{}", s);
}
```

**方法3：使用 `String::from()`**

```rust
fn main() {
    let s = String::from("hello");
    println!("{}", s);
}
```

### 6.2.3 更新 `String`

**方法1：使用 `push_str()` 追加字符串切片**

```rust
fn main() {
    let mut s = String::from("foo");
    s.push_str("bar");  // 追加字符串切片
    println!("{}", s);  // 输出: foobar
}
```

**方法2：使用 `push()` 追加字符**

```rust
fn main() {
    let mut s = String::from("lo");
    s.push('l');  // 追加字符
    println!("{}", s);  // 输出: lol
}
```

**方法3：使用 `+` 运算符（拼接字符串）**

```rust
fn main() {
    let s1 = String::from("Hello, ");
    let s2 = String::from("world!");
    let s3 = s1 + &s2;  // 注意：s1 被移动了，不能再使用
    
    println!("{}", s3);  // 输出: Hello, world!
    // println!("{}", s1);  // ❌ 错误！s1 已被移动
}
```

**`+` 运算符的原理**：

```rust
// 这行代码：
let s3 = s1 + &s2;

// 实际上调用了：
fn add(self, s: &str) -> String { ... }
```

- `s1` 被**移动**进函数（所以不能再使用）
- `s2` 是**引用**（所以还能使用）

**方法4：使用 `format!` 宏（更推荐）**

```rust
fn main() {
    let s1 = String::from("Hello");
    let s2 = String::from("world");
    let s3 = String::from("!");
    
    let s = format!("{} {}, {}", s1, s2, s3);
    println!("{}", s);  // 输出: Hello, world!
    
    // s1, s2, s3 仍然可用（format! 不会获取所有权）
    println!("s1: {}, s2: {}, s3: {}", s1, s2, s3);
}
```

### 6.2.4 字符串索引

**❌ Rust 不允许使用索引访问字符串**：

```rust
fn main() {
    let s = String::from("hello");
    let h = s[0];  // ❌ 编译错误！
}
```

**为什么？**
- Rust 字符串是 **UTF-8 编码**的
- 每个字符可能占用 1-4 字节
- 索引访问需要 O(1) 时间，但 UTF-8 字符串不行

### 6.2.5 字符串切片

可以使用切片来访问字符串的一部分：

```rust
fn main() {
    let s = String::from("hello");
    
    let hello = &s[0..2];  // 获取前两个字符
    println!("{}", hello);  // 输出: he
}
```

**⚠️ 注意**：切片索引必须落在字符边界上！

```rust
fn main() {
    let s = "你好";  // 中文字符，每个占 3 字节
    
    // let bad = &s[0..1];  // ❌ 运行时 panic!
    // 错误信息: byte index 1 is not a char boundary
}
```

### 6.2.6 遍历字符串

**方法1：按字符遍历（推荐）**

```rust
fn main() {
    let s = String::from("hello");
    
    for c in s.chars() {
        println!("{}", c);
    }
}
```

**方法2：按字节遍历**

```rust
fn main() {
    let s = String::from("hello");
    
    for b in s.bytes() {
        println!("{}", b);
    }
}
```

### 6.2.7 字符串操作常用方法

```rust
fn main() {
    let mut s = String::from("  Hello World!  ");
    
    // 去除首尾空白
    let trimmed = s.trim();
    println!("去除空白: '{}'", trimmed);
    
    // 转换为大写
    let upper = s.to_uppercase();
    println!("大写: {}", upper);
    
    // 转换为小写
    let lower = s.to_lowercase();
    println!("小写: {}", lower);
    
    // 检查是否包含子串
    let contains = s.contains("Hello");
    println!("是否包含 'Hello': {}", contains);
    
    // 替换子串
    let replaced = s.replace("Hello", "Hi");
    println!("替换: {}", replaced);
    
    // 分割字符串
    let parts: Vec<&str> = s.split_whitespace().collect();
    println!("分割: {:?}", parts);
}
```

---

## 6.3 HashMap（哈希映射）

### 6.3.1 什么是 HashMap？

**HashMap<K, V>** 存储**键值对**（key-value pairs），通过哈希函数将键映射到值。

**特点**：
- 键和值可以是任意类型（只要键实现了 `Eq` 和 `Hash` trait）
- 查找、插入、删除的平均时间复杂度是 **O(1)**

**类比**：
- C++ 的 `std::unordered_map`
- Java 的 `HashMap`
- Python 的 `dict`
- JavaScript 的 `Object` 或 `Map`

### 6.3.2 创建 HashMap

```rust
use std::collections::HashMap;

fn main() {
    // 方法1：使用 new() 和 insert()
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);
    
    println!("{:?}", scores);
}
```

### 6.3.3 访问 HashMap 中的值

使用 `get()` 方法（返回 `Option<&V>`）：

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);
    
    let team_name = String::from("Blue");
    let score = scores.get(&team_name);  // 返回 Option<&i32>
    
    match score {
        Some(s) => println!("Blue 队的分数: {}", s),
        None => println!("没有找到"),
    }
}
```

### 6.3.4 遍历 HashMap

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);
    
    for (key, value) in &scores {
        println!("{}: {}", key, value);
    }
}
```

**注意**：HashMap 的遍历顺序是不确定的（因为哈希函数）。

### 6.3.5 更新 HashMap

**覆盖旧值**：

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Blue"), 25);  // 覆盖旧值
    
    println!("{:?}", scores);  // 输出: {"Blue": 25}
}
```

**只在键不存在时插入（使用 `entry()` 和 `or_insert()`）**：

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    
    // 如果键不存在，插入新值
    scores.entry(String::from("Yellow")).or_insert(50);
    // 如果键已存在，不修改
    scores.entry(String::from("Blue")).or_insert(50);
    
    println!("{:?}", scores);  // 输出: {"Blue": 10, "Yellow": 50}
}
```

**根据旧值更新**：

```rust
use std::collections::HashMap;

fn main() {
    let text = "hello world wonderful world";
    
    let mut map = HashMap::new();
    
    for word in text.split_whitespace() {
        let count = map.entry(word).or_insert(0);
        *count += 1;  // 解引用并递增
    }
    
    println!("{:?}", map);
    // 输出: {"hello": 1, "world": 2, "wonderful": 1}
}
```

---

## 6.4 实战项目：CLI 待办事项列表

现在让我们应用本章学到的知识，构建一个**命令行待办事项列表**（Todo List）应用。

### 6.4.1 需求分析

**功能需求**：
1. 添加待办事项
2. 查看所有待办事项
3. 标记待办事项为已完成
4. 删除待办事项
5. 数据持久化（保存到文件）

**使用示例**：

```bash
# 添加待办事项
todo add "学习 Rust"

# 查看所有待办事项
todo list

# 标记完成
todo done 1

# 删除待办事项
todo delete 1
```

### 6.4.2 设计数据结构

```rust
use std::collections::HashMap;
use std::fs::{self, File};
use std::io::{self, Read, Write};
use serde::{Deserialize, Serialize};

// 待办事项结构体
#[derive(Serialize, Deserialize, Debug)]
struct TodoItem {
    title: String,
    completed: bool,
}

// 待办事项列表
#[derive(Serialize, Deserialize, Debug)]
struct TodoList {
    items: HashMap<u32, TodoItem>,  // 使用 HashMap 存储，键是 ID
    next_id: u32,                   // 下一个可用的 ID
}
```

### 6.4.3 实现核心功能

```rust
impl TodoList {
    // 创建新的待办事项列表
    fn new() -> TodoList {
        TodoList {
            items: HashMap::new(),
            next_id: 1,
        }
    }
    
    // 添加待办事项
    fn add(&mut self, title: String) {
        let item = TodoItem {
            title,
            completed: false,
        };
        
        self.items.insert(self.next_id, item);
        self.next_id += 1;
    }
    
    // 查看所有待办事项
    fn list(&self) {
        if self.items.is_empty() {
            println!("📭 没有待办事项");
            return;
        }
        
        println!("📋 待办事项列表:");
        for (id, item) in &self.items {
            let status = if item.completed { "✅" } else { "⬜" };
            println!("  {} [{}] {}", id, status, item.title);
        }
    }
    
    // 标记待办事项为已完成
    fn done(&mut self, id: u32) -> Result<(), String> {
        match self.items.get_mut(&id) {
            Some(item) => {
                item.completed = true;
                Ok(())
            },
            None => Err(format!("找不到 ID 为 {} 的待办事项", id)),
        }
    }
    
    // 删除待办事项
    fn delete(&mut self, id: u32) -> Result<(), String> {
        if self.items.remove(&id).is_some() {
            Ok(())
        } else {
            Err(format!("找不到 ID 为 {} 的待办事项", id))
        }
    }
    
    // 保存到文件（JSON 格式）
    fn save(&self, filename: &str) -> io::Result<()> {
        let json = serde_json::to_string_pretty(self)
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        let mut file = File::create(filename)?;
        file.write_all(json.as_bytes())?;
        
        Ok(())
    }
    
    // 从文件加载
    fn load(filename: &str) -> io::Result<TodoList> {
        let mut file = File::open(filename)?;
        let mut contents = String::new();
        file.read_to_string(&mut contents)?;
        
        let todo_list: TodoList = serde_json::from_str(&contents)
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;
        
        Ok(todo_list)
    }
}
```

### 6.4.4 实现命令行界面

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    
    if args.len() < 2 {
        print_usage(&args[0]);
        return;
    }
    
    let filename = "todo.json";
    let mut todo_list = load_or_create(filename);
    
    let command = &args[1];
    
    match command.as_str() {
        "add" => {
            if args.len() < 3 {
                eprintln!("❌ 用法: {} add <标题>", args[0]);
                std::process::exit(1);
            }
            
            let title = args[2..].join(" ");
            todo_list.add(title);
            println!("✅ 已添加待办事项");
        },
        
        "list" => {
            todo_list.list();
        },
        
        "done" => {
            if args.len() < 3 {
                eprintln!("❌ 用法: {} done <ID>", args[0]);
                std::process::exit(1);
            }
            
            let id: u32 = match args[2].parse() {
                Ok(n) => n,
                Err(_) => {
                    eprintln!("❌ 无效的 ID: {}", args[2]);
                    std::process::exit(1);
                },
            };
            
            match todo_list.done(id) {
                Ok(()) => println!("✅ 已标记为完成"),
                Err(err) => eprintln!("❌ {}", err),
            }
        },
        
        "delete" => {
            if args.len() < 3 {
                eprintln!("❌ 用法: {} delete <ID>", args[0]);
                std::process::exit(1);
            }
            
            let id: u32 = match args[2].parse() {
                Ok(n) => n,
                Err(_) => {
                    eprintln!("❌ 无效的 ID: {}", args[2]);
                    std::process::exit(1);
                },
            };
            
            match todo_list.delete(id) {
                Ok(()) => println!("✅ 已删除待办事项"),
                Err(err) => eprintln!("❌ {}", err),
            }
        },
        
        _ => {
            eprintln!("❌ 未知命令: {}", command);
            print_usage(&args[0]);
            std::process::exit(1);
        },
    }
    
    // 保存数据
    if let Err(err) = todo_list.save(filename) {
        eprintln!("❌ 保存失败: {}", err);
    }
}

fn load_or_create(filename: &str) -> TodoList {
    match TodoList::load(filename) {
        Ok(list) => list,
        Err(_) => {
            println!("📭 创建新的待办事项列表");
            TodoList::new()
        },
    }
}

fn print_usage(program_name: &str) {
    eprintln!("用法: {} <命令> [参数]", program_name);
    eprintln!("");
    eprintln!("命令:");
    eprintln!("  add <标题>     添加待办事项");
    eprintln!("  list            查看所有待办事项");
    eprintln!("  done <ID>       标记待办事项为已完成");
    eprintln!("  delete <ID>    删除待办事项");
}
```

### 6.4.5 添加依赖

在 `Cargo.toml` 中添加：

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

### 6.4.6 运行程序

```bash
# 添加待办事项
cargo run -- add "学习 Rust 所有权系统"

# 查看列表
cargo run -- list

# 标记完成
cargo run -- done 1

# 删除待办事项
cargo run -- delete 1
```

---

## 6.5 本章小结

在本章中，我们学习了 Rust 的集合数据类型：

1. **Vector**：动态数组，使用 `Vec<T>` 类型
2. **String**：可增长的字符串，UTF-8 编码
3. **HashMap**：键值对集合，平均 O(1) 查找
4. **实战项目**：CLI 待办事项列表

**关键要点**：
- Vector 只能存储相同类型的值
- String 是 UTF-8 编码的，不能使用索引访问
- HashMap 的遍历顺序是不确定的
- 使用 `serde` 和 `serde_json` 进行序列化/反序列化

**下一步**：
在下一章中，我们将学习 Rust 的**错误处理**，包括可恢复错误（`Result`）和不可恢复错误（`panic!`）。

---

## 6.6 练习题

### 练习 1：Vector 基础

创建一个 Vector，包含 1 到 10 的数字，然后计算所有数字的和。

### 练习 2：字符串操作

编写一个函数，接受一个字符串，返回该字符串的逆序。

**提示**：使用 `chars()` 和 `rev()`。

### 练习 3：HashMap 统计

编写一个程序，统计字符串中每个字符出现的次数。

**示例**：
```
输入: "hello"
输出:
  h: 1
  e: 1
  l: 2
  o: 1
```

### 练习 4：扩展待办事项

在 CLI 待办事项列表项目中添加以下功能：
1. 支持修改待办事项的标题
2. 支持清空所有已完成的待办事项
3. 支持按状态筛选（全部/未完成/已完成）

---

## 6.7 扩展阅读

- [Rust Book: Common Collections](https://doc.rust-lang.org/book/ch08-00-common-collections.html)
- [Rust By Example: Vec](https://doc.rust-lang.org/rust-by-example/std/vec.html)
- [Rust By Example: HashMap](https://doc.rust-lang.org/rust-by-example/std/hash.html)

---

**下一章 →** [第7章：错误处理](../part2/07-error-handling.md)
