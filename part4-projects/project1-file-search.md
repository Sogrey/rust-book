# 项目 1：文件搜索工具 —— Rust版 `find` + `grep`

> **学习目标**：通过开发一个功能完善的文件搜索工具，巩固 Rust 的文件 I/O、正则表达式、错误处理、CLI 参数解析和模块系统等知识。
> **预计篇幅**：~40 页
> **技术栈**：clap（CLI）、walkdir（目录遍历）、regex（正则匹配）、ignore（.gitignore 支持）、colored（终端彩色输出）

---

## 1. 项目概述

### 1.1 需求分析

我们要构建一个类似 `grep` + `find` 的命令行文件搜索工具，命名为 **`rf`**（Rust Find）。

**核心功能**：
- 按文件名搜索（支持通配符）
- 按文件内容搜索（正则表达式）
- 按文件类型/扩展名过滤
- 按文件大小过滤
- 递归搜索目录
- 支持 `.gitignore` 规则
- 彩色终端输出
- 搜索结果统计

**命令行接口设计**：
```bash
# 按文件名搜索
rf find --name "*.rs" ./src

# 按内容搜索
rf grep --pattern "TODO" ./src

# 组合搜索
rf search --name "*.rs" --pattern "unwrap" --type rust ./src

# 按大小过滤
rf find --name "*.log" --min-size 1MB --max-size 100MB /var/log

# 显示帮助
rf --help
rf find --help
rf grep --help
```

### 1.2 项目结构

```
rf/
├── Cargo.toml
├── README.md
├── src/
│   ├── main.rs          # 入口，CLI 解析
│   ├── lib.rs           # 库入口
│   ├── config.rs        # 搜索配置
│   ├── finder.rs        # 文件查找
│   ├── grep.rs          # 内容搜索
│   ├── filter.rs        # 文件过滤
│   ├── output.rs        # 结果输出与格式化
│   └── stats.rs         # 统计信息
└── tests/
    ├── integration_test.rs
    └── fixtures/
        ├── sample.txt
        └── nested/
            └── deep.txt
```

---

## 2. 项目初始化

### 2.1 创建项目

```bash
cargo new rf --name rf
cd rf
```

### 2.2 配置依赖

```toml
# Cargo.toml
[package]
name = "rf"
version = "0.1.0"
edition = "2021"
description = "A fast file search tool written in Rust"
license = "MIT"

[dependencies]
clap = { version = "4.0", features = ["derive"] }
walkdir = "2.4"
regex = "1.9"
ignore = "0.4"
colored = "2.0"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
humansize = "2.1"

[dev-dependencies]
assert_cmd = "2.0"
predicates = "3.0"
tempfile = "3.8"

[[bin]]
name = "rf"
path = "src/main.rs"
```

### 2.3 依赖说明

| 依赖 | 用途 |
|------|------|
| `clap` | CLI 参数解析，derive API |
| `walkdir` | 递归遍历目录 |
| `regex` | 正则表达式匹配 |
| `ignore` | .gitignore 规则支持 |
| `colored` | 终端彩色输出 |
| `humansize` | 文件大小格式化（1KB、1MB 等） |
| `assert_cmd` | 集成测试 |
| `tempfile` | 创建临时文件/目录 |

---

## 3. 核心实现

### 3.1 CLI 参数定义（`config.rs`）

