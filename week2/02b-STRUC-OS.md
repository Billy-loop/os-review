![](assets/02b-STRUC-OS/file-20260428003726992.pdf)

# 操作系统结构 (02b-STRUCT-OS) 详解

---

## 一、OS 的基本结构（OS Structure）

### OS 在哪里？

```
User（用户）
    ↕
Application（应用程序）
    ↕
Operating System（操作系统）
    ↕
Hardware（硬件）
```

OS 夹在**应用程序**和**硬件**之间，起到两个作用：
1. **中介（Mediates）**：管理谁能用什么硬件
2. **抽象（Abstracts）**：把各种不同的硬件统一成简单的接口，让程序员不用关心硬件细节

### 谁会和 OS 打交道？

**应用程序（App）** 用两种方式请求 OS 服务：
- **显式（Explicitly）**：通过 **syscall（系统调用）**，程序主动喊 OS："我要读文件！"
- **隐式（Implicitly）**：通过 **exception（异常）**，程序出错了（比如除以零），OS 自动介入

**设备（Device）** 通过 **interrupt（中断）** 通知 OS："我有数据准备好了！"

OS 处理完之后再 **dispatch（分发）** 结果回给 App。

---

## 二、OS 的设计目标（Design Goals）

OS 的设计没有"唯一正确答案"，但有两类目标需要考虑：

| 目标类型 | 具体要求 |
|---------|---------|
| **用户目标（User goals）** | 方便使用、易学、可靠、安全、速度快 |
| **系统目标（System goals）** | 易于设计、实现、维护，灵活、可靠、无错、高效 |

OS 的设计还受**硬件选择**和**系统类型**影响（比如手机 OS 和服务器 OS 的目标就不同）。

---

## 三、Policy 与 Mechanism 的分离（重要原则！）

这是 OS 设计中最重要的原则之一：

- **Policy（策略）**：**做什么？**（What）— 决定行为的算法规则
- **Mechanism（机制）**：**怎么做？**（How）— 具体实现的方法

### 为什么要分开？

因为 **Policy 会随时间和场景变化**，但 Mechanism 可以保持不变。

**举个例子：**
- Mechanism：计时器（Timer），可以记录 CPU 使用时间
- Policy A：每个进程最多用 100ms CPU（公平调度）
- Policy B：重要进程优先用 CPU（优先级调度）

同一个机制（计时器）可以支持不同的策略。

**Microkernel 就是基于这个原则**：核心 kernel 只实现机制，策略放在 kernel 外面，方便修改。

---

## 四、OS 提供的主要服务（Major OS Services）

OS 核心（Kernel）负责：
- **进程管理（Processes）**
- **内存管理（Memory）**
- **I/O 管理**
- **二级存储（Secondary Storage）**：磁盘等
- **文件系统（File Systems）**
- **保护（Protection）**：权限控制
- **网络（Networking）**

在 Kernel **外面**还有系统程序（Systems programs）：
- **Shell**（命令解释器，比如 bash）
- **GUI**（图形界面）

> Shell 和 GUI 不是 Kernel 的一部分，它们只是调用 Kernel 服务的工具。

---

## 五、OS 结构的难题

### 问题1：子系统之间关系复杂

OS 有很多子系统（File System、Memory Management、I/O、Process Management 等），它们互相依赖、互相调用，关系如同一张乱麻的网。

### 问题2：这是个巨大的软件工程问题

OS 必须同时做到：
- 性能好（performs well）
- 可靠（reliable）
- 可扩展（extensible）
- 向后兼容（backwards compatible）

**三个核心问题：**
1. 怎么组织这些子系统？
2. 代码模块在哪里？
3. 它们如何协作？

---

## 六、OS 设计方案一：Monolithic（单体/宏内核）

### 什么是 Monolithic？

把**所有 OS 服务**都放在一个大 Kernel 里，所有服务都运行在 **Kernel Mode（内核模式）**。

```
┌─────────────────────┐
│    user programs    │  ← User Mode（用户模式）
├─────────────────────┤
│   All OS Services   │  ← Kernel Mode（内核模式）
├─────────────────────┤
│      hardware       │
└─────────────────────┘
```

### Linux 的 Monolithic 结构

```
User Mode:   Shell  Make  Other...（用户进程）
             ─────────────────────────────────
Kernel Mode: FS  Proc  Reinc...（服务/Services）
             Disk  TTY  Netw  Print...（驱动/Drivers）
             Clock  Sys（底层：中断、调度）
```

### 优点

- **子系统之间调用开销极低**（就是普通的函数调用/procedure call），性能好

### 缺点

- **难以理解**：代码量巨大，互相耦合
- **难以修改**：改一个地方可能影响全局
- **不可靠**：模块之间没有隔离，一个 bug 可以崩掉整个系统
- **难以维护**

---

## 七、OS 设计方案二：Layered（分层设计）

### 什么是 Layered？

把 OS 组织成一层一层的结构，**每层只能调用下面一层**的服务，并向上面一层提供更高级的"虚拟机"。

### Dijkstra 的 THE 系统（最早的分层设计）

| 层次 | 名称 | 功能 |
|------|------|------|
| Layer 5 | Job Managers | 执行用户程序 |
| Layer 4 | Device Managers | 管理设备和缓冲 |
| Layer 3 | Console Manager | 实现虚拟控制台 |
| Layer 2 | Page Manager | 为每个进程实现虚拟内存 |
| Layer 1 | Kernel | 为每个进程实现虚拟处理器 |
| Layer 0 | Hardware | 真实硬件 |

**优点**：每层可以独立测试和验证

### 分层的问题

1. **强迫层次结构**，但现实更复杂：
   - 文件系统需要虚拟内存的服务
   - 虚拟内存又想用文件来做 swap（交换空间）
   - 两者互相依赖，严格分层根本放不下
