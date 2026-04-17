# ArtifactFS Project Overview

## Introduction
ArtifactFS is a Git-backed filesystem daemon (FUSE driver) written in Go. It mounts Git repositories as normal working trees locally while avoiding eager blob downloads. It is designed to expose the file tree immediately and hydrate file contents on demand in the background, making it highly suitable for sandboxes, agent toolchains, and CI/CD systems where waiting for a full repository clone is a bottleneck.

ArtifactFS is an optional component of Cloudflare Artifacts.

## Key Features
- **Blobless Clone**: Fetches only commits, trees, and refs initially.
- **On-Demand Hydration**: File tree is visible immediately. Reads block only until the requested blob is fetched. Prioritizes code and manifests over binary files.
- **Writable Overlay**: Supports local filesystem writes (create, modify, delete) using copy-on-write and SQLite-backed whiteouts.
- **Git Compatibility**: A synthesized `.git` file points to the real gitdir, allowing standard `git` commands (e.g., `git status`, `git add`, `git commit`) to work seamlessly inside the FUSE mount.
- **Background Sync**: Polling watcher (500ms) detects HEAD changes to automatically re-index the tree and reconcile stale overlay entries.

## Project Size and Scope
- **Language**: Go (1.24+)
- **Size**: Small/Medium (~8.5k Lines of Code)
- **Primary Dependencies**: 
  - `github.com/jacobsa/fuse` (FUSE implementation)
  - `modernc.org/sqlite` (SQLite database for metadata/overlay)
  - `urfave/cli` (CLI framework)

## Documentation Structure
This documentation collection provides a comprehensive analysis of the ArtifactFS repository:
- [Architecture & Design](ARCHITECTURE.md) - System architecture, data flow, and component relationships.
- [Development Guide](DEVELOPMENT.md) - Setup, testing, and contribution guidelines.