```rust
// src/config.rs
use clap::{Parser, Subcommand};
use std::path::PathBuf;

/// rf - Rust 文件搜索工具
#[derive(Parser, Debug)]
#[command(name = "rf", version, about = "快速的文件搜索工具")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
}

#[derive(Subcommand, Debug)]
pub enum Commands {
    /// 按文件名搜索
    Find {
        /// 搜索路径（默认：当前目录）
        #[arg(default_value = ".")]
        path: PathBuf,

        /// 文件名模式（支持通配符）
        #[arg(short, long)]
        name: Option<String>,

        /// 文件扩展名过滤（如 rs, py, js）
        #[arg(short = 'e', long)]
        ext: Option<Vec<String>>,

        /// 最小文件大小（如 1KB, 1MB）
        #[arg(long)]
        min_size: Option<String>,

        /// 最大文件大小（如 1KB, 1MB）
        #[arg(long)]
        max_size: Option<String>,

        /// 最大搜索深度
        #[arg(short, long, default_value = "0")]
        max_depth: usize,

        /// 不区分大小写
        #[arg(short = 'i', long)]
        ignore_case: bool,

        /// 隐藏文件
        #[arg(long)]
        hidden: bool,

        /// 输出格式（text/json）
        #[arg(short, long, default_value = "text")]
        format: String,
    },

    /// 按文件内容搜索
    Grep {
        /// 搜索路径（默认：当前目录）
        #[arg(default_value = ".")]
        path: PathBuf,

        /// 搜索模式（正则表达式）
        #[arg(short, long)]
        pattern: String,

        /// 文件扩展名过滤
        #[arg(short = 'e', long)]
        ext: Option<Vec<String>>,

        /// 不区分大小写
        #[arg(short = 'i', long)]
        ignore_case: bool,

        /// 显示行号
        #[arg(short = 'n', long, default_value = "true")]
        line_number: bool,

        /// 显示列号
        #[arg(short = 'c', long)]
        column: bool,

        /// 只显示文件名
        #[arg(short = 'l', long)]
        files_only: bool,

        /// 显示上下文（前后各 N 行）
        #[arg(short = 'C', long)]
        context: Option<usize>,

        /// 尊重 .gitignore
        #[arg(long, default_value = "true")]
        gitignore: bool,
    },

    /// 组合搜索
    Search {
        /// 搜索路径
        #[arg(default_value = ".")]
        path: PathBuf,

        /// 文件名模式
        #[arg(short, long)]
        name: Option<String>,

        /// 内容搜索模式
        #[arg(short, long)]
        pattern: Option<String>,

        /// 文件类型别名（rust, python, js, web, data）
        #[arg(short, long)]
        r#type: Option<String>,

        /// 不区分大小写
        #[arg(short = 'i', long)]
        ignore_case: bool,
    },
}
```

### 3.2 文件大小解析（`filter.rs`）

```rust
// src/filter.rs
use std::path::Path;
use std::path::PathBuf;
use std::time::SystemTime;

/// 文件元信息
#[derive(Debug, Clone)]
pub struct FileEntry {
    pub path: std::path::PathBuf,
    pub size: u64,
    pub modified: SystemTime,
    pub is_dir: bool,
}

/// 搜索过滤器
#[derive(Debug, Clone)]
pub struct SearchFilter {
    pub name_pattern: Option<String>,
    pub extensions: Vec<String>,
    pub min_size: Option<u64>,
    pub max_size: Option<u64>,
    pub max_depth: usize,
    pub ignore_case: bool,
    pub include_hidden: bool,
}

impl SearchFilter {
    pub fn new() -> Self {
        Self {
            name_pattern: None,
            extensions: Vec::new(),
            min_size: None,
            max_size: None,
            max_depth: 0,
            ignore_case: false,
            include_hidden: false,
        }
    }
}

/// 解析人类可读的文件大小（如 "1KB", "10MB", "1GB"）
pub fn parse_size(size_str: &str) -> Option<u64> {
    let size_str = size_str.trim().to_uppercase();

    let (num_str, multiplier) = if size_str.ends_with("GB") {
        (&size_str[..size_str.len() - 2], 1_073_741_824u64)
    } else if size_str.ends_with("MB") {
        (&size_str[..size_str.len() - 2], 1_048_576)
    } else if size_str.ends_with("KB") {
        (&size_str[..size_str.len() - 2], 1_024)
    } else if size_str.ends_with('B') {
        (&size_str[..size_str.len() - 1], 1)
    } else {
        (size_str.as_str(), 1)
    };

    num_str.trim().parse::<u64>().ok().map(|n| n * multiplier)
}

/// 检查文件是否匹配过滤条件
pub fn matches_filter(entry: &FileEntry, filter: &SearchFilter) -> bool {
    // 检查文件名
    if let Some(ref name_pattern) = filter.name_pattern {
        let filename = entry.path.file_name()
            .and_then(|n| n.to_str())
            .unwrap_or("");

        let matches = if filter.ignore_case {
            filename.to_lowercase().contains(&name_pattern.to_lowercase())
        } else {
            filename.contains(name_pattern)
        };

        if !matches {
            return false;
        }
    }

    // 检查扩展名
    if !filter.extensions.is_empty() {
        let ext = entry.path.extension()
            .and_then(|e| e.to_str())
            .map(|e| e.to_lowercase())
            .unwrap_or_default();

        let ext_matches = filter.extensions.iter()
            .any(|allowed| ext == allowed.to_lowercase());

        if !ext_matches {
            return false;
        }
    }

    // 检查大小
    if let Some(min) = filter.min_size {
        if entry.size < min {
            return false;
        }
    }
    if let Some(max) = filter.max_size {
        if entry.size > max {
            return false;
        }
    }

    true
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_size() {
        assert_eq!(parse_size("1024"), Some(1024));
        assert_eq!(parse_size("1KB"), Some(1024));
        assert_eq!(parse_size("1MB"), Some(1_048_576));
        assert_eq!(parse_size("1GB"), Some(1_073_741_824));
        assert_eq!(parse_size("1.5MB"), None);  // 不支持小数
    }

    #[test]
    fn test_matches_filter_by_name() {
        let entry = FileEntry {
            path: PathBuf::from("src/main.rs"),
            size: 1024,
            modified: SystemTime::UNIX_EPOCH,
            is_dir: false,
        };

        let mut filter = SearchFilter::new();
        filter.name_pattern = Some("main".to_string());
        assert!(matches_filter(&entry, &filter));

        filter.name_pattern = Some("test".to_string());
        assert!(!matches_filter(&entry, &filter));
    }

    #[test]
    fn test_matches_filter_by_extension() {
        let entry = FileEntry {
            path: PathBuf::from("src/main.rs"),
            size: 1024,
            modified: SystemTime::UNIX_EPOCH,
            is_dir: false,
        };

        let mut filter = SearchFilter::new();
        filter.extensions = vec!["rs".to_string(), "py".to_string()];
        assert!(matches_filter(&entry, &filter));

        filter.extensions = vec!["js".to_string()];
        assert!(!matches_filter(&entry, &filter));
    }
}
```

