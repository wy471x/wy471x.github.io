---
layout: post
title: "OceanBase 源码阅读指南"
date: 2026-12-05 18:30:00 +0800
categories: OceanBase
tags: OceanBase 源码 数据库 C++ 分布式 LSM-Tree Paxos
lang: zh
ref: oceanbase-source-code-guide
summary: "OceanBase 源码阅读指南 - 从编译调试、oblib 基础库、存储引擎、PALF 日志与 Paxos、事务引擎到 SQL 全链路的系统化阅读路线（基于 4.3.5 LTS）"
---

# OceanBase 源码阅读指南

> 目录结构与文件路径按 **v4.3.5_CE**（社区版 LTS）核对，均可在此版本仓库树中查到；4.3.5 与 master（5.x）的差异见第八章。
> 仓库：<https://github.com/oceanbase/oceanbase>

## 一、读前准备

### 1.1 必备知识

| 主题 | 需要准备到什么程度 | 对应源码位置 |
|------|-------------------|-------------|
| LSM-Tree | 清楚 MemTable / SSTable / Compaction 的关系：先写内存、后台落盘合并 | `src/storage/memtable/`、`src/storage/blocksstable/` |
| Paxos | proposer / acceptor / learner、日志序号、成员变更、选主 | `src/logservice/palf/`、`src/logservice/palf/election/` |
| MVCC | 多版本行、事务快照、提交版本、读写冲突判定 | `src/storage/memtable/mvcc/` |
| 向量化执行 | 一批行在算子间流动，`skip` 位图的作用 | `src/sql/engine/`、`src/sql/engine/ob_bit_vector.h` |
| 分布式常识 | 租户 / 资源单元 / 副本 / 分区 / 日志流能对上号 | `src/share/`、`src/rootserver/` |

OceanBase 用 **`ret` + 错误码 + 宏** 表达控制流，不抛异常。先接受这个风格，后面会顺很多。

### 1.2 编译与调试

唯一的构建入口是根目录的 `build.sh`，第三方依赖由 `deps/init/dep_create.sh` 拉取。

```bash
./build.sh init                     # 只做一次：拉依赖
./build.sh debug  --make -j24       # debug 构建，带完整调试符号
./build.sh release --make -j24      # RelWithDebInfo，生产形态
# 用法：./build.sh [BuildType] [--init] [--make [MakeOptions]]
# BuildType => debug(默认), release, errsim, dissearray, rpm
```

脚本内部还有 `asan`、coverage、latch 诊断、`OB_ERRSIM`（故障注入）等分支；读代码用 debug 足够，验证异常路径才需要 errsim。产物一般在 `build_debug/src/observer/observer`。

```bash
gdb --args ./observer --nodaemon --appname obcluster
(gdb) b oceanbase::observer::ObServer::init
(gdb) b oceanbase::observer::ObServer::start
(gdb) r
```

CLion/VSCode 可直接把根目录 `CMakeLists.txt` 当工程导入，build directory 指向 `build_debug`；`src/CMakeLists.txt` 能看到各子目录的编译单元划分。

### 1.3 约定速查

| 约定 | 说明 |
|------|------|
| `int ret = OB_SUCCESS;` + `OB_FAIL(...)` | 全仓库的错误传播方式，循环里配 `OB_SUCC(ret)` |
| `LOG_WARN("...", K(ret), K(tablet_id))` | 日志宏，`K()` 打印"变量名=值"；定义在 `deps/oblib/src/lib/oblog/ob_log_module.h` |
| `SMART_CALL(f())` | `deps/oblib/src/common/ob_smart_call.h`，把深递归切段，防爆栈 |
| `OB_SERIALIZE_MEMBER(...)` | `deps/oblib/src/lib/utility/ob_unify_serialize.h`，一行生成三个序列化函数 |
| 成员变量 `_` 结尾 | `ls_id_`、`tablet_id_`，gdb 打印时省事 |
| 命名空间即模块 | `oceanbase::{storage,sql,share,rootserver,logservice}` |

## 二、代码地图

