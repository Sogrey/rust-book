# 第 14 章：性能优化与底层原理

> **学习目标**：理解 Rust 的性能特性，掌握性能分析工具，学会内存布局优化和零成本抽象的含义，了解 Rust 与 C/C++ 的互操作。

---

## 14.1 Rust 为什么快

Rust 的性能接近 C/C++，主要得益于：

1. **零成本抽象**：高级特性（迭代器、闭包、trait）在编译后与手写底层代码等效
2. **无 GC（垃圾回收）**：没有运行时的垃圾回收停顿
3. **精确的内存控制**：编译器在编译时确定内存分配和释放
4. **优化级别的 LLVM**：Rust 基于 LLVM 后端，享受成熟的优化能力
5. **内联**：编译器会自动内联小型函数

```rust
// 零成本抽象示例：迭代器 vs 手写循环
fn sum_iterator(data: &[i32]) -> i32 {
    data.iter().filter(|&&x| x > 0).sum()
}

fn sum_manual(data: &[i32]) -> i32 {
    let mut sum = 0;
    for &x in data {
        if x > 0 {
            sum += x;
        }
    }
    sum
}
// 编译后的机器码几乎完全相同
```

---

## 14.2 性能分析工具

### 14.2.1 基准测试（criterion）

```toml
# Cargo.toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }

[[bench]]
name = "my_bench"
harness = false
```

```rust
// benches/my_bench.rs
use criterion::{criterion_group, criterion_main, Criterion};

fn bench_vec_push(c: &mut Criterion) {
    c.bench_function("vec_push_10000", |b| {
        b.iter(|| {
            let mut v = Vec::with_capacity(10000);
            for i in 0..10000 {
                v.push(i);
            }
            v
        })
    });
}

fn bench_string_concat(c: &mut Criterion) {
    let words: Vec<String> = (0..100).map(|i| format!("word{}", i)).collect();

    c.bench_function("string_concat", |b| {
        b.iter(|| {
            words.join(" ")
        })
    });
}

criterion_group!(benches, bench_vec_push, bench_string_concat);
criterion_main!(benches);
```

```bash
cargo bench -- --save-baseline before
# 优化代码后
cargo bench -- --baseline before
```

### 14.2.2 性能分析（perf）

Linux 下使用 `perf` 分析 CPU 热点：

```bash
# 编译 release 版本
cargo build --release

# 使用 perf 记录
perf record -g target/release/my_app

# 查看报告
perf report
```

### 14.2.3 时间测量

```rust
use std::time::Instant;

fn main() {
    let start = Instant::now();

    // 要测量的代码
    expensive_operation();

    let duration = start.elapsed();
    println!("耗时: {:?}", duration);
    println!("耗时: {:.2}ms", duration.as_secs_f64() * 1000.0);
}
```

---

## 14.3 内存布局与优化

### 14.3.1 了解类型大小

```rust
use std::mem::size_of;

fn main() {
    println!("bool:      {} bytes", size_of::<bool>());      // 1
    println!("u8:        {} bytes", size_of::<u8>());        // 1
    println!("i32:       {} bytes", size_of::<i32>());       // 4
    println!("f64:       {} bytes", size_of::<f64>());       // 8
    println!("&str:      {} bytes", size_of::<&str>());      // 16 (指针+长度)
    println!("String:    {} bytes", size_of::<String>());    // 24 (指针+长度+容量)
    println!("Vec<i32>:  {} bytes", size_of::<Vec<i32>>());  // 24
    println!("[i32; 3]:  {} bytes", size_of::<[i32; 3]>());  // 12
    println!("Option<u8>:{} bytes", size_of::<Option<u8>>()); // 2 (None = 255)
    println!("Result<u8,()>: {} bytes", size_of::<Result<u8, ()>>()); // 2

    // 枚举大小 = 最大变体大小 + 判别值
    #[derive(Debug)]
    enum Message {
        Quit,           // 0 字节
        Move { x: i32, y: i32 },  // 8 字节
        Text(String),   // 24 字节
    }
    println!("Message:   {} bytes", size_of::<Message>());   // 32 (24 + 8对齐)
}
```

### 14.3.2 结构体字段排序优化

Rust 默认对结构体字段重新排列以减少填充（`#[repr(C)]` 禁止重排）：

```rust
struct Bad {
    a: u8,     // 1 byte + 7 padding
    b: u64,    // 8 bytes
    c: u8,     // 1 byte + 7 padding
}
// 总大小: 24 bytes

struct Good {
    b: u64,    // 8 bytes
    a: u8,     // 1 byte
    c: u8,     // 1 byte + 6 padding
}
// 总大小: 16 bytes（减少 33%）

fn main() {
    println!("Bad:  {} bytes", std::mem::size_of::<Bad>());
    println!("Good: {} bytes", std::mem::size_of::<Good>());
}
```

