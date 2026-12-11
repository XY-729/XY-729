<div align="center">

<p><b>English</b> | <a href="./README_zh.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/hero-light.svg">
  <img alt="Yuan Xi (XY-729) · NJUPT CS · C++ Systems × Modern Frontend × AI Tooling" src="./assets/showcase/hero-light.svg" width="100%">
</picture>

<br>

<a href="https://xy-729.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/portal-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/portal-banner-light.svg">
    <img alt="Visit interactive portfolio xy-729.github.io" src="./assets/showcase/portal-banner-light.svg" width="100%">
  </picture>
</a>

</div>

---

## About

Hi, I'm **Yuan Xi (`XY-729`)**, a Computer Science and Technology undergraduate at Nanjing University of Posts and Telecommunications (NJUPT). I focus on building reliable **low-level systems** (network concurrency, persistent storage, and Linux kernel sandboxes) while crafting intuitive developer tools with **modern frontend engineering**.

- **C++ Systems & Network Infrastructure**: Hands-on work in Linux I/O multiplexing (`epoll`), async thread-pool backpressure, striped-lock concurrency control, streaming reverse proxies, and 4-layer Linux kernel sandboxing (`namespace` / `cgroup v2` / `seccomp` / `pivot_root`).
- **Full-Stack & Desktop Engineering**: Complex workspace state orchestration, recursive split-screen layouts, Web Worker off-main-thread graph layout, and cross-platform packaging (Electron + Capacitor).
- **Evidence-Driven Engineering**: Validating systems with reproducible benchmarks, kernel/runtime metrics (`cgroup memory.events`, Prometheus), and build-time UI surface audits.

---

## Engineering Stack

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/stack-bento-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/stack-bento-light.svg">
  <img alt="Engineering Stack Matrix" src="./assets/showcase/stack-bento-light.svg" width="100%">
</picture>
</div>

---

## Featured Systems

### 01 · CodeCourse — Local-First AI Workspace for Source Reading & Continuous Learning

<a href="https://github.com/XY-729/CodeCourse">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-codecourse-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-codecourse-light.svg">
    <img alt="CodeCourse overview card" src="./assets/showcase/card-codecourse-light.svg" width="100%">
  </picture>
</a>

> **Overview**: Addresses the friction of reading large open-source repositories—hard-to-find entry points, broken context when copy-pasting snippets, and scattered Q&A notes—by combining **repository scanning, recursive split-screen reading, structured course generation, streaming follow-ups, and an interactive knowledge graph** inside one local-first workspace for Windows and Android.

- **29 Validated UI Surfaces & Recursive Split Workspace**: Decouples business controllers from JSX views via a typed `AppViewModel`, enforcing build-time validation across **29** desktop/mobile views and states registered in `ui-surfaces.json`; combines **Monaco Editor + dynamic term-linked Markdown courseware** with VS Code-style recursive horizontal/vertical splits, scroll/line restoration, **8 right-click mouse gestures**, and a `Ctrl+K` command palette.
- **Off-Main-Thread Knowledge Graph & Non-Blocking Q&A Scheduling**: Builds interactive parent-child explanation chains and knowledge graphs with **Cytoscape.js**, offloading force-directed layout physics to a **Web Worker**; streams answer text in real time while executing term extraction and learner-profile updates asynchronously via persistent background jobs (up to **2** concurrent jobs per project across sessions, strictly serialized within a session).
- **Dual-Engine Local RAG & Compact Knowledge-Tree Context**: Combines **SQLite FTS5** full-text search with **Tree-sitter** (`codebase-memory-mcp`) AST structure graphs to extract symbol definitions, call chains, and imports with exact source line jumps (automatic fallback to FTS when the structural engine is unavailable); compresses knowledge trees via stable short IDs and default-field omission, with checkpointed parallel chapter generation.
- **Zero-Setup Cross-Platform Packaging (`v0.4.11`)**: Bundles FastAPI, minimal Git, and the structural indexing engine into Windows installer/portable builds via Electron + PyInstaller, and builds signed Android APKs with custom Capacitor native plugins.

`React` `TypeScript` `Vite` `Monaco Editor` `Cytoscape.js` `FastAPI` `SQLite FTS5` `Tree-sitter` `Electron` `Capacitor`

