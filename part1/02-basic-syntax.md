# 第2章：基础语法与数据类型

> "好的类型系统应该让正确的程序写出来是简单的，错误的程序写出来是困难的。" —— 编程语言设计哲学

## 章节目标

通过本章学习，你将能够：
- 理解 Rust 的变量绑定和不可变性原则
- 掌握 Rust 的基本数据类型（标量、复合）
- 编写函数并使用控制流（循环、条件）
- 初步理解所有权概念
- 使用引用和借用
- 完成第一个实战练习：温度转换器

---

## 2.1 变量与可变性

### 2.1.1 不可变性是默认行为

在 Rust 中，**变量默认是不可变的（immutable）**。这是 Rust 设计的核心原则之一，有助于你编写出更安全、更易推理的代码。

```rust
fn main() {
    let x = 5;  // x 是不可变的
    println!("x 的值是: {}", x);
    
    // x = 6;  // ❌ 编译错误！不能修改不可变变量
    // 错误信息：cannot assign twice to immutable variable `x`
}
```

**为什么默认不可变？**
- **安全性**：防止意外的数据修改
- **可预测性**：函数没有副作用，易于推理
- **并发安全**：不可变数据可以安全地在多线程间共享
- **编译器优化**：编译器可以做更多优化

### 2.1.2 使用 `mut` 使变量可变

如果确实需要修改变量，可以添加 `mut` 关键字：

```rust
fn main() {
    let mut x = 5;  // x 是可变的
    println!("x 的值是: {}", x);
    
    x = 6;  // ✅ 正确
    println!("现在 x 的值是: {}", x);
}
```

**输出**：
```
x 的值是: 5
现在 x 的值是: 6
```

### 2.1.3 变量遮蔽（Shadowing）

Rust 允许你**遮蔽（shadow）**一个变量，即使用同一个变量名声明一个新的变量。这与 `mut` 不同，遮蔽会创建一个全新的变量。

```rust
fn main() {
    let x = 5;          // x 是 i32 类型，值为 5
    
    let x = x + 1;      // 遮蔽 x，新 x 的值为 6
    
    {
        let x = x * 2;  // 在内部作用域再次遮蔽 x
        println!("内部作用域的 x: {}", x);  // 输出: 12
    }
    
    println!("外部作用域的 x: {}", x);  // 输出: 6
}
```

**遮蔽 vs `mut` 的区别**：

| 特性 | 遮蔽 (Shadowing) | `mut` |
|------|-------------------|------|
| 是否创建新变量 | ✅ 是 | ❌ 否（修改原变量） |
| 是否可以改变类型 | ✅ 可以 | ❌ 不可以 |
| 是否需要 `let` | ✅ 需要 | ❌ 不需要 |

**遮蔽的实际应用**：

```rust
fn main() {
    // 场景1：类型转换
    let guess = "42";          // guess 是 &str 类型
    let guess: u32 = guess.parse().expect("不是数字");
    // 现在 guess 是 u32 类型
    
    // 场景2：清理数据
    let spaces = "   ";
    let spaces = spaces.len();  // 从字符串变为数字
}
```

### 2.1.4 常量（Constants）

Rust 还有**常量**的概念，使用 `const` 关键字：

```rust
fn main() {
    const MAX_POINTS: u32 = 100_000;  // 常量名必须大写
    println!("最大点数: {}", MAX_POINTS);
}
```

**常量 vs 不可变变量**：

| 特性 | `const` | `let`（不可变） |
|------|---------|-----------------|
| 类型注解 | **必须**显式指定 | 可以省略（类型推断） |
| 作用域 | 任何作用域（包括全局） | 通常在函数内 |
| 计算 | 只能是常量表达式 | 可以是运行时计算 |
| 命名规范 | 全大写 + 下划线 | 小写 + 下划线（snake_case） |

**示例**：

```rust
// ✅ 正确：常量表达式
const MAX_SIZE: i32 = 100;
const PI: f64 = 3.14159;

// ❌ 错误：不能是运行时计算
let x = 5;
const WRONG: i32 = x + 1;  // 编译错误！

// ✅ 正确：使用函数（const fn）
const fn compute_value() -> i32 {
    5 + 1
}
const RIGHT: i32 = compute_value();  // OK
```

