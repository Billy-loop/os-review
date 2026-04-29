![](assets/02a-STRUCT-syscall/file-20260428003706165.pdf)
# 操作系统结构：系统调用 (Syscalls) 详细笔记

> 对应教材 Chapter 2.1, 2.2, 2.3

---

## 一、本讲三大主题

1. **硬件架构对 OS 的支持**（Architecture Features to Support OSes）
2. **应用程序与操作系统的交互**（Application-OS Interaction）
3. 操作系统的内部结构（OS Structure，下一讲详细展开）

---

## 二、硬件架构与操作系统的相互影响

### 核心思想

OS 的两大职责：
- **共享 (Sharing)**：让多个程序同时运行，共享 CPU、内存、磁盘等硬件资源
- **保护 (Protection)**：一个有 bug 或恶意的程序，不能破坏其他程序或系统本身

> 类比：OS 就像一个公寓管理员，让很多住户（程序）共用同一栋楼（硬件），同时防止某个住户砸墙影响别人。

### 硬件决定了"什么是可能的"

- 硬件架构（包括指令集、MMU、DMA 控制器等）决定了 OS 能实现哪些功能
- 例子 #1：早期 PC（DOS、MacOS）没有**虚拟内存**，因为当时 PC 硬件缺少 **MMU（内存管理单元）**
- 例子 #2：Intel PC 很晚才支持 **64 位地址**，而 MIPS、Alpha、IBM 等架构早就有了，后来是 AMD 推动了 x86 的 64 位扩展

---

## 三、硬件为 OS 提供的关键特性

硬件中有一些功能是**专门为支撑 OS 而设计**的：

| 硬件特性 | 作用 |
|---|---|
| **Timer（定时器/时钟）** | OS 用来抢占 CPU，防止一个程序霸占 CPU 不放 |
| **Memory Protection（内存保护）** | 防止程序访问不属于它的内存 |
| **I/O 控制操作** | 控制谁能访问磁盘、网卡等设备 |
| **Interrupts（中断）** | 硬件通知 OS 有事件发生（如键盘按键、磁盘读完） |
| **Protected Mode（保护模式）** | 区分"特权代码"和"普通代码"——这是本讲核心 |
| **Virtualization（虚拟化）** | 让 OS 本身也可以被虚拟化（如虚拟机） |

> **注意**：不是所有硬件都有以上全部特性，所以存在一些没有某些硬件特性的 OS（如嵌入式系统）。

---

## 四、特权模式 vs 非特权模式（Kernel Mode vs User Mode）

这是整个 OS 安全机制的**基石**。

### 两种执行模式

```
┌─────────────────────────────────────────┐
│  Application  Application  Application  │  ← User Mode（非特权模式）
│  Library      Library      Library      │
├─────────────────── Protection Boundary ─┤
│          OS Kernel（OS 内核）            │  ← Kernel Mode（特权模式/Supervisor Mode）
├─────────────────────────────────────────┤
│          Hardware（硬件）                │
└─────────────────────────────────────────┘
```

| 模式 | 别名 | 谁在里面运行 | 能做什么 |
|---|---|---|---|
| **User Mode** | 非特权模式（Unprivileged） | 普通应用程序、库 | 受限的指令集 |
| **Kernel Mode** | 特权模式（Privileged）/ Supervisor Mode | OS 内核 | 所有指令，包括特权指令 |

### 关键设计原则

- **每个应用程序**有自己独立的库实例 → 不需要互相保护
- **OS 内核**只有一个，被所有程序共享 → **必须受到保护**

---

## 五、特权指令（Privileged Instructions）

### 什么是特权指令？

某些 CPU 指令**只有 OS 才能执行**，普通程序不能用。

### 哪些操作是特权指令？

1. **直接访问某些 I/O 设备**（如直接读写磁盘、网卡）
2. **操作内存管理状态**
   - 修改页表指针（Page Table Pointers）
   - 刷新 TLB（Translation Lookaside Buffer，地址翻译缓存）
3. **修改特殊"模式位"**（Mode Bits）
   - 比如设置中断优先级别

### 为什么要限制？

> **限制提供了安全性和稳定性（Restrictions provide safety and security）**

如果普通程序可以随意执行特权指令，恶意程序就能直接操控硬件、破坏其他程序的内存。

---

## 六、OS 保护机制：CPU 如何知道当前在哪个模式？

### 模式位（Mode Bit）

CPU 内部有一个**受保护的寄存器**，其中有一个**状态位（Mode Bit）**：
- `0` = Kernel Mode（特权模式）
- `1` = User Mode（非特权模式）

### x86 的 4 个保护环（Protection Rings）