🔗 **[Repository](https://github.com/XY-729/CodeCourse)** · **[Latest Release (v0.4.11)](https://github.com/XY-729/CodeCourse/releases/latest)** · **[UI Architecture Guide](https://github.com/XY-729/CodeCourse/blob/main/frontend/UI_GUIDE.md)** · **[Local Search Service](https://github.com/XY-729/CodeCourse/blob/main/backend/app/services/index_service.py)** · **[Knowledge Graph View](https://github.com/XY-729/CodeCourse/tree/main/frontend/src/features/knowledge)**

<br>

### 02 · cpp-kv-workbench (KVBench) — Async-Decoupled C++17 Persistent Key-Value Server

<a href="https://github.com/XY-729/cpp-kv-workbench">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-kvbench-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-kvbench-light.svg">
    <img alt="cpp-kv-workbench overview card" src="./assets/showcase/card-kvbench-light.svg" width="100%">
  </picture>
</a>

> **Overview**: A single-node **C++17 persistent KV storage server** supporting both Linux (Muduo) and Windows (Winsock/`select`) network adapters, implementing RESP protocol pipelining, async storage thread-pool dispatch, atomic counters, overload backpressure, and reproducible benchmarks.

- **Decoupled I/O Event Loop & Storage Thread Pool (99.7% PING P99 Reduction Under Slow Disk)**: Keeps the network thread as the sole mutator of connection state and buffers, returning worker results via Linux `EventLoop::queueInLoop` or a Windows callback inbox + UDP wakeup; under **80ms** injected write latency, independent `PING` **P99 latency dropped from 89.56–95.45ms to 0.285–0.551ms**.
- **Per-Connection Pipeline Ordering & 256-Way Striped Locks**: Caps each connection at **1** in-flight storage task to guarantee strict per-connection `SET -> GET -> DEL` ordering across worker threads; uses **256 striped locks** to serialize 64-bit `INCR / DECR / INCRBY` read-modify-write operations with `SET / DEL`, verified across **100-command** pipelines and **800** concurrent same-key increments.
- **Dual-Dimension Backpressure & Lifecycle Guards**: Bounds queued tasks (default **128**) and queued payload bytes (default **8 MiB**), returning `BUSY` before execution with zero storage side effects; enforces **32** max connections, **1 MiB** max frame size, and **2 MiB** per-connection buffers, skipping disconnected tasks via weak references with draining graceful shutdown.
- **LevelDB `sync=true` Persistence Benchmarks**: Implements **10** core RESP commands (including live `INFO` metrics). Across **240,000** closed-loop requests (3 runs × 80,000; 8 concurrent clients, 4 workers, 80% GET / 20% SET, `sync=true`), achieved **19,208–19,794 ops/s** with **0.25ms** overall P50, **0.72ms** GET P99, **1.46ms** SET P99, **0 errors**, and **0 rejections**.

`C++17` `LevelDB` `Muduo` `Winsock` `RESP Protocol` `Thread Pool` `CMake / CTest` `ASan / UBSan`

🔗 **[Repository](https://github.com/XY-729/cpp-kv-workbench)** · **[Async Storage Design](https://github.com/XY-729/cpp-kv-workbench/blob/main/docs/async-storage.md)** · **[Benchmarks & Raw Data](https://github.com/XY-729/cpp-kv-workbench/blob/main/docs/benchmarks.md)**

<br>

### 03 · mikuOJ — Multi-Language Competitive Programming Judge with 4-Layer Linux Kernel Sandboxing

<a href="https://github.com/XY-729/mikuOJ">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-mikuoj-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-mikuoj-light.svg">
    <img alt="mikuOJ overview card" src="./assets/showcase/card-mikuoj-light.svg" width="100%">
  </picture>
</a>

> **Overview**: A single-machine multi-language competitive-programming judge pipeline (collaborative NJUPT-SAST project; contributed to sandbox core refactoring, removal of unsafe backends, and public sandbox/compiler API test delivery) enforcing kernel-level defense-in-depth to compile and run untrusted code safely on Linux.

- **4-Layer Kernel Isolation & Fail-Closed Enforcement**: Isolates processes using `clone(NEWNS | NEWPID | NEWNET | NEWIPC | NEWUTS)` with an empty network stack, constructs a minimal rootfs via `tmpfs + read-only bind(nosuid/nodev/noexec) + pivot_root`, enforces hard `cgroup v2` limits (`memory.max / pids.max / cpu`), drops privileges via `setresuid(nobody)`, and rejects non-isolated backends in production.
- **Race-Free Barrier-Pipe Child Lifecycle**: Synchronizes parent and child via barrier pipes—opening `stdio` on the host side to prevent fd spoofing, pausing the child after `pivot_root` until the parent attaches it to `cgroup v2`, then dropping privileges and installing **`seccomp` as the final step before `execve`**, leaving zero escape window for child process trees.
- **6 Languages × 4 Name-Resolved Seccomp Profiles**: Compiles and evaluates **C / C++ / Python3 / Java / Go / Rust**; provides **Strict / Standard / Extended / JVM** default-deny profiles resolved dynamically via `seccomp_syscall_resolve_name` for portable `x86_64` and `aarch64` support.
- **9-Verdict Priority Aggregation & Dual Comparators**: Evaluates **9** verdicts (`AC / WA / TLE / MLE / OLE / RE / SV (SIGSYS) / CE / SE`) under strict priority (`SE > CE > ... > AC`), with both whitespace-normalized `exact` matching and token-wise `floating` tolerance comparison, producing structured JSON reports and `cpptrace` stack traces.

`C++20` `Linux Namespace` `cgroup v2` `libseccomp` `pivot_root` `GoogleTest` `spdlog` `cpptrace`

🔗 **[Fork](https://github.com/XY-729/mikuOJ)** · **[Upstream Organization (NJUPT-SAST-CXX)](https://github.com/NJUPT-SAST-CXX/mikuOJ)** · **[Sandbox Architecture](https://github.com/XY-729/mikuOJ/blob/master/docs/ARCHITECTURE.md)**

<br>

### 04 · cpp-proxy — C++17 Streaming LLM Gateway & Multi-Backend Reverse Proxy

<a href="https://github.com/XY-729/cpp-proxy">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-proxy-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-proxy-light.svg">
    <img alt="cpp-proxy overview card" src="./assets/showcase/card-proxy-light.svg" width="100%">
  </picture>
</a>

> **Overview**: A **C++17 HTTP/1.1 reverse proxy and streaming AI inference gateway** built on Linux POSIX sockets and `libcurl`, forwarding local `/v1/chat/completions` traffic to DeepSeek over HTTPS alongside round-robin multi-backend failover and reproducible concurrency benchmarks.

- **Zero-Buffer Chunked SSE Streaming**: Uses a custom `ClientResponse` callback state machine to emit `Transfer-Encoding: chunked` headers on the first upstream byte and stream `text/event-stream` chunks immediately; omits the `0\r\n\r\n` terminator on mid-stream upstream failures so clients reliably detect truncated streams.
- **Multi-Threaded Concurrency Acceleration (4.0× Throughput, -74.8% P95 Latency)**: Uses RAII `unique_fd` wrappers and a fixed worker pool; with 8 concurrent clients and 50ms backend latency, 4 workers scale throughput from **19.58 req/s to 77.87 req/s (4.0×)** and cut **P95 latency from 409.04ms to 102.98ms**. Includes a standalone level-triggered `epoll` server example (`epoll_health`).
- **Pre-Write Failover & Timeout Guardrails**: Round-robin `/proxy` forwarding retries healthy backends only before any response byte is written to the client; enforces **3s** header/body read timeouts (**64 KiB** body cap), **5s** upstream connect timeout, **180s** streaming timeout, strict TLS certificate/hostname verification (`VERIFYHOST=2`), and API key validation.
- **Prometheus Metrics & Signal-Driven Graceful Shutdown**: Exposes **5** routes including `/health`, `/backend-check`, and `/metrics` (Prometheus text format covering connections, timeouts, backend attempts, `502` counts, in-flight requests, duration, and TTFT), draining active SSE streams cleanly on `SIGTERM / SIGINT`.

`C++17` `Linux Socket` `epoll` `libcurl / OpenSSL` `Chunked SSE` `Prometheus Metrics` `CMake`

🔗 **[Repository](https://github.com/XY-729/cpp-proxy)** · **[DeepSeek Streaming Forwarder](https://github.com/XY-729/cpp-proxy/blob/main/src/deepseek.cpp)** · **[epoll State Machine](https://github.com/XY-729/cpp-proxy/blob/main/src/epoll_health.cpp)** · **[Concurrency Benchmark](https://github.com/XY-729/cpp-proxy/blob/main/tests/benchmark.py)**

---

## More Projects

| Project | Focus & Core Implementation | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **[CPPJUDGE](https://github.com/XY-729/CPPJUDGE)** | Standalone Linux C++ judge core integrating `nsjail + cgroup v2 + seccomp`, using `memory.events` `oom_kill` deltas to separate MLE from RE with Schema v1 structured logs. | `C++17` `nsjail` `cgroup v2` `seccomp` | [Source](https://github.com/XY-729/CPPJUDGE) · [Security Matrix](https://github.com/XY-729/CPPJUDGE/blob/master/docs/security-test-matrix.md) |
| **[bookloop-market](https://github.com/XY-729/bookloop-market)** | Full-stack used-textbook marketplace with a native WeChat Mini Program, Vue 3 admin dashboard, and NestJS transaction API covering listing, moderation, checkout, chat, delivery, and refunds. | `TypeScript` `Vue 3` `NestJS` `Prisma` | [Source](https://github.com/XY-729/bookloop-market) · [Live Demo](https://xy-729.github.io/bookloop-market/) |
| **[JSON](https://github.com/XY-729/JSON)** | Lightweight C++ JSON parser built from scratch with nested object/array parsing, JSON Pointer queries, iterator traversal, and schema/rule validation. | `C++` `Parser` `JSON Pointer` | [Source](https://github.com/XY-729/JSON) |
| **[deskpet](https://github.com/XY-729/deskpet)** | Stateful Qt Widgets desktop pet supporting click/idle frame animations, hot-swappable GIF skins, window scaling, and persistent local settings. | `C++` `Qt Widgets` `Desktop` | [Source](https://github.com/XY-729/deskpet) |

---

<div align="center">
  <sub>🌐 Visit <a href="https://xy-729.github.io"><b>xy-729.github.io</b></a> for the interactive project showcase, or connect via GitHub Issues / PRs.</sub>
</div>