| 目录 | 职责 |
|------|------|
| `src/observer/` | observer 进程：启动、网络框架、RPC 分发、OMT 线程与租户、虚拟表、MySQL 结果集 |
| `src/storage/` | 存储引擎：MemTable、SSTable、压缩、合并、Tablet、LS、事务、DDL、备份恢复 |
| `src/sql/` | SQL 编译与执行：parser → resolver → rewrite → optimizer → code generator → engine/executor，另有 plan cache 与 DAS |
| `src/share/` | 跨模块共享：schema、分区位置缓存、内部表、配置项、虚拟表基类、`ObDatum` |
| `src/rootserver/` | RootService：bootstrap、DDL 服务、负载均衡、副本调度、Zone/Unit/Server 管理 |
| `src/logservice/` | PALF（Paxos 实现）、日志回放、归档、CDC、日志路由 |
| `src/pl/` | PL/SQL 编译与执行 |
| `src/objit/` | 测试框架与目标迭代工具（自带 gtest），`unittest/`、`mittest/` 依赖它 |
| `deps/oblib/` | 基础库：`deps/oblib/src/lib`（allocator、container、lock、log、errno）、`deps/oblib/src/common`（`ObObj`、行结构、类型系统）、`deps/oblib/src/rpc`（RPC 框架、MySQL 协议） |
| `deps/easy/` | libeasy 网络库，observer 的网络底座 |
| `tools/ob_admin/` | 运维工具，`dumpsst` 可直接 dump 宏块/微块，读存储格式很省事 |
| `unittest/` `mittest/` | 单元测试与多租户集成测试，理解单模块最快的一手资料 |

⚠️ 与 3.x 的一个关键差异：**4.x 的 `src/` 下没有 `src/common`、`src/lib`、`src/election`、`src/clog`**。基础库在 `deps/oblib/src`，选举在 `src/logservice/palf/election/`，日志归入 `src/logservice/`。

一次查询穿过哪些目录：

```text
客户端(MySQL 协议) → deps/oblib/src/rpc/obmysql/   解析报文
  → src/observer/ob_srv_network_frame.h            网络框架/线程分发
    → src/sql/ob_sql.cpp                           ObSql::stmt_query / stmt_execute
       ├ src/sql/parser/         → ParseNode
       ├ src/sql/resolver/       → Stmt
       ├ src/sql/rewrite/        → 改写后的 Stmt
       ├ src/sql/optimizer/      → ObLogPlan
       ├ src/sql/code_generator/ → ObPhysicalPlan
       └ src/sql/executor/ + src/sql/engine/   算子执行
          └ src/sql/das/ + src/storage/access/ → memtable / blocksstable
```

## 三、推荐阅读路线

每步给出入口文件与耗时估算（按每天有效阅读 4–6 小时计）。别跳步：第 1、2 步的收益会复利到 SQL 层。

### 第 0 步：把进程跑起来（3–4 小时）

1. `src/observer/main.cpp` — `main()` 只做参数解析、信号注册、构造 `ObServer`
2. `src/observer/ob_server.h` — `ObServer::init()` / `start()` / `wait()` / `stop()`
3. `src/observer/ob_srv_network_frame.h` — 监听端口、注册 RPC handler、起线程
4. `src/observer/omt/ob_tenant.h`、`ob_multi_tenant.h` — 租户级线程与队列，资源隔离落在这

单机 `--nodaemon` 启动、只建一个租户、日志留 WARN 级别，先看清"启动都做了哪些事"。

### 第 1 步：oblib 基础库（8–12 小时）

复用率最高的代码，值得慢读。

