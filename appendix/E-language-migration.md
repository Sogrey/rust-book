# 附录 E：从其他语言迁移到 Rust

## E.1 从 Python 迁移

### 思维转变

| Python 概念 | Rust 等价 | 注意事项 |
|-------------|----------|---------|
| `list` | `Vec<T>` | 需要类型注解 |
| `dict` | `HashMap<K, V>` / `BTreeMap<K, V>` | 键类型需要实现 `Hash + Eq` |
| `set` | `HashSet<T>` | 元素需要 `Hash + Eq` |
| `tuple` | `(T1, T2, ...)` | 固定长度 |
| `None` | `None` (`Option<T>`) | 必须显式处理 |
| `Exception` | `Result<T, E>` | 不存在 try-catch |
| `class` | `struct` + `impl` | 没有继承 |
| `for x in items` | `for x in &items` 或 `for x in items.iter()` | 注意所有权 |
| `with open(...)` | `File::open(...)?` + RAII | 自动关闭文件 |
| `*args, **kwargs` | 泛型 + trait 对象 | 需要静态类型 |
| GC | 所有权系统 | 手动管理生命周期 |

### 常见陷阱

```python
# Python
def process(items):
    result = []
    for item in items:
        if item > 0:
            result.append(item * 2)
    return result
```

```rust
// Rust（惯用写法）
fn process(items: &[i32]) -> Vec<i32> {
    items.iter()
        .filter(|&&x| x > 0)
        .map(|&x| x * 2)
        .collect()
}

// Rust（错误写法 - 过多 clone）
fn process_bad(items: Vec<i32>) -> Vec<i32> {
    let mut result = Vec::new();
    for item in items.clone() {  // 不必要的 clone
        if item > 0 {
            result.push(item);
        }
    }
    result
}
```

---

## E.2 从 Java 迁移

### 思维转变

| Java 概念 | Rust 等价 | 注意事项 |
|-----------|----------|---------|
| `interface` | `trait` | 默认实现类似 default 方法 |
| `extends` | 无直接对应 | 使用 trait 组合替代继承 |
| `implements` | `impl Trait for Type` | |
| `null` | `None` / `Option<T>` | 不能用 null |
| `final` | 所有权转移 | 值默认不可变 |
| `Optional<T>` | `Option<T>` | 更轻量，更安全 |
| `try-catch` | `Result<T, E>` + `?` | |
| ` generics` | 泛型 | 类似，但更强大 |
| `synchronized` | `Mutex<T>` / 消息传递 | |
| `Stream` | 迭代器 + `Iterator` trait | |

### 异常处理迁移

```java
// Java
public int readFile(String path) throws IOException {
    String content = Files.readString(Path.of(path));
    return content.length();
}
```

```rust
// Rust
fn read_file(path: &str) -> Result<usize, std::io::Error> {
    let content = std::fs::read_to_string(path)?;
    Ok(content.len())
}
```

---

## E.3 从 C++ 迁移

### 思维转变

| C++ 概念 | Rust 等价 | 注意事项 |
|----------|----------|---------|
| `new/delete` | 所有权 + RAII | 自动管理 |
| `shared_ptr` | `Rc<T>` / `Arc<T>` | |
| `unique_ptr` | `Box<T>` | |
| `weak_ptr` | `Weak<T>` | |
| `template` | 泛型 | 更安全 |
| `constexpr` | `const fn` | 功能持续扩展 |
| `move` 语义 | 默认 move | C++ 需要 `std::move` |
| `RAII` | Drop trait | 完全支持 |
| `virtual` | `dyn Trait` | 动态分发 |
| `#include` | `use` / `mod` | 模块系统 |
| `宏` | 宏（更安全） | 卫生宏 |
| `undefined behavior` | 编译时防止 | Rust 几乎没有 UB |

### 智能指针映射

```cpp
// C++
auto p = std::make_unique<int>(42);
auto shared = std::make_shared<int>(42);
auto weak = std::weak_ptr<int>(shared);
```

```rust
// Rust
let p = Box::new(42);
let shared = Rc::new(42);  // 或 Arc::new(42) 多线程
let weak = Rc::downgrade(&shared);
```

---

## E.4 从 JavaScript/TypeScript 迁移

### 思维转变

| JS/TS 概念 | Rust 等价 | 注意事项 |
|-----------|----------|---------|
| `number` | `i32`, `f64` 等 | 需要指定类型 |
| `string` | `String` / `&str` | 两种字符串类型 |
| `boolean` | `bool` | |
| `array` | `Vec<T>` | 固定大小用 `[T; N]` |
| `object` | `struct` | 需要定义结构 |
| `undefined/null` | `Option<T>` / `None` | |
| `Promise` | `Future` + `async/await` | |
| `try-catch` | `Result<T, E>` + `?` | |
| `interface` | `trait` | |
| `function` | `fn` | |
| `=>` (arrow) | 闭包 `\|x\| x + 1` | 捕获规则不同 |
| `map/filter/reduce` | 迭代器方法 | 类似 |

### 异步编程迁移

```javascript
// JavaScript
async function fetchUser(id) {
    try {
        const response = await fetch(`/api/users/${id}`);
        const user = await response.json();
        return user;
    } catch (error) {
        console.error("Failed:", error);
        return null;
    }
}
```

```rust
// Rust
async fn fetch_user(id: u32) -> Result<User, reqwest::Error> {
    let response = reqwest::get(&format!("/api/users/{}", id))?;
        .await?
        .json::<User>()
        .await?;
    Ok(response)
}
```

---

## E.5 迁移检查清单

### 第一周：基础适应
- [ ] 理解所有权和借用
- [ ] 学会使用 `cargo` 命令
- [ ] 掌握 `Result` 和 `Option` 的处理
- [ ] 能编写简单的命令行程序

### 第二周：类型系统
- [ ] 理解 `String` vs `&str`
- [ ] 学会使用 `struct` 和 `enum`
- [ ] 掌握 `impl` 块和方法
- [ ] 理解 trait 和 trait bound

### 第三周：进阶概念
- [ ] 理解生命周期
- [ ] 学会使用泛型
- [ ] 掌握常用集合类型
- [ ] 能编写带测试的库

### 第四周：实战
- [ ] 使用外部 crate
- [ ] 编写一个完整项目
- [ ] 掌握 clippy 和 rustfmt
- [ ] 发布第一个 crate（可选）

---

## E.6 学习资源对照

| 来源语言 | 推荐入门资源 |
|---------|------------|
| Python | Rust by Example + Rustlings |
| Java | 《Rust 权威指南》第 1-10 章 |
| C++ | 《Programming Rust》前半部分 |
| JavaScript | Rust and WebAssembly 官方教程 |
| Go | 对比所有权 vs GC，重点学 trait |
