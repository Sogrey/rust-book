# 项目 3：自定义 Redis 客户端

> **学习目标**：通过实现一个 Redis 客户端，深入理解 Rust 的网络编程、Redis 协议（RESP）、连接池管理、异步 I/O 和性能优化。
> **预计篇幅**：~50 页
> **技术栈**：tokio（异步运行时）、bytes（字节处理）、连接池（自实现）、RESP 协议解析

---

## 1. 项目概述

### 1.1 需求分析

构建一个轻量级的 Redis 客户端库 **`mini-redis-client`**，支持常用 Redis 命令，展示 Rust 在系统编程和网络编程方面的能力。

**核心功能**：
- RESP（REdis Serialization Protocol）协议实现
- 同步和异步两种 API
- 连接池管理
- 支持 String、List、Hash、Set、Sorted Set 操作
- 发布/订阅（Pub/Sub）
- 管道（Pipeline）和事务（Transaction）
- 超时与重连机制

**API 设计目标**：

```rust
// 同步用法
let mut client = Client::connect("127.0.0.1:6379")?;
client.set("key", "value")?;
let value: String = client.get("key")?;

// 异步用法
let mut client = AsyncClient::connect("127.0.0.1:6379").await?;
client.set("key", "value").await?;
let value: String = client.get("key").await?;
```

### 1.2 项目结构

```
mini-redis-client/
├── Cargo.toml
├── src/
│   ├── lib.rs              # 库入口
│   ├── client.rs           # 同步客户端
│   ├── async_client.rs     # 异步客户端
│   ├── connection.rs       # 连接管理
│   ├── pool.rs             # 连接池
│   ├── resp.rs             # RESP 协议编解码
│   ├── commands.rs         # Redis 命令
│   ├── types.rs            # Redis 类型映射
│   ├── error.rs            # 错误类型
│   └── pubsub.rs           # 发布/订阅
├── examples/
│   ├── basic.rs            # 基本用法
│   ├── pipeline.rs         # 管道示例
│   └── pubsub.rs           # 订阅示例
└── tests/
    ├── integration_test.rs
    └── pool_test.rs
```

---

## 2. 项目初始化

```toml
# Cargo.toml
[package]
name = "mini-redis-client"
version = "0.1.0"
edition = "2021"
description = "A lightweight Redis client written in Rust"

[dependencies]
# 异步运行时
tokio = { version = "1.35", features = ["full"] }
# 字节处理
bytes = "1.5"
# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
# 错误处理
thiserror = "1.0"
anyhow = "1.0"
# 工具
log = "0.4"
env_logger = "0.10"

[dev-dependencies]
tokio-test = "0.4"
```

---

## 3. RESP 协议实现

### 3.1 RESP 协议简介

Redis 使用 RESP（REdis Serialization Protocol）进行客户端与服务端通信。

**5 种数据类型**：

| 类型 | 前缀 | 说明 | 示例 |
|------|------|------|------|
| Simple String | `+` | 简单字符串 | `+OK\r\n` |
| Error | `-` | 错误 | `-ERR unknown command\r\n` |
| Integer | `:` | 整数 | `:42\r\n` |
| Bulk String | `$` | 二进制安全字符串 | `$5\r\nhello\r\n` |
| Array | `*` | 数组 | `*2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n` |

### 3.2 协议编解码器