| 文件 | 重点 |
|------|------|
| `deps/oblib/src/lib/ob_errno.h`、`src/share/ob_errno.def` | 错误码由 `.def` 生成，`OB_SUCCESS=0`，其余为负 |
| `deps/oblib/src/lib/allocator/ob_allocator.h` | `ObIAllocator` 接口：`alloc`/`free`/`reuse`/`reset` |
| `deps/oblib/src/lib/allocator/page_arena.h` | `ObArenaAllocator`，全仓库出现频率最高的分配器 |
| `deps/oblib/src/lib/alloc/ob_tenant_ctx_allocator.h` | 租户内存池，`ob_malloc` 的最终落点 |
| `deps/oblib/src/lib/container/ob_se_array.h` | `ObSEArray`：小数组内联，超阈值才上堆 |
| `deps/oblib/src/lib/lock/ob_latch.h` | 读写闩：重入、死锁检测、等待事件统计 |
| `deps/oblib/src/lib/allocator/ob_retire_station.h` | 退役站（hazard pointer），无锁读 + 安全回收 |
| `deps/oblib/src/lib/oblog/ob_log_module.h` | `LOG_WARN`/`K()` 的实现，看"级别不到近乎零开销"怎么做到 |
| `deps/oblib/src/common/object/ob_object.h` | `ObObj`：存储层的值表示 |
| `src/share/datum/ob_datum.h` | `ObDatum`：执行期的紧凑值表示 |

### 第 2 步：MemTable 与 MVCC（10–14 小时）

| 文件 | 重点 |
|------|------|
| `src/storage/memtable/ob_memtable.h` | `ObMemtable`：`set` / `multi_get` / `scan`，写入先在这里落地 |
| `src/storage/memtable/mvcc/ob_mvcc_row.h` | `ObMvccRow` 挂 `ObMvccTransNode` 链，每个节点带 `trans_version` |
| `src/storage/memtable/mvcc/ob_mvcc_engine.h` | 冲突检测与锁等待 |

读法：先追一条 `INSERT`（`ObMemtable::set` 在 `ObMvccRow` 上挂节点），再追一条 `SELECT`（`multi_get` 如何按 `trans_version` 过滤可见版本）。

### 第 3 步：SSTable、宏块与微块（8–12 小时）

| 文件 | 重点 |
|------|------|
| `src/storage/blocksstable/ob_macro_block.h` | 宏块（默认 2MB）是落盘与 IO 的基本单位 |
| `src/storage/blocksstable/ob_micro_block_reader.h` | 微块（通常 16KB）内部行读取，前缀编码 + 变长整数 |
| `src/storage/blocksstable/encoding/ob_micro_block_encoder.h` | 编码器族；另有 `cs_encoding/` 一套列式编码 |
| `src/storage/blocksstable/ob_sstable.h` | `ObSSTable` = 元数据 + 若干宏块 |
| `src/storage/blocksstable/ob_datum_row.h` | `ObDatumRow`，盘上 / 算子间的行载体 |
| `src/storage/compaction/ob_tablet_merge_task.h` | 合并任务：MemTable → SSTable 的现场 |
| `src/storage/compaction/ob_tenant_tablet_scheduler.h` | 合并调度：谁在何时触发 minor / major |

配合 `tools/ob_admin/dumpsst/ob_admin_dumpsst_executor.cpp` 直接 dump 宏块对照结构体，比纯读代码快。

### 第 4 步：clog、PALF 与选举（10–14 小时）

**PALF = Paxos + Log File**，一个 PALF 实例就是一份日志的共识组。

| 文件 | 重点 |
|------|------|
| `src/logservice/palf/palf_env.h` | `PalfEnv`：一个 observer 上所有 PALF 实例的容器 |
| `src/logservice/palf/palf_handle.h` | 对外句柄：`append` / `read` / `get_end_lsn` / 角色切换回调 |
| `src/logservice/palf/palf_handle_impl.h` | `PalfHandleImpl`，`append` 走网络复制与落盘 |
| `src/logservice/palf/log_engine.h` | 日志存储引擎：日志块、日志条目、LSN 与 block 的映射 |
| `src/logservice/palf/election/algorithm/election_impl.h` | 选举算法：优先级、prepare/vote、心跳 |
| `src/logservice/ob_log_service.h` | 日志服务门面：注册 LS、申请日志流、回放推进 |
| `src/logservice/ob_log_handler.h` | `ObLogHandler`：存储层写日志的入口（提交 clog 靠它） |
| `src/logservice/replayservice/` | 日志回放：把 clog 应用到 MemTable |

读法：先读 `append` 的同步/异步两条路与 callback 语义，再读 `replayservice` 如何把日志条目变成 memtable 写入。

