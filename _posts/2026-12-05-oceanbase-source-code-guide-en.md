---
layout: post
title: "OceanBase Source Code Reading Guide"
date: 2026-12-05 18:30:00 +0800
categories: OceanBase
tags: OceanBase source-code database C++ distributed LSM-Tree Paxos
lang: en
ref: oceanbase-source-code-guide
summary: "OceanBase source code reading guide - a systematic route from build and debug, oblib foundation, storage engine, PALF log and Paxos, transaction engine all the way to the SQL layer (based on 4.3.5 LTS)"
---

# OceanBase Source Code Reading Guide

> Directory structure and file paths are verified against **v4.3.5_CE** (Community Edition LTS) and every path below exists in that repository tree. Differences between 4.3.5 and master (5.x) are covered in Chapter 8.
> Repository: <https://github.com/oceanbase/oceanbase>

## 1. Preparation

### 1.1 Prerequisites

| Topic | How deep you need to go | Where it shows up in the code |
|-------|--------------------------|-------------------------------|
| LSM-Tree | Know how MemTable / SSTable / Compaction relate: write to memory first, flush and merge in the background | `src/storage/memtable/`, `src/storage/blocksstable/` |
| Paxos | proposer / acceptor / learner, log sequence numbers, membership change, leader election | `src/logservice/palf/`, `src/logservice/palf/election/` |
| MVCC | multi-version rows, transaction snapshot, commit version, read-write conflict detection | `src/storage/memtable/mvcc/` |
| Vectorized execution | a batch of rows flows between operators; what the `skip` bitmap is for | `src/sql/engine/`, `src/sql/engine/ob_bit_vector.h` |
| Distributed systems basics | tenant / resource unit / replica / partition / log stream should all click | `src/share/`, `src/rootserver/` |

OceanBase expresses control flow with **`ret` + error codes + macros**, not exceptions. Accept that style early and everything afterwards reads much faster.

### 1.2 Build and debug

The only build entry is `build.sh` at the repository root; third-party dependencies are fetched by `deps/init/dep_create.sh`.

```bash
./build.sh init                     # once only: fetch dependencies
./build.sh debug  --make -j24       # debug build with full debug symbols
./build.sh release --make -j24      # RelWithDebInfo, production shape
# Usage: ./build.sh [BuildType] [--init] [--make [MakeOptions]]
# BuildType => debug(default), release, errsim, dissearray, rpm
```

The script also has `asan`, coverage, latch-diagnosis and `OB_ERRSIM` (fault injection) branches. Debug mode is enough for reading code; errsim is only needed to exercise failure paths. The binary normally lands in `build_debug/src/observer/observer`.

```bash
gdb --args ./observer --nodaemon --appname obcluster
(gdb) b oceanbase::observer::ObServer::init
(gdb) b oceanbase::observer::ObServer::start
(gdb) r
```

For CLion or VSCode, import the root `CMakeLists.txt` as the project and point the build directory at `build_debug`; `src/CMakeLists.txt` shows how the compilation units are split per subdirectory.

### 1.3 Conventions cheat sheet

| Convention | Meaning |
|------------|---------|
| `int ret = OB_SUCCESS;` + `OB_FAIL(...)` | The error propagation idiom used everywhere; loops pair it with `OB_SUCC(ret)` |
| `LOG_WARN("...", K(ret), K(tablet_id))` | Log macro; `K()` prints "name=value". Defined in `deps/oblib/src/lib/oblog/ob_log_module.h` |
| `SMART_CALL(f())` | `deps/oblib/src/common/ob_smart_call.h`, splits deep recursion into segments to avoid stack overflow |
| `OB_SERIALIZE_MEMBER(...)` | `deps/oblib/src/lib/utility/ob_unify_serialize.h`, one line generates three serialization functions |
| Member names end with `_` | `ls_id_`, `tablet_id_`; convenient when printing in gdb |
| Namespace == module | `oceanbase::{storage,sql,share,rootserver,logservice}` |

