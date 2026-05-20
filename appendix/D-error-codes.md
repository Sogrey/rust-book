# 附录 D：常见错误代码索引

## D.1 编译错误（E0xxx）

| 错误代码 | 描述 | 常见原因 | 解决方法 |
|----------|------|---------|---------|
| E0106 | 生命期缺失 | 函数返回引用时缺少生命期标注 | 添加生命期参数 `<'a>` |
| E0277 | trait 未实现 | 类型不支持某个操作 | 添加 `use` 导入 trait 或实现 trait |
| E0308 | 类型不匹配 | 赋值/参数类型不一致 | 检查类型，使用 `as` 或 `into()` |
| E0382 | 值已移动 | 使用了所有权已转移的变量 | 克隆、重新绑定或使用引用 |
| E0381 | 值已借用 | 在借用期间尝试修改或转移 | 等待借用结束或使用 `clone` |
| E0425 | 未找到值 | 变量/函数未定义或未导入 | 检查拼写、添加 `use` 导入 |
| E0432 | 未解析的导入 | 模块路径不存在 | 检查 mod.rs 或路径 |
| E0433 | 未解析的导入 | 同 E0432 | 同上 |
| E0499 | 可变借用冲突 | 同时存在多个可变引用 | 减少借用范围，使用 `clone` |
| E0502 | 不可变与可变借用冲突 | 同时有 `&T` 和 `&mut T` | 减少借用范围 |
| E0596 | 不可变借用无法修改 | 试图通过不可变引用修改数据 | 使用 `&mut` 或 `Rc<RefCell<T>>` |
| E0597 | 借用生命周期不够长 | 借用的数据在引用之前被释放 | 检查所有权和生命期 |
| E0609 | 字段访问不安全 | 对可选值直接访问字段 | 先解包 `if let Some(val) = opt` |
| E0614 | 类型不可解引用 | 尝试解引用不支持的类型 | 检查类型或使用 `as_ref()` |
| E0658 | 特性尚未稳定 | 使用了 nightly 特性 | 等待稳定或使用 `#![feature(...)]` |
| E0716 | 临时值已释放 | 引用了临时创建的值 | 绑定到变量再引用 |

## D.2 常见 Clippy 警告

| 警告 | 描述 | 修复 |
|------|------|------|
| `needless_range_loop` | 可以用 `for x in &v` 替代索引循环 | 改用迭代器 |
| `redundant_clone` | 不必要的 clone | 改用引用 |
| `unwrap_used` | 使用了 `unwrap()` | 改用 `?` 或 `unwrap_or` |
| `expect_used` | 使用了 `expect()` | 改用 `?` |
| `needless_return` | 不必要的 `return` | 删除 return |
| `single_match_else` | match 可以改为 if let | 改用 if let |
| `clone_on_copy` | Copy 类型不需要 clone | 直接复制 |
| `manual_range_contains` | 手写的范围检查 | 改用 `(1..=10).contains(&x)` |
| `let_and_return` | 语句赋值后直接 return | 直接 return 表达式 |
| `map_identity` | `.map(|x| x)` 无意义 | 删除 `.map` |

## D.3 运行时 Panic

| Panic | 描述 | 解决方法 |
|-------|------|---------|
| `index out of bounds` | 数组/Vec 索引越界 | 检查索引或使用 `.get()` |
| `called Option::unwrap() on a None value` | unwrap 空值 | 使用 `unwrap_or` 或 `?` |
| `called Result::unwrap() on an Err value` | unwrap 错误 | 使用 `?` 或 `match` |
| `assertion failed` | assert! 失败 | 检查条件 |
| `arithmetic overflow` | 整数溢出 | 使用 `wrapping_add` / `saturating_add` |
| `not enough capacity` | 容量不足 | 预分配或增加容量 |
| `lock poisoned` | Mutex 中毒 | 处理 `PoisonError` |
| `channel closed` | 通道已关闭 | 检查发送端状态 |
| `already mutably borrowed` | RefCell 借用冲突 | 减少借用范围 |
| `already borrowed` | RefCell 不可变借用冲突 | 等待借用释放 |

## D.4 Cargo 错误

| 错误 | 描述 | 解决方法 |
|------|------|---------|
| `no matching package` | 依赖找不到 | 检查名称和版本，`cargo update` |
| `cannot find function in this scope` | 函数未导入 | `use` 导入或检查模块 |
| `the trait is not implemented` | 缺少 trait 约束 | 添加 trait bound |
| `overflow evaluating the requirement` | trait 求解溢出 | 检查 trait bound 循环 |
| `cargo: could not compile` | 编译失败 | 查看详细错误信息 |