```rust
// src/resp.rs
use bytes::{Buf, BufMut, BytesMut};
use std::io;
use thiserror::Error;

#[derive(Debug, Error)]
pub enum RespError {
    #[error("协议错误: {0}")]
    ProtocolError(String),
    #[error("IO 错误: {0}")]
    IoError(#[from] io::Error),
    #[error("不完整的数据")]
    Incomplete,
}

/// RESP 值类型
#[derive(Debug, Clone, PartialEq)]
pub enum RespValue {
    /// 简单字符串 (+)
    SimpleString(String),
    /// 错误 (-)
    Error(String),
    /// 整数 (:)
    Integer(i64),
    /// 批量字符串 ($)
    BulkString(Option<Vec<u8>>),
    /// 数组 (*)
    Array(Vec<RespValue>),
    /// 空值（Null Bulk String）
    Null,
}

/// RESP 解码器
pub struct RespDecoder;

impl RespDecoder {
    /// 从字节流中解码一个 RESP 值
    pub fn decode(buf: &mut BytesMut) -> Result<Option<RespValue>, RespError> {
        if buf.is_empty() {
            return Ok(None);
        }

        match buf[0] {
            b'+' => Self::decode_simple_string(buf),
            b'-' => Self::decode_error(buf),
            b':' => Self::decode_integer(buf),
            b'$' => Self::decode_bulk_string(buf),
            b'*' => Self::decode_array(buf),
            _ => Err(RespError::ProtocolError(
                format!("未知的前缀: {}", buf[0] as char)
            )),
        }
    }

    fn decode_simple_string(buf: &mut BytesMut) -> Result<Option<RespValue>, RespError> {
        let line = Self::read_line(buf)?;
        let s = String::from_utf8_lossy(&line).to_string();
        Ok(Some(RespValue::SimpleString(s)))
    }

    fn decode_error(buf: &mut BytesMut) -> Result<Option<RespValue>, RespError> {
        let line = Self::read_line(buf)?;
        let s = String::from_utf8_lossy(&line).to_string();
        Ok(Some(RespValue::Error(s)))
    }

    fn decode_integer(buf: &mut BytesMut) -> Result<Option<RespValue>, RespError> {
        let line = Self::read_line(buf)?;
        let s = String::from_utf8_lossy(&line);
        let n: i64 = s.parse()
            .map_err(|_| RespError::ProtocolError("无效的整数".into()))?;
        Ok(Some(RespValue::Integer(n)))
    }

    fn decode_bulk_string(buf: &mut BytesMut) -> Result<Option<RespValue>, RespError> {
        // 读取长度行
        let line = Self::read_line(buf)?;
        let len: i64 = String::from_utf8_lossy(&line)
            .trim()
            .parse()
            .map_err(|_| RespError::ProtocolError("无效的长度".into()))?;

        if len < 0 {
            // Null Bulk String
            return Ok(Some(RespValue::Null));
        }

        let len = len as usize;

        // 检查是否有足够的数据
        if buf.len() < len + 2 {
            // 数据不完整
            buf.unsplit(BytesMut::from(&line[..]));
            buf.put_u8(b'$');
            return Err(RespError::Incomplete);
        }

        // 读取字符串数据
        let mut data = buf.split_to(len);
        let result = data.to_vec();
        buf.advance(2);  // 跳过 \r\n

        Ok(Some(RespValue::BulkString(Some(result))))
    }

    fn decode_array(buf: &mut BytesMut) -> Result<Option<RespValue>, RespError> {
        let line = Self::read_line(buf)?;
        let count: i64 = String::from_utf8_lossy(&line)
            .trim()
            .parse()
            .map_err(|_| RespError::ProtocolError("无效的数组长度".into()))?;

        if count < 0 {
            return Ok(Some(RespValue::Null));
        }

        let count = count as usize;
        let mut elements = Vec::with_capacity(count);

        for _ in 0..count {
            match Self::decode(buf)? {
                Some(val) => elements.push(val),
                None => return Err(RespError::Incomplete),
            }
        }

        Ok(Some(RespValue::Array(elements)))
    }

    /// 读取一行（到 \r\n）
    fn read_line(buf: &mut BytesMut) -> Result<Vec<u8>, RespError> {
        // 跳过前缀字节
        buf.advance(1);

        let newline_pos = buf.iter()
            .position(|&b| b == b'\n')
            .ok_or(RespError::Incomplete)?;

        if newline_pos == 0 || buf[newline_pos - 1] != b'\r' {
            return Err(RespError::ProtocolError("无效的行结束符".into()));
        }

        let line = buf.split_to(newline_pos - 1).to_vec();  // 去掉 \r
        buf.advance(2);  // 跳过 \r\n

        Ok(line)
    }
}

/// RESP 编码器
pub struct RespEncoder;

impl RespEncoder {
    /// 将 RespValue 编码为字节
    pub fn encode(value: &RespValue) -> Vec<u8> {
        let mut buf = Vec::new();

        match value {
            RespValue::SimpleString(s) => {
                buf.push(b'+');
                buf.extend_from_slice(s.as_bytes());
                buf.extend_from_slice(b"\r\n");
            }
            RespValue::Error(s) => {
                buf.push(b'-');
                buf.extend_from_slice(s.as_bytes());
                buf.extend_from_slice(b"\r\n");
            }
            RespValue::Integer(n) => {
                buf.push(b':');
                buf.extend_from_slice(n.to_string().as_bytes());
                buf.extend_from_slice(b"\r\n");
            }
            RespValue::BulkString(Some(data)) => {
                buf.push(b'$');
                buf.extend_from_slice(data.len().to_string().as_bytes());
                buf.extend_from_slice(b"\r\n");
                buf.extend_from_slice(data);
                buf.extend_from_slice(b"\r\n");
            }
            RespValue::BulkString(None) => {
                buf.extend_from_slice(b"$-1\r\n");
            }
            RespValue::Null => {
                buf.extend_from_slice(b"$-1\r\n");
            }
            RespValue::Array(elements) => {
                buf.push(b'*');
                buf.extend_from_slice(elements.len().to_string().as_bytes());
                buf.extend_from_slice(b"\r\n");
                for elem in elements {
                    buf.extend(Self::encode(elem));
                }
            }
        }

        buf
    }

    /// 将命令编码为 RESP 数组
    pub fn encode_command(args: &[&str]) -> Vec<u8> {
        let elements: Vec<RespValue> = args
            .iter()
            .map(|arg| RespValue::BulkString(Some(arg.as_bytes().to_vec())))
            .collect();

        Self::encode(&RespValue::Array(elements))
    }
}

// 辅助转换
impl RespValue {
    pub fn to_string_lossy(&self) -> Option<String> {
        match self {
            RespValue::SimpleString(s) => Some(s.clone()),
            RespValue::BulkString(Some(data)) => {
                Some(String::from_utf8_lossy(data).to_string())
            }
            RespValue::Integer(n) => Some(n.to_string()),
            RespValue::Null => None,
            RespValue::Error(e) => Some(format!("ERROR: {}", e)),
            RespValue::Array(arr) => {
                let items: Vec<String> = arr.iter()
                    .filter_map(|v| v.to_string_lossy())
                    .collect();
                Some(format!("[{}]", items.join(", ")))
            }
        }
    }

    pub fn to_i64(&self) -> Option<i64> {
        match self {
            RespValue::Integer(n) => Some(*n),
            RespValue::BulkString(Some(data)) => {
                String::from_utf8_lossy(data).parse().ok()
            }
            _ => None,
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_encode_simple_string() {
        let encoded = RespEncoder::encode(&RespValue::SimpleString("OK".into()));
        assert_eq!(encoded, b"+OK\r\n");
    }

    #[test]
    fn test_encode_integer() {
        let encoded = RespEncoder::encode(&RespValue::Integer(42));
        assert_eq!(encoded, b":42\r\n");
    }

    #[test]
    fn test_encode_bulk_string() {
        let encoded = RespEncoder::encode(
            &RespValue::BulkString(Some(b"hello".to_vec()))
        );
        assert_eq!(encoded, b"$5\r\nhello\r\n");
    }

    #[test]
    fn test_encode_command() {
        let encoded = RespEncoder::encode_command(&["SET", "key", "value"]);
        let expected = b"*3\r\n$3\r\nSET\r\n$3\r\nkey\r\n$5\r\nvalue\r\n";
        assert_eq!(encoded, expected);
    }

    #[test]
    fn test_decode_simple_string() {
        let mut buf = BytesMut::from("+OK\r\n");
        let value = RespDecoder::decode(&mut buf).unwrap().unwrap();
        assert_eq!(value, RespValue::SimpleString("OK".into()));
    }

    #[test]
    fn test_decode_integer() {
        let mut buf = BytesMut::from(":42\r\n");
        let value = RespDecoder::decode(&mut buf).unwrap().unwrap();
        assert_eq!(value, RespValue::Integer(42));
    }

    #[test]
    fn test_decode_bulk_string() {
        let mut buf = BytesMut::from(&b"$5\r\nhello\r\n"[..]);
        let value = RespDecoder::decode(&mut buf).unwrap().unwrap();
        assert_eq!(
            value,
            RespValue::BulkString(Some(b"hello".to_vec()))
        );
    }

    #[test]
    fn test_decode_array() {
        let input = b"*2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n";
        let mut buf = BytesMut::from(&input[..]);
        let value = RespDecoder::decode(&mut buf).unwrap().unwrap();

        match value {
            RespValue::Array(arr) => {
                assert_eq!(arr.len(), 2);
                assert_eq!(arr[0], RespValue::BulkString(Some(b"foo".to_vec())));
                assert_eq!(arr[1], RespValue::BulkString(Some(b"bar".to_vec())));
            }
            _ => panic!("Expected Array"),
        }
    }
}
```