## 2. Code Map

| Directory | Responsibility |
|-----------|----------------|
| `src/observer/` | The observer process: startup, network frame, RPC dispatch, OMT threads and tenants, virtual tables, MySQL result sets |
| `src/storage/` | Storage engine: MemTable, SSTable, compression, compaction, Tablet, LS, transactions, DDL, backup/restore |
| `src/sql/` | SQL compilation and execution: parser → resolver → rewrite → optimizer → code generator → engine/executor, plus plan cache and DAS |
| `src/share/` | Cross-module shared code: schema, partition location cache, inner tables, config items, virtual table base classes, `ObDatum` |
| `src/rootserver/` | RootService: bootstrap, DDL service, load balancing, replica scheduling, Zone/Unit/Server management |
| `src/logservice/` | PALF (the Paxos implementation), log replay, archive, CDC, log routing |
| `src/pl/` | PL/SQL compilation and execution |
| `src/objit/` | Test framework and object iterator tooling (bundles gtest); `unittest/` and `mittest/` depend on it |
| `deps/oblib/` | Foundation library: `deps/oblib/src/lib` (allocator, container, lock, log, errno), `deps/oblib/src/common` (`ObObj`, row structures, type system), `deps/oblib/src/rpc` (RPC framework, MySQL protocol) |
| `deps/easy/` | libeasy network library, the networking base of observer |
| `tools/ob_admin/` | Ops tooling; `dumpsst` dumps macro/micro blocks, very handy when reading storage formats |
| `unittest/` `mittest/` | Unit tests and multi-tenant integration tests - the fastest primary material for a single module |

⚠️ A key difference from 3.x: **4.x has no `src/common`, `src/lib`, `src/election` or `src/clog` under `src/`**. The foundation library lives in `deps/oblib/src`, election lives in `src/logservice/palf/election/`, and the log service is part of `src/logservice/`.

How one query walks the tree:

```text
client (MySQL protocol) → deps/oblib/src/rpc/obmysql/   parse the packet
  → src/observer/ob_srv_network_frame.h                 network frame / thread dispatch
    → src/sql/ob_sql.cpp                                ObSql::stmt_query / stmt_execute
       ├ src/sql/parser/         → ParseNode
       ├ src/sql/resolver/       → Stmt
       ├ src/sql/rewrite/        → rewritten Stmt
       ├ src/sql/optimizer/      → ObLogPlan
       ├ src/sql/code_generator/ → ObPhysicalPlan
       └ src/sql/executor/ + src/sql/engine/   operator execution
          └ src/sql/das/ + src/storage/access/ → memtable / blocksstable
```

## 3. Recommended Reading Route

Each step lists entry files and an effort estimate (assuming 4-6 effective hours per day). Do not skip: the payoff from steps 1 and 2 compounds all the way up to the SQL layer.

### Step 0: Get the process running (3-4 hours)

1. `src/observer/main.cpp` - `main()` only parses options, installs signal handlers and constructs `ObServer`
2. `src/observer/ob_server.h` - `ObServer::init()` / `start()` / `wait()` / `stop()`
3. `src/observer/ob_srv_network_frame.h` - listen on ports, register RPC handlers, start threads
4. `src/observer/omt/ob_tenant.h`, `ob_multi_tenant.h` - per-tenant threads and queues; resource isolation lives here

Start a single node with `--nodaemon`, create one tenant, keep the log level at WARN, and first get a clear picture of "what startup actually does".

### Step 1: oblib foundation (8-12 hours)

This is the most reused code in the repository and deserves slow reading.