2. **性能差**：每穿越一层都有额外开销（overhead）
3. **模型和现实脱节**：系统在图上画成分层，实际代码根本不是

### Hardware Abstraction Layer（HAL，硬件抽象层）

这是现代 OS 中分层思想的实际应用（比如 Windows）：

```
┌─────────────────────────────────────────┐
│         Application Interface (API)     │
├──────────┬──────────┬──────────┬────────┤
│File Sys  │Memory Mgr│Process Mgr│Network│  ← Portable（可移植）
├──────────┴──┬───────┴──┬───────┘        │
│Device Drivers│Interrupt │Boot & Init    │
├─────────────┴──────────┴───────────────┤
│        Hardware Abstraction Layer       │
└─────────────────────────────────────────┘
```

**目的**：把硬件相关的代码隔离在 HAL 里，上面的代码不用管具体硬件细节，实现**可移植性**。

---

## 八、OS 设计方案三：Microkernel（微内核）

### 什么是 Microkernel？

**核心思想**：Kernel 里只放最少、最必要的东西，其他服务都移到用户空间（User Space）作为独立进程运行。

### Kernel 里只保留什么？
- 低级虚拟内存（Low-level virtual memory）
- 进程间通信（Communication/IPC）
- 保护（Protection）
- 处理器控制（Processor control）

### 其他服务移到用户空间运行
- 文件系统（File system）
- 网络（Network）
- 调度（Scheduling）
- 线程（Threads）
- 分页（Paging）

### 图示

```
user processes:  firefox  apache  word  photoshop...
                 ─────────────────────────────────── user mode
system processes: file system  network  scheduling...
                 ───────────────────────────────────
microkernel:     virtual memory | communication | protection  ← kernel mode
                 ─────────────────────────────────────────
                              hardware
```

当 firefox 要读文件，它要：
1. 穿越 user/kernel 边界发消息给 microkernel
2. microkernel 转发给 file system 进程
3. file system 进程处理后再发消息回来
4. 再穿越边界返回 firefox

每次都要穿越 user/kernel 边界，这就是性能开销的来源。

### 优点

- **可靠性高**：各服务相互隔离，一个服务崩了不会崩整个系统
- **易于扩展和定制**

### 缺点

- **性能差**：频繁的 user/kernel 边界穿越，消息传递开销大

### 历史上著名的微内核系统
- Hydra（CMU，1970，第一个）
- Mach（CMU）
- Chorus（法国）
- MINIX（阿姆斯特丹自由大学）

### MINIX 对比 Linux

| | Linux（Monolithic） | MINIX（Microkernel） |
|--|--|--|
| FS、Proc 等 | 在 Kernel Mode | 在 User Mode（作为 Servers） |
| Kernel 负责 | 所有服务 | 中断、进程、调度、IPC |

---

## 九、内核功能扩展性（Extensibility）

OS 如何在不重启的情况下扩展功能？

### 方案A：编译时（Compile Time）
选择要编译进去哪些组件，一次性决定。

### 方案B：运行时（Execution Time）

#### 1. Loadable Kernel Modules（可加载内核模块）

- **Microkernel**：模块加载到用户空间
- **Monolithic（如 Linux、Solaris）**：模块加载到内核空间

Linux 的 LKM（Loadable Kernel Module）优点：
- **方便（Convenient）**：添加新模块不需要重启
- **高效（Efficient）**：模块在内核空间，不需要消息传递（不像微内核）
- **灵活（Flexible）**：任何模块都可以调用任何其他模块（不像分层模型的限制）

#### 2. Program Injection（程序注入，基于事件）
- **eBPF/BPF**：Linux 中可以把小程序注入内核，用于网络过滤、性能监控等
- **WebAssembly**：用于安全地在受控环境中运行代码

---

## 十、OS 设计方案四：Hybrid（混合设计）

### 什么是 Hybrid？

**结合 Monolithic 和 Microkernel 的优点**。

代表系统：
- **Windows**
- **macOS/iOS（XNU/Darwin）**
- **DragonFly BSD**

### 三种设计的对比

| 设计 | Kernel 包含 | 特点 |
|------|-------------|------|
| Monolithic | 所有服务 | 性能好，但臃肿 |
| Microkernel | 最少服务，其余在用户空间 | 可靠，但慢 |
| Hybrid | 核心服务在 Kernel，部分服务在用户空间，通过 Kernel modules 扩展 | 折中 |

---

## 十一、总结（Summary）

1. **User Mode 和 Kernel Mode 的区分**是现代硬件的基本支持（大多数 CPU 都有）
2. OS 设计是一个**不断试错的演化过程**，没有完美答案
3. 三种主要结构各有优劣：
   - Monolithic → 快但脆
   - Layered → 清晰但不灵活
   - Microkernel → 可靠但慢
4. OS 的角色和设计**仍在持续演化**
5. **不存在"理想"的 OS 结构**

---

## 一图总结

```
OS 设计方案对比
┌────────────┬──────────────┬──────────────┬────────────────┐
│            │  Monolithic  │   Layered    │  Microkernel   │
├────────────┼──────────────┼──────────────┼────────────────┤
│ 性能       │  ★★★★★      │  ★★★         │  ★★            │
│ 可靠性     │  ★★          │  ★★★         │  ★★★★★        │
│ 可扩展性   │  ★★          │  ★★★         │  ★★★★★        │
│ 代表       │  Linux       │ Windows(HAL) │  MINIX, Mach   │
│ 现实应用   │  最广泛      │  部分采用    │  逐渐回归流行  │
└────────────┴──────────────┴──────────────┴────────────────┘

现代 OS 趋势：Hybrid（混合），
用 Kernel Modules 给 Monolithic 补充灵活性
```