<div align="center">

<p><a href="./README.md">English</a> | <b>简体中文</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/hero-light.svg">
  <img alt="XY-729 · NJUPT CS · C++ 系统研发 × 现代前端交互 × AI 学习工具" src="./assets/showcase/hero-light.svg" width="100%">
</picture>

<br>

<a href="https://xy-729.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/portal-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/portal-banner-light.svg">
    <img alt="访问交互式个人主页 xy-729.github.io" src="./assets/showcase/portal-banner-light.svg" width="100%">
  </picture>
</a>

</div>

---

## 关于我 · About

你好，我是 **XY-729**，南京邮电大学（NJUPT）计算机科学与技术专业本科生。我热衷于把**底层系统机制**（网络并发、持久化存储、Linux 内核沙箱）做扎实，同时用**现代前端工程化设计**将复杂工具打磨成直觉、流畅的交互体验。

- **全栈交互与桌面工程**：关注复杂工作区状态编排、递归分屏布局、Web Worker 离屏图计算与跨端交付（Electron + Capacitor）。
- **C++ 系统与网络基础设施**：围绕 I/O 多路复用、异步线程池背压、分段锁并发控制、流式网关透传与 Linux 四层安全隔离持续实践。
- **可验证的工程标准**：坚持用自动化基准压测、真实系统证据（`cgroup memory.events` / Prometheus 指标）与构建期 UI 清单审计保障交付质量。

---

## 技术矩阵 · Engineering Stack

<div align="center">

<p><a href="./README.md">English</a> | <b>简体中文</b></p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/stack-bento-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/stack-bento-light.svg">
  <img alt="技术栈矩阵" src="./assets/showcase/stack-bento-light.svg" width="100%">
</picture>
</div>

---

## 核心代表项目 · Featured Systems

### 01 · CodeCourse — 面向源码理解与持续学习的本地优先 AI 工作区

<a href="https://github.com/XY-729/CodeCourse">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-codecourse-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-codecourse-light.svg">
    <img alt="CodeCourse 项目概览卡片" src="./assets/showcase/card-codecourse-light.svg" width="100%">
  </picture>
</a>

> **功能定位**：解决阅读大型开源仓库时“找不到入口、复制上下文断思路、零散问答难沉淀”的痛点，将**项目扫描、递归分屏阅读、教材化课程生成、流式追问与可视化知识网络**整合进同一本地工作区，支持 Windows 桌面端与 Android 端同步体验。

- **29 组校验视图与递归分屏工作区**：通过类型化 `AppViewModel` 解耦业务控制器与 JSX 视图装配，构建期强制校验 `ui-surfaces.json` 登记的 **29 组**桌面/移动界面及状态；集成 **Monaco 阅读器 + 动态术语 Markdown 课件**，支持 VS Code 式横向/纵向递归拖拽拆分、行号与滚动位置恢复、**8 种右键鼠标手势**与 `Ctrl+K` 全局命令面板。
- **Web Worker 离屏知识图谱与非阻塞问答调度**：基于 **Cytoscape.js** 构建可交互父子解释链与知识网络，将力导向布局与物理模拟放入 **Web Worker** 避免阻塞主线程阅读；回答正文实时流式呈现，术语提取与学习者画像更新异步交由持久化后台任务处理（单项目最多 **2 路**跨会话并发、同会话严格串行）。
- **双引擎本地 RAG 与紧凑知识树压缩**：底层融合 **SQLite FTS5** 全文检索与 **Tree-sitter**（`codebase-memory-mcp`）语法结构图，提取符号定义、调用链与导入关系并精确回跳真实源码行号（结构引擎异常自动回退 FTS）；采用稳定短 ID 与默认字段省略压缩完整知识树上下文，分章并发生成支持检查点续跑与正文/知识清单解耦校验。
- **零环境依赖跨端交付（已迭代至 `v0.4.11`）**：基于 Electron + PyInstaller 内置 FastAPI 后端、精简 Git 与结构索引引擎打包 Windows 安装版/便携版，并通过 Capacitor 自定义原生插件构建 Android 签名 APK。