| File | Focus |
|------|-------|
| `deps/oblib/src/lib/ob_errno.h`, `src/share/ob_errno.def` | Error codes are generated from the `.def`; `OB_SUCCESS=0` and everything else is negative |
| `deps/oblib/src/lib/allocator/ob_allocator.h` | The `ObIAllocator` interface: `alloc`/`free`/`reuse`/`reset` |
| `deps/oblib/src/lib/allocator/page_arena.h` | `ObArenaAllocator`, the most frequently used allocator in the codebase |
| `deps/oblib/src/lib/alloc/ob_tenant_ctx_allocator.h` | Per-tenant memory pool, the final stop of `ob_malloc` |
| `deps/oblib/src/lib/container/ob_se_array.h` | `ObSEArray`: small arrays stored inline, heap only past a threshold |
| `deps/oblib/src/lib/lock/ob_latch.h` | Read-write latch: reentrancy, deadlock detection, wait event statistics |
| `deps/oblib/src/lib/allocator/ob_retire_station.h` | Retire station (a hazard pointer variant): lock-free reads with safe reclamation |
| `deps/oblib/src/lib/oblog/ob_log_module.h` | How `LOG_WARN` / `K()` achieve near-zero cost when the level is off |
| `deps/oblib/src/common/object/ob_object.h` | `ObObj`: the storage-layer value representation |
| `src/share/datum/ob_datum.h` | `ObDatum`: the compact value representation used during execution |

### Step 2: MemTable and MVCC (10-14 hours)

| File | Focus |
|------|-------|
| `src/storage/memtable/ob_memtable.h` | `ObMemtable`: `set` / `multi_get` / `scan`; writes land here first |
| `src/storage/memtable/mvcc/ob_mvcc_row.h` | `ObMvccRow` links a chain of `ObMvccTransNode`, each carrying a `trans_version` |
| `src/storage/memtable/mvcc/ob_mvcc_engine.h` | Conflict detection and lock waiting |

How to read it: trace one `INSERT` first (`ObMemtable::set` hangs a node on an `ObMvccRow`), then trace one `SELECT` (`multi_get` filters visible versions by `trans_version`).

### Step 3: SSTable, macro blocks and micro blocks (8-12 hours)

| File | Focus |
|------|-------|
| `src/storage/blocksstable/ob_macro_block.h` | The macro block (2MB by default) is the unit of persistence and IO |
| `src/storage/blocksstable/ob_micro_block_reader.h` | Row reads inside a micro block (usually 16KB): prefix encoding plus varints |
| `src/storage/blocksstable/encoding/ob_micro_block_encoder.h` | The encoder family; `cs_encoding/` holds a separate columnar encoding |
| `src/storage/blocksstable/ob_sstable.h` | `ObSSTable` = metadata + a set of macro blocks |
| `src/storage/blocksstable/ob_datum_row.h` | `ObDatumRow`, the row carrier between disk and operators |
| `src/storage/compaction/ob_tablet_merge_task.h` | The merge task: where MemTable turns into SSTable |
| `src/storage/compaction/ob_tenant_tablet_scheduler.h` | Compaction scheduling: who triggers minor / major and when |

Pair this with `tools/ob_admin/dumpsst/ob_admin_dumpsst_executor.cpp` to dump real macro blocks and match them against the structs; it is much faster than reading code alone.

### Step 4: clog, PALF and election (10-14 hours)

**PALF = Paxos + Log File**: one PALF instance is the consensus group of one log stream.

| File | Focus |
|------|-------|
| `src/logservice/palf/palf_env.h` | `PalfEnv`: the container of all PALF instances on one observer |
| `src/logservice/palf/palf_handle.h` | The external handle: `append` / `read` / `get_end_lsn` / role change callbacks |
| `src/logservice/palf/palf_handle_impl.h` | `PalfHandleImpl`, where `append` performs replication and persistence |
| `src/logservice/palf/log_engine.h` | Log storage engine: log blocks, log entries, the LSN-to-block mapping |
| `src/logservice/palf/election/algorithm/election_impl.h` | Election algorithm: priority, prepare/vote, heartbeat |
| `src/logservice/ob_log_service.h` | The log service facade: register LS, allocate log streams, advance replay |
| `src/logservice/ob_log_handler.h` | `ObLogHandler`: the storage layer's entry point for writing log (how clog gets committed) |
| `src/logservice/replayservice/` | Log replay: apply clog to MemTable |