---

## 4. 连接管理

### 4.1 同步连接

```rust
// src/connection.rs
use crate::error::{RedisError, RedisResult};
use crate::resp::{RespDecoder, RespEncoder, RespValue};
use std::io::{Read, Write};
use std::net::TcpStream;
use std::time::Duration;

/// Redis 连接
pub struct Connection {
    stream: TcpStream,
    buffer: bytes::BytesMut,
}

impl Connection {
    /// 建立连接
    pub fn connect(addr: &str) -> RedisResult<Self> {
        let stream = TcpStream::connect(addr)?;
        stream.set_read_timeout(Some(Duration::from_secs(5)))?;
        stream.set_write_timeout(Some(Duration::from_secs(5)))?;
        stream.set_nodelay(true)?;

        Ok(Connection {
            stream,
            buffer: bytes::BytesMut::with_capacity(4096),
        })
    }

    /// 发送命令
    pub fn send_command(&mut self, args: &[&str]) -> RedisResult<RespValue> {
        let command = RespEncoder::encode_command(args);
        self.stream.write_all(&command)?;

        self.read_response()
    }

    /// 读取响应
    fn read_response(&mut self) -> RedisResult<RespValue> {
        loop {
            match RespDecoder::decode(&mut self.buffer)? {
                Some(value) => return Ok(value),
                None => {
                    // 需要更多数据
                    let mut tmp = [0u8; 4096];
                    let n = self.stream.read(&mut tmp)?;
                    if n == 0 {
                        return Err(RedisError::ConnectionLost);
                    }
                    self.buffer.extend_from_slice(&tmp[..n]);
                }
            }
        }
    }

    /// Ping 测试连接
    pub fn ping(&mut self) -> RedisResult<String> {
        let response = self.send_command(&["PING"])?;
        response.to_string_lossy()
            .ok_or(RedisError::InvalidResponse)
    }
}
```