### 2.1.5 静态变量（Static Variables）

**静态变量**使用 `static` 关键字，与常量的区别在于：

```rust
static mut COUNTER: u32 = 0;  // 可变静态变量（危险！）

fn main() {
    // 访问可变静态变量需要 unsafe 块
    unsafe {
        COUNTER += 1;
        println!("COUNTER = {}", COUNTER);
    }
}
```

**注意**：可变静态变量是**不安全的**，通常应避免使用。

---

## 2.2 基本数据类型

Rust 是**静态类型语言**，每个值都有明确的类型。编译器通常可以推断出类型，但在某些情况下需要显式标注。

### 2.2.1 标量类型（Scalar Types）

标量类型表示单个值。

#### 1. 整数类型（Integer Types）

| 长度 | 有符号 | 无符号 |
|------|--------|--------|
| 8-bit | `i8` | `u8` |
| 16-bit | `i16` | `u16` |
| 32-bit | `i32`（默认） | `u32` |
| 64-bit | `i64` | `u64` |
| 128-bit | `i128` | `u128` |
| arch | `isize` | `usize` |

**说明**：
- **有符号**：可以表示正数、负数和零（-2^(n-1) 到 2^(n-1)-1）
- **无符号**：只能表示非负数（0 到 2^n-1）
- **isize/usize**：取决于操作系统架构（64位系统上是64位，32位系统上是32位）
- **默认类型**：如果你不指定，Rust 默认使用 `i32`

**整数字面量**：

```rust
fn main() {
    let decimal = 98_222;      // 十进制（下划线提高可读性）
    let hex = 0xff;            // 十六进制
    let octal = 0o77;          // 八进制
    let binary = 0b1111_0000;  // 二进制
    let byte = b'A';            // 字节（u8 类型）
    
    println!("decimal: {}", decimal);
    println!("hex: {:#x}", hex);  // 输出: 0xff（带前缀）
}
```

**整数溢出**：

在 **debug 模式**下，Rust 会触发调试检查，当检测到溢出时程序会中止（abort）：
```rust
fn main() {
    let mut num: u8 = 255;
    num += 1;  // ❌ 运行时 panic！在 debug 模式下溢出会导致程序中止
}
```

在 **release 模式**下，Rust 使用**二进制补码包装**（two's complement wrapping）：
- `255u8 + 1` 会变成 `0`
- `0u8 - 1` 会变成 `255`

**显式处理溢出**：

```rust
fn main() {
    let x: u8 = 255;
    
    // 方法1：使用 wrapping_* 方法
    let y = x.wrapping_add(1);  // y = 0
    
    // 方法2：使用 checked_* 方法（返回 Option）
    match x.checked_add(1) {
        Some(val) => println!("结果: {}", val),
        None => println!("溢出！"),
    }
    
    // 方法3：使用 overflowing_* 方法（返回结果和溢出标志）
    let (val, overflowed) = x.overflowing_add(1);
    println!("结果: {}, 溢出: {}", val, overflowed);
}
```

#### 2. 浮点数类型（Floating-Point Types）

Rust 有两种浮点数类型：
- `f32`：32位，精度约 6-7 位小数
- `f64`：**默认类型**，64位，精度约 15-16 位小数

```rust
fn main() {
    let x = 2.0;      // f64（默认）
    let y: f32 = 3.0;  // f32（显式标注）
    
    // 浮点数运算
    let sum = 5.0 + 10.0;
    let difference = 95.5 - 4.0;
    let product = 4.0 * 30.0;
    let quotient = 56.7 / 32.2;
    let remainder = 43.5 % 5.0;
    
    println!("sum: {}", sum);
    println!("quotient: {}", quotient);
}
```

**特殊浮点数值**：

```rust
fn main() {
    let x = f64::NAN;         // 不是数字（Not a Number）
    let y = f64::INFINITY;    // 无穷大
    let z = f64::NEG_INFINITY; // 负无穷大
    
    println!("x: {}", x);  // NaN
    println!("y: {}", y);  // inf
}
```