Read the synchronous and asynchronous `append` paths plus the callback semantics first, then read how `replayservice` turns log entries into memtable writes.

### Step 5: LS, Tablet and metadata (6-8 hours)

This is the biggest architectural change from 3.x: **partition → log stream (LS) + Tablet**.

| File | Focus |
|------|-------|
| `src/storage/ls/ob_ls.h` | `ObLS`: a log stream, the unit of log replication and transaction commit |
| `src/storage/tx_storage/ob_ls_service.h` | `ObLSService`, which replaces 3.x `ObPartitionService` |
| `src/storage/tablet/ob_tablet.h` | `ObTablet`: the data container owning `ObTabletTableStore` and a memtable manager |
| `src/storage/tablet/ob_tablet_table_store.h` | `ObTabletTableStore`: the tablet's collection of SSTables |
| `src/storage/meta_mem/ob_tenant_meta_mem_mgr.h` | `ObTenantMetaMemMgr`: caching and eviction of meta objects |
| `src/storage/meta_mem/ob_tablet_handle.h` | `ObTabletHandle`: refcount plus eviction protection; read paths must take one first |
| `src/storage/ls/ob_freezer.h` | Freeze: MemTable becomes frozen, which triggers dump / merge |

One diagram is enough: `ObLS` → `ObTablet` → `ObTabletTableStore` → `ObSSTable[]` + `ObMemtable`.

### Step 6: Transaction engine (12-16 hours)

| File | Focus |
|------|-------|
| `src/storage/tx/ob_trans_service.h` | `ObTransService`: `start_trans` / `commit` / `abort` |
| `src/storage/tx/ob_trans_define.h` | Transaction constants and state machine definitions |
| `src/storage/tx/ob_trans_part_ctx.h` | `ObPartTransCtx`, shared by coordinator and participant; the 2PC state machine lives here |
| `src/storage/tx/ob_gts_source.h` | `ObGtsSource`: the global timestamp client that hands out commit versions |
| `src/storage/tx/ob_gts_local_cache.h` | GTS local cache and how batching timestamp requests saves RPCs |
| `src/storage/tx/ob_tx_data_define.h` | The 4.x `ObTxData`: transaction state externalized |
| `src/storage/tx_table/ob_tx_data_table.h` | The transaction data table, so large transactions stop living entirely in memory |
| `src/storage/tx/ob_tx_2pc_ctx_impl.cpp` | 2PC commit/rollback logging and callbacks |

Three questions unlock the whole area: **where the commit version comes from** (GTS), **how replicas agree** (clog + PALF), and **how participants learn they may commit** (2PC log + transaction state table).

### Step 7: The SQL layer (20-30 hours) ⭐ core

The pipeline is regular and has a single entry: `ObSql::generate_plan()` in `src/sql/ob_sql.cpp` chains five stages in exactly the order you should read them.

