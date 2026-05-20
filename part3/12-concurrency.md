# 第 12 章：并发编程

> **学习目标**：掌握 Rust 的线程创建与管理、消息传递、共享状态并发，理解 `Send` 和 `Sync` trait，通过多线程 Web 服务器实战巩固并发编程能力。

---

## 12.1 并发 vs 并行

在开始之前，先明确两个容易混淆的概念：

- **并发（Concurrency）**：多个任务的执行在时间上交替进行，可能同时在运行，也可能交替运行
- **并行（Parallelism）**：多个任务在同一时刻真正同时执行，需要多核 CPU

Rust 的标准库提供了线程级别的并发原语。语言本身通过所有权系统在**编译时**防止数据竞争，这与其他语言在运行时才发现并发问题的做法截然不同。

---

## 12.2 线程创建与管理

### 12.2.1 创建线程

```rust
use std::thread;
use std::time::Duration;

fn main() {
    // 创建新线程（move 闭包转移所有权）
    thread::spawn(|| {
        for i in 1..5 {
            println!("子线程 - 数字 {}", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    // 主线程
    for i in 1..5 {
        println!("主线程 - 字母 {}", (b'A' + i - 1) as char);
        thread::sleep(Duration::from_millis(1));
    }

    // 注意：主线程结束会导致所有子线程被强制终止
    // 所以需要等待子线程完成
}
```

### 12.2.2 等待线程完成

使用 `JoinHandle` 来等待子线程完成并获取返回值：

```rust
use std::thread;

fn main() {
    // spawn 返回 JoinHandle
    let handle = thread::spawn(|| {
        println!("子线程开始工作");
        thread::sleep(std::time::Duration::from_secs(1));
        42  // 返回值
    });

    println!("主线程等待中...");
    // join() 阻塞当前线程，等待子线程完成
    let result = handle.join().unwrap();
    println!("子线程返回: {}", result);
}
```

### 12.2.3 move 闭包与所有权

`thread::spawn` 的闭包默认使用借用，但新线程可能比创建它的线程活得更久，导致悬垂引用。`move` 关键字强制闭包获取所有捕获变量的所有权：

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    // 不使用 move：编译错误！v 的生命周期可能不够长
    // let handle = thread::spawn(|| {
    //     println!("v = {:?}", v);
    // });

    // 使用 move：v 的所有权转移到闭包中
    let handle = thread::spawn(move || {
        println!("v = {:?}", v);
    });

    // v 已被 move，这里不能再使用
    // println!("{:?}", v);  // 编译错误

    handle.join().unwrap();
}
```

### 12.2.4 获取线程信息

```rust
use std::thread;

fn main() {
    println!("主线程 ID: {:?}", thread::current().id());

    let handle = thread::spawn(|| {
        println!("子线程 ID: {:?}", thread::current().id());
    });

    handle.join().unwrap();

    // 也可以设置线程名称
    let builder = thread::Builder::new()
        .name("my-worker".to_string())
        .stack_size(4 * 1024 * 1024);  // 4MB 栈大小

    let handle = builder.spawn(|| {
        let thread = thread::current();
        println!("线程名: {:?}", thread.name());
    }).unwrap();

    handle.join().unwrap();
}
```

---

## 12.3 消息传递：通道（Channel）

Rust 的并发哲学之一是：**不要通过共享内存来通信，而要通过通信来共享内存**（来自 Go 语言的格言）。通道（Channel）是实现这一理念的核心工具。

### 12.3.1 基本概念

通道有两个端：
- **发送端（Sender）**：发送数据
- **接收端（Receiver）**：接收数据

`mpsc`（multiple producer, single consumer）是多生产者单消费者通道。

### 12.3.2 发送和接收

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    // 创建通道，返回发送端和接收端
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("你好");
        tx.send(val).unwrap();  // 发送数据
        // val 的所有权已被转移，不能再使用
    });

    // rx.recv() 阻塞等待数据
    let received = rx.recv().unwrap();
    println!("收到: {}", received);
}
```