### 3.3 文件查找（`finder.rs`）

```rust
// src/finder.rs
use crate::filter::{FileEntry, SearchFilter, matches_filter};
use std::path::{Path, PathBuf};
use std::time::SystemTime;
use std::fs;
use walkdir::WalkDir;

/// 查找结果
pub struct FindResult {
    pub entries: Vec<FileEntry>,
    pub errors: Vec<String>,
    pub dirs_searched: usize,
    pub files_searched: usize,
}

/// 递归查找文件
pub fn find_files(path: &Path, filter: &SearchFilter) -> FindResult {
    let mut result = FindResult {
        entries: Vec::new(),
        errors: Vec::new(),
        dirs_searched: 0,
        files_searched: 0,
    };

    let max_depth = if filter.max_depth == 0 {
        usize::MAX
    } else {
        filter.max_depth
    };

    for entry in WalkDir::new(path)
        .max_depth(max_depth)
        .hidden(!filter.include_hidden)
        .into_iter()
    {
        match entry {
            Ok(dir_entry) => {
                let path = dir_entry.path().to_path_buf();

                if path.is_dir() {
                    result.dirs_searched += 1;
                    continue;
                }

                result.files_searched += 1;

                let file_entry = FileEntry {
                    size: dir_entry.metadata().map(|m| m.len()).unwrap_or(0),
                    modified: dir_entry.metadata()
                        .and_then(|m| m.modified())
                        .unwrap_or(SystemTime::UNIX_EPOCH),
                    is_dir: false,
                    path: path.clone(),
                };

                if matches_filter(&file_entry, filter) {
                    result.entries.push(file_entry);
                }
            }
            Err(e) => {
                result.errors.push(format!("{}", e));
            }
        }
    }

    result
}

/// 尊重 .gitignore 的文件查找
pub fn find_files_with_gitignore(path: &Path, filter: &SearchFilter) -> FindResult {
    let mut result = FindResult {
        entries: Vec::new(),
        errors: Vec::new(),
        dirs_searched: 0,
        files_searched: 0,
    };

    for entry in ignore::WalkBuilder::new(path)
        .hidden(!filter.include_hidden)
        .build()
    {
        match entry {
            Ok(dir_entry) => {
                let path = dir_entry.path().to_path_buf();

                if path.is_dir() {
                    result.dirs_searched += 1;
                    continue;
                }

                result.files_searched += 1;

                let metadata = fs::metadata(&path).ok();

                let file_entry = FileEntry {
                    size: metadata.as_ref().map(|m| m.len()).unwrap_or(0),
                    modified: metadata.as_ref()
                        .and_then(|m| m.modified())
                        .unwrap_or(SystemTime::UNIX_EPOCH),
                    is_dir: false,
                    path: path.clone(),
                };

                if matches_filter(&file_entry, filter) {
                    result.entries.push(file_entry);
                }
            }
            Err(e) => {
                result.errors.push(format!("{}", e));
            }
        }
    }

    result
}

/// 文件类型别名映射
pub fn get_extensions_for_type(file_type: &str) -> Vec<String> {
    match file_type.to_lowercase().as_str() {
        "rust" => vec!["rs".to_string()],
        "python" => vec!["py".to_string(), "pyw".to_string()],
        "js" | "javascript" => vec!["js".to_string(), "mjs".to_string()],
        "ts" | "typescript" => vec!["ts".to_string(), "tsx".to_string()],
        "web" => vec![
            "html".to_string(), "css".to_string(), "js".to_string(),
            "ts".to_string(), "json".to_string(),
        ],
        "data" => vec![
            "json".to_string(), "xml".to_string(), "yaml".to_string(),
            "yml".to_string(), "toml".to_string(), "csv".to_string(),
        ],
        "doc" => vec![
            "md".to_string(), "txt".to_string(), "pdf".to_string(),
            "doc".to_string(), "docx".to_string(),
        ],
        _ => Vec::new(),
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;

    #[test]
    fn test_find_files_by_name() {
        let dir = TempDir::new().unwrap();
        fs::write(dir.path().join("main.rs"), "fn main() {}").unwrap();
        fs::write(dir.path().join("test.rs"), "fn test() {}").unwrap();
        fs::write(dir.path().join("README.md"), "# Test").unwrap();

        let mut filter = SearchFilter::new();
        filter.name_pattern = Some("main".to_string());

        let result = find_files(dir.path(), &filter);
        assert_eq!(result.entries.len(), 1);
        assert!(result.entries[0].path.ends_with("main.rs"));
    }

    #[test]
    fn test_find_files_by_extension() {
        let dir = TempDir::new().unwrap();
        fs::write(dir.path().join("a.rs"), "").unwrap();
        fs::write(dir.path().join("b.py"), "").unwrap();
        fs::write(dir.path().join("c.rs"), "").unwrap();

        let mut filter = SearchFilter::new();
        filter.extensions = vec!["rs".to_string()];

        let result = find_files(dir.path(), &filter);
        assert_eq!(result.entries.len(), 2);
    }
}
```

