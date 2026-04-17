# 系统架构

ArtifactFS 的运行被严格划分为两个不同的阶段：一次性执行的**部署阶段**（`add-repo` 命令），负责快速对仓库进行无 Blob 克隆；以及长期驻留的**守护进程阶段**（`daemon` 命令），通过 FUSE 挂载仓库并接管所有的文件系统操作服务。

## 架构概览图
```mermaid
graph TD
    RemoteRepo((远程仓库))

    subgraph 守护进程
        GitStore[GitStore (Git库封装)]
        Snapshot[(Snapshot 快照)]
        BlobCache[(Blob 缓存)]
        Resolver[Resolver (视图解析器)]
        Hydrator[Hydrator (数据拉取器)]
        Engine[Engine (FUSE引擎)]
        Overlay[(Overlay 覆盖层)]
        FUSELayer[FUSE 底层]
        Watcher[Watcher (监听器)]
    end

    RemoteRepo -- "克隆/拉取" --> GitStore
    GitStore -- "ls-tree / batch-check" --> Snapshot
    GitStore -- "cat-file --batch" --> BlobCache
    Hydrator -- "预取" --> BlobCache
    Hydrator -- "水合 (Hydrate)" --> Resolver
    Snapshot -- "基础节点 (base_nodes)" --> Resolver
    Overlay -- "元数据 + upper/ 目录" --> Resolver
    Resolver -- "合并视图" --> Engine
    Engine -- "读取/写入/创建/删除" --> FUSELayer
    FUSELayer -- "挂载点" --> MountPoint(/tmp/myrepo)
    Watcher -- "HEAD 轮询" --> GitStore
    Watcher -- "重新索引/数据协调" --> Snapshot
```

## 数据流向与生命周期

1. **克隆 (Clone)**：`add-repo` 执行 `git clone --filter=blob:none` 进行无 Blob 克隆。这一步只提取提交对象、树对象和引用信息，不下载任何实际的文件内容。
2. **索引 (Index)**：通过 `git ls-tree -r -t -z HEAD` 枚举文件树中的每一个路径。文件大小通过 `git cat-file --batch-check` 在本地解析，此时强制附加 `GIT_NO_LAZY_FETCH=1` 标志以避免意外触发网络回源。索引结果作为新的一代 (generation) 被批量插入至 SQLite 存储的 `base_nodes` 表。
3. **挂载 (Mount)**：FUSE 驱动层将文件树立即暴露给操作系统。一个合成的 `.git` 文件会指向真实的 `.git` 目录，确保在挂载点内部仍可正常使用所有 Git 命令。
4. **读取 (Read)**：`Resolver`（解析器）将底层快照与顶层覆盖层（本地写入数据）合并。当读取基础文件时，读取操作将挂起，直到 `Hydrator` 模块通过持久化的 `git cat-file --batch` 进程拉取到相应的 Blob，并将其数据流式写入缓存。
5. **写入 (Write)**：`Engine`（引擎）利用写时复制技术将基础文件提升到覆盖层（先拉取 Blob，后将其复制到 `upper/` 目录）。随后的读取请求都将直接命中覆盖层。文件删除操作则被记录为白化 (Whiteout)——即在 SQLite 数据库中生成 `kind='delete'` 的条目。
6. **后台监听 (Background Watch)**：`Watcher` 模块每隔 500 毫秒轮询一次 `HEAD` 或引用的变更。当 `HEAD` 发生变动（例如：执行了提交、切换分支、执行 Fetch）时，守护进程会重新索引整个文件树，发布新的快照世代，协调废弃的覆盖层记录，并刷新 Git 索引。

## 核心战术模块

- **`internal/daemon`**：负责调度整个仓库的生命周期，管理 FUSE 的挂载流程、刷新循环和监听器的回调。
- **`internal/fusefs`**：FUSE 协议适配器，负责 inode 节点管理与系统调用分发。其中封装了 `Resolver`（合并基础视图与覆盖视图）和 `Engine`（处理读写和写时复制逻辑）。
- **`internal/gitstore`**：Git CLI 命令的底层封装层，管理 Clone、Fetch、`ls-tree` 以及供 `cat-file` 使用的批处理池。此处包含了许多严苛的性能和安全约束。
- **`internal/snapshot`**：负责管理基础文件树（快照）的 SQLite 持久化存储，以 `(generation, path)` 建立索引。
- **`internal/overlay`**：可读写的顶层文件系统。它的状态由两部分构成：基于 SQLite 的元数据记录（包含文件白化状态），以及用于存储被修改文件真实数据的 `upper/` 物理目录。
- **`internal/hydrator`**：按需下载 Blob 对象的优先级队列，附带等待者去重机制。内部工作进程能够安全地将下载流写入 Blob 缓存。
- **`internal/watcher`**：以 500ms 的频率，基于 Git 目录的时间戳变动轮询 `HEAD`、`index` 与引用的状态。
- **`internal/registry`**：用于持久化保存已注册仓库配置的 SQLite 存储模块。
- **`internal/model`**：提供贯穿全库的标准接口抽象（如 `GitStore`, `SnapshotStore`, `OverlayStore`, `Hydrator`），以此来强制维护模块的结构完整性。

## 绝对执行准则 (Critical Invariants)

1. **凭证隔离**：绝对禁止任何认证凭证暴露于 Git CLI 的启动参数中。强制使用基于环境变量的凭证辅助工具以及 `auth.RedactString` 对输出进行脱敏。
2. **二进制安全**：从 Git 拉取的 Blob 字节流必须直接写入磁盘（由 `BlobToCache` 执行），严禁在内存中将其转换为字符串处理，以确保数据完整性。
3. **网络回源阻断**：在执行 `batchResolveSizes` 解析文件大小时，必须严格附带 `GIT_NO_LAZY_FETCH=1` 环境变量。若缺失该约束，`git cat-file --batch-check` 操作将不可控地触发网络请求。
4. **覆盖层完整性**：文件删除行为仅以 SQLite 数据库条目（`kind='delete'`）的形式存在，系统不使用独立的磁盘级白化标记文件。