### 14.3.3 堆 vs 栈

```rust
fn main() {
    // 栈分配：快速、自动管理
    let x = 42;
    let arr = [1, 2, 3];

    // 堆分配：灵活、较大开销
    let boxed = Box::new([1u64; 1000]);
    let vec = vec![1, 2, 3];
    let s = String::from("hello");

    // 预分配容量，避免重复分配
    let mut vec = Vec::with_capacity(1000);
    for i in 0..1000 {
        vec.push(i);  // 不会重新分配
    }
}
```

### 14.3.4 String vs &str

```rust
// &str： borrowed slice，栈上 16 字节（指针+长度）
// String： owned，栈上 24 字节（指针+长度+容量）+ 堆数据

fn process(s: &str) -> &str {
    // 优先使用 &str 作为参数
    // 既能接受 &str 也能接受 &String
    &s[0..3]
}

fn main() {
    let s1 = "hello";           // &str
    let s2 = String::from("world"); // String

    println!("{}", process(s1));  // OK
    println!("{}", process(&s2)); // OK，&String 自动解引用为 &str
}
```

---

## 14.4 零成本抽象

### 14.4.1 迭代器的零开销

```rust
// 高级写法
fn sum_even(numbers: &[i32]) -> i32 {
    numbers.iter()
        .filter(|x| *x % 2 == 0)
        .map(|x| x * x)
        .sum()
}

// 低级写法
fn sum_even_manual(numbers: &[i32]) -> i32 {
    let mut sum = 0;
    for &x in numbers {
        if x % 2 == 0 {
            sum += x * x;
        }
    }
    sum
}

// 两者编译后的汇编代码几乎完全相同
```

### 14.4.2 trait 对象 vs 泛型

```rust
trait Draw {
    fn draw(&self);
}

struct Circle;
impl Draw for Circle {
    fn draw(&self) { println!("Circle"); }
}

// 泛型（静态分发）：编译器为每种类型生成特化代码，无运行时开销
fn draw_static<T: Draw>(item: &T) {
    item.draw();
}

// trait 对象（动态分发）：通过虚函数表（vtable）查找，有少量运行时开销
fn draw_dynamic(item: &dyn Draw) {
    item.draw();
}

fn main() {
    let circle = Circle;

    draw_static(&circle);   // 零开销
    draw_dynamic(&circle);  // vtable 查找（极小开销）
}
```

---

## 14.5 与 C/C++ 互操作

### 14.5.1 调用 C 函数（FFI）

```rust
use std::ffi::{CStr, CString};
use std::os::raw::{c_char, c_int};

extern "C" {
    // 声明 C 函数
    fn strlen(s: *const c_char) -> usize;
    fn abs(n: c_int) -> c_int;
}

fn main() {
    unsafe {
        let len = strlen(b"hello\0".as_ptr() as *const c_char);
        println!("长度: {}", len);  // 5

        let val = abs(-42);
        println!("绝对值: {}", val);  // 42
    }
}
```

### 14.5.2 传递字符串给 C

```rust
use std::ffi::CString;

fn call_c_function() {
    let s = CString::new("Hello from Rust").unwrap();
    let ptr = s.as_ptr();

    unsafe {
        // 将 ptr 传递给 C 函数
        // 注意：C 函数不能保存这个指针（s 可能被释放）
        // 如果 C 需要持久化，使用 CString::into_raw()
    }
}

// 从 C 接收字符串
fn receive_from_c(s: *const std::os::raw::c_char) {
    unsafe {
        let c_str = CStr::from_ptr(s);
        let rust_str = c_str.to_str().unwrap();
        println!("C 传来: {}", rust_str);
    }
}
```

### 14.5.3 从 C 调用 Rust

```rust
// 导出 Rust 函数给 C
#[no_mangle]
pub extern "C" fn rust_add(a: i32, b: i32) -> i32 {
    a + b
}

#[no_mangle]
pub extern "C" fn rust_greet(name: *const std::os::raw::c_char) {
    unsafe {
        let c_str = std::ffi::CStr::from_ptr(name);
        let name_str = c_str.to_str().unwrap_or("unknown");
        println!("Hello, {}!", name_str);
    }
}
```

编译为动态库：

```bash
cargo build --release
# 生成 target/release/libmylib.so (Linux) 或 .dll (Windows)
```

### 14.5.4 使用 bindgen 自动生成绑定

```bash
cargo install bindgen
bindgen wrapper.h -o src/bindings.rs
```

---

## 14.6 编译优化选项

### 14.6.1 Profile 配置