### 3.4 内容搜索（`grep.rs`）

```rust
// src/grep.rs
use colored::*;
use regex::Regex;
use std::fs;
use std::path::Path;

/// 匹配行
#[derive(Debug, Clone)]
pub struct MatchLine {
    pub file_path: String,
    pub line_number: usize,
    pub line_content: String,
    pub match_start: usize,
    pub match_end: usize,
}

/// 内容搜索结果
pub struct GrepResult {
    pub matches: Vec<MatchLine>,
    pub files_matched: usize,
    pub total_matches: usize,
    pub files_searched: usize,
}

/// 在文件中搜索内容
pub fn grep_file(
    path: &Path,
    pattern: &Regex,
    ignore_case: bool,
) -> Vec<MatchLine> {
    let content = match fs::read_to_string(path) {
        Ok(c) => c,
        Err(_) => return Vec::new(),
    };

    let mut matches = Vec::new();

    for (line_num, line) in content.lines().enumerate() {
        if let Some(m) = pattern.find(line) {
            matches.push(MatchLine {
                file_path: path.display().to_string(),
                line_number: line_num + 1,
                line_content: line.to_string(),
                match_start: m.start(),
                match_end: m.end(),
            });
        }
    }

    matches
}

/// 递归搜索目录
pub fn grep_directory(
    dir: &Path,
    pattern: &str,
    extensions: &[String],
    ignore_case: bool,
    use_gitignore: bool,
) -> GrepResult {
    let regex_pattern = if ignore_case {
        format!("(?i){}", pattern)
    } else {
        pattern.to_string()
    };

    let re = match Regex::new(&regex_pattern) {
        Ok(r) => r,
        Err(e) => {
            eprintln!("无效的正则表达式: {}", e);
            return GrepResult {
                matches: Vec::new(),
                files_matched: 0,
                total_matches: 0,
                files_searched: 0,
            };
        }
    };

    let mut result = GrepResult {
        matches: Vec::new(),
        files_matched: 0,
        total_matches: 0,
        files_searched: 0,
    };

    let builder = if use_gitignore {
        ignore::WalkBuilder::new(dir)
    } else {
        ignore::WalkBuilder::new(dir).ignore(false).git_ignore(false).git_global(false)
    };

    for entry in builder.build() {
        if let Ok(dir_entry) = entry {
            if dir_entry.file_type().is_dir() {
                continue;
            }

            result.files_searched += 1;

            // 扩展名过滤
            if !extensions.is_empty() {
                let ext = dir_entry.path().extension()
                    .and_then(|e| e.to_str())
                    .map(|e| e.to_lowercase())
                    .unwrap_or_default();

                if !extensions.iter().any(|allowed| ext == allowed.to_lowercase()) {
                    continue;
                }
            }

            let file_matches = grep_file(dir_entry.path(), &re, ignore_case);

            if !file_matches.is_empty() {
                result.files_matched += 1;
                result.total_matches += file_matches.len();
                result.matches.extend(file_matches);
            }
        }
    }

    result
}

/// 格式化输出匹配结果
pub fn format_match(
    m: &MatchLine,
    show_line_number: bool,
    show_column: bool,
) -> String {
    let filename = m.file_path.cyan().bold();
    let line_num = if show_line_number {
        format!(":{}:", m.line_number.to_string().yellow())
    } else {
        String::new()
    };

    let highlighted = format_highlighted_line(m);

    format!("{}{}{}", filename, line_num, highlighted)
}

fn format_highlighted_line(m: &MatchLine) -> String {
    let before = &m.line_content[..m.match_start];
    let matched = &m.line_content[m.match_start..m.match_end];
    let after = &m.line_content[m.match_end..];

    format!("{}{}{}", before, matched.on_red().white(), after)
}

#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;

    #[test]
    fn test_grep_file() {
        let dir = TempDir::new().unwrap();
        let file_path = dir.path().join("test.txt");
        fs::write(&file_path, "hello world\nfoo bar\nhello rust").unwrap();

        let re = Regex::new("hello").unwrap();
        let matches = grep_file(&file_path, &re, false);

        assert_eq!(matches.len(), 2);
        assert_eq!(matches[0].line_number, 1);
        assert_eq!(matches[1].line_number, 3);
    }

    #[test]
    fn test_grep_case_insensitive() {
        let dir = TempDir::new().unwrap();
        let file_path = dir.path().join("test.txt");
        fs::write(&file_path, "Hello\nhello\nHELLO").unwrap();

        let re = Regex::new("(?i)hello").unwrap();
        let matches = grep_file(&file_path, &re, true);

        assert_eq!(matches.len(), 3);
    }
}
```