### 12.3.3 发送多个值

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let values = vec![
            String::from("第一个消息"),
            String::from("第二个消息"),
            String::from("第三个消息"),
        ];

        for val in values {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_millis(100));
        }
    });

    // rx 可以当作迭代器使用
    // 它会阻塞等待每个值，直到发送端关闭
    for received in rx {
        println!("收到: {}", received);
    }
}
```

### 12.3.4 多生产者

通过克隆 `tx` 创建多个发送端：

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    let tx1 = tx.clone();
    let tx2 = tx.clone();

    // 生产者 1
    thread::spawn(move || {
        let values = vec!["A1", "A2", "A3"];
        for val in values {
            tx1.send(val).unwrap();
            thread::sleep(Duration::from_millis(1));
        }
    });

    // 生产者 2
    thread::spawn(move || {
        let values = vec!["B1", "B2", "B3"];
        for val in values {
            tx2.send(val).unwrap();
            thread::sleep(Duration::from_millis(1));
        }
    });

    // 接收端不需要 clone，只有一个
    for received in rx {
        println!("收到: {}", received);
    }
}
```

### 12.3.5 非阻塞接收

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        thread::sleep(Duration::from_secs(1));
        tx.send("延迟消息").unwrap();
    });

    // try_recv() 非阻塞接收
    // 如果没有消息，返回 Err(TryRecvError::Empty)
    loop {
        match rx.try_recv() {
            Ok(msg) => {
                println!("收到: {}", msg);
                break;
            }
            Err(mpsc::TryRecvError::Empty) => {
                println!("暂无消息，继续等待...");
                thread::sleep(Duration::from_millis(100));
            }
            Err(mpsc::TryRecvError::Disconnected) => {
                println!("通道已关闭");
                break;
            }
        }
    }
}
```

### 12.3.6 同步通道

`channel()` 创建的是**异步通道**（无界缓冲区）。使用 `sync_channel()` 创建**同步通道**（有界缓冲区），发送操作会阻塞直到有接收者取走数据：

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    // 缓冲区大小为 0（完全同步）
    let (tx, rx) = mpsc::sync_channel(0);

    thread::spawn(move || {
        println!("准备发送...");
        tx.send("消息").unwrap();  // 阻塞，直到有人接收
        println!("发送完成");
    });

    thread::sleep(std::time::Duration::from_secs(1));
    println!("准备接收...");
    let msg = rx.recv().unwrap();
    println!("收到: {}", msg);
}
```

### 12.3.7 传递多种类型的消息

```rust
use std::sync::mpsc;
use std::thread;

enum Message {
    Text(String),
    Number(i32),
    Quit,
}

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        tx.send(Message::Text(String::from("你好"))).unwrap();
        tx.send(Message::Number(42)).unwrap();
        tx.send(Message::Quit).unwrap();
    });

    loop {
        match rx.recv() {
            Ok(Message::Text(s)) => println!("文本: {}", s),
            Ok(Message::Number(n)) => println!("数字: {}", n),
            Ok(Message::Quit) => {
                println!("收到退出信号");
                break;
            }
            Err(_) => break,
        }
    }
}
```

---

## 12.4 共享状态并发

与消息传递不同，共享状态并发是多个线程通过共享内存（配合互斥锁等同步原语）来通信。

### 12.4.1 Mutex\<T\>：互斥锁

`Mutex<T>`（mutual exclusion）确保同一时刻只有一个线程可以访问数据：

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    // 用 Mutex 保护共享数据
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            // lock() 获取锁，返回 MutexGuard
            let mut num = counter.lock().unwrap();
            *num += 1;
            // MutexGuard 离开作用域时自动释放锁
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("结果: {}", *counter.lock().unwrap());
}
```

### 12.4.2 Mutex 的工作原理

```
线程 A 想要访问数据:
  1. 调用 mutex.lock()
  2. 如果锁空闲 → 获取锁，返回 MutexGuard<T>
  3. 如果锁被占用 → 阻塞等待

线程 A 使用数据:
  - 通过 MutexGuard<T> 访问内部数据

线程 A 完成操作:
  - MutexGuard 离开作用域
  - 自动调用 Drop 释放锁
  - 等待的线程被唤醒