```text
ObSql::stmt_query / stmt_execute          // text protocol / prepared protocol entry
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

**7.1 Parsing and semantic analysis (4-6 hours).** `src/sql/parser/ob_parser.h` wraps the bison parser and produces a `ParseNode`; `src/sql/resolver/ob_resolver.h` turns that into an `ObDMLStmt` while doing name binding, type deduction and privilege checks.

**7.2 Rewrite (4-6 hours).** `src/sql/rewrite/ob_transformer_impl.h` is a rule pipeline, one file per rule (`ob_transform_or_expansion.h`, `ob_transform_decorrelate.h`, `ob_transform_late_materialization.h`, ...), with shared utilities in `ob_transform_utils.h` and `ob_query_range.h` (predicate to range, preparing access paths for the optimizer). Reading `or_expansion` and `decorrelate` thoroughly is enough to recognize the pattern everywhere else.

**7.3 Optimizer (6-8 hours).** `ObOptimizer::optimize()` in `src/sql/optimizer/ob_optimizer.h` enumerates access path → join order → distributed plan; `ob_log_plan.h` holds the logical plan tree (`ObLogicalOperator` subclasses) and `ob_optimizer_util.h` holds the cost and selectivity helpers.

**7.4 Code generation (3-5 hours).** `generate()` in `src/sql/code_generator/ob_code_generator.h` produces the `ObPhysicalPlan`; `ob_static_engine_cg.h` generates static-engine operators and `ob_expr_generator_impl.h` compiles expressions (`ObRawExpr` → `ObExpr`); `detect_batch_size()` decides the vectorized batch size.

**7.5 Execution engine (6-8 hours).** `ObOperator` in `src/sql/engine/ob_operator.h` is the base class of all operators (`get_next_row()` / `inner_get_next_row()`); `table/ob_table_scan_op.h` is the boundary between SQL and storage; reading `join/ob_merge_join_op.h` against `ob_hash_join_op.h` pays off most; `ob_exec_context.h` runs through the whole execution; `src/sql/executor/ob_executor.h` is the scheduling layer.

**7.6 DAS (Distributed Access Service).** 4.x extracted "accessing storage" into its own layer. `src/sql/das/ob_data_access_service.h` is the facade, `ob_das_scan_op.h` / `ob_das_insert_op.h` are the operations, and `iter/ob_das_iter.h` is the iterator family (lookup / merge / sort / text retrieval). Read this after you understand how `ObTableScanOp` fetches rows, then see how DAS replaces it with a unified iterator.

**7.7 Plan cache (2-3 hours).** `get_plan()` / `add_plan()` in `src/sql/plan_cache/ob_plan_cache.h`, with `ob_plan_cache_value.h` storing parameterized plans and `ob_ps_cache.h` caching prepared statements. To confirm a hit, watch the `result.get_is_from_plan_cache()` branch inside `ObSql::generate_plan`.

### Step 8: RootService, DDL and scheduling (10-12 hours)

| File | Focus |
|------|-------|
| `src/rootserver/ob_root_service.h` | `ObRootService`: the RS entry point with a pile of background threads attached |
| `src/rootserver/ob_bootstrap.h` | Cluster bootstrap: create inner tables and the sys tenant |
| `src/rootserver/ob_ddl_service.h` | DDL service: the single entry for create/alter table and create index |
| `src/rootserver/ddl_task/ob_ddl_task.h` | 4.x DDL-as-a-task: reentrant and replayable |
| `src/rootserver/ob_server_manager.h` | Server online/offline, heartbeat, state machine |
| `src/rootserver/ob_root_balancer.h` + `balance/` | Load balancing entry point and the concrete strategies |
| `src/rootserver/ob_zone_manager.h` | Zone state machine; required reading for multi-replica deployments |
| `src/share/location_cache/ob_location_service.h` | Partition location cache: how SQL finds "which machine hosts this tablet" |

## 4. Key Data Structures

| Name | Location | One-liner |
|------|----------|-----------|
| `ObLSID` | `src/share/ob_ls_id.h` | Log stream ID, the 4.x resource unit |
| `ObTabletID` | `deps/oblib/src/common/ob_tablet_id.h` | Tablet identifier |
| `SCN` | `src/share/scn.h` | Globally monotonic version = transaction commit version |
| `LSN` | `src/logservice/palf/log_define.h` | Log sequence number = replication position |
| `ObTabletHandle` | `src/storage/meta_mem/ob_tablet_handle.h` | Safe access handle for a tablet |
| `ObTabletTableStore` | `src/storage/tablet/ob_tablet_table_store.h` | The tablet's SSTable collection |
| `ObMemtable` / `ObMvccRow` | `src/storage/memtable/` | In-memory table / multi-version row |
| `ObSSTable` | `src/storage/blocksstable/ob_sstable.h` | Static table, the product of one merge |
| `ObDatumRow` | `src/storage/blocksstable/ob_datum_row.h` | Row carrier (storage to operators) |
| `ObDatum` | `src/share/datum/ob_datum.h` | Value representation during execution |
| `ObObj` | `deps/oblib/src/common/object/ob_object.h` | General value representation (type + value + accuracy) |
| `ObPhysicalPlan` | `src/sql/engine/ob_physical_plan.h` | Physical plan, the object plan cache stores |
| `ObOperator` | `src/sql/engine/ob_operator.h` | Base class of execution operators |
| `PalfHandle` | `src/logservice/palf/palf_handle.h` | Handle of one PALF instance |

## 5. Cross-Cutting Designs

**5.1 Memory management: everything needs an owner.** The interface is `ObIAllocator` (`deps/oblib/src/lib/allocator/ob_allocator.h`) with three main implementations: `ObArenaAllocator` (`page_arena.h`, reset as a whole), the `ob_malloc` family (tenant memory pools) and `ObFifoArena` (`src/share/allocator/ob_fifo_arena.h`, memstore only). **Memory label + tenant_id** are the two rulers; every allocation is accounted for. Rule of thumb: a parameter typed `ObIAllocator &` means the caller owns the lifetime, while `ObArenaAllocator` means the whole arena is reset at the end.

**5.2 Row formats and vectorization.** Historically the storage layer uses `ObObj` (`ob_object.h`) and `ObNewRow` (`deps/oblib/src/common/row/ob_row.h`); execution uses `ObDatum` + `ObDatumRow` (fixed-length header plus variable-length area, no virtual calls). 4.x adds the **rich format** (`ObPhysicalPlan::set_use_rich_format`) together with `ObIVector` (`src/share/vector/ob_i_vector.h`) and `ObBitVector` (`src/sql/engine/ob_bit_vector.h`) for real batching; expressions all go through `ObExpr::eval_*` (`src/sql/engine/expr/ob_expr.h`), so vectorization is "evaluate a batch plus a `skip` bitmap".

**5.3 Containers and serialization.** Containers include `ObSEArray` (inline small arrays), `ObVector`, `ObHashMap` and `ObLink` (intrusive list). `OB_SERIALIZE_MEMBER(CLS, a, b, c)` generates the three serialization functions in one line and advances a `pos` cursor; cross-version compatibility comes from passing `min_cluster_version`.

**5.4 Error codes.** `OB_SUCCESS=0` and every failure is negative; `OB_FAIL(x)` expands to `OB_SUCCESS != (ret = x)`. Codes are generated from `src/share/ob_errno.def` and are grouped: `OB_ERR_*` (user visible) versus storage codes such as `OB_EAGAIN` and `OB_TRY_LOCK_ROW_CONFLICT`. Retryable errors must be handled explicitly, never swallowed as ordinary failures.

**5.5 Concurrency primitives.** `ObLatch` (`deps/oblib/src/lib/lock/ob_latch.h`) supports a `TRY` mode and deadlock detection; lock-free reads rely on `ObRetireStation` for reclamation; transaction conflicts use row locks plus the `ObMvccEngine` wait queue; DDL uses `src/storage/tablelock/`. Every wait is registered as a wait event, which is also your lever when debugging production.

**5.6 Iterator layering.** Reads from storage to SQL come in three stages, each exposing only `init` plus `get_next_row`:

```text
ObIStoreRowIterator   src/storage/access/ob_store_row_iterator.h
 └ ObMultipleMerge    ob_multiple_merge.h        merges MemTable + SSTable
    └ ObTableScanIterator  ob_table_scan_iterator.h   the table scan SQL sees
       └ ObTableScanOp src/sql/engine/table/ob_table_scan_op.h
