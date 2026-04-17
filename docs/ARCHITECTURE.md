# System Architecture

ArtifactFS operates in two distinct phases: a one-shot **setup** (`add-repo`) that performs a fast blobless clone of a repo, and a long-running **daemon** that mounts it via FUSE and serves file operations.

## Architecture Diagram
```mermaid
graph TD
    RemoteRepo((Remote Repo))

    subgraph Daemon
        GitStore[GitStore]
        Snapshot[(Snapshot SQLite)]
        BlobCache[(Blob Cache)]
        Resolver[Resolver]
        Hydrator[Hydrator]
        Engine[Engine]
        Overlay[(Overlay SQLite)]
        FUSELayer[FUSE Layer]
        Watcher[Watcher]
    end

    RemoteRepo -- "clone/fetch" --> GitStore
    GitStore -- "ls-tree / batch-check" --> Snapshot
    GitStore -- "cat-file --batch" --> BlobCache
    Hydrator -- "prefetch" --> BlobCache
    Hydrator -- "hydrate" --> Resolver
    Snapshot -- "base_nodes" --> Resolver
    Overlay -- "metadata + upper/" --> Resolver
    Resolver -- "merged view" --> Engine
    Engine -- "read/write/create/rm" --> FUSELayer
    FUSELayer -- "mount point" --> MountPoint(/tmp/myrepo)
    Watcher -- "HEAD poll" --> GitStore
    Watcher -- "re-index/reconcile" --> Snapshot
```

## Data Flow

1. **Clone** – `add-repo` runs `git clone --filter=blob:none` (blobless). Only commits, trees, and refs are fetched. No file content is downloaded.
2. **Index** – `git ls-tree -r -t -z HEAD` enumerates every path in the tree. Sizes are resolved locally via `git cat-file --batch-check` with `GIT_NO_LAZY_FETCH=1` to avoid network round-trips. The result is bulk-inserted into a SQLite `base_nodes` table as a new generation.
3. **Mount** – The FUSE layer exposes the tree immediately. A synthesized `.git` gitfile points at the real gitdir so git commands work inside the mount.
4. **Read** – The `Resolver` merges the snapshot (base tree) with the overlay (local writes). For base files, reads block until the `Hydrator` fetches the blob via a persistent `git cat-file --batch` process and streams it to the blob cache.
5. **Write** – The `Engine` promotes base files to the overlay via copy-on-write (hydrate, then copy to the `upper/` directory). Subsequent reads come from the overlay. Deletes are recorded as whiteouts (in the SQLite store with `kind='delete'`).
6. **Background Watch** – A `Watcher` polls `HEAD`/refs every 500ms. On `HEAD` changes (commit, branch switch, fetch), the daemon re-indexes the tree, publishes a new snapshot generation, reconciles stale overlay entries, and refreshes the git index.

## Core Subsystems

- **`internal/daemon`**: Orchestrates repository lifecycle, FUSE mounting, refresh loop, and watcher callbacks.
- **`internal/fusefs`**: FUSE adapter for inode management and op dispatch. Includes `Resolver` (merged view) and `Engine` (read/write copy-on-write logic).
- **`internal/gitstore`**: Wrapper for Git CLI commands (clone, fetch, `ls-tree`, and `cat-file` batch pool). Sensitive to performance invariants.
- **`internal/snapshot`**: SQLite store for base trees, keyed by `(generation, path)`.
- **`internal/overlay`**: Writable filesystem layer. Persisted in SQLite metadata (including whiteouts) and an `upper/` directory for local file modifications.
- **`internal/hydrator`**: Priority queue for on-demand blob downloading with deduped waiters. Workers stream output securely to the blob cache.
- **`internal/watcher`**: A 500ms polling mechanism for gitdir mtimes (HEAD, index, refs).
- **`internal/registry`**: SQLite-backed configuration persistence for registered repositories.
- **`internal/model`**: Canonical interfaces (`GitStore`, `SnapshotStore`, `OverlayStore`, `Hydrator`) to enforce structural integrity.

## Critical Invariants

1. **Credentials**: Never appear in git CLI arguments. Uses env-based helper and `auth.RedactString`.
2. **Binary Safety**: Blob bytes are streamed to disk and never converted to strings.
3. **Network Prevention**: Size resolution requires `GIT_NO_LAZY_FETCH=1` to prevent `git cat-file --batch-check` from unexpectedly hitting the network.
4. **Overlay Integrity**: Deletes are purely SQLite entries (`kind='delete'`); there is no separate on-disk whiteout marker file layer.
