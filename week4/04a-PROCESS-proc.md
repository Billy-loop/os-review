![](assets/04a-PROCESS-proc/file-20260428141617661.pdf)

# 操作系统 — 进程（Processes）基础

> Chapter 3.1, 3.2, 3.3

---

## 一、什么是进程（Process）？

**程序 vs 进程的区别：**

- **程序（Program）**：磁盘上存的文件，包含指令列表、初始数据等，是静止的
- **进程（Process）**：正在执行的程序，是动态的

**顺序进程（Sequential Process）：**
- 一次只执行一条指令，有一个单一的执行流
- 是操作系统对 **CPU** 的抽象
- 某一时刻，一个 CPU 核心上**只能运行一个进程**
- 不同的进程可以运行同一个程序（如两个浏览器窗口）

---

## 二、进程里有什么？

一个进程包含三大部分：

### 1. 地址空间（Address Space）

```
高地址 0xFFFFFFFF
┌─────────────────────┐
│   Stack（栈）        │ ← SP（栈指针）
│   向下增长           │
├─────────────────────┤
│   （空闲区域）        │
├─────────────────────┤
│   Heap（堆）         │
│   向上增长           │
├─────────────────────┤
│   Data（数据段）     │ 静态/全局变量
├─────────────────────┤
│   Code（代码段）     │ ← PC（程序计数器）
低地址 0x00000000
```

| 段 | 内容 |
|----|------|
| Code（text segment） | 程序机器指令，PC 指向当前执行指令 |
| Data（data segment） | 已初始化和未初始化的全局/静态变量 |
| Heap（堆） | 动态分配内存（`malloc`/`new`），向上增长 |
| Stack（栈） | 函数调用的局部变量、返回地址，向下增长 |

### 2. CPU 状态（CPU State）

- **PC（Program Counter）**：指向下一条要执行的指令地址
- **SP（Stack Pointer）**：指向当前栈顶
- **通用寄存器（General-purpose registers）**：存放临时计算结果

### 3. OS 资源（OS Resources）

- 打开的文件、网络连接、声音通道等

> **一句话总结**：进程 = 运行一个程序所需要的一切，以及中断后重新运行所需的全部状态。

---

## 三、进程控制块（PCB）

OS 为每个进程维护一个数据结构，叫 **PCB（Process Control Block）**，也叫进程/任务描述符，通过 PID 标识。

### PCB 的字段

| 字段 | 说明 |
|------|------|
| PID | 进程ID |
| Parent PID | 父进程 PID |
| List of children | 子进程列表 |
| Process state | 当前执行状态（ready/running/waiting） |
| Address space descriptor | 指向地址空间描述符的指针 |
| PC / SP / 寄存器 | 保存的 CPU 状态 |
| uid / gid / euid | 用户ID、组ID（权限管理） |
| Open file list | 打开的文件列表 |
| Scheduling priority | 调度优先级 |
| Accounting info | 记账信息（CPU使用时间等） |
| Pointers for state queues | 状态队列的链表指针 |
| Exit code | 退出返回值 |

**Linux 实现**：`task_struct`，定义于 `include/linux/sched.h`，超过 **100 个字段**。

### PCB 与 CPU 状态的关系

- 进程**正在运行**：CPU 状态（寄存器值）存在 CPU 硬件里
- 进程**不在运行**：CPU 状态从硬件转移，保存到 PCB 里
- 进程**恢复运行**：从 PCB 读取状态，写回 CPU 寄存器

---

## 四、PID 与进程命名空间

- 每个进程有唯一的 **PID（Process ID）**，是一个整数
- PID 命名空间是**全局的**，同一时刻同一 PID 只属于一个进程（cgroups 等除外）
- 创建进程的操作（如 `fork()`）返回 PID
- 操作进程的系统调用（如 `kill()`, `wait()`, `nice()`）以 PID 为参数

---

## 五、上下文切换（Context Switch）

### 三种触发 OS 获得 CPU 控制权的情况

| 触发类型 | 说明 |
|---------|------|
| **Syscall（系统调用）** | 程序主动请求 OS 服务 |
| **Exception（异常）** | 程序出现意外，如 page fault |
| **Interrupt（中断）** | 硬件设备请求服务 |

### 上下文切换过程（P0 → P1）

