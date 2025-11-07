# LiteDB Rust 实现分析文档

## 📋 目录
1. [项目概览](#项目概览)
2. [核心架构](#核心架构)
3. [技术难点与 Rust 实现方案](#技术难点与-rust-实现方案)
4. [推荐的 Rust Crate](#推荐的-rust-crate)
5. [实现路线图](#实现路线图)

---

## 项目概览

### LiteDB 简介
- **类型**: .NET NoSQL 嵌入式文档数据库
- **代码量**: 34,037 行 C# 代码，238 个文件
- **特性**: 单文件存储、ACID 事务、B+树索引、AES 加密、LINQ 查询
- **类比**: SQLite 的文档数据库版本

### 核心特性
```
✓ 单文件数据存储 (类似 SQLite)
✓ ACID 事务支持
✓ WAL (Write-Ahead Logging) 日志
✓ AES/DES 数据加密
✓ BSON 文档存储
✓ B+树索引
✓ SQL-like 查询语言
✓ 多读者无锁并发
✓ 自动崩溃恢复
```

---

## 核心架构

### 1. 四层架构设计

```
┌─────────────────────────────────────────────┐
│         客户端 API 层 (Client Layer)         │
│  - LiteDatabase (数据库连接)                 │
│  - LiteCollection<T> (集合操作)              │
│  - LINQ 查询接口                             │
│  - SQL 解析器                                │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│        对象映射层 (Mapper Layer)             │
│  - BsonMapper (POCO ↔ BSON)                 │
│  - LINQ Expression → BsonExpression          │
│  - 自定义序列化器                            │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│         文档层 (Document Layer)              │
│  - BsonDocument / BsonArray                  │
│  - BsonValue (17种类型)                      │
│  - BsonSerializer / JsonSerializer           │
│  - BsonExpression (表达式系统)               │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│        存储引擎层 (Engine Layer)             │
│  - LiteEngine (核心引擎)                     │
│  - 事务管理 (TransactionService)             │
│  - 索引管理 (IndexService - B+树)            │
│  - 查询执行 (QueryExecutor)                  │
│  - 磁盘 I/O (DiskService)                    │
│  - WAL 日志 (WalIndexService)                │
│  - 页面管理 (8KB Pages)                      │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│           存储层 (Storage Layer)             │
│  - 页面类型 (Header/Collection/Data/Index)   │
│  - 文件流管理 (FileStream/AesStream)         │
│  - 内存缓存 (MemoryCache)                    │
│  - 对象池 (StreamPool)                       │
└─────────────────────────────────────────────┘
```

### 2. 核心模块详解

#### 2.1 存储引擎核心组件

```rust
// 核心服务架构 (Rust 设计)
pub struct LiteEngine {
    // 磁盘 I/O
    disk_service: DiskService,

    // 并发控制
    lock_service: LockService,

    // 事务管理
    transaction_service: TransactionService,

    // 索引管理 (B+树)
    index_service: IndexService,

    // 数据操作
    data_service: DataService,

    // 集合管理
    collection_service: CollectionService,

    // WAL 日志
    wal_service: WalIndexService,

    // 查询执行
    query_executor: QueryExecutor,

    // 排序服务 (外部排序)
    sort_service: SortService,
}
```

#### 2.2 页面管理 (8KB 单位)

```
文件结构:
┌──────────────────────────────────┐
│  Page 0: HeaderPage              │  ← 数据库元信息
│  - 版本号                        │
│  - 加密标志                      │
│  - 集合指针                      │
├──────────────────────────────────┤
│  Page 1-N: CollectionPage        │  ← 集合定义
│  - 集合名称                      │
│  - 索引定义                      │
│  - 数据页指针                    │
├──────────────────────────────────┤
│  Page N+1: DataPage              │  ← 文档数据 (BSON)
│  - BSON 二进制数据               │
│  - 空闲空间管理                  │
├──────────────────────────────────┤
│  Page M: IndexPage (B+树)        │  ← 索引页面
│  - 键值对                        │
│  - 节点指针                      │
└──────────────────────────────────┘
```

#### 2.3 并发控制模型

```
LiteDB v5 多读单写设计:

读操作:
  ├─ 无锁读取 (Lock-Free)
  ├─ 多线程并发支持
  └─ 快照隔离 (MVCC)

写操作:
  ├─ 集合级写锁 (Collection-level Lock)
  ├─ 事务串行化
  └─ WAL 日志保证

事务:
  ├─ 显式事务: BeginTrans/Commit/Rollback
  ├─ 隐式事务: 单操作自动包装
  └─ ACID 保证:
      ├─ A (Atomicity): WAL 日志
      ├─ C (Consistency): 约束检查
      ├─ I (Isolation): 快照隔离
      └─ D (Durability): Checkpoint
```

---

## 技术难点与 Rust 实现方案

### 难点 1: B+树索引实现

#### 挑战
- 需要自己实现完整的 B+树
- 支持多种键类型 (字符串、数字、日期等)
- 范围查询优化
- 节点页面管理

#### Rust 实现方案

```rust
// 1. 使用泛型和 trait 实现类型安全的 B+树
use std::cmp::Ordering;

pub trait IndexKey: Clone + Ord + Serialize + Deserialize {
    fn compare(&self, other: &Self) -> Ordering;
}

pub struct BPlusTree<K: IndexKey> {
    root: PageId,
    order: usize,  // B+树阶数
    disk: Arc<DiskService>,
}

impl<K: IndexKey> BPlusTree<K> {
    pub fn insert(&mut self, key: K, value: PageAddress) -> Result<()> {
        // 插入逻辑
    }

    pub fn search(&self, key: &K) -> Result<Option<PageAddress>> {
        // 查找逻辑
    }

    pub fn range_scan(&self, start: &K, end: &K) -> impl Iterator<Item = (K, PageAddress)> {
        // 范围扫描
    }
}

// 2. 节点类型定义
enum BPlusNode<K: IndexKey> {
    Internal {
        keys: Vec<K>,
        children: Vec<PageId>,
    },
    Leaf {
        keys: Vec<K>,
        values: Vec<PageAddress>,
        next_leaf: Option<PageId>,  // 链表结构用于范围查询
    },
}
```

#### 推荐 Crate
- **serde**: 序列化/反序列化
- **bincode**: 二进制序列化 (比 serde_json 快)

---

### 难点 2: 并发控制与事务管理

#### 挑战
- 多读单写并发模型
- 快照隔离 (MVCC)
- 死锁检测
- WAL 日志实现

#### Rust 实现方案

```rust
use std::sync::{Arc, RwLock, Mutex};
use std::collections::HashMap;

// 1. 读写锁服务 (利用 Rust 原生 RwLock)
pub struct LockService {
    // 集合级锁: 每个集合有独立的读写锁
    collection_locks: Arc<RwLock<HashMap<String, Arc<RwLock<()>>>>>,
}

impl LockService {
    pub fn acquire_read_lock(&self, collection: &str) -> Result<RwLockReadGuard<'_, ()>> {
        // 获取读锁 (允许多个读者)
        let locks = self.collection_locks.read()?;
        let lock = locks.get(collection).ok_or(Error::CollectionNotFound)?;
        Ok(lock.read()?)
    }

    pub fn acquire_write_lock(&self, collection: &str) -> Result<RwLockWriteGuard<'_, ()>> {
        // 获取写锁 (独占)
        let locks = self.collection_locks.read()?;
        let lock = locks.get(collection).ok_or(Error::CollectionNotFound)?;
        Ok(lock.write()?)
    }
}

// 2. 事务快照 (MVCC)
pub struct Snapshot {
    transaction_id: u64,
    timestamp: SystemTime,
    // 事务开始时的页面版本快照
    page_versions: HashMap<PageId, u64>,
}

pub struct TransactionService {
    active_transactions: Arc<Mutex<HashMap<u64, Transaction>>>,
    next_transaction_id: AtomicU64,
}

impl TransactionService {
    pub fn begin(&self) -> Result<Transaction> {
        let tx_id = self.next_transaction_id.fetch_add(1, Ordering::SeqCst);
        let snapshot = self.create_snapshot(tx_id)?;

        let tx = Transaction {
            id: tx_id,
            snapshot,
            wal_log: WalLog::new(),
            state: TransactionState::Active,
        };

        self.active_transactions.lock()?.insert(tx_id, tx.clone());
        Ok(tx)
    }

    pub fn commit(&self, tx_id: u64) -> Result<()> {
        // 1. 写入 WAL 日志
        // 2. 刷新到磁盘
        // 3. 更新页面版本
        // 4. 释放事务
        todo!()
    }

    pub fn rollback(&self, tx_id: u64) -> Result<()> {
        // 1. 丢弃 WAL 日志
        // 2. 恢复页面状态
        // 3. 释放事务
        todo!()
    }
}
```

#### 推荐 Crate
- **parking_lot**: 更快的 RwLock 实现 (比标准库快 2-5 倍)
- **crossbeam**: 无锁并发数据结构
- **tokio**: 异步运行时 (如果需要异步 API)

---

### 难点 3: BSON 序列化与反序列化

#### 挑战
- 支持 17 种 BSON 类型
- 高效的二进制序列化
- 嵌套文档与数组
- ObjectId、DateTime、Binary 等特殊类型

#### Rust 实现方案

```rust
use serde::{Serialize, Deserialize};
use chrono::{DateTime, Utc};

// 1. BSON 类型系统
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum BsonValue {
    Null,
    Int32(i32),
    Int64(i64),
    Double(f64),
    Decimal(Decimal),  // 使用 rust_decimal crate
    String(String),
    Binary(Vec<u8>),
    ObjectId(ObjectId),
    Guid(uuid::Uuid),
    Boolean(bool),
    DateTime(DateTime<Utc>),
    Document(BsonDocument),
    Array(Vec<BsonValue>),
    MinValue,
    MaxValue,
}

// 2. BSON 文档 (HashMap)
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct BsonDocument {
    fields: IndexMap<String, BsonValue>,  // 保持插入顺序
}

impl BsonDocument {
    pub fn get(&self, key: &str) -> Option<&BsonValue> {
        self.fields.get(key)
    }

    pub fn insert(&mut self, key: String, value: BsonValue) {
        self.fields.insert(key, value);
    }
}

// 3. 自定义 ObjectId (类似 MongoDB)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct ObjectId {
    bytes: [u8; 12],
}

impl ObjectId {
    pub fn new() -> Self {
        // 时间戳 (4字节) + 机器ID (3字节) + 进程ID (2字节) + 计数器 (3字节)
        let timestamp = (SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs() as u32).to_be_bytes();
        let machine_id = get_machine_id();  // 随机或基于 MAC
        let process_id = (std::process::id() as u16).to_be_bytes();
        let counter = COUNTER.fetch_add(1, Ordering::SeqCst).to_be_bytes();

        let mut bytes = [0u8; 12];
        bytes[0..4].copy_from_slice(&timestamp);
        bytes[4..7].copy_from_slice(&machine_id[0..3]);
        bytes[7..9].copy_from_slice(&process_id);
        bytes[9..12].copy_from_slice(&counter[0..3]);

        Self { bytes }
    }

    pub fn to_hex(&self) -> String {
        hex::encode(&self.bytes)
    }
}

// 4. 二进制序列化
pub struct BsonSerializer;

impl BsonSerializer {
    pub fn serialize(doc: &BsonDocument) -> Result<Vec<u8>> {
        // 使用 bincode 或自定义二进制格式
        bincode::serialize(doc).map_err(Into::into)
    }

    pub fn deserialize(bytes: &[u8]) -> Result<BsonDocument> {
        bincode::deserialize(bytes).map_err(Into::into)
    }
}
```

#### 推荐 Crate
- **serde**: 序列化框架
- **bincode**: 二进制序列化 (快速、紧凑)
- **indexmap**: 保持插入顺序的 HashMap
- **chrono**: 日期时间处理
- **uuid**: GUID 支持
- **rust_decimal**: 高精度十进制数
- **hex**: 十六进制编码

---

### 难点 4: WAL (Write-Ahead Logging) 日志

#### 挑战
- 事务日志记录
- 崩溃恢复
- Checkpoint 机制
- 日志清理

#### Rust 实现方案

```rust
use std::fs::{File, OpenOptions};
use std::io::{Write, Read, Seek, SeekFrom};

// 1. WAL 日志条目
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum WalEntry {
    BeginTransaction { tx_id: u64, timestamp: u64 },
    WritePage { tx_id: u64, page_id: PageId, data: Vec<u8> },
    Commit { tx_id: u64 },
    Rollback { tx_id: u64 },
    Checkpoint { lsn: u64 },  // Log Sequence Number
}

// 2. WAL 日志服务
pub struct WalIndexService {
    log_file: Mutex<File>,
    current_lsn: AtomicU64,
    checkpoint_lsn: AtomicU64,
}

impl WalIndexService {
    pub fn new(path: &Path) -> Result<Self> {
        let log_file = OpenOptions::new()
            .create(true)
            .append(true)
            .read(true)
            .open(path)?;

        Ok(Self {
            log_file: Mutex::new(log_file),
            current_lsn: AtomicU64::new(0),
            checkpoint_lsn: AtomicU64::new(0),
        })
    }

    pub fn log(&self, entry: WalEntry) -> Result<u64> {
        let lsn = self.current_lsn.fetch_add(1, Ordering::SeqCst);

        // 序列化条目
        let data = bincode::serialize(&entry)?;
        let len = (data.len() as u32).to_le_bytes();

        // 写入日志: [LSN(8字节)][长度(4字节)][数据][CRC32(4字节)]
        let mut log = self.log_file.lock()?;
        log.write_all(&lsn.to_le_bytes())?;
        log.write_all(&len)?;
        log.write_all(&data)?;

        let crc = crc32(&data);
        log.write_all(&crc.to_le_bytes())?;
        log.sync_data()?;  // 强制刷新到磁盘

        Ok(lsn)
    }

    pub fn recover(&self, disk: &mut DiskService) -> Result<()> {
        // 1. 读取所有日志条目
        // 2. 重放未提交的事务
        // 3. 恢复到一致状态

        let mut log = self.log_file.lock()?;
        log.seek(SeekFrom::Start(0))?;

        let mut active_txs: HashMap<u64, Vec<WalEntry>> = HashMap::new();

        while let Ok(entry) = self.read_next_entry(&mut log) {
            match entry {
                WalEntry::BeginTransaction { tx_id, .. } => {
                    active_txs.insert(tx_id, Vec::new());
                }
                WalEntry::WritePage { tx_id, page_id, data } => {
                    if let Some(entries) = active_txs.get_mut(&tx_id) {
                        entries.push(entry);
                    }
                }
                WalEntry::Commit { tx_id } => {
                    // 提交所有页面写入
                    if let Some(entries) = active_txs.remove(&tx_id) {
                        for e in entries {
                            if let WalEntry::WritePage { page_id, data, .. } = e {
                                disk.write_page(page_id, &data)?;
                            }
                        }
                    }
                }
                WalEntry::Rollback { tx_id } => {
                    // 丢弃事务
                    active_txs.remove(&tx_id);
                }
                WalEntry::Checkpoint { lsn } => {
                    // 所有 LSN <= lsn 的事务都已持久化
                    self.checkpoint_lsn.store(lsn, Ordering::SeqCst);
                }
            }
        }

        Ok(())
    }

    pub fn checkpoint(&self) -> Result<()> {
        let lsn = self.current_lsn.load(Ordering::SeqCst);
        self.log(WalEntry::Checkpoint { lsn })?;

        // 可以安全地删除 LSN <= checkpoint_lsn 的日志
        self.truncate_log(lsn)?;

        Ok(())
    }
}
```

#### 推荐 Crate
- **crc32fast**: CRC32 校验和
- **memmap2**: 内存映射文件 (加速大文件读取)

---

### 难点 5: 查询执行与优化

#### 挑战
- SQL 解析器
- 查询计划生成
- 索引选择优化
- LINQ 表达式转换

#### Rust 实现方案

```rust
use pest::Parser;  // PEG 解析器生成器

// 1. SQL 解析器 (使用 pest)
// sql.pest 文件定义语法
/*
select = { "SELECT" ~ fields ~ "FROM" ~ collection ~ where? ~ orderby? ~ limit? }
where = { "WHERE" ~ expression }
expression = { term ~ (op ~ term)* }
...
*/

#[derive(Parser)]
#[grammar = "sql.pest"]
pub struct SqlParser;

// 2. 查询计划
pub struct QueryPlan {
    collection: String,
    filter: Option<BsonExpression>,
    projection: Option<Vec<String>>,
    sort: Option<Vec<(String, SortOrder)>>,
    limit: Option<usize>,
    skip: Option<usize>,

    // 索引选择
    selected_index: Option<IndexInfo>,
    index_scan_type: IndexScanType,
}

#[derive(Debug)]
pub enum IndexScanType {
    FullScan,           // 全表扫描
    IndexEquals,        // 精确匹配 (最快)
    IndexRange,         // 范围扫描
    IndexIn,            // IN 查询
    IndexLike,          // LIKE 模式
}

// 3. 查询优化器
pub struct QueryOptimizer {
    index_service: Arc<IndexService>,
}

impl QueryOptimizer {
    pub fn optimize(&self, query: &Query) -> Result<QueryPlan> {
        // 1. 分析 WHERE 条件
        // 2. 选择最优索引
        // 3. 估算成本

        let available_indexes = self.index_service.get_indexes(&query.collection)?;

        let mut best_index = None;
        let mut best_cost = f64::MAX;

        for index in available_indexes {
            if let Some(cost) = self.estimate_cost(&index, &query.filter) {
                if cost < best_cost {
                    best_cost = cost;
                    best_index = Some(index);
                }
            }
        }

        Ok(QueryPlan {
            collection: query.collection.clone(),
            filter: query.filter.clone(),
            selected_index: best_index,
            // ...
        })
    }

    fn estimate_cost(&self, index: &IndexInfo, filter: &Option<BsonExpression>) -> Option<f64> {
        // 简单的成本模型
        match filter {
            None => Some(f64::MAX),  // 全表扫描成本最高
            Some(expr) => {
                // 分析表达式是否可以使用索引
                // 精确匹配 (=) 成本最低
                // 范围查询 (<, >, <=, >=) 成本中等
                // LIKE 成本较高
                todo!()
            }
        }
    }
}

// 4. 查询执行器
pub struct QueryExecutor {
    disk: Arc<DiskService>,
    index_service: Arc<IndexService>,
}

impl QueryExecutor {
    pub fn execute(&self, plan: &QueryPlan) -> Result<impl Iterator<Item = BsonDocument>> {
        // 1. 根据索引选择扫描文档
        let docs = match &plan.selected_index {
            Some(index) => self.index_scan(index, &plan.filter)?,
            None => self.full_scan(&plan.collection)?,
        };

        // 2. 应用过滤
        let filtered = docs.filter(|doc| {
            plan.filter.as_ref()
                .map(|f| self.evaluate_expression(f, doc))
                .unwrap_or(true)
        });

        // 3. 应用排序
        let sorted = if let Some(sort) = &plan.sort {
            self.sort(filtered, sort)?
        } else {
            Box::new(filtered)
        };

        // 4. 应用 LIMIT/SKIP
        let limited = sorted
            .skip(plan.skip.unwrap_or(0))
            .take(plan.limit.unwrap_or(usize::MAX));

        Ok(limited)
    }
}
```

#### 推荐 Crate
- **pest**: PEG 解析器生成器 (用于 SQL 解析)
- **nom**: 解析器组合子库 (另一种选择)
- **sqlparser**: SQL 解析器 (可直接使用)

---

### 难点 6: 加密与安全

#### 挑战
- AES 加密实现
- 性能影响
- 密钥管理

#### Rust 实现方案

```rust
use aes::Aes256;
use block_modes::{BlockMode, Cbc};
use block_modes::block_padding::Pkcs7;

type Aes256Cbc = Cbc<Aes256, Pkcs7>;

// 1. 加密流包装
pub struct AesStream {
    inner: File,
    cipher: Aes256Cbc,
    buffer: Vec<u8>,
}

impl AesStream {
    pub fn new(file: File, key: &[u8; 32]) -> Result<Self> {
        let iv = [0u8; 16];  // 初始化向量 (应该随机生成)
        let cipher = Aes256Cbc::new_from_slices(key, &iv)?;

        Ok(Self {
            inner: file,
            cipher,
            buffer: Vec::new(),
        })
    }
}

impl Read for AesStream {
    fn read(&mut self, buf: &mut [u8]) -> io::Result<usize> {
        // 1. 读取加密数据
        let mut encrypted = vec![0u8; buf.len()];
        let n = self.inner.read(&mut encrypted)?;

        // 2. 解密
        let decrypted = self.cipher.clone().decrypt(&mut encrypted[..n])
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?;

        // 3. 复制到输出缓冲区
        buf[..decrypted.len()].copy_from_slice(decrypted);
        Ok(decrypted.len())
    }
}

impl Write for AesStream {
    fn write(&mut self, buf: &[u8]) -> io::Result<usize> {
        // 1. 加密数据
        let mut encrypted = vec![0u8; buf.len() + 16];  // PKCS7 padding
        let encrypted_len = self.cipher.clone().encrypt(buf, buf.len())
            .map_err(|e| io::Error::new(io::ErrorKind::Other, e))?
            .len();

        // 2. 写入加密数据
        self.inner.write_all(&encrypted[..encrypted_len])?;
        Ok(buf.len())
    }

    fn flush(&mut self) -> io::Result<()> {
        self.inner.flush()
    }
}
```

#### 推荐 Crate
- **aes**: AES 加密算法
- **block-modes**: 块加密模式 (CBC, CTR 等)
- **sha2**: SHA-256 哈希 (用于密钥派生)
- **ring**: 高性能密码学库 (另一种选择)

---

### 难点 7: 内存管理与对象池

#### 挑战
- 页面缓存管理 (LRU)
- 对象池减少分配
- 零拷贝优化

#### Rust 实现方案

```rust
use lru::LruCache;
use std::num::NonZeroUsize;

// 1. 页面缓存 (LRU)
pub struct MemoryCache {
    cache: Mutex<LruCache<PageId, Arc<Page>>>,
    max_size: usize,
}

impl MemoryCache {
    pub fn new(max_pages: usize) -> Self {
        Self {
            cache: Mutex::new(LruCache::new(NonZeroUsize::new(max_pages).unwrap())),
            max_size: max_pages,
        }
    }

    pub fn get(&self, page_id: PageId) -> Option<Arc<Page>> {
        self.cache.lock().unwrap().get(&page_id).cloned()
    }

    pub fn put(&self, page_id: PageId, page: Arc<Page>) {
        let mut cache = self.cache.lock().unwrap();

        // LRU 淘汰策略
        if cache.len() >= self.max_size {
            if let Some((evicted_id, evicted_page)) = cache.pop_lru() {
                // 如果页面是脏页，先写回磁盘
                if evicted_page.is_dirty() {
                    // 写回逻辑
                }
            }
        }

        cache.put(page_id, page);
    }
}

// 2. 对象池 (用于 BsonDocument 等)
use object_pool::Pool;

pub struct BsonDocumentPool {
    pool: Pool<BsonDocument>,
}

impl BsonDocumentPool {
    pub fn new() -> Self {
        Self {
            pool: Pool::new(1000, || BsonDocument::default()),
        }
    }

    pub fn acquire(&self) -> impl Deref<Target = BsonDocument> + DerefMut + '_ {
        self.pool.pull(|| BsonDocument::default())
    }
}

// 3. 零拷贝 (使用 bytes::Bytes)
use bytes::{Bytes, BytesMut};

pub struct Page {
    id: PageId,
    data: Bytes,  // Arc 引用计数，支持零拷贝
    dirty: AtomicBool,
}

impl Page {
    pub fn slice(&self, range: Range<usize>) -> Bytes {
        // 零拷贝切片
        self.data.slice(range)
    }
}
```

#### 推荐 Crate
- **lru**: LRU 缓存实现
- **object-pool**: 对象池
- **bytes**: 零拷贝字节缓冲区
- **memmap2**: 内存映射文件

---

### 难点 8: 外部排序 (处理大数据集)

#### 挑战
- 内存有限时排序大数据集
- 多路归并排序
- 临时文件管理

#### Rust 实现方案

```rust
use std::fs::File;
use std::io::{BufReader, BufWriter};
use tempfile::TempDir;

// 外部排序服务
pub struct SortService {
    temp_dir: TempDir,
    chunk_size: usize,  // 每个内存块大小 (如 10MB)
}

impl SortService {
    pub fn sort<T: Ord + Serialize + Deserialize>(
        &self,
        input: impl Iterator<Item = T>,
    ) -> Result<impl Iterator<Item = T>> {
        // 1. 分块排序并写入临时文件
        let mut temp_files = Vec::new();
        let mut chunk = Vec::with_capacity(self.chunk_size);

        for item in input {
            chunk.push(item);

            if chunk.len() >= self.chunk_size {
                // 内存中排序
                chunk.sort();

                // 写入临时文件
                let file = self.write_chunk(&chunk)?;
                temp_files.push(file);
                chunk.clear();
            }
        }

        // 处理最后一块
        if !chunk.is_empty() {
            chunk.sort();
            let file = self.write_chunk(&chunk)?;
            temp_files.push(file);
        }

        // 2. 多路归并
        Ok(self.merge_sorted_files(temp_files)?)
    }

    fn merge_sorted_files<T: Ord + Deserialize>(
        &self,
        files: Vec<File>,
    ) -> Result<impl Iterator<Item = T>> {
        use std::collections::BinaryHeap;
        use std::cmp::Reverse;

        // 使用优先队列 (最小堆) 进行 K路归并
        let mut heap = BinaryHeap::new();
        let mut readers: Vec<_> = files.into_iter()
            .map(|f| BufReader::new(f))
            .collect();

        // 初始化堆: 从每个文件读取第一个元素
        for (i, reader) in readers.iter_mut().enumerate() {
            if let Ok(Some(item)) = Self::read_next::<T>(reader) {
                heap.push(Reverse((item, i)));
            }
        }

        // K路归并迭代器
        std::iter::from_fn(move || {
            if let Some(Reverse((item, file_idx))) = heap.pop() {
                // 从该文件读取下一个元素
                if let Ok(Some(next)) = Self::read_next::<T>(&mut readers[file_idx]) {
                    heap.push(Reverse((next, file_idx)));
                }
                Some(item)
            } else {
                None
            }
        })
        .into()
    }
}
```

#### 推荐 Crate
- **tempfile**: 临时文件管理
- **rayon**: 并行排序加速

---

## 推荐的 Rust Crate

### 核心依赖

| 分类 | Crate | 用途 |
|------|-------|------|
| **序列化** | serde | 序列化框架 |
|  | bincode | 快速二进制序列化 |
|  | serde_json | JSON 支持 |
| **数据结构** | indexmap | 有序 HashMap |
|  | lru | LRU 缓存 |
|  | bytes | 零拷贝字节缓冲 |
| **并发** | parking_lot | 高性能锁 |
|  | crossbeam | 无锁数据结构 |
|  | rayon | 数据并行 |
| **I/O** | memmap2 | 内存映射文件 |
|  | tempfile | 临时文件 |
| **加密** | aes | AES 加密 |
|  | sha2 | SHA-256 哈希 |
|  | ring | 综合密码学库 |
| **解析** | pest | PEG 解析器 |
|  | nom | 解析器组合子 |
| **类型** | chrono | 日期时间 |
|  | uuid | GUID |
|  | rust_decimal | 高精度小数 |
| **性能** | object-pool | 对象池 |
|  | crc32fast | CRC32 校验 |
| **异步** | tokio | 异步运行时 (可选) |

---

## 实现路线图

### 阶段 1: 基础设施 (2-3周)

```
✓ 项目结构搭建
├── litedb-core/         # 核心库
├── litedb-client/       # 客户端 API
├── litedb-cli/          # 命令行工具
└── litedb-tests/        # 集成测试

✓ 核心数据结构
├── BsonValue 类型系统
├── BsonDocument / BsonArray
├── ObjectId 实现
└── 二进制序列化

✓ 页面管理
├── BasePage trait
├── HeaderPage
├── DataPage
└── 页面缓冲池 (MemoryCache)

✓ 磁盘 I/O
├── DiskService
├── 文件流管理
└── 页面读写
```

### 阶段 2: 存储引擎 (3-4周)

```
✓ B+树索引
├── 节点结构
├── 插入/删除/查找
├── 范围查询
└── 节点分裂/合并

✓ 数据服务
├── 文档插入
├── 文档更新
├── 文档删除
└── 文档读取

✓ 集合管理
├── 集合创建/删除
├── CollectionPage 管理
└── 元数据存储
```

### 阶段 3: 事务与并发 (2-3周)

```
✓ 锁服务
├── 读写锁 (RwLock)
├── 集合级锁
└── 死锁检测 (可选)

✓ 事务管理
├── TransactionService
├── 事务 ID 生成
├── 快照隔离 (MVCC)
└── Begin/Commit/Rollback

✓ WAL 日志
├── WalIndexService
├── 日志写入
├── 崩溃恢复
└── Checkpoint
```

### 阶段 4: 查询引擎 (3-4周)

```
✓ 表达式系统
├── BsonExpression AST
├── 表达式解析器
├── 表达式求值
└── 函数支持 (UPPER, LOWER, etc.)

✓ 查询执行
├── QueryExecutor
├── 索引扫描
├── 全表扫描
└── 过滤 / 排序 / 分页

✓ 查询优化
├── QueryOptimizer
├── 索引选择
├── 成本估算
└── 执行计划生成

✓ SQL 解析器
├── SELECT / INSERT / UPDATE / DELETE
├── WHERE / ORDER BY / LIMIT
└── CREATE INDEX / DROP INDEX
```

### 阶段 5: 客户端 API (2周)

```
✓ LiteDatabase
├── 连接管理
├── 集合获取
└── 事务 API

✓ LiteCollection<T>
├── CRUD 操作
├── 查询 API
└── 索引管理

✓ 对象映射 (可选)
├── 使用 serde 自动映射
├── 自定义属性 (derive macro)
└── #[bson(rename = "...")] 等
```

### 阶段 6: 高级特性 (2-3周)

```
✓ 加密
├── AesStream
├── 加密页面
└── 密钥管理

✓ 文件存储 (GridFS)
├── LiteStorage
├── 大文件分块
└── 流式读写

✓ 外部排序
├── SortService
├── 多路归并
└── 临时文件管理

✓ 系统集合
├── $cols
├── $indexes
└── 统计信息
```

### 阶段 7: 测试与优化 (2周)

```
✓ 单元测试
├── 核心数据结构
├── B+树操作
└── 事务正确性

✓ 集成测试
├── CRUD 操作
├── 并发测试
└── 崩溃恢复测试

✓ 性能优化
├── Benchmarking
├── 内存优化
├── I/O 优化
└── 并发优化
```

---

## 架构设计建议

### 1. 模块组织

```
litedb/
├── Cargo.toml
├── litedb-core/              # 核心库
│   ├── src/
│   │   ├── lib.rs
│   │   ├── bson/             # BSON 类型系统
│   │   │   ├── mod.rs
│   │   │   ├── value.rs
│   │   │   ├── document.rs
│   │   │   ├── array.rs
│   │   │   ├── objectid.rs
│   │   │   └── serializer.rs
│   │   ├── page/             # 页面管理
│   │   │   ├── mod.rs
│   │   │   ├── base_page.rs
│   │   │   ├── header_page.rs
│   │   │   ├── collection_page.rs
│   │   │   ├── data_page.rs
│   │   │   └── index_page.rs
│   │   ├── disk/             # 磁盘 I/O
│   │   │   ├── mod.rs
│   │   │   ├── disk_service.rs
│   │   │   ├── memory_cache.rs
│   │   │   └── stream.rs
│   │   ├── index/            # B+树索引
│   │   │   ├── mod.rs
│   │   │   ├── btree.rs
│   │   │   ├── node.rs
│   │   │   └── index_service.rs
│   │   ├── transaction/      # 事务管理
│   │   │   ├── mod.rs
│   │   │   ├── transaction.rs
│   │   │   ├── lock_service.rs
│   │   │   └── wal.rs
│   │   ├── query/            # 查询执行
│   │   │   ├── mod.rs
│   │   │   ├── executor.rs
│   │   │   ├── optimizer.rs
│   │   │   ├── expression.rs
│   │   │   └── plan.rs
│   │   ├── engine/           # 存储引擎
│   │   │   ├── mod.rs
│   │   │   ├── engine.rs
│   │   │   ├── collection_service.rs
│   │   │   └── data_service.rs
│   │   └── error.rs          # 错误类型
│   └── Cargo.toml
│
├── litedb-client/            # 客户端 API
│   ├── src/
│   │   ├── lib.rs
│   │   ├── database.rs       # LiteDatabase
│   │   ├── collection.rs     # LiteCollection<T>
│   │   ├── storage.rs        # LiteStorage (GridFS)
│   │   └── mapper.rs         # BSON 映射 (使用 serde)
│   └── Cargo.toml
│
├── litedb-sql/               # SQL 解析器 (可选独立模块)
│   ├── src/
│   │   ├── lib.rs
│   │   ├── parser.rs
│   │   ├── sql.pest          # Pest 语法文件
│   │   └── commands.rs
│   └── Cargo.toml
│
├── litedb-cli/               # 命令行工具
│   ├── src/
│   │   └── main.rs
│   └── Cargo.toml
│
└── litedb-tests/             # 集成测试
    ├── tests/
    │   ├── crud_tests.rs
    │   ├── transaction_tests.rs
    │   ├── query_tests.rs
    │   └── concurrent_tests.rs
    └── Cargo.toml
```

### 2. 错误处理

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum LiteDbError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Serialization error: {0}")]
    Serialization(String),

    #[error("Transaction error: {0}")]
    Transaction(String),

    #[error("Index error: {0}")]
    Index(String),

    #[error("Query error: {0}")]
    Query(String),

    #[error("Collection not found: {0}")]
    CollectionNotFound(String),

    #[error("Document not found")]
    DocumentNotFound,

    #[error("Duplicate key: {0}")]
    DuplicateKey(String),

    #[error("Lock acquisition failed")]
    LockFailed,
}

pub type Result<T> = std::result::Result<T, LiteDbError>;
```

### 3. 配置管理

```rust
#[derive(Debug, Clone)]
pub struct EngineSettings {
    /// 数据库文件路径
    pub filename: PathBuf,

    /// 页面大小 (默认 8KB)
    pub page_size: usize,

    /// 内存缓存页面数 (默认 1000)
    pub cache_size: usize,

    /// 是否启用加密
    pub encrypted: bool,

    /// 加密密钥
    pub password: Option<String>,

    /// WAL 模式
    pub wal_enabled: bool,

    /// Checkpoint 间隔 (操作数)
    pub checkpoint_interval: usize,

    /// 是否只读模式
    pub readonly: bool,

    /// 超时时间 (秒)
    pub timeout: Duration,
}

impl Default for EngineSettings {
    fn default() -> Self {
        Self {
            filename: PathBuf::from("data.db"),
            page_size: 8192,
            cache_size: 1000,
            encrypted: false,
            password: None,
            wal_enabled: true,
            checkpoint_interval: 1000,
            readonly: false,
            timeout: Duration::from_secs(60),
        }
    }
}
```

---

## 性能优化建议

### 1. 使用 `parking_lot` 替代标准库锁
```rust
// 比标准库 RwLock 快 2-5 倍
use parking_lot::{RwLock, Mutex};
```

### 2. 零拷贝优化
```rust
use bytes::Bytes;

// 避免数据复制
pub struct Page {
    data: Bytes,  // Arc 引用计数
}

impl Page {
    pub fn slice(&self, range: Range<usize>) -> Bytes {
        self.data.slice(range)  // 零拷贝
    }
}
```

### 3. 使用内存映射文件
```rust
use memmap2::MmapMut;

// 大文件读写加速
let mmap = unsafe { MmapMut::map_mut(&file)? };
```

### 4. 批量操作优化
```rust
// 批量插入
collection.insert_many(vec![doc1, doc2, doc3])?;

// 而不是
for doc in docs {
    collection.insert(doc)?;  // 每次都刷新
}
```

### 5. 异步 I/O (可选)
```rust
// 使用 tokio 异步运行时
#[tokio::main]
async fn main() {
    let db = LiteDatabase::open_async("data.db").await?;
    let collection = db.collection::<User>("users");
    collection.insert_async(user).await?;
}
```

---

## 测试策略

### 1. 单元测试
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_bson_serialization() {
        let doc = BsonDocument::new();
        let bytes = BsonSerializer::serialize(&doc).unwrap();
        let restored = BsonSerializer::deserialize(&bytes).unwrap();
        assert_eq!(doc, restored);
    }

    #[test]
    fn test_btree_insert() {
        let mut tree = BPlusTree::new(4);
        tree.insert(1, PageAddress::new(0, 0)).unwrap();
        assert_eq!(tree.search(&1).unwrap(), Some(PageAddress::new(0, 0)));
    }
}
```

### 2. 集成测试
```rust
#[test]
fn test_concurrent_read_write() {
    let db = LiteDatabase::open("test.db").unwrap();
    let collection = db.collection::<User>("users");

    // 启动多个线程
    let handles: Vec<_> = (0..10).map(|i| {
        let col = collection.clone();
        thread::spawn(move || {
            if i % 2 == 0 {
                // 写线程
                col.insert(&User { id: i, name: format!("User{}", i) }).unwrap();
            } else {
                // 读线程
                col.find_one(format!("id = {}", i - 1)).unwrap();
            }
        })
    }).collect();

    for handle in handles {
        handle.join().unwrap();
    }
}
```

### 3. 压力测试
```rust
#[test]
fn stress_test_insert() {
    let db = LiteDatabase::open("stress.db").unwrap();
    let collection = db.collection::<Document>("docs");

    // 插入 100 万条记录
    for i in 0..1_000_000 {
        let doc = BsonDocument::from([
            ("id", i.into()),
            ("data", format!("data_{}", i).into()),
        ]);
        collection.insert(&doc).unwrap();
    }
}
```

---

## 总结

### 核心挑战
1. **B+树索引**: 完整实现，支持多种键类型
2. **并发控制**: MVCC + 读写锁 + WAL 日志
3. **查询优化**: 索引选择 + 成本估算
4. **BSON 序列化**: 高效二进制格式
5. **事务管理**: ACID 保证 + 崩溃恢复

### Rust 优势
- **内存安全**: 编译期保证，无 GC 暂停
- **零成本抽象**: 泛型、trait 无运行时开销
- **并发安全**: 所有权系统防止数据竞争
- **高性能**: 接近 C/C++ 的性能
- **丰富生态**: serde、tokio、parking_lot 等优秀库

### 预估工作量
- **总代码量**: 预计 20,000-30,000 行 Rust 代码
- **开发时间**: 3-4 个月 (1-2 名全职开发者)
- **难度等级**: ⭐⭐⭐⭐ (4/5)

### 下一步行动
1. ✅ 搭建项目结构
2. ✅ 实现 BSON 类型系统
3. ✅ 实现页面管理
4. ✅ 实现 B+树索引
5. ✅ 实现事务与 WAL
6. ✅ 实现查询引擎
7. ✅ 完善客户端 API
8. ✅ 测试与优化

---

**文档版本**: 1.0
**生成时间**: 2025-11-07
**作者**: Claude Code Analysis