**注意**：浮点数比较需要使用 `partial_cmp` 或处理 NaN 情况。

#### 3. 布尔类型（Boolean Type）

Rust 的布尔类型有两个可能的值：`true` 和 `false`。

```rust
fn main() {
    let t = true;
    let f: bool = false;  // 显式类型标注
    
    let is_greater = 10 > 5;  // is_greater 是 bool 类型
    println!("10 > 5: {}", is_greater);  // 输出: true
}
```

#### 4. 字符类型（Character Type）

Rust 的 `char` 类型是**Unicode 标量值**，占 4 字节。

```rust
fn main() {
    let c = 'z';
    let z = 'ℤ';          // 数学符号
    let heart_eyed_cat = '😻';  // Emoji
    
    println!("c: {}", c);
    println!("z: {}", z);
    println!("emoji: {}", heart_eyed_cat);
}
```

**注意**：
- 字符字面量使用**单引号** `'`
- 字符串字面量使用**双引号** `"`
- Rust 的 `char` 是 Unicode 标量值，可以表示几乎任何字符

### 2.2.2 复合类型（Compound Types）

复合类型可以将多个值组合成一个类型。

#### 1. 元组（Tuple）

**元组**是将多个不同类型的值组合在一起的复合类型。

```rust
fn main() {
    // 创建一个元组
    let tup: (i32, f64, u8) = (500, 6.4, 1);
    
    // 使用模式匹配解构元组
    let (x, y, z) = tup;
    println!("x: {}, y: {}, z: {}", x, y, z);
    
    // 使用点号访问元组元素
    println!("第一个元素: {}", tup.0);
    println!("第二个元素: {}", tup.1);
    println!("第三个元素: {}", tup.2);
}
```

**没有元素的元组**：`()` 称为**单元类型**（unit type），表示"什么都没有"。

```rust
fn main() {
    let unit = ();  // 单元类型
    println!("单元类型: {:?}", unit);
}
```

**应用**：函数没有返回值时，实际上返回 `()`。

```rust
fn function1() {
    // 隐式返回 ()
}

fn function2() -> () {
    // 显式返回 ()
}
```

#### 2. 数组（Array）

**数组**是将多个**相同类型**的值组合在一起的复合类型。

```rust
fn main() {
    // 创建一个数组
    let a = [1, 2, 3, 4, 5];  // a 是 [i32; 5] 类型
    
    // 显式指定类型和长度
    let b: [i32; 5] = [1, 2, 3, 4, 5];
    
    // 初始化数组为相同的值
    let c = [3; 5];  // [3, 3, 3, 3, 3]
    
    // 访问数组元素
    let first = a[0];
    let second = a[1];
    println!("第一个元素: {}, 第二个元素: {}", first, second);
    
    // 修改可变数组的元素
    let mut d = [1, 2, 3];
    d[0] = 4;
    println!("修改后的数组: {:?}", d);  // [4, 2, 3]
}
```

**数组越界访问**：

Rust 会在**运行时**检查数组访问，防止越界：

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    // ❌ 运行时 panic！
    let element = a[10];  // 数组只有 5 个元素，索引 0-4
    
    // 错误信息：index out of bounds: the len is 5 but the index is 10
}
```

**这是 Rust 安全性的体现**：不会因为越界访问导致未定义行为（Undefined Behavior）。

**数组的长度**：

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    println!("数组长度: {}", a.len());  // 输出: 5
}
```

#### 3. 切片（Slice）

**切片**是对数组（或字符串）的**引用**（不拥有所有权）。

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    // 创建一个切片，引用 a 的部分元素
    let slice = &a[1..3];  // 引用索引 1 和 2（不包含 3）
    println!("切片: {:?}", slice);  // [2, 3]
    
    // 引用整个数组
    let whole_slice = &a[..];  // 等同于 &a[0..a.len()]
    println!("整个切片: {:?}", whole_slice);
}
```

**切片的类型**：`&[T]`（例如 `&[i32]`）

**字符串切片**：`&str`

```rust
fn main() {
    let s = String::from("hello world");
    
    let hello = &s[0..5];   // "hello"
    let world = &s[6..11];  // "world"
    
    println!("hello: {}, world: {}", hello, world);
}
```

---

## 2.3 函数与控制流

### 2.3.1 函数定义

Rust 使用 `fn` 关键字定义函数。

```rust
// 函数定义
fn print_hello() {
    println!("Hello!");
}