```
P0 正在执行
    ↓ 中断或系统调用
OS: 把 P0 的 CPU 状态保存到 PCB₀
OS: 从 PCB₁ 读取 P1 的 CPU 状态，加载到 CPU 寄存器
P1 开始执行
    ↓ 中断或系统调用
OS: 把 P1 的 CPU 状态保存到 PCB₁
OS: 从 PCB₀ 读取 P0 的 CPU 状态，加载到 CPU 寄存器
P0 继续执行（从中断处接着跑）
```

**性能特点：**
- 每秒可发生数百到数千次上下文切换
- 每次切换耗时约几微秒
- 比线程上下文切换更贵（需要切换整个地址空间）

> 决定下一个运行哪个进程，叫做**调度（Scheduling）**。

---

## 六、进程执行状态（Process States）

| 状态 | 含义 |
|------|------|
| **Ready（就绪）** | 可以运行，但 CPU 被别的进程占用，等待被调度 |
| **Running（运行）** | 正在 CPU 上执行 |
| **Waiting / Blocked（等待）** | 等待某个事件（如 I/O 完成），无法推进 |

### 状态转换图

```
           create
             ↓
          [Ready] ←──── preempt（被抢占）────← [Running] ──→ terminate
             ↑                                      ↓
   interrupt │                               waiting for I/O
  (I/O完成)  │                                      ↓
             └───────────────────────────── [Waiting/Blocked]
```

| 转换 | 触发条件 |
|------|---------|
| Ready → Running | OS 调度（dispatch/schedule） |
| Running → Ready | 被抢占（时间片用完） |
| Running → Waiting | 进程请求 I/O 或等待事件 |
| Waiting → Ready | I/O 完成（硬件中断通知 OS） |
| Running → 终止 | 进程调用 `exit()` 或被杀死 |

> 大多数进程大部分时间处于 **Waiting** 状态（等待 I/O）。

**Linux 查看进程状态：**
- `top`：STAT 列显示当前状态
- `ps`：也可查看进程状态

---

## 七、状态队列（State Queues）

OS 用一组**队列（通常是链表）**管理所有进程的 PCB：

- **Ready Queue（就绪队列）**：所有 Ready 状态进程的 PCB
- **Wait Queue（等待队列）**：每种等待原因一个队列（等设备、等定时器、等消息…）

**运作机制：**
- 进程创建 → PCB 放入就绪队列
- 进程请求 I/O → PCB 从就绪队列移到对应等待队列
- I/O 完成 → PCB 从等待队列移回就绪队列
- 实现上是 PCB 指针的链接关系改变（linked list）

### PCB 的生命周期

| 阶段 | OS 的操作 |
|------|----------|
| 进程创建时 | 分配并初始化 PCB，放入就绪队列 |
| 进程运行时 | PCB 在各队列之间移动 |
| 进程终止时 | PCB 暂时保留（接收信号等），最终释放 |

---

## 八、进程创建（Process Creation）

### 基本概念

- 新进程由**已有进程**创建
- 创建者叫**父进程（parent）**，被创建的叫**子进程（child）**
- 所有进程形成一棵**进程树**
- Linux 上第一个进程是 `init` 或 `systemd`（PID=1），由内核在启动时创建

```
init/systemd (PID=1)
├── login (8415)
│   └── bash (8416)
│       ├── ps (9298)
│       └── vim (9204)
├── kthreadd (2)
└── sshd (3028)
    └── sshd (3610)
        └── tcsh (4005)
```

用 `ps -ef` 可以看每个进程的 PPID（父进程PID）。

### 进程创建语义

- 子进程**继承**父进程的某些属性（如打开的文件表 → 继承 stdin/stdout/stderr）
- 某些系统中，父进程资源可以分给子进程
- 父进程创建子进程后，可以**等待子进程完成**或**与子进程并行运行**

---

## 九、`fork()` 系统调用

`fork()` 是 UNIX 创建进程的系统调用，含义是"**克隆我自己**"。

### `fork()` 做了什么？

1. 创建新的 PCB，初始化内核资源（继承父进程打开的文件等），PC/SP 与父进程相同
2. 创建新的地址空间，拷贝父进程地址空间的完整内容
3. 把新进程的 PCB 放入就绪队列

### `fork()` "返回两次"

| 返回值 | 位置 |
|--------|------|
| 子进程的 PID（> 0） | 父进程中 |
| 0 | 子进程中 |
| 负数 | 出错 |

```c
int pid = fork();
if (pid < 0) {
    // 出错处理
} else if (pid > 0) {
    // 父进程：pid 是子进程的 PID
    printf("Child of %s is %d\n", name, pid);
} else {
    // 子进程：pid == 0
    pid = getpid();
    printf("The child is %d\n", pid);
}
```