### 4.2 异步连接

```rust
// src/async_connection.rs
use crate::error::{RedisError, RedisResult};
use crate::resp::{RespDecoder, RespEncoder, RespValue};
use bytes::BytesMut;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;

/// 异步 Redis 连接
pub struct AsyncConnection {
    stream: TcpStream,
    buffer: BytesMut,
}

impl AsyncConnection {
    /// 异步建立连接
    pub async fn connect(addr: &str) -> RedisResult<Self> {
        let stream = TcpStream::connect(addr).await?;
        stream.set_nodelay(true)?;

        Ok(AsyncConnection {
            stream,
            buffer: BytesMut::with_capacity(4096),
        })
    }

    /// 异步发送命令
    pub async fn send_command(&mut self, args: &[&str]) -> RedisResult<RespValue> {
        let command = RespEncoder::encode_command(args);
        self.stream.write_all(&command).await?;

        self.read_response().await
    }

    /// 异步读取响应
    async fn read_response(&mut self) -> RedisResult<RespValue> {
        loop {
            match RespDecoder::decode(&mut self.buffer) {
                Ok(Some(value)) => return Ok(value),
                Ok(None) => {
                    let mut tmp = [0u8; 4096];
                    let n = self.stream.read(&mut tmp).await?;
                    if n == 0 {
                        return Err(RedisError::ConnectionLost);
                    }
                    self.buffer.extend_from_slice(&tmp[..n]);
                }
                Err(e) => return Err(e.into()),
            }
        }
    }
}
```

---

## 5. 错误类型

```rust
// src/error.rs
use std::io;
use thiserror::Error;

#[derive(Debug, Error)]
pub enum RedisError {
    #[error("IO 错误: {0}")]
    Io(#[from] io::Error),

    #[error("连接断开")]
    ConnectionLost,

    #[error("无效的响应")]
    InvalidResponse,

    #[error("协议错误: {0}")]
    Protocol(String),

    #[error("命令错误: {0}")]
    Command(String),

    #[error("超时")]
    Timeout,

    #[error("连接池错误: {0}")]
    PoolError(String),
}

pub type RedisResult<T> = Result<T, RedisError>;
```

---

## 6. Redis 命令封装