```

`ObMultipleMerge` absorbs the difference between MemTable and SSTable, which makes this the cheapest abstraction to learn the storage path through.

## 6. Debugging Techniques

**6.1 Logging.** `LOG_WARN` / `LOG_TRACE` and friends take `K(obj)` and `KP(ptr)`; the level is controlled by the `syslog_level` parameter. Output defaults to `observer.log`, with `election.log` (election) and `rootservice.log` (RS) alongside. Use `LOG_TRACE` on hot paths - the macro short-circuits through `OB_LOG_NEED_TO_PRINT`.

**6.2 Useful gdb breakpoints:**

```gdb
b oceanbase::observer::ObServer::init      # process lifecycle
b oceanbase::sql::ObSql::stmt_query        # start of the whole SQL path
b oceanbase::sql::ObSql::generate_plan
b oceanbase::sql::ObTransformerImpl::transform
b oceanbase::sql::ObOptimizer::optimize
b oceanbase::sql::ObCodeGenerator::generate
b oceanbase::storage::ObMemtable::set      # storage write path
b oceanbase::storage::ObMvccEngine::lock
b oceanbase::palf::PalfHandleImpl::append  # log and consensus
```

A helper makes printing `ObString` much easier:

```gdb
define pstr
  set $s = (oceanbase::common::ObString*)$arg0
  printf "%.*s\n", $s->length(), $s->ptr()
