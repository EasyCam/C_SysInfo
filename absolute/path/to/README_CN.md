# C_SysInfo

一个用 C 语言编写的跨平台系统信息工具，用于显示有关您的计算机的详细硬件和软件信息。

## 概述

C_SysInfo 是一个轻量级实用程序，可收集并显示全面的系统信息，包括有关您的 CPU、GPU、内存、操作系统等的详细信息。它可在 Windows 和 Linux 系统上运行，自动检测平台并收集相关信息。

## 功能

- **跨平台支持**：可在 Windows 和 Linux 上运行
- **硬件信息**：
  - CPU 型号和核心数
  - GPU 详细信息
  - 内存使用情况 (RAM)
  - 磁盘使用情况
  - 主板信息
  - BIOS 版本
  - 电池状态（适用于笔记本电脑）
- **软件信息**：
  - 操作系统名称和版本
  - 内核版本
  - 系统运行时间
  - Shell 信息
  - 桌面环境
  - 窗口管理器

## 屏幕截图

![](./images/ubuntu.png)

![](./images/windows.png)

## 从源代码构建

### 先决条件

#### Windows
- C 编译器 (GCC、MSVC 等)
- Windows SDK

#### Linux
- GCC 或 Clang
- X11 开发库
- 基本开发工具

### 编译

#### Windows

```bash
git clone https://github.com/EasyCam/C_SysInfo.git
cd C_SysInfo
gcc -o c_sys_info.exe src/c_sys_info.c
./c_sys_info.exe
```

#### Linux

```bash
git clone https://github.com/EasyCam/C_SysInfo.git
cd C_SysInfo
gcc -o c_sys_info src/c_sys_info.c
./c_sys_info
```

## 使用方法

只需运行可执行文件：

```bash
./c_sys_info
```

程序将显示格式化的输出，其中包含它能够收集的所有系统信息。

## 实现细节

C_SysInfo 使用平台特定的 API 来收集系统信息：

- **Windows**：使用 Windows API 函数、WMI 查询和 CPUID 指令
- **Linux**：使用 `/proc` 和 `/sys` 中的系统文件、环境变量和命令行实用程序

## 贡献

欢迎贡献！请随时提交拉取请求或创建问题来报告错误和功能请求。

## 许可证

该项目根据 GNU 通用公共许可证 v3.0 (GPLv3) 授权 - 有关详细信息，请参见 [LICENSE](LICENSE) 文件。