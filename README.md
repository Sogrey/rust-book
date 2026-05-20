# Rust 实战：从入门到项目开发

> 面向有经验开发者的系统编程实践指南

## 书籍简介

本书是为已有编程经验的开发者设计的 Rust 实战指南。通过循序渐进的讲解和三个完整的实战项目，帮助你掌握 Rust 的核心概念，建立 Rust 思维，并能够独立开发生产级应用。

### 目标读者
- 已有至少一门编程语言经验（Python、Java、C++、JavaScript等）
- 希望学习 Rust 进行系统编程、Web 后端、命令行工具开发
- 关注性能、安全性、并发编程的开发者

### 学习收获
- 掌握 Rust 核心概念（所有权、借用、生命周期）
- 通过实际项目驱动学习（3个完整项目）
- 培养 Rust 思维和最佳实践
- 能够独立开发生产级 Rust 应用

---

## 目录结构

### 第一部分：Rust 基础入门（第1-5章）
*建立Rust开发环境，理解核心概念*

| 章节 | 标题 | 内容概要 | 文件 |
|------|------|----------|------|
| 第1章 | 为什么选择 Rust | Rust设计哲学、应用场景、环境搭建、Hello World、Cargo入门 | [part1/01-why-rust.md](part1/01-why-rust.md) |
| 第2章 | 基础语法与数据类型 | 变量与可变性、数据类型、函数与控制流、所有权入门、引用基础 | [part1/02-basic-syntax.md](part1/02-basic-syntax.md) |
| 第3章 | 深入理解所有权系统 | 所有权规则、移动与复制、引用与借用、切片类型 | [part1/03-ownership.md](part1/03-ownership.md) |
| 第4章 | 结构体与枚举 | 结构体定义与使用、方法语法、枚举与模式匹配、Option与Result | [part1/04-structs-enums.md](part1/04-structs-enums.md) |
| 第5章 | 包、Crate 与模块系统 | 包与Crate概念、模块系统、路径、访问控制、外部Crate | [part1/05-packages-modules.md](part1/05-packages-modules.md) |

**第一部分目标**：建立对 Rust 的整体认知，彻底理解所有权系统，掌握基础语法和代码组织方式。

---

### 第二部分：Rust 核心进阶（第6-10章）
*掌握集合类型、错误处理、泛型与Trait*

| 章节 | 标题 | 内容概要 | 文件 |
|------|------|----------|------|
| 第6章 | 集合数据类型 | Vector、String、HashMap、实战：CLI待办事项 | [part2/06-collections.md](part2/06-collections.md) |
| 第7章 | 错误处理 | Result与可恢复错误、panic!与不可恢复错误、自定义错误类型 | [part2/07-error-handling.md](part2/07-error-handling.md) |
| 第8章 | 泛型与 Trait | 泛型数据类型、Trait定义共享行为、trait对象、常用标准库Trait | [part2/08-generics-traits.md](part2/08-generics-traits.md) |
| 第9章 | 生命周期 | 生命周期注解、函数中的生命周期、结构体中的生命周期、省略规则 | [part2/09-lifetimes.md](part2/09-lifetimes.md) |
| 第10章 | 自动化测试 | 编写测试、测试组织、集成测试、TDD实践 | [part2/10-testing.md](part2/10-testing.md) |

---

### 第三部分：Rust 高级特性（第11-16章）
*智能指针、并发编程、宏系统、性能优化、工具链、进阶学习*

| 章节 | 标题 | 内容概要 | 文件 |
|------|------|----------|------|
| 第11章 | 智能指针 | Box<T>、Rc<T>与Arc<T>、RefCell<T>、Cow<T>、Deref与Drop | [part3/11-smart-pointers.md](part3/11-smart-pointers.md) |
| 第12章 | 并发编程 | 线程管理、消息传递、共享状态并发、Sync与Send、async/await | [part3/12-concurrency.md](part3/12-concurrency.md) |
| 第13章 | 宏系统 | 声明式宏、过程宏入门、常用宏、自定义宏 | [part3/13-macros.md](part3/13-macros.md) |
| 第14章 | 性能优化与底层原理 | 性能分析工具、内存布局、零成本抽象、与C/C++互操作 | [part3/14-performance.md](part3/14-performance.md) |
| 第15章 | Rust 生态与工具链 | rustup、Cargo、rustfmt、clippy、rustdoc、交叉编译、CI/CD | [part3/15-toolchain.md](part3/15-toolchain.md) |
| 第16章 | 继续你的 Rust 之旅 | 学习资源、开源社区、常用速查表、未来发展方向 | [part3/16-continue-learning.md](part3/16-continue-learning.md) |