```

### 12.4.3 处理锁中毒（Poisoning）

如果一个线程在持有锁时 panic 了，锁会进入「中毒」状态。其他线程尝试获取锁时会得到错误：

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let lock = Arc::new(Mutex::new(0));

    let lock1 = Arc::clone(&lock);
    let handle = thread::spawn(move || {
        let _guard = lock1.lock().unwrap();
        panic!("线程 panic 了！");
    });

    // handle.join() 返回 Err（因为线程 panic）
    if handle.join().is_err() {
        println!("子线程 panic 了，锁已中毒");
    }

    // 尝试获取中毒的锁
    match lock.lock() {
        Ok(guard) => println!("值: {}", *guard),
        Err(poisoned) => {
            // 可以选择忽略中毒状态，继续使用数据
            println!("恢复数据: {}", *poisoned.into_inner());
        }
    }
}
```

### 12.4.4 RwLock\<T\>：读写锁

当读操作远多于写操作时，`RwLock<T>` 比 `Mutex<T>` 更高效——它允许多个读者同时读取，但写者需要独占访问：

```rust
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let data = Arc::new(RwLock::new(vec![1, 2, 3]));
    let mut handles = vec![];

    // 5 个读取线程
    for i in 0..5 {
        let data = Arc::clone(&data);
        handles.push(thread::spawn(move || {
            let read = data.read().unwrap();  // 多个读者可以同时持有读锁
            println!("读取线程 {}: {:?}", i, *read);
        }));
    }

    // 1 个写入线程
    let data = Arc::clone(&data);
    handles.push(thread::spawn(move || {
        let mut write = data.write().unwrap();  // 写锁需要独占
        write.push(4);
        println!("写入完成: {:?}", *write);
    }));

    for handle in handles {
        handle.join().unwrap();
    }

    println!("最终数据: {:?}", *data.read().unwrap());
}
```

| 特性 | `Mutex<T>` | `RwLock<T>` |
|------|-----------|-------------|
| 并发读 | 不支持 | 支持 |
| 并发写 | 不支持 | 不支持 |
| 读-写同时 | 不支持 | 不支持 |
| 性能 | 简单场景更快 | 读多写少场景更快 |
| 开销 | 低 | 略高 |

---

## 12.5 Send 和 Sync Trait

Rust 的并发安全性由两个 marker trait 保证：

### 12.5.1 Send

`Send` trait 标记的类型可以安全地**转移到另一个线程**：

```rust
// 几乎所有 Rust 类型都自动实现 Send
// 包括：i32, String, Vec<T>, Box<T>, Arc<T> 等

// 不自动实现 Send 的类型：
// - Rc<T>：引用计数不是线程安全的
// - *const T / *mut T：裸指针
// - 包含非 Send 类型的类型
```

### 12.5.2 Sync

`Sync` trait 标记的类型可以安全地**被多个线程同时引用**：

```rust
// 如果 &T 是 Send（即 T 的引用可以安全地发送到另一个线程），
// 那么 T 就是 Sync

// Rc<T> 不是 Sync（多线程同时修改引用计数不安全）
// Arc<T> 是 Sync（原子操作保证线程安全）
// Mutex<T> 是 Sync（互斥锁保护内部数据）
```

### 12.5.3 Send/Sync 速查

| 类型 | Send | Sync | 说明 |
|------|------|------|------|
| `i32` | ✅ | ✅ | 基本类型 |
| `String` | ✅ | ✅ | 独占所有权的字符串 |
| `Vec<T>` (T: Send) | ✅ | ✅ | 动态数组 |
| `Box<T>` (T: Send) | ✅ | ✅ | 堆分配 |
| `Rc<T>` | ❌ | ❌ | 非线程安全的引用计数 |
| `Arc<T>` (T: Send+Sync) | ✅ | ✅ | 原子引用计数 |
| `Mutex<T>` (T: Send) | ✅ | ✅ | 互斥锁 |
| `RefCell<T>` | ✅ | ❌ | 运行时借用检查，非线程安全 |
| `Cell<T>` (T: Copy) | ✅ | ❌ | Copy 类型的内部可变性 |
| `&T` (T: Sync) | ✅ | ✅ | 不可变引用 |

### 12.5.4 手动实现 Send/Sync

在极少数情况下，你可以手动实现 Send/Sync（使用 `unsafe`）：