`React` `TypeScript` `Vite` `Monaco Editor` `Cytoscape.js` `FastAPI` `SQLite FTS5` `Tree-sitter` `Electron` `Capacitor`

🔗 **[仓库主页](https://github.com/XY-729/CodeCourse)** · **[下载最新版 (v0.4.11)](https://github.com/XY-729/CodeCourse/releases/latest)** · **[前端重绘与界面清单架构](https://github.com/XY-729/CodeCourse/blob/main/frontend/UI_GUIDE.md)** · **[本地检索实现](https://github.com/XY-729/CodeCourse/blob/main/backend/app/services/index_service.py)** · **[知识网络视图](https://github.com/XY-729/CodeCourse/tree/main/frontend/src/features/knowledge)**

<br>

### 02 · cpp-kv-workbench (KVBench) — 异步解耦的 C++17 持久化键值服务

<a href="https://github.com/XY-729/cpp-kv-workbench">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-kvbench-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-kvbench-light.svg">
    <img alt="cpp-kv-workbench 项目概览卡片" src="./assets/showcase/card-kvbench-light.svg" width="100%">
  </picture>
</a>

> **功能定位**：跨 Linux（Muduo）与 Windows（Winsock/select）双网络适配器的 **C++17 单机持久化 KV 存储引擎**，实现 RESP 协议流水线解析、异步线程池调度、原子计数与过载保护，配套完整可复现实验基准。

- **I/O 事件循环与存储线程池彻底解耦（慢存储下 PING P99 降低 99.7%）**：网络线程作为连接状态与缓冲区的唯一修改者，工作线程通过 Linux `EventLoop::queueInLoop` 或 Windows 回调收件箱 + UDP 唤醒回投结果；在 **80ms** 慢写注入对照实验中，独立连接 `PING` **P99 延迟从 89.56–95.45ms 骤降至 0.285–0.551ms**。
- **连接内流水线保序 + 256 路分段锁原子读改写**：每连接限制最多 **1 个**在途存储任务，严格保证多工作线程下同连接 `SET → GET → DEL` 执行与回包顺序；服务层引入 **256 个分段锁（Striped Locks）** 保证 `INCR / DECR / INCRBY` 64 位整数运算与 `SET / DEL` 互斥，通过 **100 条**流水线拆包与 **800 次**并发同 key 累加验证。
- **双维度队列背压拒绝与全生命周期管控**：同时约束排队任务数（默认 **128**）与参数载荷字节数（默认 **8 MiB**），超载在执行前即时返回 `BUSY` 且零存储副作用；实施 **32 并发连接**、**1 MiB** 帧上限与每连接 **2 MiB** 收发缓冲保护，结合会话弱引用跳过断连排队任务并支持排空式优雅退出。
- **真实 LevelDB `sync=true` 持久化压测**：实现 **10 条** RESP 核心命令（含 `INFO` 实时队列/连接/修改指标），在 8 并发客户端、4 工作线程、80% GET / 20% SET、开启同步落盘条件下完成 **240,000 次**闭环请求（3 轮 × 80,000），吞吐达 **19,208–19,794 ops/s**，混合 **P50 0.25ms、GET P99 0.72ms、SET P99 1.46ms**，实现 **0 错误、0 拒绝**。

`C++17` `LevelDB` `Muduo` `Winsock` `RESP Protocol` `Thread Pool` `CMake / CTest` `ASan / UBSan`

🔗 **[仓库主页](https://github.com/XY-729/cpp-kv-workbench)** · **[异步调度与并发设计](https://github.com/XY-729/cpp-kv-workbench/blob/main/docs/async-storage.md)** · **[性能基准与原始数据](https://github.com/XY-729/cpp-kv-workbench/blob/main/docs/benchmarks.md)**

<br>

### 03 · mikuOJ — 四层 Linux 内核安全隔离的多语言竞赛判题系统

<a href="https://github.com/XY-729/mikuOJ">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-mikuoj-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-mikuoj-light.svg">
    <img alt="mikuOJ 项目概览卡片" src="./assets/showcase/card-mikuoj-light.svg" width="100%">
  </picture>
</a>

> **功能定位**：面向算法竞赛场景的单机多语言判题流水线（NJUPT-SAST 协作项目，参与沙箱核心重构、移除不安全后端与公共沙箱/编译器 API 测试交付），在 Linux 下构建内核级纵深隔离以安全编译并评测不可信源码。

- **4 层 Linux 内核纵深隔离与 Fail-Closed 保护**：通过 `clone(NEWNS | NEWPID | NEWNET | NEWIPC | NEWUTS)` 隔离命名空间与空网络栈，构建 `tmpfs + 只读 bind(nosuid/nodev/noexec) + pivot_root` 最小根文件系统，叠加 `cgroup v2`（`memory.max / pids.max / cpu`）硬上限与 `setresuid(nobody)` 权限丢弃；生产环境强制拒绝非隔离后端。
- **管道同步的零竞态子进程生命周期**：父子进程通过同步门控管道（Barrier Pipe）严格锁定执行时序——宿主侧先打开 `stdio` 防止 fd 继承伪造，子进程完成 `pivot_root` 后挂起等待父进程将其挂载至 `cgroup v2`，放行后降权并将 **`seccomp` 作为 `execve` 前最后一步**加载，确保整棵子进程树零逃逸窗口。
- **6 种竞赛语言 × 4 档按名解析 seccomp 白名单**：自动识别并评测 **C / C++ / Python3 / Java / Go / Rust** 共 **6 种**语言；按运行时特征设计 **Strict / Standard / Extended / JVM** 四级默认拒绝策略，调用 `seccomp_syscall_resolve_name` 运行时解析系统调用号，无缝兼容 `x86_64` 与 `aarch64` 架构。
- **9 类判决优先级聚合与双模输出比较**：完整支持 `AC / WA / TLE / MLE / OLE / RE / SV (SIGSYS 违规) / CE / SE` **9 种**判决并按 `SE > CE > ... > AC` 严格优先级推导；内置行尾空白规范化的 `exact` 模式与支持绝对/相对误差阈值的逐 token `floating` 模式，输出结构化 JSON 判题报告与 `cpptrace` 异常调用栈。

`C++20` `Linux Namespace` `cgroup v2` `libseccomp` `pivot_root` `GoogleTest` `spdlog` `cpptrace`

🔗 **[个人分支仓库](https://github.com/XY-729/mikuOJ)** · **[上游组织仓库 (NJUPT-SAST-CXX)](https://github.com/NJUPT-SAST-CXX/mikuOJ)** · **[沙箱架构文档](https://github.com/XY-729/mikuOJ/blob/master/docs/ARCHITECTURE.md)**

<br>

### 04 · cpp-proxy — 面向流式大模型与多后端调度的 C++17 反向代理

<a href="https://github.com/XY-729/cpp-proxy">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase/card-proxy-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/showcase/card-proxy-light.svg">
    <img alt="cpp-proxy 项目概览卡片" src="./assets/showcase/card-proxy-light.svg" width="100%">
  </picture>
</a>

> **功能定位**：构建在 Linux POSIX Socket 与 `libcurl` 之上的 **C++17 HTTP/1.1 反向代理与 AI 流式推理网关**，统一承接本地 `/v1/chat/completions` 请求转发至 DeepSeek HTTPS 上游，并支持多本地后端负载均衡、故障转移与并发对照实验。

- **零缓冲直通的 Chunked SSE 流式转发**：通过自定义 `ClientResponse` 回调状态机，在收到上游首个响应分片时立即写出 `Transfer-Encoding: chunked` 头并逐块实时透传 `text/event-stream` 事件流，无需等待完整响应即可流式输出首 Token；若上游中途异常断开则主动省略 `0\r\n\r\n` 终止块，向客户端准确暴露流未完成状态。
- **多线程 I/O 并发加速（吞吐提升 4.0×，P95 延迟降低 74.8%）**：使用 RAII `unique_fd` 管理文件描述符与固定工作线程池；在 8 并发客户端、50ms 后端 I/O 等待实测中，4 工作线程将吞吐从单线程的 **19.58 req/s 提升至 77.87 req/s（4.0×）**，**P95 延迟由 409.04ms 压缩至 102.98ms**；仓库另附独立单线程水平触发 `epoll` 状态机服务（`epoll_health`）。
- **Round-Robin 轮询、写前故障切换与分级超时安全边界**：`/proxy` 路由在多台后端间轮询分发，仅在尚未向客户端发送字节前自动重试健康节点，杜绝半包污染；内置读请求头 **3s**、读正文 **3s**（上限 **64 KiB**）、上游连接 **5s**、流式总长 **180s** 超时控制，强制开启 TLS 证书与主机名校验（`VERIFYHOST=2`）并校验环境变量密钥字符集。
- **Prometheus 指标暴露与信号级优雅停机**：提供 `/health`、`/backend-check`、`/metrics` 等 **5 条**核心路由，原生输出累计连接、活跃连接、读头超时、后端尝试及 `502` 计数共 **5 项** Prometheus 文本指标；捕获 `SIGTERM / SIGINT` 后停止接收新连接并排空正在传输的 SSE 流。

`C++17` `Linux Socket` `epoll` `libcurl / OpenSSL` `Chunked SSE` `Prometheus Metrics` `CMake`

🔗 **[仓库主页](https://github.com/XY-729/cpp-proxy)** · **[DeepSeek 流式转发实现](https://github.com/XY-729/cpp-proxy/blob/main/src/deepseek.cpp)** · **[epoll 状态机示例](https://github.com/XY-729/cpp-proxy/blob/main/src/epoll_health.cpp)** · **[并发压测脚本](https://github.com/XY-729/cpp-proxy/blob/main/tests/benchmark.py)**

---

## 更多探索 · More Projects

| 项目 | 方向与核心实现 | 技术标签 | 链接 |
| :--- | :--- | :--- | :--- |
| **[CPPJUDGE](https://github.com/XY-729/CPPJUDGE)** | 个人独立开发的 Linux C++ 单机判题内核，接入 `nsjail + cgroup v2 + seccomp`，结合 `memory.events` `oom_kill` 增量精准区分 MLE 与 RE，输出 Schema v1 结构化日志。 | `C++17` `nsjail` `cgroup v2` `seccomp` | [源码](https://github.com/XY-729/CPPJUDGE) · [安全矩阵](https://github.com/XY-729/CPPJUDGE/blob/master/docs/security-test-matrix.md) |
| **[bookloop-market](https://github.com/XY-729/bookloop-market)** | 二手教材交易全栈平台，涵盖原生微信小程序、Vue 3 管理后台与 NestJS 交易 API，跑通发布、审核、下单、聊天、交付与退款全链路。 | `TypeScript` `Vue 3` `NestJS` `Prisma` | [源码](https://github.com/XY-729/bookloop-market) · [在线样品](https://xy-729.github.io/bookloop-market/) |
| **[JSON](https://github.com/XY-729/JSON)** | 从零实现的轻量 C++ JSON 解析器，支持嵌套对象/数组解析、JSON Pointer 路径查询、迭代器遍历与规则校验。 | `C++` `Parser` `JSON Pointer` | [源码](https://github.com/XY-729/JSON) |
| **[deskpet](https://github.com/XY-729/deskpet)** | 基于 Qt Widgets 编写的跨状态桌面宠物，支持点击/闲置帧动画、GIF 皮肤热切换、窗口缩放与本地配置持久化。 | `C++` `Qt Widgets` `Desktop` | [源码](https://github.com/XY-729/deskpet) |

---

<div align="center">

<p><a href="./README.md">English</a> | <b>简体中文</b></p>
  <sub>🌐 欢迎访问 <a href="https://xy-729.github.io"><b>xy-729.github.io</b></a> 体验交互式项目沙盘，或通过 Issues / PR 交流系统研发与前端交互工程。</sub>
</div>