```
Ring 0 (最内层) = Kernel          ← 最高特权
Ring 1           = Device Drivers（有些架构用）
Ring 2           = Device Drivers（有些架构用）
Ring 3 (最外层) = Applications    ← 最低特权
```

实际上，Linux/Windows 主要只用 **Ring 0（内核）** 和 **Ring 3（用户程序）**。

### 违规会怎样？

当一个**用户模式**的程序试图执行**特权指令**时，CPU 会触发一个异常：
> **"Privileged Instruction" Exception（特权指令异常）**

这会导致程序被强制中止（就是你见过的那种 Application Error 弹窗）。

---

## 七、跨越保护边界：系统调用（System Call / Syscall）

### 问题：用户程序怎么做需要特权的事？

例如：你的程序想从磁盘读文件，但读磁盘需要 I/O 特权指令，而你是用户模式，不能执行特权指令——那怎么办？

### 解决方案：请求 OS 帮你做

用户程序**不直接执行特权操作**，而是**请求 OS 代劳**。
这个请求机制就叫 **System Call（系统调用）**。

### 底层实现：Syscall 指令

在汇编层面，常见的 syscall 指令有：
- `int 0x80`（老式 Linux 32位）
- `sysenter`（Intel 32位优化版）
- `syscall`（x86-64，最常用）

在 C 语言库中：
```c
long syscall(long num, ...);  // libc 提供的包装函数
```

---

## 八、Syscall 的执行原理

### Syscall 指令做了什么？（原子操作！）

Syscall 指令在**单个 CPU 周期**内，**原子地（atomically）** 完成三件事：

1. **保存当前 PC**（Program Counter，即下一条要执行的指令地址）
2. **将执行模式切换为特权模式（Kernel Mode）**
3. **将 PC 设置为内核中的处理函数地址（trap handler address）**

> **原子性（Atomically）很关键**：这三步必须一起完成，中间不能被打断。如果分开做，就有安全漏洞（比如在切换模式之前被打断，攻击者可能利用这个间隙）。

### Syscall 类似于函数调用，但有重要区别

**相似之处：**
- 调用者（用户程序）把参数放到寄存器里
- 其中一个参数是 **syscall 编号**（告诉 OS 你要调用哪个功能）
- 被调用者（OS）保存调用者的寄存器状态，执行完后恢复


---

## 九、完整的 Syscall 执行流程（以 `read()` 为例）

```
Firefox 调用: read(fileDescriptor, buffer, numBytes)
           │
           │ ① 原子操作
           ▼
[用户模式] ──────────────────────────── [保存用户 PC]
                                         [PC = trap handler 地址]
                                         [进入内核模式]
           │
           ▼
[内核模式] trap handler（陷阱处理函数）
           │  • 保存应用程序状态（所有寄存器）
           │  • 验证 syscall 编号是否合法
           │  • 在"向量表"中查找 sys_read() 的地址
           ▼
        sys_read() 内核函数
           │  • 验证参数（指针是否合法、buffer 是否属于该进程）
           │  • 发起实际的磁盘读取操作
           │  • 选择下一个要运行的进程（调度）
           │  • 设置返回值
           │  • 恢复应用程序状态
           ▼
        ERET 指令（② 原子操作）
           │  • PC = 之前保存的用户 PC（返回地址）
           │  • 切换回用户模式
           ▼
[用户模式] Firefox 继续执行（read() 调用返回）
```

---

## 十、OS 如何知道调用哪个系统调用？（Syscall 分发机制）

### 调用流程

```
用户程序
  │  调用 open()（libc 库函数）
  ▼
Windows/UNIX API 库（libc）
  │  把 syscall 编号放入寄存器，执行 syscall 指令
  ▼
─────────── Protection Boundary ─────────────
  │
  ▼
内核：System Call Interface（系统调用接口）
  │  根据 syscall 编号 i，查找"系统调用表"
  │  系统调用表[i] → open() 的内核实现地址
  ▼
open() 内核实现
  │  执行实际操作
  ▼
return（返回用户模式）
```

### 系统调用表（Syscall Table）

内核维护一张表，每个编号对应一个内核函数：
- Linux 的 `read` = syscall 编号 0
- Linux 的 `write` = syscall 编号 1
- Linux 的 `open` = syscall 编号 2
- ...（共几百个）

---

## 十一、System Call vs 普通函数调用（重要区别！）