```rust
struct MyType {
    // 某些非 Send 的内部数据
    // 但你确认它在线程间使用是安全的
}

// 手动标记为 Send（危险！需要确保真的安全）
unsafe impl Send for MyType {}
```

> **警告**：手动实现 Send/Sync 需要极其谨慎。如果标记了不安全的类型为 Send/Sync，可能导致数据竞争。

---

## 12.6 线程同步原语

### 12.6.1 Barrier：屏障

`Barrier` 让多个线程在同一点等待，全部到达后继续执行：

```rust
use std::sync::{Arc, Barrier};
use std::thread;

fn main() {
    let barrier = Arc::new(Barrier::new(3));
    let mut handles = vec![];

    for i in 0..3 {
        let barrier = Arc::clone(&barrier);
        handles.push(thread::spawn(move || {
            println!("线程 {} 准备就绪", i);
            barrier.wait();  // 所有线程在这里等待
            println!("线程 {} 开始执行", i);
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }
}
```

输出：
```
线程 0 准备就绪
线程 1 准备就绪
线程 2 准备就绪
线程 2 开始执行  (顺序不固定)
线程 0 开始执行
线程 1 开始执行
```

### 12.6.2 Condvar：条件变量

`Condvar` 用于线程间的条件通知：

```rust
use std::sync::{Arc, Mutex, Condvar};
use std::thread;

fn main() {
    let pair = Arc::new((Mutex::new(false), Condvar::new()));
    let pair2 = Arc::clone(&pair);

    // 等待线程
    thread::spawn(move || {
        let (lock, cvar) = &*pair2;
        let mut started = lock.lock().unwrap();
        println!("等待线程：等待通知...");

        // wait() 临时释放锁并阻塞，被唤醒时重新获取锁
        while !*started {
            started = cvar.wait(started).unwrap();
        }

        println!("等待线程：收到通知，开始工作！");
    });

    thread::sleep(std::time::Duration::from_secs(1));

    // 通知线程
    {
        let (lock, cvar) = &*pair;
        let mut started = lock.lock().unwrap();
        *started = true;
        println!("通知线程：发送通知");
        cvar.notify_one();  // 唤醒一个等待线程
    }
}
```

### 12.6.3 Once：单次执行

`Once` 确保某个操作只执行一次，即使多个线程同时调用：

```rust
use std::sync::Once;
use std::thread;

static INIT: Once = Once::new();

fn initialize() {
    INIT.call_once(|| {
        println!("初始化（只执行一次）");
    });
}

fn main() {
    let mut handles = vec![];

    for _ in 0..5 {
        handles.push(thread::spawn(|| {
            initialize();
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }
}
```

---

## 12.7 实战：线程池

线程池是并发编程中的经典模式——预先创建一组线程，将任务分发给它们执行：

```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

type Job = Box<dyn FnOnce() + Send + 'static>;

struct Worker {
    id: usize,
    thread: Option<thread::JoinHandle<()>>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Self {
        let thread = thread::spawn(move || loop {
            let job = receiver.lock().unwrap().recv();

            match job {
                Ok(job) => {
                    println!("Worker {} 执行任务", id);
                    job();
                }
                Err(_) => {
                    println!("Worker {} 退出", id);
                    break;
                }
            }
        });

        Worker {
            id,
            thread: Some(thread),
        }
    }
}

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: Option<mpsc::Sender<Job>>,
}

impl ThreadPool {
    /// 创建指定数量的线程池
    pub fn new(size: usize) -> Self {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();
        let receiver = Arc::new(Mutex::new(receiver));

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }

        ThreadPool {
            workers,
            sender: Some(sender),
        }
    }

    /// 提交任务到线程池
    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static,
    {
        let job = Box::new(f);
        self.sender.as_ref().unwrap().send(job).unwrap();
    }
}

impl Drop for ThreadPool {
    fn drop(&mut self) {
        // 关闭发送端，工作线程的 recv() 会返回 Err，从而退出
        self.sender.take();

        for worker in &mut self.workers {
            println!("关闭 Worker {}", worker.id);
            if let Some(thread) = worker.thread.take() {
                thread.join().unwrap();
            }
        }
    }
}

fn main() {
    // 创建 4 个工作线程的线程池
    let pool = ThreadPool::new(4);

    for i in 0..8 {
        pool.execute(move || {
            println!("处理任务 {} (线程 {:?})", i, thread::current().id());
            thread::sleep(std::time::Duration::from_millis(100));
        });
    }

    println!("所有任务已提交");
    // pool 离开作用域时，Drop 自动关闭线程池
}
```