---

### 第四部分：实战项目
*三个完整的实战项目*

| 项目 | 标题 | 内容概要 | 文件 |
|------|------|----------|------|
| 项目1 | 命令行工具 - 文件搜索工具 | clap、walkdir、正则搜索、.gitignore 支持、彩色输出 | [part4-projects/project1-file-search.md](part4-projects/project1-file-search.md) |
| 项目2 | Web 应用 - RESTful API 服务 | Actix-web、SQLx、JWT 认证、中间件、Docker 部署 | [part4-projects/project2-rest-api.md](part4-projects/project2-rest-api.md) |
| 项目3 | 系统工具 - 自定义 Redis 客户端 | RESP 协议、TCP 连接、命令封装、连接池、管道操作 | [part4-projects/project3-redis-client.md](part4-projects/project3-redis-client.md) |

---

---

### 附录

| 附录 | 标题 | 内容概要 | 文件 |
|------|------|----------|------|
| 附录A | 安装与配置详细指南 | 各平台安装、环境变量、工具链管理 | [appendix/A-installation.md](appendix/A-installation.md) |
| 附录B | Cargo.toml 配置详解 | 依赖管理、构建配置、工作空间、.cargo/config.toml | [appendix/B-cargo-config.md](appendix/B-cargo-config.md) |
| 附录C | 常用标准库 API 速查 | String、Vec、HashMap、Option、Result、File I/O | [appendix/C-stdlib-cheatsheet.md](appendix/C-stdlib-cheatsheet.md) |
| 附录D | 错误代码索引 | 编译器错误（E0xxx）、clippy 警告、运行时 panic | [appendix/D-error-codes.md](appendix/D-error-codes.md) |
| 附录E | 从其他语言迁移到 Rust | Python/Java/C++/JavaScript 概念对照与代码对比 | [appendix/E-language-migration.md](appendix/E-language-migration.md) |

---

## 学习路线图

```
开始
  ↓
第1章：了解 Rust
  ↓
第2章：基础语法（变量、数据类型、函数）
  ↓
第3章：★★★ 所有权系统（最核心概念）
  ↓
第4章：结构体与枚举
  ↓
第5章：模块系统
  ↓
第6章：集合类型 + 第一个小项目
  ↓
第7-10章：错误处理、泛型、生命周期、测试
  ↓
第11-16章：智能指针、并发、宏、性能优化、工具链、进阶学习
  ↓
项目1：命令行工具（巩固基础）
  ↓
项目2：Web API（学习异步）
  ↓
项目3：系统工具（深入理解）
  ↓
进阶：性能优化、生态工具
  ↓
完成 🎉
```

---

## 代码示例约定

本书中的所有代码示例都遵循以下约定：

1. **代码注释使用中文**，便于理解
2. **完整可运行**：每个示例都是完整的程序或函数
3. **逐步演进**：复杂示例会分步骤展示
4. **对比说明**：与其他语言的对比会特别标注

### 代码块示例

```rust
// 这是一个示例函数
fn greet(name: &str) -> String {
    format!("你好, {}!", name)
}

fn main() {
    let message = greet("Rust 学习者");
    println!("{}", message);
}
```

---

## 如何阅读本书

### 对于系统性学习者
按章节顺序阅读，完成所有练习题和实战项目。

### 对于有经验的系统程序员
可以快速浏览第1-2章，重点关注第3章（所有权）、第9章（生命周期）、第12章（并发）。

### 对于Web开发者
重点关注第6章（集合）、项目2（Web API），可以先跳过第11-13章（高级特性）和第14章（性能优化）。

### 对于学生或培训使用
每章都设计了练习题，适合作为教材使用。

---

## 配套资源

- **代码示例仓库**：本书所有代码示例将发布在 GitHub（待创建）
- **练习题答案**：每章练习题的参考答案
- **补充材料**：某些章节的扩展内容和深入讨论
- **勘误表**：本书的勘误和更新记录

---

## 版本信息

- **当前版本**：v1.0（撰写中）
- **最后更新**：2026-05-14
- **Rust 版本**：基于 Rust 2021 Edition
- **最低支持版本**：Rust 1.56.0+

---

## 贡献与反馈

如果你发现本书有任何错误、遗漏或改进建议，欢迎通过以下方式反馈：
- 提交 Issue（GitHub 仓库，待创建）
- 提交 Pull Request
- 联系作者

---

## 许可证

本书采用 [待定] 许可证。

---

**开始你的 Rust 学习之旅 →** [第1章：为什么选择 Rust](part1/01-why-rust.md)