```rust
// src/commands.rs
use crate::connection::Connection;
use crate::error::RedisResult;
use crate::resp::RespValue;

/// 高级 Redis 命令接口
pub struct Commands<'a> {
    conn: &'a mut Connection,
}

impl<'a> Commands<'a> {
    pub fn new(conn: &'a mut Connection) -> Self {
        Self { conn }
    }

    // ===== String 操作 =====

    /// SET key value
    pub fn set(&mut self, key: &str, value: &str) -> RedisResult<bool> {
        let resp = self.conn.send_command(&["SET", key, value])?;
        Ok(resp.to_string_lossy()
            .map(|s| s == "OK")
            .unwrap_or(false))
    }

    /// GET key
    pub fn get(&mut self, key: &str) -> RedisResult<Option<String>> {
        let resp = self.conn.send_command(&["GET", key])?;
        Ok(resp.to_string_lossy())
    }

    /// DEL key [key ...]
    pub fn del(&mut self, keys: &[&str]) -> RedisResult<u64> {
        let mut args = vec!["DEL"];
        args.extend(keys);
        let resp = self.conn.send_command(&args)?;
        Ok(resp.to_i64().unwrap_or(0) as u64)
    }

    /// EXISTS key
    pub fn exists(&mut self, key: &str) -> RedisResult<bool> {
        let resp = self.conn.send_command(&["EXISTS", key])?;
        Ok(resp.to_i64().unwrap_or(0) > 0)
    }

    /// INCR key
    pub fn incr(&mut self, key: &str) -> RedisResult<i64> {
        let resp = self.conn.send_command(&["INCR", key])?;
        Ok(resp.to_i64().unwrap_or(0))
    }

    /// EXPIRE key seconds
    pub fn expire(&mut self, key: &str, seconds: i64) -> RedisResult<bool> {
        let resp = self.conn.send_command(&[
            "EXPIRE", key, &seconds.to_string()
        ])?;
        Ok(resp.to_i64().unwrap_or(0) > 0)
    }

    // ===== Hash 操作 =====

    /// HSET key field value
    pub fn hset(&mut self, key: &str, field: &str, value: &str) -> RedisResult<bool> {
        let resp = self.conn.send_command(&["HSET", key, field, value])?;
        Ok(resp.to_i64().unwrap_or(0) > 0)
    }

    /// HGET key field
    pub fn hget(&mut self, key: &str, field: &str) -> RedisResult<Option<String>> {
        let resp = self.conn.send_command(&["HGET", key, field])?;
        Ok(resp.to_string_lossy())
    }

    /// HGETALL key
    pub fn hgetall(&mut self, key: &str) -> RedisResult<Vec<(String, String)>> {
        let resp = self.conn.send_command(&["HGETALL", key])?;
        match resp {
            RespValue::Array(arr) => {
                let mut result = Vec::new();
                let mut iter = arr.into_iter();
                while let (Some(field), Some(value)) = (iter.next(), iter.next()) {
                    result.push((
                        field.to_string_lossy().unwrap_or_default(),
                        value.to_string_lossy().unwrap_or_default(),
                    ));
                }
                Ok(result)
            }
            _ => Ok(Vec::new()),
        }
    }

    // ===== List 操作 =====

    /// LPUSH key element [element ...]
    pub fn lpush(&mut self, key: &str, values: &[&str]) -> RedisResult<u64> {
        let mut args = vec!["LPUSH", key];
        args.extend(values);
        let resp = self.conn.send_command(&args)?;
        Ok(resp.to_i64().unwrap_or(0) as u64)
    }

    /// RPUSH key element [element ...]
    pub fn rpush(&mut self, key: &str, values: &[&str]) -> RedisResult<u64> {
        let mut args = vec!["RPUSH", key];
        args.extend(values);
        let resp = self.conn.send_command(&args)?;
        Ok(resp.to_i64().unwrap_or(0) as u64)
    }

    /// LRANGE key start stop
    pub fn lrange(&mut self, key: &str, start: i64, stop: i64) -> RedisResult<Vec<String>> {
        let resp = self.conn.send_command(&[
            "LRANGE", key,
            &start.to_string(),
            &stop.to_string(),
        ])?;
        match resp {
            RespValue::Array(arr) => {
                Ok(arr.iter()
                    .filter_map(|v| v.to_string_lossy())
                    .collect())
            }
            _ => Ok(Vec::new()),
        }
    }

    /// LLEN key
    pub fn llen(&mut self, key: &str) -> RedisResult<u64> {
        let resp = self.conn.send_command(&["LLEN", key])?;
        Ok(resp.to_i64().unwrap_or(0) as u64)
    }

    // ===== Set 操作 =====

    /// SADD key member [member ...]
    pub fn sadd(&mut self, key: &str, members: &[&str]) -> RedisResult<u64> {
        let mut args = vec!["SADD", key];
        args.extend(members);
        let resp = self.conn.send_command(&args)?;
        Ok(resp.to_i64().unwrap_or(0) as u64)
    }

    /// SMEMBERS key
    pub fn smembers(&mut self, key: &str) -> RedisResult<Vec<String>> {
        let resp = self.conn.send_command(&["SMEMBERS", key])?;
        match resp {
            RespValue::Array(arr) => {
                Ok(arr.iter()
                    .filter_map(|v| v.to_string_lossy())
                    .collect())
            }
            _ => Ok(Vec::new()),
        }
    }

    // ===== 管道操作 =====

    /// 发送多个命令但不等待响应
    pub fn pipeline<R, F>(&mut self, f: F) -> RedisResult<Vec<RespValue>>
    where
        F: FnOnce(&mut Pipeline) -> R,
    {
        // 管道：批量发送命令，然后批量读取响应
        let mut pipeline = Pipeline::new();
        let _ = f(&mut pipeline);

        // 发送所有命令
        for cmd in &pipeline.commands {
            let encoded = crate::resp::RespEncoder::encode_command(cmd);
            self.conn.stream.write_all(&encoded)?;
        }
        self.conn.stream.flush()?;

        // 读取所有响应
        let mut results = Vec::with_capacity(pipeline.commands.len());
        for _ in 0..pipeline.commands.len() {
            let response = self.conn.read_response()?;
            results.push(response);
        }

        Ok(results)
    }
}

/// 管道构建器
pub struct Pipeline {
    commands: Vec<Vec<String>>,
}

impl Pipeline {
    fn new() -> Self {
        Self {
            commands: Vec::new(),
        }
    }

    pub fn cmd(&mut self, args: &[&str]) -> &mut Self {
        self.commands.push(args.iter().map(|s| s.to_string()).collect());
        self
    }

    pub fn set(&mut self, key: &str, value: &str) -> &mut Self {
        self.cmd(&["SET", key, value])
    }

    pub fn get(&mut self, key: &str) -> &mut Self {
        self.cmd(&["GET", key])
    }

    pub fn del(&mut self, key: &str) -> &mut Self {
        self.cmd(&["DEL", key])
    }

    pub fn incr(&mut self, key: &str) -> &mut Self {
        self.cmd(&["INCR", key])
    }
}
```