// 带参数的函数
fn print_sum(a: i32, b: i32) {
    println!("sum: {}", a + b);
}

// 带返回值的函数
fn add(a: i32, b: i32) -> i32 {
    a + b  // ⚠️ 注意：没有分号！这是一个表达式
}

fn main() {
    print_hello();
    print_sum(5, 10);
    
    let result = add(5, 10);
    println!("5 + 10 = {}", result);
}
```

**重要概念**：

1. **函数名命名规范**：`snake_case`（小写 + 下划线）
2. **参数必须显式标注类型**
3. **返回值类型使用 `->` 标注**
4. **Rust 中，函数是"一等公民"**：可以作为参数、返回值、存储在变量中

### 2.3.2 语句 vs 表达式

Rust 是一门**基于表达式的语言**。理解语句和表达式的区别非常重要。

**语句（Statement）**：执行操作但不返回值。
```rust
let x = 5;  // 语句（变量绑定）
```

**表达式（Expression）**：计算并产生值。
```rust
let y = {
    let x = 3;
    x + 1  // 表达式（没有分号）
};  // y = 4
```

**关键规则**：
- **语句以分号结尾**
- **表达式不以分号结尾**
- **代码块 `{}` 的值是最后一个表达式的值**

**示例**：

```rust
fn main() {
    let x = 5;
    
    let y = {
        let x = 3;
        x + 1  // ✅ 表达式，值为 4
    };
    
    println!("y: {}", y);  // 输出: 4
    
    // ❌ 错误示例
    let z = {
        let x = 3;
        x + 1;  // ❌ 有分号，变成语句，返回 ()
    };
    // 编译错误：mismatched types (expected integer, found ())
}
```

### 2.3.3 控制流

#### 1. `if` 表达式

Rust 的 `if` 是**表达式**，可以有返回值。

```rust
fn main() {
    let number = 6;
    
    // 基本 if
    if number < 5 {
        println!("条件为真");
    } else {
        println!("条件为假");
    }
    
    // if 作为表达式（返回值）
    let condition = true;
    let value = if condition { 5 } else { 6 };
    println!("value: {}", value);  // 输出: 5
    
    // ⚠️ 注意：分支的返回值类型必须相同
    // ❌ 错误示例
    // let value = if condition { 5 } else { "six" };  // 编译错误！
}
```

**`else if` 处理多重条件**：

```rust
fn main() {
    let number = 6;
    
    if number % 4 == 0 {
        println!("能被 4 整除");
    } else if number % 3 == 0 {
        println!("能被 3 整除");
    } else if number % 2 == 0 {
        println!("能被 2 整除");
    } else {
        println!("不能被 4、3、2 整除");
    }
}
```

#### 2. 循环

Rust 有三种循环：`loop`、`while`、`for`。

##### `loop`：无限循环

```rust
fn main() {
    let mut counter = 0;
    
    let result = loop {
        counter += 1;
        
        if counter == 10 {
            break counter * 2;  // 从循环中返回值
        }
    };
    
    println!("result: {}", result);  // 输出: 20
}
```

**`break` 返回值**：Rust 允许从 `loop` 循环中返回值（这是 Rust 的独特特性）。

**标签循环**：

```rust
fn main() {
    let mut count = 0;
    
    'outer: loop {
        println!("外层循环: {}", count);
        count += 1;
        
        let mut inner_count = 0;
        'inner: loop {
            println!("  内层循环: {}", inner_count);
            inner_count += 1;
            
            if inner_count == 3 {
                break 'inner;  // 跳出内层循环
            }
            
            if count == 2 {
                break 'outer;  // 跳出外层循环
            }
        }
        
        if count == 5 {
            break;
        }
    }
}
```

##### `while` 循环

```rust
fn main() {
    let mut number = 3;
    
    while number != 0 {
        println!("{}!", number);
        number -= 1;
    }
    
    println!("发射！");
}
```

##### `for` 循环（推荐）

`for` 循环是 Rust 中最常用的循环，因为它更安全、更简洁。

```rust
fn main() {
    let a = [10, 20, 30, 40, 50];
    
    // ❌ 不推荐：使用 while（容易越界）
    let mut index = 0;
    while index < a.len() {
        println!("值: {}", a[index]);
        index += 1;
    }
    
    // ✅ 推荐：使用 for（安全且简洁）
    for element in a {
        println!("值: {}", element);
    }
    
    // 使用 range
    for number in 1..4 {  // 1, 2, 3（不包含 4）
        println!("{}", number);
    }
    
    // 反向迭代
    for number in (1..4).rev() {
        println!("{}", number);  // 3, 2, 1
    }
}
```

**`Range` 详解**：

```rust
fn main() {
    // 1..4 表示 [1, 2, 3]（不包含 4）
    for i in 1..4 {
        println!("{}", i);
    }
    
    // 1..=4 表示 [1, 2, 3, 4]（包含 4）
    for i in 1..=4 {
        println!("{}", i);
    }
}
```

---

## 2.4 所有权概念入门

### 2.4.1 什么是所有权？

**所有权（Ownership）**是 Rust 最独特的特性，它使 Rust 无需垃圾回收（GC）就能保证内存安全。

**所有权规则**（必须记住！）：
1. Rust 中的每个值都有一个**所有者**（owner）
2. 每个值在一个时间只能有**一个所有者**
3. 当所有者离开作用域（scope），这个值会被**丢弃**（dropped）

### 2.4.2 作用域（Scope）

```rust
fn main() {
    // s 在这里不可用（尚未声明）
    
    let s = "hello";  // s 开始可用
    
    // 可以使用 s
    println!("{}", s);
    
}  // ← 这里，s 离开作用域，被丢弃
```

**对于字符串字面量**（如 `"hello"`）：
- 它们存储在**栈（stack）**上
- 大小固定，编译时已知
- 离开作用域时自动释放（很快）

### 2.4.3 堆分配的字符串（`String` 类型）

字符串字面量是不可变的。如果你需要可变的、运行时才能知道的字符串，使用 `String` 类型。

```rust
fn main() {
    let mut s = String::from("hello");  // s 分配在堆上
    s.push_str(", world!");  // 追加字符串
    println!("{}", s);  // 输出: hello, world!
}
```

**`String` 类型**：
- 分配在**堆（heap）**上
- 大小可变
- 需要手动管理内存（在 C/C++ 中），但在 Rust 中自动管理

### 2.4.4 移动（Move）语义

这是 Rust 所有权系统的核心！

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 的所有权**移动**给 s2
    
    // println!("{}", s1);  // ❌ 编译错误！s1 不再有效
    println!("{}", s2);      // ✅ 正确
}
```