---

## 12.8 使用标准库的 scoped 线程

Rust 1.63 引入了 `std::thread::scope`，允许创建的线程**借用外部变量**（不需要 `move`）：

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3, 4, 5];

    let mut results = Vec::new();

    thread::scope(|s| {
        // scoped 线程可以安全借用外部的 data
        for &val in &data {
            s.spawn(|| {
                results.push(val * 2);  // 可以借用外部的 results
            });
        }
    });

    // scope 内的所有线程完成后才继续
    println!("结果: {:?}", results);  // [2, 4, 6, 8, 10]
}
```

`thread::scope` 的优势：
- 不需要 `move` 闭包
- 可以借用外部变量（编译器保证生命周期安全）
- 不需要手动 `join`——作用域结束时自动等待所有线程

---

## 12.9 原子操作

对于简单的计数器等场景，原子类型比 Mutex 更轻量：

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;

fn main() {
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                // fetch_add 是原子操作，不需要锁
                counter.fetch_add(1, Ordering::SeqCst);
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("计数: {}", counter.load(Ordering::SeqCst));  // 10000
}
```

### 12.9.1 内存排序（Ordering）

内存排序决定了原子操作对其他线程的可见性：

| Ordering | 含义 | 使用场景 |
|----------|------|---------|
| `Relaxed` | 最弱，只保证当前操作的原子性 | 统计计数 |
| `Release` | 写操作之前的所有写入对其他线程可见 | 发布数据 |
| `Acquire` | 配合 Release，确保看到之前所有写入 | 接收数据 |
| `AcqRel` | Acquire + Release | 读-改-写操作 |
| `SeqCst` | 最强，全局顺序一致 | 默认选择，最安全但最慢 |

> **建议**：不确定时使用 `SeqCst`，性能足够好且最安全。

### 12.9.2 常用原子类型

```rust
use std::sync::atomic::{AtomicBool, AtomicI32, AtomicUsize, AtomicPtr};

fn main() {
    let flag = AtomicBool::new(false);
    let count = AtomicI32::new(0);
    let pointer = AtomicUsize::new(0);

    // AtomicBool: load, store, swap, compare_exchange
    flag.store(true, std::sync::atomic::Ordering::Relaxed);

    // AtomicI32: fetch_add, fetch_sub, compare_exchange
    count.fetch_add(1, std::sync::atomic::Ordering::SeqCst);

    println!("flag: {}", flag.load(std::sync::atomic::Ordering::Relaxed));
    println!("count: {}", count.load(std::sync::atomic::Ordering::SeqCst));
}
```

---

## 12.10 通道 vs 共享状态：如何选择

| 场景 | 推荐 | 原因 |
|------|------|------|
| 任务分发/流水线 | 通道 | 清晰的数据流 |
| 共享计数器/状态 | 原子类型 / Mutex | 直接操作数据 |
| 线程间通知 | 通道 或 Condvar | 事件驱动 |
| 读多写少 | RwLock | 提高并发读性能 |
| 复杂状态共享 | Mutex | 简单可靠 |

**经验法则**：优先使用通道——它让数据流更加显式，更容易推理。只在需要共享复杂状态时使用 Mutex/RwLock。

---

## 12.11 常见并发模式

### 12.11.1 生产者-消费者模式

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn producer(tx: mpsc::Sender<i32>) {
    let mut i = 0;
    loop {
        if tx.send(i).is_err() {
            break;  // 接收端已关闭
        }
        i += 1;
        thread::sleep(Duration::from_millis(100));
    }
}

fn consumer(rx: mpsc::Receiver<i32>) {
    for val in rx.iter() {
        println!("消费: {}", val);
        if val >= 10 {
            break;
        }
    }
}