### 3.5 输出格式化（`output.rs`）

```rust
// src/output.rs
use crate::filter::FileEntry;
use crate::grep::GrepResult;
use crate::grep::MatchLine;
use colored::*;
use humansize::{format_size, BINARY};
use std::time::Duration;

/// 格式化文件条目
pub fn format_file_entry(entry: &FileEntry) -> String {
    let size = format_size(entry.size, BINARY).green();
    format!("  {}  {}", size, entry.path.display().to_string().white())
}

/// 格式化统计信息
pub fn format_find_stats(
    total_files: usize,
    matched_files: usize,
    dirs_searched: usize,
    duration: Duration,
) -> String {
    let elapsed = format!("{:.2?}", duration);
    let stats = format!(
        "\n{}",
        format!(
            "搜索完成: {} 个目录, {} 个文件, 匹配 {} 个, 耗时 {}",
            dirs_searched.to_string().yellow(),
            total_files.to_string().yellow(),
            matched_files.to_string().green(),
            elapsed.to_string().blue()
        )
    );
    stats
}

/// 格式化 grep 统计
pub fn format_grep_stats(result: &GrepResult, duration: Duration) -> String {
    let elapsed = format!("{:.2?}", duration);
    format!(
        "\n{}",
        format!(
            "搜索完成: 扫描 {} 个文件, 匹配 {} 个文件, 共 {} 处, 耗时 {}",
            result.files_searched.to_string().yellow(),
            result.files_matched.to_string().green(),
            result.total_matches.to_string().green(),
            elapsed.to_string().blue()
        )
    )
}

/// 输出为 JSON 格式
pub fn format_json(entries: &[FileEntry]) -> String {
    let json_entries: Vec<serde_json::Value> = entries
        .iter()
        .map(|e| {
            serde_json::json!({
                "path": e.path.display().to_string(),
                "size": e.size,
            })
        })
        .collect();

    serde_json::to_string_pretty(&json_entries).unwrap_or_default()
}
```