end
```

**6.3 Inspecting internal state: virtual tables.** Runtime snapshots live almost entirely in `__all_virtual_*` tables (implemented under `src/observer/virtual_table/`, base class `src/share/ob_virtual_table_iterator.h`).

| What you want | What to query |
|---------------|---------------|
| Tablet distribution and state | `__all_virtual_tablet_info` |
| MemTable memory usage | `__all_virtual_memstore_info` |
| Compaction progress | `__all_virtual_tablet_compaction_progress` |
| Memory breakdown | `__all_virtual_memory_info` (by label and tenant) |
| Transaction data | `__all_virtual_tx_data` |
| Per-SQL execution stats | `v$ob_sql_audit` / `gv$ob_sql_audit`; see `src/observer/virtual_table/ob_gv_sql_audit.cpp` and `src/observer/mysql/ob_mysql_request_manager.h` |
| Plan cache | `__all_virtual_plan_cache_stat` |
| Operator-level instrumentation | `src/sql/monitor/ob_exec_stat.h`, `ob_plan_info_manager.h` |

Debugging flow: find the slow SQL and its `plan_id` in `sql_audit`, look at the plan with `EXPLAIN`, then go back to `src/sql/monitor/ob_sql_plan.h` to see how operator timings are collected.

**6.4 Single-node observation.** Deploy one observer locally (`tools/deploy/obd.sh`), then:

```sql
alter system set enable_sql_audit = true;
select * from oceanbase.gv$ob_sql_audit
 where query_sql like '%your table%' order by request_time desc limit 1 \G
