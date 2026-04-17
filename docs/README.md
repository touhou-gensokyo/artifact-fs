# ArtifactFS 项目概述

## 简介
ArtifactFS 是一个基于 Go 语言编写的 Git 后端文件系统守护进程（FUSE 驱动）。它能够在避免全量 Blob 数据下载的情况下，将 Git 仓库作为常规的本地工作树进行挂载。该系统的设计理念是立即暴露文件树结构，并在后台按需拉取文件内容（Hydration）。这使得它非常适合沙盒、代理工具链以及 CI/CD 系统——在这些场景中，等待全量仓库克隆往往是巨大的性能瓶颈。

ArtifactFS 是 Cloudflare Artifacts 的一个可选组件。

## 核心特性
- **无 Blob 克隆 (Blobless Clone)**：初始阶段仅拉取提交 (commits)、树对象 (trees) 和引用 (refs)，不下载任何文件内容。
- **按需拉取数据 (On-Demand Hydration)**：文件树立即可见。读取操作仅在请求的 blob 数据被拉取时才会阻塞。系统会优先拉取代码和清单文件（如 package.json），而非二进制文件。
- **可写覆盖层 (Writable Overlay)**：支持本地文件系统写入（创建、修改、删除），底层使用写时复制 (copy-on-write) 和基于 SQLite 的白化 (whiteout) 记录机制。
- **Git 兼容性**：挂载点内生成了一个合成的 `.git` 文件并指向真正的 gitdir，允许在 FUSE 挂载内部无缝执行标准的 `git` 命令（例如 `git status`, `git add`, `git commit`）。
- **后台同步 (Background Sync)**：高频轮询侦测器（500ms）实时检测 `HEAD` 更改，从而自动重新索引文件树并协调过期的覆盖层条目。

## 项目规模与范围
- **开发语言**：Go (1.24+)
- **代码规模**：中小型 (~8500 行代码)
- **主要依赖**：
  - `github.com/jacobsa/fuse` (FUSE 底层实现)
  - `modernc.org/sqlite` (用于元数据与覆盖层的 SQLite 数据库)
  - `urfave/cli` (CLI 命令行框架)

## 文档结构
本套档提供了对 ArtifactFS 仓库的深度分析与调研报告：
- [系统架构 (ARCHITECTURE.md)](ARCHITECTURE.md) - 系统架构蓝图、数据流向及核心组件关系。
- [开发指南 (DEVELOPMENT.md)](DEVELOPMENT.md) - 环境配置、测试规范与代码贡献约束。