### 第 5 步：LS、Tablet 与元数据（6–8 小时）

这是 4.x 相对 3.x 最大的架构变化：**分区（Partition）→ 日志流（LS）+ Tablet**。

| 文件 | 重点 |
|------|------|
| `src/storage/ls/ob_ls.h` | `ObLS`：日志流，日志复制与事务提交的基本单位 |
| `src/storage/tx_storage/ob_ls_service.h` | `ObLSService`，取代 3.x 的 `ObPartitionService` |
| `src/storage/tablet/ob_tablet.h` | `ObTablet`：数据容器，持有 `ObTabletTableStore` 与 MemTable 管理器 |
| `src/storage/tablet/ob_tablet_table_store.h` | `ObTabletTableStore`：Tablet 的 SSTable 集合 |
| `src/storage/meta_mem/ob_tenant_meta_mem_mgr.h` | `ObTenantMetaMemMgr`：元对象缓存与淘汰 |
| `src/storage/meta_mem/ob_tablet_handle.h` | `ObTabletHandle`：引用计数 + 防淘汰，读路径必须先拿它 |
| `src/storage/ls/ob_freezer.h` | 冻结：MemTable 转 frozen，触发 dump / merge |

画对一张图就够：`ObLS` → `ObTablet` → `ObTabletTableStore` → `ObSSTable[]` + `ObMemtable`。

### 第 6 步：事务引擎（12–16 小时）

| 文件 | 重点 |
|------|------|
| `src/storage/tx/ob_trans_service.h` | `ObTransService`：`start_trans` / `commit` / `abort` |
| `src/storage/tx/ob_trans_define.h` | 事务常量与状态机定义 |
| `src/storage/tx/ob_trans_part_ctx.h` | `ObPartTransCtx`：协调者与参与者共用，2PC 状态机在这 |
| `src/storage/tx/ob_gts_source.h` | `ObGtsSource`：全局时间戳客户端，取提交版本 |
| `src/storage/tx/ob_gts_local_cache.h` | GTS 本地缓存，"批量取时间戳"如何省 RPC |
| `src/storage/tx/ob_tx_data_define.h` | 4.x 的 `ObTxData`：事务状态外置 |
| `src/storage/tx_table/ob_tx_data_table.h` | 事务数据表：大事务不再全塞内存 |
| `src/storage/tx/ob_tx_2pc_ctx_impl.cpp` | 2PC 的提交/回滚日志与回调 |

搞清三件事就通了：**提交版本从哪来**（GTS）、**多副本如何一致**（clog + PALF）、**参与者如何知道可以提交**（2PC 日志 + 事务状态表）。

### 第 7 步：SQL 层（20–30 小时）⭐ 核心

流水线规整，入口只有一个，`src/sql/ob_sql.cpp` 的 `ObSql::generate_plan()` 按源码顺序串起五段：

```text
ObSql::stmt_query / stmt_execute          // 文本协议 / 预处理协议入口
 └ ObSql::generate_stmt()                 // parser + resolver
    ├ src/sql/parser/ob_parser.h             ObParser::parse → ParseNode
    └ src/sql/resolver/ob_resolver.h         ObResolver::stmt_resolver_func → Stmt
 └ ObSql::transform_stmt()
    └ src/sql/rewrite/ob_transformer_impl.h  ObTransformerImpl::transform
 └ ObSql::optimize_stmt()
    └ src/sql/optimizer/ob_optimizer.h       ObOptimizer::optimize → ObLogPlan
 └ ObSql::code_generate()
    └ src/sql/code_generator/ob_code_generator.h  ObCodeGenerator::generate → ObPhysicalPlan
```

**7.1 解析与语义分析（4–6 小时）**：`src/sql/parser/ob_parser.h` 封装 bison 语法分析，产出 `ParseNode`；`src/sql/resolver/ob_resolver.h` 把 `ParseNode` 变 `ObDMLStmt`，做名字绑定、类型推导、权限检查。