select * from oceanbase.__all_virtual_tablet_info where tablet_id = 200001;
```

**6.5 Dump the on-disk structures directly.** `./ob_admin dumpsst -f <sstable path> -a dump_macro`, implemented in `tools/ob_admin/dumpsst/ob_admin_dumpsst_executor.cpp`. When learning the storage format this beats reading code by a wide margin.

## 7. Core File Index

| File | Priority | Content |
|------|:---:|---------|
| `src/observer/main.cpp` | ★★★ | Process entry |
| `src/observer/ob_server.h` | ★★★ | `ObServer::init/start/stop` |
| `src/storage/memtable/ob_memtable.h` | ★★★ | Main MemTable read/write path |
| `src/storage/memtable/mvcc/ob_mvcc_row.h` | ★★★ | Multi-version row structure |
| `src/storage/blocksstable/ob_sstable.h` | ★★★ | SSTable structure |
| `src/storage/ls/ob_ls.h` | ★★★ | Log stream (the key 4.x abstraction) |
| `src/storage/tx_storage/ob_ls_service.h` | ★★★ | LS service (replaces partition service) |
| `src/storage/tablet/ob_tablet.h` | ★★★ | Tablet |
| `src/storage/tx/ob_trans_service.h` | ★★★ | Transaction facade |
| `src/storage/tx/ob_trans_part_ctx.h` | ★★★ | Transaction context and 2PC |
| `src/storage/tx/ob_gts_source.h` | ★★★ | GTS client |
| `src/logservice/palf/palf_env.h` | ★★★ | PALF container |
| `src/logservice/palf/palf_handle_impl.h` | ★★★ | Paxos log replication |
| `src/sql/ob_sql.cpp` | ★★★ | The full SQL pipeline |
| `src/sql/resolver/ob_resolver.h` | ★★★ | Semantic analysis |
| `src/sql/rewrite/ob_transformer_impl.h` | ★★★ | Rewrite rule pipeline |
| `src/sql/optimizer/ob_optimizer.h` | ★★★ | Logical plan and costing |
| `src/sql/code_generator/ob_code_generator.h` | ★★☆ | Physical plan generation |
| `src/sql/engine/ob_operator.h` | ★★★ | Operator base class |
| `src/sql/das/ob_data_access_service.h` | ★★☆ | DAS facade |
| `src/rootserver/ob_root_service.h` | ★★★ | RootService entry |
| `src/rootserver/ob_ddl_service.h` | ★★★ | DDL service |
| `src/share/location_cache/ob_location_service.h` | ★★★ | Partition location cache |
| `deps/oblib/src/lib/allocator/page_arena.h` | ★★★ | `ObArenaAllocator` |
| `deps/oblib/src/lib/utility/ob_unify_serialize.h` | ★★☆ | Serialization macros |
| `deps/oblib/src/common/object/ob_object.h` | ★★★ | `ObObj` |

## 8. Version Notes: 3.x to 4.x

This guide is organized around **4.3.5 LTS**. If you are on 3.1.x, these mappings matter:

| Topic | 3.x | 4.x |
|-------|-----|-----|
| Data unit | Partition `ObPartition` plus `ObPartitionService` | **Log stream `ObLS`** plus `ObLSService`, with data living in `ObTablet` |
| Log and consensus | Two top-level directories, `src/clog/` and `src/election/` | Merged into `src/logservice/`: PALF (`palf/`) and election (`palf/election/`) |
| Foundation library | Historically separate `src/common` and `src/lib` directories | Unified under `deps/oblib/src` (`common` / `lib` / `rpc`) |
| SSTable | minor/major merge products managed per partition | Tablet holds `ObTabletTableStore`; multiple SSTables carry medium levels |
| Transaction state | Mostly resident in the in-memory transaction context | Externalized into the **transaction data table** (`src/storage/tx_table/ob_tx_data_table.h`) |
| Storage access | Scattered inside physical operators | Extracted into **DAS** (`src/sql/das/`) with unified iterators |
| DDL | Advanced synchronously inside RS | **DDL as a task** (`src/rootserver/ddl_task/`), reentrant and replayable |

> master (5.x) largely continues the 4.x layout and adds modules such as `src/sql/hybrid_search/` and `src/storage/fts/` (full-text search). The paths in this guide remain valid.

## 9. Final Advice

1. **Do not read files front to back.** Follow the request path from Chapter 2 and chase one line at a time.
2. **Get it running before you read.** Single-node observer + gdb + `sql_audit` is an order of magnitude more efficient than static reading.
3. **Use unit tests as documentation.** `unittest/storage/` and `unittest/sql/` contain plenty of minimal runnable examples.
4. **Draw three diagrams**: the containment of LS/Tablet/SSTable, the PALF replication timeline, and the five-stage SQL pipeline.
5. **Keep three version numbers apart**: `trans_version` (MVCC visibility), `LSN` (log position) and `SCN` (commit order).

OceanBase is an order of magnitude larger than Nginx, yet it layers more cleanly than you would expect: storage is "tables plus iterators", transactions are "contexts plus state machines", and SQL is a five-stage pipeline. Get those three trunks right and the rest is branches.