### 3.6 主程序（`main.rs`）

```rust
// src/main.rs
mod config;
mod filter;
mod finder;
mod grep;
mod output;

use clap::Parser;
use colored::*;
use config::Cli;
use filter::{SearchFilter, parse_size};
use regex::Regex;
use std::time::Instant;

fn main() {
    let cli = Cli::parse();

    match cli.command {
        config::Commands::Find {
            path,
            name,
            ext,
            min_size,
            max_size,
            max_depth,
            ignore_case,
            hidden,
            format,
        } => {
            let mut filter = SearchFilter::new();
            filter.name_pattern = name;
            if let Some(exts) = ext {
                filter.extensions = exts;
            }
            filter.min_size = min_size.as_deref().and_then(parse_size);
            filter.max_size = max_size.as_deref().and_then(parse_size);
            filter.max_depth = max_depth;
            filter.ignore_case = ignore_case;
            filter.include_hidden = hidden;

            let start = Instant::now();
            let result = finder::find_files(&path, &filter);
            let duration = start.elapsed();

            if format == "json" {
                println!("{}", output::format_json(&result.entries));
            } else {
                println!("{}", "搜索结果:".green().bold());
                for entry in &result.entries {
                    println!("{}", output::format_file_entry(entry));
                }
                println!(
                    "{}",
                    output::format_find_stats(
                        result.files_searched,
                        result.entries.len(),
                        result.dirs_searched,
                        duration,
                    )
                );
            }
        }

        config::Commands::Grep {
            path,
            pattern,
            ext,
            ignore_case,
            line_number,
            column: _,
            files_only,
            context,
            gitignore,
        } => {
            let extensions = ext.unwrap_or_default();

            let start = Instant::now();
            let result = grep::grep_directory(
                &path,
                &pattern,
                &extensions,
                ignore_case,
                gitignore,
            );
            let duration = start.elapsed();

            if files_only {
                let mut seen = std::collections::HashSet::new();
                for m in &result.matches {
                    if seen.insert(&m.file_path) {
                        println!("{}", m.file_path);
                    }
                }
            } else {
                for m in &result.matches {
                    println!(
                        "{}",
                        grep::format_match(m, line_number, column.is_some())
                    );
                }
            }

            println!(
                "{}",
                output::format_grep_stats(&result, duration)
            );
        }

        config::Commands::Search {
            path,
            name,
            pattern,
            r#type,
            ignore_case,
        } => {
            let mut filter = SearchFilter::new();
            filter.name_pattern = name;
            filter.ignore_case = ignore_case;

            if let Some(file_type) = r#type {
                filter.extensions = finder::get_extensions_for_type(&file_type);
            }

            let start = Instant::now();

            // 先按文件名过滤
            let files = if filter.name_pattern.is_some()
                || !filter.extensions.is_empty()
            {
                finder::find_files(&path, &filter).entries
            } else {
                // 无过滤条件，搜索所有文件
                let default_filter = SearchFilter::new();
                finder::find_files(&path, &default_filter).entries
            };

            // 如果有内容搜索模式，进一步过滤
            if let Some(pat) = pattern {
                let re = Regex::new(&if ignore_case {
                    format!("(?i){}", pat)
                } else {
                    pat.to_string()
                }).unwrap();

                println!("{}", "搜索结果:".green().bold());
                for entry in &files {
                    let matches = grep::grep_file(&entry.path, &re, ignore_case);
                    if !matches.is_empty() {
                        println!("{}", output::format_file_entry(entry));
                        for m in &matches {
                            println!("    {}", grep::format_match(m, true, false));
                        }
                    }
                }
            } else {
                println!("{}", "搜索结果:".green().bold());
                for entry in &files {
                    println!("{}", output::format_file_entry(entry));
                }
            }

            let duration = start.elapsed();
            println!(
                "\n搜索完成, 耗时 {}",
                format!("{:.2?}", duration).blue()
            );
        }
    }
}

```