```toml
# Cargo.toml
[profile.dev]
opt-level = 0           # 无优化（编译快）

[profile.release]
opt-level = 3           # 最大优化
lto = true              # 链接时优化（减小体积、提升性能）
codegen-units = 1       # 单代码生成单元（更好的优化）
strip = true            # 去掉调试符号
panic = "abort"         # 直接 abort（减小体积）

[profile.bench]
opt-level = 3
```

### 14.6.2 优化建议

1. **使用 `cargo build --release`** 进行性能测试
2. **开启 LTO**：`lto = true` 可提升 5-15% 性能
3. **避免不必要的 clone**
4. **预分配容量**：`Vec::with_capacity`、`String::with_capacity`
5. **使用 `Cow<str>`**：只在需要修改时分配内存
6. **避免频繁的内存分配**

---

## 14.7 常见性能陷阱

### 14.7.1 不必要的 clone

```rust
// 差：每次迭代都 clone
fn bad(items: &[String]) -> Vec<String> {
    items.iter().map(|s| s.clone()).collect()
}

// 好：引用
fn good(items: &[String]) -> Vec<&str> {
    items.iter().map(|s| s.as_str()).collect()
}
```

### 14.7.2 过度的边界检查

```rust
// 安全但有开销（每次索引都检查）
fn sum(data: &[i32]) -> i32 {
    let mut s = 0;
    for i in 0..data.len() {
        s += data[i];  // 边界检查
    }
    s
}

// 更好：迭代器（编译器可以优化掉边界检查）
fn sum_better(data: &[i32]) -> i32 {
    data.iter().sum()
}

// 最高性能：不安全（确保索引正确时使用）
fn sum_unsafe(data: &[i32]) -> i32 {
    let mut s = 0;
    unsafe {
        for i in 0..data.len() {
            s += *data.get_unchecked(i);  // 无边界检查
        }
    }
    s
}
```

### 14.7.3 锁粒度过粗

```rust
// 差：整段代码都在锁内
fn bad(counter: &Mutex<i32>) {
    let mut c = counter.lock().unwrap();
    let value = *c;
    expensive_computation(value);  // 长时间运算也持有锁
    *c = value + 1;
}

// 好：只在必要时持有锁
fn good(counter: &Mutex<i32>) {
    let value = {
        let c = counter.lock().unwrap();
        *c  // 锁在此释放
    };
    let result = expensive_computation(value);  // 不持锁
    let mut c = counter.lock().unwrap();
    *c = result;
}
```

---

## 14.8 练习题

### 练习 1（基础）：criterion 基准测试

为标准库的 `Vec::push` 和 `Vec::insert(0, x)` 编写 criterion 基准测试，对比尾部插入和头部插入的性能差异。

**提示**：使用 `criterion_group!` 和 `criterion_main!` 配置测试套件。

---

### 练习 2（基础）：内存布局观察

定义一个包含 `u8`、`u32`、`u16` 字段的结构体，使用 `std::mem::size_of` 和 `std::mem::align_of` 观察其实际占用空间，然后调整字段顺序以优化内存占用。

**提示**：Rust 会对字段重排以最小化 padding，但了解原始布局仍有价值。

---

### 练习 3（进阶）：零成本抽象验证

编写两个版本的"数组求和"函数：
- 版本 A：手写 `for` 循环
- 版本 B：使用迭代器 `.iter().sum()`

用 criterion 测试两者性能，验证"零成本抽象"的承诺。

**提示**：在 release 模式下，两者汇编代码应基本一致。

---

### 练习 4（进阶）：FFI 调用 C 函数

编写一个 Rust 程序，通过 `extern "C"` 调用标准 C 库中的 `abs()` 函数（绝对值）。

**提示**：`[link(name = "msvcrt")]`（Windows）或 `[link(name = "c")]`（Linux/macOS）。

---

### 练习 5（综合）：优化热点函数

给定一个处理 `String` 的热点函数（如反复 `push_str` 拼接），使用以下技术优化：
1. 预分配容量（`String::with_capacity`）
2. 使用 `Write` trait（`write!` 宏）
3. 对比优化前后的性能差异

**提示**：使用 criterion 测量，`cargo build --release` 测试真实性能。

---

## 14.9 本章小结

| 概念 | 要点 |
|------|------|
| 零成本抽象 | 高级特性编译后与手写代码等效 |
| criterion | Rust 基准测试框架 |
| 内存布局 | 字段排序、栈堆选择、类型大小 |
| trait 对象 vs 泛型 | 动态分发 vs 静态分发 |
| FFI | Rust 调用 C / C 调用 Rust |
| 编译优化 | release profile、LTO、codegen-units |
| 性能陷阱 | 避免 clone、减少边界检查、锁粒度 |

下一章将介绍 Rust 的生态与工具链。
