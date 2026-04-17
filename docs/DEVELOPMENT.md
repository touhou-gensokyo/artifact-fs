# 开发与作战指南

## 基础环境配置

- **Go 语言环境**：要求 1.24 或更高版本。
- **FUSE 底层实现**：
  - **macOS 系统**：需部署 [macFUSE](https://osxfuse.github.io/)
  - **Linux 系统**：需部署 `fuse3`（Debian/Ubuntu 运行 `apt install fuse3`，Fedora 运行 `dnf install fuse3`）
- **Git 工具链**：必须安装并配置于系统 PATH 中。

## 构建与部署指令

在系统级别安装命令行终端：
```bash
go install github.com/cloudflare/artifact-fs/cmd/artifact-fs@latest
```

或在本地目录执行源码级构建：
```bash
go build -o artifact-fs ./cmd/artifact-fs
```

## 测试协议

持续集成 (CI) 将依次执行以下指令：`go build ./cmd/artifact-fs` -> `go vet ./...` -> `go test ./...`。对代码库进行任何战术修改后，必须严格按照此顺序进行本地验证。

- **全量单元测试**：`go test ./...`
- **针对单模块测试**：`go test ./internal/<pkg>`
- **执行单项测试**：`go test -run TestName ./internal/<pkg>`

### 端到端 (E2E) 测试（基于 FUSE 挂载）

E2E 测试通过 FUSE 实际挂载 Git 仓库，并全面检验文件系统及 Git 操作（涵盖 Commit 和 Overlay 数据协调逻辑）。此类测试默认关闭，且必须存在 FUSE 环境方可执行。

```bash
# 默认使用本地生成的裸仓库（无需网络访问）
AFS_RUN_E2E_TESTS=1 go test -v -run TestE2E -count=1 -timeout 10m .

# 指定远端仓库进行测试
AFS_RUN_E2E_TESTS=1 AFS_E2E_REPO=https://github.com/cloudflare/workers-sdk.git go test -v -run TestE2E -count=1 -timeout 10m .
```

### 性能基准测试 (Benchmarks)

基准测试需主动触发：
```bash
# 核心组件基准测试
AFS_RUN_BENCH=1 go test -run TestBenchRepos -v .

# 端到端性能基准测试
AFS_RUN_E2E_BENCH=1 go test -run TestE2EBenchmarkRepos -v .
```

## 运行期环境与状态特性

- `ARTIFACT_FS_ROOT` 指定了系统的持久化状态根目录（macOS 下通常为 `~/.local/share/artifact-fs`，Linux 下为 `/var/lib/artifact-fs`）。
- `--mount-root` 指定 FUSE 实际挂载的目标点（例如 `/tmp/myrepo`）。
- `add-repo` 为一次性任务指令：完成仓库注册、执行无 Blob 克隆、构建初始快照，随后进程退出，**不负责挂载 FUSE**。
- `daemon` 为长驻留任务指令：挂载已注册的仓库，并拉起所有的后台协程（监听器、刷新循环、数据拉取器等）。

## 核心代码与提交约束

机体在执行任何代码重构或修复任务时，必须严格遵循以下硬性协议：

1. **凭证安全性**：任何 Auth Token 或凭证均不可作为 Git CLI 的参数传入。应统一使用 `internal/gitstore/gitstore.go` 中基于环境变量的辅助工具，并通过 `auth.RedactString` 防止日志泄漏。
2. **二进制隔离机制**：Blob 数据必须保持二进制原始格式。禁止将 Blob 字节流直接转换为 `string`。`BlobToCache` 的工作机制是流式写入磁盘，请勿破坏此链路。
3. **网络回源阻断**：在 `batchResolveSizes` 函数的 `git cat-file --batch-check` 操作中，必须保留 `GIT_NO_LAZY_FETCH=1` 标识，严禁发生未经预期的网络延迟。
4. **路径正规化**：`model.CleanPath()` 是唯一被允许使用的路径格式化函数，严禁在局部模块中实现私有封装。
5. **接口规范**：严禁针对 Snapshot, Overlay, Hydrator, 或 Gitstore 模块创建子集接口，一律使用标准的 `model.*` 统一接口。
6. **Git 克隆副作用**：请注意，`git.CloneBlobless` 已在底层通过 `read-tree HEAD` 填充了 Git Index。避免执行多余的 Index 重置操作，以防丢失 Staged 状态。
7. **FUSE 读取**：`Readdir()` 函数必须保持精简。目录合并与状态协调逻辑应统一归置于 `ReaddirTyped()`。
8. **覆盖层数据抹除**：Overlay 系统的文件删除统一记录为 SQLite 中的 `kind='delete'` 状态，不支持且不需要在磁盘层创建实体 Whiteout 标记文件。

执行代码提交前，请务必进行自检（`go test` 与 `go vet`），未附带测试用例或不合规的构建方案将被拒绝合并。