### `fork()` 前后的内存状态

```
Before fork():
  Parent PCB → Parent address space (code, data, heap, stack)

After fork():
  Parent PCB → Parent address space (code, data, heap, stack)
  Child  PCB → Child  address space (完全相同的副本，除栈顶的返回值不同)
```

---

## 十、`exec()` 系统调用

### 问题：`fork()` 只是克隆，怎么运行一个全新的程序？

答：先 `fork()`，再 `exec()`。

### `exec()` 做了什么？

- 停止当前进程的执行
- 用新程序**覆盖**当前进程的地址空间（代码、数据、堆、栈全部替换）
- 初始化新程序的硬件上下文（寄存器、栈等）
- 把 PCB 放入就绪队列
- **不创建新进程！** 只是替换当前进程里运行的程序

```
After exec():
  Parent PCB → Parent address space（不变）
  Child  PCB → Child  address space（全新程序内容，颜色变了）
```

### `fork()` + `exec()` 经典用法

```c
pid = fork();
if (pid < 0) {
    fprintf(stderr, "Fork Failed");
    return 1;
}
else if (pid == 0) {          // 子进程
    execlp("/bin/ls", "ls", NULL);  // 用 ls 替换子进程
}
else {                         // 父进程
    wait(NULL);                // 等子进程完成
    printf("Child Complete");
}
```

---

## 十一、加快进程创建：优化 `fork()`

直接拷贝整个地址空间很慢，需要：分配物理内存 + 设置页表 + 复制内容，而且 `exec()` 之后这些复制都白费了。

### 方法一：`vfork()`（旧方法，现已不常用）

- 不复制地址空间，子进程**直接使用父进程的地址空间**
- "承诺"子进程不修改地址空间，马上调用 `execve()`（但**无强制执行**，风险自担）
- 父进程阻塞，直到子进程调用 `execve()`
- 避免了无谓的内存复制

### 方法二：Copy-On-Write（COW，写时复制）— 现代 Linux 使用

核心思想：**只在真正需要修改时才复制，而不是提前复制整个地址空间。**

**具体步骤：**
1. `fork()` 时创建新地址空间，子进程页表和父进程指向**同一块物理内存**
2. 把父进程和子进程的页表都设为**只读**
3. 任何一方要写内存 → 触发 **page fault（异常）**
4. OS 捕获异常，**只复制那一页**，更新页表，允许写入
5. 未被写的页面永远不会被复制

**优势：** `fork()` 后立刻 `exec()` 几乎不需要复制任何内存，非常高效。

---

## 十二、UNIX Shell 的工作原理

Shell 本质上是一个 `fork()` + `exec()` 的循环：

```c
while (1) {
    printf("$ ");
    char *cmd = get_next_command();  // 读取用户输入
    int pid = fork();                // 创建子进程
    if (pid == 0) {
        exec(cmd);                   // 子进程执行命令
        panic("exec failed!");
    } else {
        wait(pid);                   // 父进程（Shell）等待命令完成
    }
}
```

---

## 十三、进程与 OS 内核的关系

```
┌──────────────────────────────────────────┐
│  Process A    Process B    Process C      │  User-mode（用户态，非特权）
│   [code]       [code]       [code]        │
├──────────────────────────────────────────┤  ← Syscall 边界
│              OS Kernel                   │  Kernel-mode（内核态，特权）
├──────────────────────────────────────────┤  ← ISA/uArch
│                  CPU                     │  Hardware（硬件）
└──────────────────────────────────────────┘
```

- 进程在**用户态**运行自己的代码（无特权）
- 需要 OS 服务时，通过 **Syscall** 进入内核态
- OS 内核代码实际上是在**进程的上下文中**执行的，不是独立进程

---

## 知识点总结

```
进程 = 程序在执行
  ├── 地址空间（code / data / heap / stack）
  ├── CPU 状态（PC / SP / 寄存器）
  └── OS 资源（文件、网络…）

PCB = OS 管理进程的数据结构
  └── 进程不运行时，CPU 状态保存在 PCB 里

进程状态：Ready ↔ Running ↔ Waiting
  └── OS 用队列管理所有进程的 PCB

上下文切换 = 保存当前进程状态 + 恢复下一进程状态

进程创建：
  fork()  → 克隆父进程（返回两次）
  exec()  → 替换当前进程的程序（不创建新进程）
  COW     → 延迟复制，提高 fork() 效率

进程层次：父 → 子，形成进程树，根是 init/systemd（PID=1）
```