| 对比项 | 普通函数调用（Subroutine Call） | 系统调用（Syscall） |
|---|---|---|
| **跳转目标** | 调用者知道函数在内存中的地址，直接跳转 | 调用者只提供**编号**，OS 决定跳到哪里 |
| **信任关系** | 调用者和被调用者相互信任（同一个程序） | 内核**不信任**用户程序，必须验证参数 |
| **内存空间** | 共享同一内存空间 | 用户缓冲区和内核缓冲区**分开**，数据需要复制 |
| **状态保存** | 由编译器/调用约定处理 | 内核**主动保存**调用者状态，防止值被覆盖 |
| **参数验证** | 通常不验证 | **必须验证**（防止恶意/有 bug 的指针崩溃系统） |
| **模式切换** | 不需要 | 从用户模式切换到内核模式，再切换回来 |

> **核心安全设计**：用户程序**不能指定 PC 跳到内核的任意位置**，只能通过 syscall 编号间接调用——这样 OS 完全控制了进入内核的"门"在哪里。

---

## 十二、Windows 和 Unix 系统调用对比

| 类别 | Windows | Unix/Linux |
|---|---|---|
| **进程控制** | `CreateProcess()` `ExitProcess()` `WaitForSingleObject()` | `fork()` `exit()` `wait()` |
| **文件操作** | `CreateFile()` `ReadFile()` `WriteFile()` `CloseHandle()` | `open()` `read()` `write()` `close()` |
| **设备操作** | `SetConsoleMode()` `ReadConsole()` `WriteConsole()` | `ioctl()` `read()` `write()` |
| **系统信息** | `GetCurrentProcessID()` `SetTimer()` `Sleep()` | `getpid()` `alarm()` `sleep()` |
| **通信** | `CreatePipe()` `CreateFileMapping()` `MapViewOfFile()` | `pipe()` `shmget()` `mmap()` |
| **权限保护** | `SetFileSecurity()` `InitializeSecurityDescriptor()` | `chmod()` `umask()` `chown()` |

---

## 十三、实例：strace 追踪系统调用

Linux 的 `strace` 工具可以显示一个程序运行时调用了哪些系统调用。

### 例子：一个最简单的 Hello World 程序

```c
#include <stdio.h>
int main() {
    printf("Hello World!\n");
    return 0;
}
```

运行 `strace ./hello` 可以看到：
- 程序启动时，OS 调用了大量 `mmap`、`openat`、`read` 等 syscall 来加载动态库（libc）
- `printf` 最终调用了 `write(1, "Hello World!\n", 13)` 这个 syscall（向文件描述符 1 即标准输出写 13 个字节）
- 最后调用 `exit_group(0)` 退出

> **结论**：即使是最简单的程序，背后也有几十个系统调用！

---

## 十四、OS 服务与关键术语

### 所有进入 OS 的入口都通过同一机制

获取特权模式 + 跳转到 trap handler，这两步**不可分割**（inseparable），这保证了安全性。

### 三个容易混淆的术语

| 术语 | 触发方式 | 是否预期 | 例子 |
|---|---|---|---|
| **Syscall（系统调用）** | 同步（程序主动触发） | 预期（程序故意发起） | `read()`、`write()` |
| **Exception（异常）** | 同步（程序执行时触发） | 非预期（程序出错） | 除以零、非法内存访问 |
| **Interrupt（中断）** | 异步（外部设备触发） | 非预期（随时可能发生） | 键盘输入、网络包到达 |

> 三者都会导致 CPU 进入内核模式，走 trap handler 流程，只是触发原因不同。

### 为什么这一切很重要？

特权指令 + 资源共享机制，是几乎所有 OS 功能的基础：
- 内存保护
- 受保护的 I/O
- 限制用户资源使用（CPU 时间、内存上限等）

---

## 总结：知识点脑图

```
OS 结构 (Syscalls)
├── 硬件与 OS 的关系
│   ├── OS 提供共享和保护
│   └── 硬件决定 OS 能做什么（MMU、DMA、Timer...）
│
├── 硬件保护模式
│   ├── User Mode（用户模式）← 普通程序
│   ├── Kernel Mode（内核模式）← OS
│   └── x86: Ring 0~3（实际用 Ring 0 和 Ring 3）
│
├── 特权指令
│   ├── 只有内核才能执行
│   ├── I/O 控制、页表操作、模式位
│   └── 违规触发 "Privileged Instruction Exception"
│
├── System Call（跨越保护边界的机制）
│   ├── syscall 指令原子操作：保存PC + 切换模式 + 跳转handler
│   ├── 用编号（不是地址）指定要调用哪个服务
│   ├── 内核验证参数（安全！）
│   └── ERET 指令原子返回用户模式
│
└── 三种内核进入方式
    ├── Syscall：同步，程序主动
    ├── Exception：同步，程序出错
    └── Interrupt：异步，外部设备
```