**7.2 改写（4–6 小时）**：`src/sql/rewrite/ob_transformer_impl.h` 是规则流水线，每条规则一个文件（`ob_transform_or_expansion.h`、`ob_transform_decorrelate.h`、`ob_transform_late_materialization.h`…），公共工具在 `ob_transform_utils.h`、`ob_query_range.h`（谓词 → 范围，为优化器准备访问路径）。挑 `or_expansion` 与 `decorrelate` 读透即可。

**7.3 优化器（6–8 小时）**：`src/sql/optimizer/ob_optimizer.h` 的 `ObOptimizer::optimize()` 按访问路径 → join order → 分布式计划逐层枚举；`ob_log_plan.h` 是逻辑计划树（`ObLogicalOperator` 子类），`ob_optimizer_util.h` 是代价与选择率工具。

**7.4 代码生成（3–5 小时）**：`src/sql/code_generator/ob_code_generator.h` 的 `generate()` 产出 `ObPhysicalPlan`；`ob_static_engine_cg.h` 生成静态引擎算子，`ob_expr_generator_impl.h` 编译表达式（`ObRawExpr` → `ObExpr`）；`detect_batch_size()` 决定向量化 batch size。

**7.5 执行引擎（6–8 小时）**：`src/sql/engine/ob_operator.h` 的 `ObOperator` 是所有算子基类（`get_next_row()` / `inner_get_next_row()`）；`table/ob_table_scan_op.h` 是 SQL 与存储的分界；`join/ob_merge_join_op.h` 与 `ob_hash_join_op.h` 对比读收益最大；`ob_exec_context.h` 贯穿执行期；`src/sql/executor/ob_executor.h` 是调度层。

**7.6 DAS（Distributed Access Service）**：4.x 把"访问存储"抽成独立一层。`src/sql/das/ob_data_access_service.h` 是门面，`ob_das_scan_op.h`/`ob_das_insert_op.h` 是各类操作，`iter/ob_das_iter.h` 是迭代器族（lookup / merge / sort / text retrieval）。等看懂 `ObTableScanOp` 如何拿行，再看 DAS 如何用统一迭代器替代它。

**7.7 Plan Cache（2–3 小时）**：`src/sql/plan_cache/ob_plan_cache.h` 的 `get_plan()` / `add_plan()`，`ob_plan_cache_value.h` 存参数化计划，`ob_ps_cache.h` 是预处理语句缓存。验证命中看 `ObSql::generate_plan` 里 `result.get_is_from_plan_cache()` 的分支。

### 第 8 步：RootService、DDL 与调度（10–12 小时）

| 文件 | 重点 |
|------|------|
| `src/rootserver/ob_root_service.h` | `ObRootService`：RS 总入口，挂着一堆后台线程 |
| `src/rootserver/ob_bootstrap.h` | 集群初始化：建内部表、建 sys 租户 |
| `src/rootserver/ob_ddl_service.h` | DDL 服务：建表/改表/建索引的统一入口 |
| `src/rootserver/ddl_task/ob_ddl_task.h` | 4.x 的 DDL 任务化：可重入、可回放 |
| `src/rootserver/ob_server_manager.h` | Server 上下线、心跳、状态机 |
| `src/rootserver/ob_root_balancer.h` + `balance/` | 负载均衡入口与具体策略 |
| `src/rootserver/ob_zone_manager.h` | Zone 状态机，理解多副本部署必读 |
| `src/share/location_cache/ob_location_service.h` | 分区位置缓存：SQL 层查"tablet 在哪台机器" |

## 四、关键数据结构速查