**为什么 `s1` 无效了？**

为了性能，Rust **不会深拷贝堆数据**。赋值操作只是：
1. 复制栈上的数据（指针、长度、容量）
2. 将 `s1` 标记为无效（防止二次释放）

这称为**移动（move）**。

**对比其他语言**：

```rust
// 在 C++ 中（浅拷贝 + 深拷贝问题）
std::string s1 = "hello";
std::string s2 = s1;  // 深拷贝（可能很慢）

// 在 Python/Java 中（引用计数 + GC）
s1 = "hello"
s2 = s1  // s2 和 s1 引用同一个对象（GC 管理）
```

### 2.4.5 克隆（Clone）

如果你**真的需要**深拷贝堆数据，可以调用 `clone()` 方法：

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();  // 深拷贝堆数据
    
    println!("s1: {}, s2: {}", s1, s2);  // ✅ 都有效
}
```

**注意**：`clone()` 可能很昂贵（性能开销），谨慎使用。

### 2.4.6 栈数据的拷贝（Copy trait）

对于**完全存储在栈上**的类型，赋值操作会**自动拷贝**（而不是移动）。

```rust
fn main() {
    let x = 5;
    let y = x;  // x 被拷贝给 y
    
    println!("x: {}, y: {}", x, y);  // ✅ 都有效
}
```

**实现了 `Copy` trait 的类型**：
- 所有整数类型（`i32`、`u32` 等）
- 布尔类型（`bool`）
- 字符类型（`char`）
- 所有元素都实现 `Copy` 的元组（如 `(i32, i32)`）

**规则**：如果一个类型**实现了 `Drop` trait**（自定义析构逻辑），就不能实现 `Copy` trait。

### 2.4.7 所有权与函数

将值传递给函数时，也会发生**移动**或**拷贝**。

```rust
fn main() {
    let s = String::from("hello");  // s 进入作用域
    
    takes_ownership(s);  // s 的值移动到函数里
    // s 在这里不再有效
    
    let x = 5;  // x 进入作用域
    
    makes_copy(x);  // x 被拷贝到函数里
    // x 仍然有效（因为它是 i32，实现了 Copy）
    
    println!("x: {}", x);  // ✅ 正确
    // println!("s: {}", s);  // ❌ 错误
}

