# Development Guide

## Environment Prerequisites

- **Go version**: 1.24+
- **FUSE implementation**:
  - **macOS**: [macFUSE](https://osxfuse.github.io/)
  - **Linux**: `fuse3` (`apt install fuse3` on Debian/Ubuntu, `dnf install fuse3` on Fedora)
- **Git**: Installed and available in PATH.

## Build and Install

Install the CLI:
```bash
go install github.com/cloudflare/artifact-fs/cmd/artifact-fs@latest
```

Or build it locally for development:
```bash
go build -o artifact-fs ./cmd/artifact-fs
```

## Running Tests

CI runs `go build ./cmd/artifact-fs`, then `go vet ./...`, then `go test ./...`. Follow that exact order for non-trivial changes.

- **Unit tests**: `go test ./...`
- **Run one package**: `go test ./internal/<pkg>`
- **Run one test**: `go test -run TestName ./internal/<pkg>`

### End-to-End Tests (FUSE)

End-to-end tests mount a git repo via FUSE and exercise filesystem + git operations (including commit and overlay reconciliation). They require a FUSE implementation (macFUSE on macOS, `fuse3` on Linux) and are off by default.

```bash
# E2E tests default to a local bare repo (no network)
AFS_RUN_E2E_TESTS=1 go test -v -run TestE2E -count=1 -timeout 10m .

# Run against a specific remote repo
AFS_RUN_E2E_TESTS=1 AFS_E2E_REPO=https://github.com/cloudflare/workers-sdk.git go test -v -run TestE2E -count=1 -timeout 10m .
```

### Benchmarks

Benchmarks are opt-in and separate:
```bash
# Core Benchmarks
AFS_RUN_BENCH=1 go test -run TestBenchRepos -v .

# E2E Benchmarks
AFS_RUN_E2E_BENCH=1 go test -run TestE2EBenchmarkRepos -v .
```

## Runtime and State Quirks

- `ARTIFACT_FS_ROOT` is the state root (`~/.local/share/artifact-fs` on macOS, `/var/lib/artifact-fs` on Linux).
- `--mount-root` is where FUSE will mount the repo (`/tmp/myrepo`).
- `add-repo` command is one-shot: registers the repo, performs blobless clone, builds initial snapshot, then exits. It does not start FUSE.
- `daemon` command is long-running: mounts registered repos and starts background goroutines (watcher, refresh loop, hydrators).

## Code Constraints and Conventions

When making changes to the codebase, strictly adhere to the following rules:
- **Credentials**: Must never appear in git CLI arguments. Use the env-based credential helper path in `internal/gitstore/gitstore.go` and `auth.RedactString`.
- **Binary Safety**: Blob content must stay binary-safe. Do not convert blob bytes to `string`. `BlobToCache` streams output to disk.
- **Git `cat-file` Flags**: Keep `GIT_NO_LAZY_FETCH=1` on `git cat-file --batch-check` in `batchResolveSizes`. This prevents network round-trips.
- **Path Normalization**: `model.CleanPath()` is the *only* path-normalization function. Do not add local wrappers.
- **Interfaces**: Do not reintroduce subset interfaces around snapshot, overlay, hydrator, or gitstore access. Use the canonical `model.*` interfaces.
- **`git clone` Behavior**: `git.CloneBlobless` populates the git index with `read-tree HEAD`. Be careful about extra index resets that can discard staged state.
- **FUSE `Readdir()`**: `Readdir()` stays thin; merged directory logic belongs in `ReaddirTyped()`.
- **Overlay Deletes**: The overlay stores deletes as SQLite entries with `kind='delete'`; there is no on-disk whiteout file layer.

## Contributing

1. Run `go build`, `go vet`, and `go test` before submitting changes.
2. Provide clear PR descriptions, including why the change should be upstreamed.
3. Open an issue describing bugs or proposals first.
4. Self-review your code. Automated or low-effort submissions without tests may be rejected.