| 名字 | 位置 | 一句话 |
|------|------|--------|
| `ObLSID` | `src/share/ob_ls_id.h` | 日志流 ID，4.x 的资源单位 |
| `ObTabletID` | `deps/oblib/src/common/ob_tablet_id.h` | Tablet 标识 |
| `SCN` | `src/share/scn.h` | 全局单调版本号 = 事务提交版本 |
| `LSN` | `src/logservice/palf/log_define.h` | 日志序号 = 复制位置 |
| `ObTabletHandle` | `src/storage/meta_mem/ob_tablet_handle.h` | Tablet 安全访问句柄 |
| `ObTabletTableStore` | `src/storage/tablet/ob_tablet_table_store.h` | Tablet 的 SSTable 集合 |
| `ObMemtable` / `ObMvccRow` | `src/storage/memtable/` | 内存表 / 多版本行 |
| `ObSSTable` | `src/storage/blocksstable/ob_sstable.h` | 静态表，一次合并的产物 |
| `ObDatumRow` | `src/storage/blocksstable/ob_datum_row.h` | 行载体（存储 → 算子） |
| `ObDatum` | `src/share/datum/ob_datum.h` | 执行期值表示 |
| `ObObj` | `deps/oblib/src/common/object/ob_object.h` | 通用值表示（类型 + 值 + 精度） |
| `ObPhysicalPlan` | `src/sql/engine/ob_physical_plan.h` | 物理计划，plan cache 缓存对象 |
| `ObOperator` | `src/sql/engine/ob_operator.h` | 算子基类 |
| `PalfHandle` | `src/logservice/palf/palf_handle.h` | 一个 PALF 实例的句柄 |

## 五、贯穿始终的设计

**5.1 内存管理：一切都要"有主"**。接口是 `ObIAllocator`（`deps/oblib/src/lib/allocator/ob_allocator.h`），三大实现：`ObArenaAllocator`（`page_arena.h`，整段用完 reset）、`ob_malloc` 系列（租户内存池）、`ObFifoArena`（`src/share/allocator/ob_fifo_arena.h`，memstore 专用）。**内存标签 + tenant_id** 是两把标尺，所有分配都记账。规律：参数是 `ObIAllocator &` 的由调用方管生命周期，是 `ObArenaAllocator` 的整段用完 reset。

**5.2 行格式与向量化**。存储层历史上是 `ObObj`（`ob_object.h`）与 `ObNewRow`（`deps/oblib/src/common/row/ob_row.h`）；执行期是 `ObDatum` + `ObDatumRow`（定长头 + 变长区，零虚函数）。4.x 引入 **rich format**（`ObPhysicalPlan::set_use_rich_format`），配 `ObIVector`（`src/share/vector/ob_i_vector.h`）与 `ObBitVector`（`src/sql/engine/ob_bit_vector.h`）做真正的批处理；表达式统一走 `ObExpr` 的 `eval_*`（`src/sql/engine/expr/ob_expr.h`），向量化就是"一次算一批 + `skip` 位图"。

**5.3 容器与序列化**。容器有 `ObSEArray`（内联小数组）、`ObVector`、`ObHashMap`、`ObLink`（侵入式链表）。`OB_SERIALIZE_MEMBER(CLS, a, b, c)` 一行生成三个序列化函数，用 `pos` 游标推进；跨版本兼容靠传 `min_cluster_version`。

**5.4 错误码体系**。`OB_SUCCESS=0`，失败全为负值；`OB_FAIL(x)` 展开为 `OB_SUCCESS != (ret = x)`。错误码从 `src/share/ob_errno.def` 生成并分段：`OB_ERR_*`（用户可见）、存储层 `OB_*`（如 `OB_EAGAIN`、`OB_TRY_LOCK_ROW_CONFLICT`）。可重试错误必须显式处理，不能当普通失败吞掉。

**5.5 并发原语**。`ObLatch`（`deps/oblib/src/lib/lock/ob_latch.h`）支持 `TRY` 模式与死锁检测；无锁读靠 `ObRetireStation` 回收；事务冲突靠行锁 + `ObMvccEngine` 等待队列；DDL 靠 `src/storage/tablelock/`。所有等待都登记到等待事件，这也是线上排查的抓手。

**5.6 迭代器分层**。存储到 SQL 的读取分三段，每层都只提供 `init` + `get_next_row`：

```text
ObIStoreRowIterator   src/storage/access/ob_store_row_iterator.h
 └ ObMultipleMerge    ob_multiple_merge.h        多路归并 MemTable + SSTable
    └ ObTableScanIterator  ob_table_scan_iterator.h   SQL 侧看到的表扫描
       └ ObTableScanOp src/sql/engine/table/ob_table_scan_op.h
```