fn takes_ownership(some_string: String) {
    println!("{}", some_string);
}  // ← some_string 离开作用域，内存被释放

fn makes_copy(some_integer: i32) {
    println!("{}", some_integer);
}  // ← some_integer 离开作用域，但因为是 i32（Copy），什么都不发生
```

### 2.4.8 返回值与所有权

函数也可以转移所有权（返回值）。

```rust
fn main() {
    let s1 = gives_ownership();  // gives_ownership 将返回值移动给 s1
    
    let s2 = String::from("hello");  // s2 进入作用域
    
    let s3 = takes_and_gives_back(s2);  // s2 被移动到函数里，
    // 函数将返回值移动给 s3
    // s2 在这里不再有效
    
    println!("s1: {}", s1);
    println!("s3: {}", s3);
}

fn gives_ownership() -> String {
    let some_string = String::from("yours");  // some_string 进入作用域
    some_string  // 返回 some_string，移动给调用者
}

fn takes_and_gives_back(a_string: String) -> String {
    a_string  // 返回 a_string，移动给调用者
}
```

**这个模式（移动进去、移动出来）太常见了，Rust 提供了引用（references）来避免这种繁琐的操作。**

---

## 2.5 引用与借用基础

### 2.5.1 什么是引用？

**引用**允许你**引用某个值而不取得其所有权**。

```rust
fn main() {
    let s1 = String::from("hello");
    
    let len = calculate_length(&s1);  // 传递引用（不取得所有权）
    
    println!("'{}' 的长度是 {}", s1, len);  // ✅ s1 仍然有效
}

fn calculate_length(s: &String) -> usize {
    s.len()
}  // ← s 离开作用域，但因为它不拥有引用的值，所以什么都不发生
```

**关键符号**：
- `&`：创建引用（借用）
- `*`：解引用

### 2.5.2 借用规则

**借用（Borrowing）**是引用的另一种说法。借用规则：

1. **任意时刻，要么有多个不可变引用，要么有一个可变引用**
2. **引用必须始终有效**（不能悬垂引用）

#### 不可变引用

```rust
fn main() {
    let s = String::from("hello");
    
    let r1 = &s;  // 不可变引用
    let r2 = &s;  // 另一个不可变引用（允许）
    
    println!("r1: {}, r2: {}", r1, r2);
}
```

#### 可变引用

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &mut s;  // 可变引用
    r1.push_str(", world");
    
    println!("{}", r1);
}
```

**❌ 错误示例：多个可变引用**

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &mut s;
    let r2 = &mut s;  // ❌ 编译错误！不能同时有两个可变引用
    
    println!("{}, {}", r1, r2);
}
```

**为什么？** 防止**数据竞争（data race）**。

**✅ 正确做法：使用作用域分隔**

```rust
fn main() {
    let mut s = String::from("hello");
    
    {
        let r1 = &mut s;
        r1.push_str(", world");
        println!("{}", r1);
    }  // r1 离开作用域
    
    let r2 = &mut s;  // ✅ 现在可以创建新的可变引用
    r2.push_str("!");
    println!("{}", r2);
}
```

#### 不可变引用与可变引用不能共存

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;      // 不可变引用
    let r2 = &s;      // 另一个不可变引用
    // let r3 = &mut s;  // ❌ 编译错误！已有不可变引用，不能创建可变引用
    
    println!("{}, {}", r1, r2);
}
```