---

## 7. 连接池

```rust
// src/pool.rs
use crate::connection::Connection;
use crate::error::{RedisError, RedisResult};
use std::sync::{Arc, Mutex};

/// 连接池
pub struct Pool {
    addr: String,
    connections: Mutex<Vec<Connection>>,
    max_size: usize,
}

impl Pool {
    /// 创建连接池
    pub fn new(addr: &str, max_size: usize) -> RedisResult<Self> {
        Ok(Pool {
            addr: addr.to_string(),
            connections: Mutex::new(Vec::with_capacity(max_size)),
            max_size,
        })
    }

    /// 从池中获取连接
    pub fn get(&self) -> RedisResult<PooledConnection> {
        let mut conns = self.connections.lock()
            .map_err(|_| RedisError::PoolError("锁获取失败".into()))?;

        if let Some(conn) = conns.pop() {
            return Ok(PooledConnection {
                conn: Some(conn),
                pool: self,
            });
        }

        // 创建新连接
        let conn = Connection::connect(&self.addr)?;
        Ok(PooledConnection {
            conn: Some(conn),
            pool: self,
        })
    }

    /// 归还连接到池中
    fn put_back(&self, conn: Connection) {
        let mut conns = self.connections.lock().unwrap();
        if conns.len() < self.max_size {
            conns.push(conn);
        }
        // 超过最大大小则丢弃（自动关闭）
    }
}

/// 池化连接（RAII guard）
pub struct PooledConnection<'a> {
    conn: Option<Connection>,
    pool: &'a Pool,
}

impl<'a> std::ops::Deref for PooledConnection<'a> {
    type Target = Connection;

    fn deref(&self) -> &Connection {
        self.conn.as_ref().unwrap()
    }
}

impl<'a> std::ops::DerefMut for PooledConnection<'a> {
    fn deref_mut(&mut self) -> &mut Connection {
        self.conn.as_mut().unwrap()
    }
}

impl<'a> Drop for PooledConnection<'a> {
    fn drop(&mut self) {
        if let Some(conn) = self.conn.take() {
            self.pool.put_back(conn);
        }
    }
}
```