MemTable 与 SSTable 的差异被 `ObMultipleMerge` 吸收掉了，这是读存储路径最省力的一层抽象。

## 六、调试技巧

**6.1 日志**。`LOG_WARN`/`LOG_TRACE` 等配 `K(obj)`、`KP(ptr)`；级别用 `syslog_level` 调，默认写 `observer.log`，另有 `election.log`（选举）与 `rootservice.log`（RS）。热路径用 `LOG_TRACE`，宏内部有 `OB_LOG_NEED_TO_PRINT` 短路。

**6.2 GDB 常用断点**：

```gdb
b oceanbase::observer::ObServer::init      # 进程生命周期
b oceanbase::sql::ObSql::stmt_query        # SQL 全链路起点
b oceanbase::sql::ObSql::generate_plan
b oceanbase::sql::ObTransformerImpl::transform
b oceanbase::sql::ObOptimizer::optimize
b oceanbase::sql::ObCodeGenerator::generate
b oceanbase::storage::ObMemtable::set      # 存储写路径
b oceanbase::storage::ObMvccEngine::lock
b oceanbase::palf::PalfHandleImpl::append  # 日志与共识
```

打印 `ObString` 之类加个小脚本更舒服：

```gdb
define pstr
  set $s = (oceanbase::common::ObString*)$arg0
  printf "%.*s\n", $s->length(), $s->ptr()
end
```

**6.3 看内部状态：虚拟表**。运行时快照几乎都在 `__all_virtual_*` 里（实现位于 `src/observer/virtual_table/`，基类 `src/share/ob_virtual_table_iterator.h`）。

| 想看什么 | 查什么 |
|---------|--------|
| Tablet 分布与状态 | `__all_virtual_tablet_info` |
| MemTable 内存占用 | `__all_virtual_memstore_info` |
| 合并进度 | `__all_virtual_tablet_compaction_progress` |
| 内存分配明细 | `__all_virtual_memory_info`（标签 + 租户维度） |
| 事务数据 | `__all_virtual_tx_data` |
| 每条 SQL 的执行统计 | `v$ob_sql_audit` / `gv$ob_sql_audit`，实现见 `src/observer/virtual_table/ob_gv_sql_audit.cpp` 与 `src/observer/mysql/ob_mysql_request_manager.h` |
| 计划缓存 | `__all_virtual_plan_cache_stat` |
| 算子级埋点 | `src/sql/monitor/ob_exec_stat.h`、`ob_plan_info_manager.h` |

排查思路：`sql_audit` 找到慢 SQL 的 `plan_id` → `EXPLAIN` 看计划 → 回 `src/sql/monitor/ob_sql_plan.h` 看算子耗时怎么采集。

**6.4 单机观察**。单机起一个 observer（`tools/deploy/obd.sh`），然后：

```sql
alter system set enable_sql_audit = true;
select * from oceanbase.gv$ob_sql_audit
 where query_sql like '%your table%' order by request_time desc limit 1 \G
select * from oceanbase.__all_virtual_tablet_info where tablet_id = 200001;
```

**6.5 直接 dump 磁盘结构**：`./ob_admin dumpsst -f <sstable 路径> -a dump_macro`，实现是 `tools/ob_admin/dumpsst/ob_admin_dumpsst_executor.cpp`。读存储格式时这条路比纯看代码快得多。

## 七、核心文件索引