fn main() {
    let (tx, rx) = mpsc::channel();

    let p = thread::spawn(|| producer(tx));
    let c = thread::spawn(|| consumer(rx));

    p.join().unwrap();
    c.join().unwrap();
}
```

### 12.11.2 Map-Reduce 模式

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn map_reduce<T, R, F1, F2>(
    data: Vec<T>,
    map_fn: F1,
    reduce_fn: F2,
) -> R
where
    T: Send + 'static,
    R: Send + 'static,
    F1: Fn(T) -> R + Send + Sync + Copy + 'static,
    F2: Fn(R, R) -> R + Send + Sync + Copy + 'static,
    R: Default,
{
    let results = Arc::new(Mutex::new(Vec::new()));
    let mut handles = vec![];

    for item in data {
        let results = Arc::clone(&results);
        handles.push(thread::spawn(move || {
            let result = map_fn(item);
            results.lock().unwrap().push(result);
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    let results = results.lock().unwrap();
    results.iter().cloned().fold(R::default(), reduce_fn)
}

fn main() {
    let numbers: Vec<i32> = (1..=100).collect();

    // 计算 1-100 的平方和
    let result = map_reduce(
        numbers,
        |x| x * x,            // map: 平方
        |acc, x| acc + x,     // reduce: 求和
    );

    println!("1-100 的平方和: {}", result);
}
```

---

## 12.12 练习题

### 练习 1（基础）：线程创建与 join

使用 `thread::spawn` 创建 5 个线程，每个线程打印自己的编号，主线程等待所有子线程完成。

**提示**：使用 `JoinHandle` 的 `join()` 方法等待线程结束。

---

### 练习 2（基础）：消息传递（mpsc channel）

编写一个程序，主线程通过 `mpsc::channel` 向 3 个工作线程分发任务（1-100 的数字），工作线程计算数字的平方并发送回主线程，主线程收集并打印结果。

**提示**：可以将发送端（tx）clone 三次，分给 3 个线程。

---

### 练习 3（进阶）：Mutex + Arc 共享计数器

使用 `Arc<Mutex<i32>>` 实现多线程安全计数器：启动 10 个线程，每个线程将计数器加 1，最终主线程打印计数值（应为 10）。

**提示**：`Arc` 实现多所有权，`Mutex` 保证同一时刻只有一个线程能修改数据。

---

### 练习 4（进阶）：理解 Send 与 Sync

判断以下类型是否实现了 `Send` 和 `Sync`，并说明理由：
- `i32`
- `Rc<i32>`
- `Arc<i32>`
- `Mutex<i32>`
- `RefCell<i32>`

**提示**：`Rc` 不是 `Send`（不能在线程间转移），`RefCell` 不是 `Sync`（不能在线程间共享不可变引用）。

---

### 练习 5（综合）：多线程任务分发器

设计一个简单的任务分发系统：
1. 主线程向任务通道发送 20 个任务
2. 启动 4 个工作线程，从通道接收任务并执行（打印任务编号）
3. 所有任务完成后，主线程打印总耗时

**提示**：使用 `mpsc::channel` 发送任务，使用 `Arc<AtomicBool>` 或关闭发送端来通知结束。

---

## 12.13 本章小结

| 概念 | 要点 |
|------|------|
| `thread::spawn` | 创建新线程，返回 `JoinHandle` |
| `move` 闭包 | 转移所有权到新线程 |
| `mpsc::channel` | 多生产者单消费者通道 |
| `sync_channel` | 同步通道，发送时阻塞 |
| `Mutex<T>` | 互斥锁，同一时刻只有一个线程访问 |
| `RwLock<T>` | 读写锁，允许多读单写 |
| `Send` | 类型可以安全转移到另一个线程 |
| `Sync` | 类型可以安全地被多线程同时引用 |
| `Barrier` | 屏障，多线程在同一点等待 |
| `Condvar` | 条件变量，线程间通知 |
| `Once` | 单次执行，全局初始化 |
| `Atomic*` | 原子类型，无锁并发 |
| `thread::scope` | 作用域线程，无需 move |

Rust 在编译时保证线程安全，消除了数据竞争的可能性。你不需要运行时检测工具来发现并发 bug——编译器就是你的安全网。

下一章我们将学习 Rust 的宏系统，了解如何在编译时生成代码。