---

## 4. 测试

### 4.1 单元测试

上面的代码中每个模块都包含了 `#[cfg(test)]` 模块，使用 `cargo test` 运行：

```bash
cargo test
```

### 4.2 集成测试

```rust
// tests/integration_test.rs
use assert_cmd::Command;
use predicates::prelude::*;
use tempfile::TempDir;
use std::fs;

#[test]
fn test_find_by_name() {
    let dir = TempDir::new().unwrap();
    fs::write(dir.path().join("main.rs"), "fn main() {}").unwrap();
    fs::write(dir.path().join("test.rs"), "").unwrap();

    Command::cargo_bin("rf")
        .unwrap()
        .arg("find")
        .arg("--name")
        .arg("main")
        .arg(dir.path())
        .assert()
        .stdout(predicate::str::contains("main.rs"))
        .stdout(predicate::str::contains("test.rs").not());
}

#[test]
fn test_grep_content() {
    let dir = TempDir::new().unwrap();
    fs::write(dir.path().join("main.rs"), "fn main() { println!(\"hello\"); }").unwrap();

    Command::cargo_bin("rf")
        .unwrap()
        .arg("grep")
        .arg("--pattern")
        .arg("hello")
        .arg(dir.path())
        .assert()
        .stdout(predicate::str::contains("hello"));
}

#[test]
fn test_find_by_extension() {
    let dir = TempDir::new().unwrap();
    fs::write(dir.path().join("a.rs"), "").unwrap();
    fs::write(dir.path().join("b.py"), "").unwrap();
    fs::write(dir.path().join("c.rs"), "").unwrap();

    Command::cargo_bin("rf")
        .unwrap()
        .arg("find")
        .arg("--ext")
        .arg("rs")
        .arg(dir.path())
        .assert()
        .stdout(predicate::str::contains("a.rs"))
        .stdout(predicate::str::contains("c.rs"))
        .stdout(predicate::str::contains("b.py").not());
}
```

---

## 5. 使用示例

### 5.1 搜索项目中的 Rust 文件

```bash
# 查找所有 .rs 文件
rf find --ext rs ./src

# 查找所有测试文件
rf find --name "test" ./src
```

### 5.2 搜索代码内容

```bash
# 搜索所有 TODO 注释
rf grep --pattern "TODO" ./src

# 搜索不安全的代码块
rf grep --pattern "unsafe" ./src

# 只显示文件名
rf grep --pattern "unwrap" -l ./src
```

### 5.3 组合搜索

```bash
# 在 Rust 文件中搜索 unwrap
rf search --type rust --pattern "unwrap" .

# 在 Python 文件中搜索 class 定义
rf search --type python --pattern "class " .
```

---

## 6. 优化与扩展

### 6.1 性能优化方向

1. **并行搜索**：使用 `rayon` 并行遍历文件
2. **内存映射**：对大文件使用 `memmap2` 避免 read_to_string 开销
3. **增量搜索**：结合文件修改时间，跳过未变更的文件
4. **索引预建**：对大型代码库预建搜索索引

### 6.2 功能扩展方向

1. **替换功能**：支持搜索并替换
2. **二进制文件检测**：跳过二进制文件
3. **编码检测**：支持 UTF-8/GBK 等编码
4. **文件预览**：显示匹配行的上下文
5. **配置文件**：支持 `.rfconfig` 配置文件

### 6.3 发布到 crates.io

```bash
# 1. 确保所有测试通过
cargo test

# 2. 检查代码质量
cargo clippy -- -D warnings

# 3. 格式化代码
cargo fmt

# 4. 构建发布版本
cargo build --release

# 5. 发布到 crates.io
cargo publish
```

---

## 7. 项目总结

通过这个文件搜索工具项目，我们实践了以下 Rust 知识点：

| 知识点 | 应用场景 |
|--------|---------|
| 所有权与借用 | 文件路径、配置对象的传递 |
| 结构体与方法 | FileEntry、SearchFilter |
| 枚举与模式匹配 | Commands 命令枚举 |
| 错误处理 | 文件 I/O 错误、正则表达式错误 |
| 泛型与 Trait | serde 序列化 |
| 模块系统 | 项目代码组织 |
| 外部 Crate | clap、walkdir、regex、colored |
| 测试 | 单元测试和集成测试 |
| CLI 工具开发 | 完整的命令行应用 |