| 文件 | 优先级 | 核心内容 |
|------|:---:|---------|
| `src/observer/main.cpp` | ★★★ | 进程入口 |
| `src/observer/ob_server.h` | ★★★ | `ObServer::init/start/stop` |
| `src/storage/memtable/ob_memtable.h` | ★★★ | MemTable 读写主路径 |
| `src/storage/memtable/mvcc/ob_mvcc_row.h` | ★★★ | 多版本行结构 |
| `src/storage/blocksstable/ob_sstable.h` | ★★★ | SSTable 结构 |
| `src/storage/ls/ob_ls.h` | ★★★ | 日志流（4.x 核心抽象） |
| `src/storage/tx_storage/ob_ls_service.h` | ★★★ | LS 服务（替代分区服务） |
| `src/storage/tablet/ob_tablet.h` | ★★★ | Tablet |
| `src/storage/tx/ob_trans_service.h` | ★★★ | 事务门面 |
| `src/storage/tx/ob_trans_part_ctx.h` | ★★★ | 事务上下文与 2PC |
| `src/storage/tx/ob_gts_source.h` | ★★★ | GTS 客户端 |
| `src/logservice/palf/palf_env.h` | ★★★ | PALF 容器 |
| `src/logservice/palf/palf_handle_impl.h` | ★★★ | Paxos 日志复制 |
| `src/sql/ob_sql.cpp` | ★★★ | SQL 总流水线 |
| `src/sql/resolver/ob_resolver.h` | ★★★ | 语义分析 |
| `src/sql/rewrite/ob_transformer_impl.h` | ★★★ | 改写规则流水线 |
| `src/sql/optimizer/ob_optimizer.h` | ★★★ | 逻辑计划与代价 |
| `src/sql/code_generator/ob_code_generator.h` | ★★☆ | 物理计划生成 |
| `src/sql/engine/ob_operator.h` | ★★★ | 算子基类 |
| `src/sql/das/ob_data_access_service.h` | ★★☆ | DAS 门面 |
| `src/rootserver/ob_root_service.h` | ★★★ | RootService 入口 |
| `src/rootserver/ob_ddl_service.h` | ★★★ | DDL 服务 |
| `src/share/location_cache/ob_location_service.h` | ★★★ | 分区位置缓存 |
| `deps/oblib/src/lib/allocator/page_arena.h` | ★★★ | `ObArenaAllocator` |
| `deps/oblib/src/lib/utility/ob_unify_serialize.h` | ★★☆ | 序列化宏 |
| `deps/oblib/src/common/object/ob_object.h` | ★★★ | `ObObj` |

## 八、版本注意：3.x → 4.x

本文按 **4.3.5 LTS** 组织。如果你手上是 3.1.x，以下映射必须知道：

| 主题 | 3.x | 4.x |
|------|-----|-----|
| 数据单位 | 分区 `ObPartition` + `ObPartitionService` | **日志流 `ObLS`** + `ObLSService`，数据装在 `ObTablet` 里 |
| 日志与共识 | `src/clog/` + `src/election/` 两个顶层目录 | 合并进 `src/logservice/`：PALF（`palf/`）与选举（`palf/election/`） |
| 基础库 | 历史上曾有 `src/common`、`src/lib` 独立目录 | 统一在 `deps/oblib/src`（`common` / `lib` / `rpc`） |
| SSTable | 以分区为单位管理 minor/major 合并产物 | Tablet 持 `ObTabletTableStore`，多 SSTable 带 medium 层级 |
| 事务状态 | 主要驻留内存事务上下文 | 外置到**事务数据表**（`src/storage/tx_table/ob_tx_data_table.h`） |
| 存储访问 | 散落在物理算子内 | 抽出 **DAS**（`src/sql/das/`）统一迭代器 |
| DDL | RS 内同步推进 | **DDL 任务化**（`src/rootserver/ddl_task/`），可重入可回放 |

> master（5.x）基本延续 4.x，新增 `src/sql/hybrid_search/`、`src/storage/fts/`（全文检索）等模块，本文路径依然有效。

## 九、最后的建议

1. **别从头读文件**。按第二章的请求链路，一次只追一条线。
2. **先跑通再读**。单机 observer + gdb + `sql_audit`，效率比静态阅读高一个量级。
3. **用 unittest 当文档**。`unittest/storage/`、`unittest/sql/` 里有大量最小可运行示例。
4. **画三张图**：LS/Tablet/SSTable 的包含关系、PALF 的复制时序、SQL 五段流水线。
5. **抓住三个版本号**：`trans_version`（MVCC 可见性）、`LSN`（日志位置）、`SCN`（提交顺序）。

OceanBase 体量比 Nginx 大一个量级，但分层比想象中干净：存储是"表 + 迭代器"，事务是"上下文 + 状态机"，SQL 是"五段流水线"。把这三条主干立住，剩下的都是枝叶。
