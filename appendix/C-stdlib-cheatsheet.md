# 附录 C：常用标准库 API 速查

## C.1 String 和 &str

```rust
// 创建
String::new()
String::from("hello")
"hello".to_string()
format!("{} + {}", a, b)

// 修改
s.push_str("world");
s.push('!');
s.insert(0, 'H');
s.remove(0);
s.replace_range(0..5, "Hello");
s.clear();

// 查询
s.len()
s.is_empty()
s.contains("lo")
s.starts_with("he")
s.ends_with("lo")
s.find("ll")       // Option<usize>
s.rfind("l")       // Option<usize>
s.matches("l").count()

// 转换
s.to_lowercase()
s.to_uppercase()
s.trim()
s.trim_start()
s.trim_end()
s.as_str()         // &str
s.as_bytes()       // &[u8]
s.into_bytes()     // Vec<u8>

// 分割与合并
s.split(',')
s.split_whitespace()
s.lines()
s.splitn(2, ' ')
s.split_once('|')
a + &b             // 连接
format!("{}{}", a, b)
[&a, &b, &c].join("-")

// 切片
&s[0..3]
&s[..5]
&s[3..]
```

## C.2 Vec\<T\>

```rust
// 创建
Vec::new()
Vec::with_capacity(100)
vec![1, 2, 3]
vec![0; 10]   // [0, 0, ..., 0]

// 添加/删除
v.push(4);
v.pop();         // Option<T>
v.insert(0, 10);
v.remove(2);     // T
v.swap(0, 1);
v.retain(|x| *x > 0);
v.clear();
v.truncate(5);

// 查询
v.len()
v.is_empty()
v.capacity()
v.contains(&2)
v.first()
v.last()
v.get(0)
v.get(0..3)

// 排序
v.sort();
v.sort_by(|a, b| b.cmp(a));
v.sort_by_key(|x| x.abs());
v.reverse();
v.dedup();

// 迭代
v.iter()
v.iter_mut()
v.into_iter()
v.windows(2)
v.chunks(3)

// 转换
v.to_vec()
v.as_slice()
v.as_mut_slice()
```

## C.3 HashMap\<K, V\>

```rust
use std::collections::HashMap;

// 创建
HashMap::new()
HashMap::with_capacity(100)
HashMap::from([("a", 1), ("b", 2)])

// 插入/修改
m.insert("key", "value");
m.entry("count").or_insert(0);
m.entry("count").and_modify(|e| *e += 1).or_insert(1);
m.remove("key");

// 查询
m.get("key")
m.get_key_value("key")
m.contains_key("key")
m.len()
m.is_empty()

// 遍历
for (k, v) in &m { ... }
for k in m.keys() { ... }
for v in m.values() { ... }
```

## C.4 HashSet\<T\>

```rust
use std::collections::HashSet;

// 创建
HashSet::new()
HashSet::from([1, 2, 3]);

// 操作
s.insert(1);
s.remove(&1);
s.contains(&1);
s.len();

// 集合运算
a.intersection(&b)
a.union(&b)
a.difference(&b)
a.symmetric_difference(&b)
a.is_subset(&b)
a.is_superset(&b)
```

## C.5 Option\<T\>

```rust
let x: Option<i32> = Some(5);

// 处理
x.is_some()
x.is_none()
x.unwrap()
x.expect("msg")
x.unwrap_or(0)
x.unwrap_or_default()
x.unwrap_or_else(|| compute())
x.map(|v| v * 2)          // Option<i32>
x.and_then(|v| Some(v + 1))
x.ok_or(Error::NotFound)   // Result<T, E>
x.filter(|v| *v > 0)
x.as_ref()                 // Option<&T>
x.as_mut()                 // Option<&mut T>
x.as_deref()               // Option<&U>
if let Some(v) = x { ... }
while let Some(v) = iter.next() { ... }
```

## C.6 Result\<T, E\>

```rust
let r: Result<i32, Error> = Ok(42);

// 处理
r.is_ok()
r.is_err()
r.unwrap()
r.expect("msg")
r.unwrap_or(0)
r.unwrap_or_else(|e| handle(e))
r.map(|v| v * 2)          // Result<i32, E>
r.map_err(|e| e.to_string())  // Result<T, String>
r.and_then(|v| another_op(v))
r.or_else(|e| fallback())
r.ok()                     // Option<T>
r.err()                    // Option<E>
if let Ok(v) = r { ... }
match r { Ok(v) => ..., Err(e) => ... }
?                         // 提前返回错误
```

## C.7 文件 I/O

```rust
use std::fs;
use std::io::{self, Read, Write, BufRead, BufReader};

// 读写文件
fs::read_to_string("file.txt")?    // String
fs::read("file.bin")?              // Vec<u8>
fs::write("file.txt", "content")?;
fs::copy("src", "dest")?;

// 文件存在性
fs::metadata("file.txt")?;
std::path::Path::new("file.txt").exists()

// 目录
fs::create_dir("new_dir")?;
fs::create_dir_all("a/b/c")?;
fs::remove_dir("dir")?;
fs::remove_dir_all("dir")?;
fs::read_dir("dir")?;

// 逐行读取
let file = File::open("file.txt")?;
let reader = BufReader::new(file);
for line in reader.lines() {
    let line = line?;
    println!("{}", line);
}
```

## C.8 线程与通道

```rust
use std::thread;
use std::sync::mpsc;
use std::sync::{Arc, Mutex};

// 线程
thread::spawn(move || { ... });
thread::spawn(move || { ... }).join().unwrap();

// 通道
let (tx, rx) = mpsc::channel();
tx.send(value).unwrap();
let value = rx.recv().unwrap();
for val in rx.iter() { ... }

// 共享状态
let data = Arc::new(Mutex::new(0));
let data = Arc::clone(&data);
let mut d = data.lock().unwrap();
*d += 1;
```

## C.9 时间

```rust
use std::time::{Instant, Duration};

// 计时
let start = Instant::now();
// ... 操作 ...
let elapsed = start.elapsed();

// Duration
Duration::from_secs(1)
Duration::from_millis(500)
Duration::from_micros(100)
thread::sleep(Duration::from_secs(1));
```