---

## 8. 使用示例

### 8.1 基本操作

```rust
// examples/basic.rs
use mini_redis_client::commands::Commands;
use mini_redis_client::connection::Connection;

fn main() -> mini_redis_client::error::RedisResult<()> {
    let mut conn = Connection::connect("127.0.0.1:6379")?;
    let mut cmd = Commands::new(&mut conn);

    // String 操作
    cmd.set("name", "Alice")?;
    let name = cmd.get("name")?;
    println!("name = {:?}", name);  // Some("Alice")

    cmd.incr("counter")?;
    cmd.incr("counter")?;
    let counter = cmd.incr("counter")?;
    println!("counter = {}", counter);  // 3

    // Hash 操作
    cmd.hset("user:1", "name", "Alice")?;
    cmd.hset("user:1", "age", "30")?;
    let user = cmd.hgetall("user:1")?;
    println!("user: {:?}", user);  // [("name", "Alice"), ("age", "30")]

    // List 操作
    cmd.rpush("tasks", &["task1", "task2", "task3"])?;
    let tasks = cmd.lrange("tasks", 0, -1)?;
    println!("tasks: {:?}", tasks);
    println!("task count: {}", cmd.llen("tasks")?);

    // Set 操作
    cmd.sadd("tags", &["rust", "redis", "programming"])?;
    let tags = cmd.smembers("tags")?;
    println!("tags: {:?}", tags);

    Ok(())
}
```

### 8.2 管道操作

```rust
// examples/pipeline.rs
use mini_redis_client::commands::Commands;
use mini_redis_client::connection::Connection;

fn main() -> mini_redis_client::error::RedisResult<()> {
    let mut conn = Connection::connect("127.0.0.1:6379")?;
    let mut cmd = Commands::new(&mut conn);

    // 管道：批量发送命令
    let results = cmd.pipeline(|pipe| {
        pipe.set("k1", "v1")
            .set("k2", "v2")
            .set("k3", "v3")
            .get("k1")
            .get("k2")
            .get("k3")
            .incr("counter");
    })?;

    for (i, result) in results.iter().enumerate() {
        println!("结果 {}: {:?}", i, result.to_string_lossy());
    }

    Ok(())
}
```

### 8.3 连接池使用

```rust
use mini_redis_client::commands::Commands;
use mini_redis_client::pool::Pool;

fn main() -> mini_redis_client::error::RedisResult<()> {
    // 创建连接池
    let pool = Pool::new("127.0.0.1:6379", 5)?;

    // 获取连接
    let conn = pool.get()?;
    let mut cmd = Commands::new(&mut *conn);

    cmd.set("pooled_key", "pooled_value")?;
    println!("{:?}", cmd.get("pooled_key")?);

    // conn 离开作用域后自动归还到池中
    Ok(())
}
```

---

## 9. 性能优化

### 9.1 批量操作优化

管道（Pipeline）是最有效的优化手段——将多个命令打包发送，减少网络往返：

```
不使用管道：N 个命令 = N 次网络往返
使用管道：  N 个命令 = 1 次网络往返

1000 个 SET 操作：
- 不用管道：~1000ms（假设 RTT = 1ms）
- 用管道：  ~5ms
```

### 9.2 连接池大小调优

| 场景 | 建议池大小 |
|------|-----------|
| 低并发 | 5-10 |
| 中等并发 | 20-50 |
| 高并发 | 100-200 |

### 9.3 内存优化

- 使用 `BytesMut` 的 `split_to` 避免数据拷贝
- 对大 value 使用零拷贝读取
- RESP 解码器的增量解析

---

## 10. 项目总结

| 知识点 | 应用场景 |
|--------|---------|
| TCP 网络编程 | 建立和管理 Redis 连接 |
| RESP 协议 | 编解码 Redis 通信数据 |
| 异步 I/O (tokio) | 高性能异步网络操作 |
| 连接池 | 复用连接，减少开销 |
| RAII 模式 | 自动归还连接到池 |
| trait 系统 | 解码器的抽象设计 |
| 泛型 | 类型安全的响应转换 |
| 单元测试 | 协议编解码的完整测试 |

通过这个项目，你掌握了 Rust 系统编程的核心能力：网络通信、协议实现、异步编程和资源管理。