**为什么？** 如果有一个可变引用，Rust 会假设你将要修改数据，这时不允许有其他引用（防止在读的过程中数据被修改）。

### 2.5.3 悬垂引用（Dangling References）

**悬垂引用**是指引用已经释放的内存。

**❌ 错误示例（其他语言常见）**：

```rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String {
    let s = String::from("hello");
    &s  // ❌ 编译错误！返回局部变量的引用
}  // ← s 离开作用域，内存被释放
```

**✅ 正确做法：返回所有权**

```rust
fn main() {
    let string = no_dangle();
    println!("{}", string);
}

fn no_dangle() -> String {
    let s = String::from("hello");
    s  // ✅ 返回所有权（移动）
}
```

---

## 2.6 实战练习：温度转换器

现在让我们应用本章学到的知识，编写一个实用的温度转换器。

### 2.6.1 需求分析

我们要编写一个程序，能够在**摄氏度（Celsius）**和**华氏度（Fahrenheit）**之间转换。

**转换公式**：
- 摄氏度转华氏度：`F = C × 9/5 + 32`
- 华氏度转摄氏度：`C = (F - 32) × 5/9`

### 2.6.2 版本1：简单的控制台程序

```rust
use std::io;

fn main() {
    println!("=== 温度转换器 ===");
    println!("请选择转换类型：");
    println!("1. 摄氏度转华氏度");
    println!("2. 华氏度转摄氏度");
    
    let mut choice = String::new();
    
    io::stdin()
        .read_line(&mut choice)
        .expect("读取输入失败");
    
    let choice: u32 = choice.trim().parse().expect("请输入数字");
    
    match choice {
        1 => celsius_to_fahrenheit(),
        2 => fahrenheit_to_celsius(),
        _ => println!("无效选择"),
    }
}

fn celsius_to_fahrenheit() {
    println!("请输入摄氏度：");
    
    let mut celsius = String::new();
    
    io::stdin()
        .read_line(&mut celsius)
        .expect("读取输入失败");
    
    let celsius: f64 = celsius.trim().parse().expect("请输入有效的数字");
    
    let fahrenheit = celsius * 9.0 / 5.0 + 32.0;
    
    println!("{}°C = {}°F", celsius, fahrenheit);
}

fn fahrenheit_to_celsius() {
    println!("请输入华氏度：");
    
    let mut fahrenheit = String::new();
    
    io::stdin()
        .read_line(&mut fahrenheit)
        .expect("读取输入失败");
    
    let fahrenheit: f64 = fahrenheit.trim().parse().expect("请输入有效的数字");
    
    let celsius = (fahrenheit - 32.0) * 5.0 / 9.0;
    
    println!("{}°F = {}°C", fahrenheit, celsius);
}
```

**代码解析**：

1. **`use std::io;`**：导入标准库的 `io` 模块
2. **`String::new()`**：创建一个空的 `String`
3. **`io::stdin().read_line(&mut choice)`**：
   - 从标准输入读取一行
   - `&mut choice`：传递可变引用（函数会修改 `choice`）
   - `expect()`：如果读取失败，程序 panic 并打印消息
4. **`trim()`**：去掉字符串两端的空白字符（包括换行符）
5. **`parse()`**：将字符串解析为数字
6. **`match`**：模式匹配（类似其他语言的 `switch`）

### 2.6.3 版本2：改进版（使用循环和更好的错误处理）

```rust
use std::io;

fn main() {
    loop {
        println!("\n=== 温度转换器 ===");
        println!("1. 摄氏度转华氏度");
        println!("2. 华氏度转摄氏度");
        println!("3. 退出");
        println!("请选择（输入数字）：");
        
        let mut choice = String::new();
        io::stdin().read_line(&mut choice).expect("读取失败");
        
        match choice.trim() {
            "1" => convert_c_to_f(),
            "2" => convert_f_to_c(),
            "3" => {
                println!("再见！");
                break;
            }
            _ => println!("❌ 无效选择，请重新输入"),
        }
    }
}

fn convert_c_to_f() {
    let celsius = read_number("请输入摄氏度：");
    let fahrenheit = celsius * 9.0 / 5.0 + 32.0;
    println!("✅ {}°C = {}°F", celsius, fahrenheit);
}

fn convert_f_to_c() {
    let fahrenheit = read_number("请输入华氏度：");
    let celsius = (fahrenheit - 32.0) * 5.0 / 9.0;
    println!("✅ {}°F = {}°C", fahrenheit, celsius);
}

/// 读取用户输入的数字（带错误处理）
fn read_number(prompt: &str) -> f64 {
    loop {
        println!("{}", prompt);
        
        let mut input = String::new();
        io::stdin().read_line(&mut input).expect("读取失败");
        
        match input.trim().parse() {
            Ok(num) => return num,
            Err(_) => println!("❌ 请输入有效的数字！"),
        }
    }
}
```

**改进点**：

1. **使用 `loop`**：程序持续运行，直到用户选择退出
2. **更好的错误处理**：如果用户输入无效数字，`read_number` 会提示重新输入
3. **提取函数**：将重复的代码提取到 `read_number` 函数中
4. **添加文档注释**：`///` 用于函数文档注释

### 2.6.4 练习任务

**任务1**：扩展程序，支持**开尔文（Kelvin）**温度转换。

**提示**：
- 摄氏度转开尔文：`K = C + 273.15`
- 开尔文转摄氏度：`C = K - 273.15`

**任务2**：将转换逻辑改为**函数式风格**（使用表达式返回值）。

**任务3**：添加**历史记录**功能，保存每次转换的结果。

---

## 2.7 本章小结

在本章中，我们学习了：

1. **变量与可变性**：默认不可变、`mut`、遮蔽（shadowing）、常量
2. **基本数据类型**：标量类型（整数、浮点数、布尔、字符）、复合类型（元组、数组、切片）
3. **函数与控制流**：函数定义、语句 vs 表达式、`if`、`loop`、`while`、`for`
4. **所有权概念入门**：所有权规则、移动（move）、克隆（clone）、Copy trait
5. **引用与借用基础**：不可变引用、可变引用、借用规则、悬垂引用
6. **实战练习**：温度转换器（使用 `match`、循环、错误处理）

**关键要点**：
- Rust 的变量默认不可变，使用 `mut` 使其可变
- 理解**语句**（不返回值）和**表达式**（返回值）的区别
- 所有权系统是 Rust 的核心，确保内存安全
- 引用允许你使用值而不取得所有权
- 借用规则防止数据竞争和悬垂引用

**下一步**：
在下一章中，我们将**深入理解所有权系统**，这是 Rust 最独特也最重要的概念。请务必掌握本章内容后再继续！

---

## 2.8 练习题

### 练习 1：变量与可变性

以下代码有什么问题？如何修复？

```rust
fn main() {
    let x = 5;
    x = x + 1;
    println!("x: {}", x);
}
```

### 练习 2：数组与切片

编写一个函数，接受 `i32` 数组的切片，返回数组中所有元素的和。

**提示**：
```rust
fn sum_slice(slice: &[i32]) -> i32 {
    // 你的代码
}
```

### 练习 3：所有权

以下代码的输出是什么？如果有错误，请说明原因。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    println!("{}, {}", s1, s2);
}
```

### 练习 4：引用

修复以下代码，使其编译通过：

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;
    let r2 = &mut s;
    
    println!("{}, {}", r1, r2);
}
```

### 练习 5：温度转换器扩展

在温度转换器程序中添加以下功能：
1. 支持开尔文温度转换
2. 显示转换历史记录（最近5次）

---

## 2.9 扩展阅读

- [Rust Book: Common Programming Concepts](https://doc.rust-lang.org/book/ch03-00-common-programming-concepts.html)
- [Rust Book: Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [Rust By Example: Flow Control](https://doc.rust-lang.org/rust-by-example/flow_control/)

---

**下一章 →** [第3章：深入理解所有权系统](03-ownership.md)
