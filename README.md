# C_SysInfo

A cross-platform system information tool written in C that displays detailed hardware and software information about your computer.

## Overview

C_SysInfo is a lightweight utility that collects and displays comprehensive system information, including details about your CPU, GPU, memory, operating system, and more. It works on both Windows and Linux systems, automatically detecting the platform and gathering relevant information.

## Features

- **Cross-platform support**: Works on both Windows and Linux
- **Hardware information**:
  - CPU model and core count
  - GPU details
  - Memory usage (RAM)
  - Disk usage
  - Motherboard information
  - BIOS version
  - Battery status (for laptops)
- **Software information**:
  - Operating system name and version
  - Kernel version
  - System uptime
  - Shell information
  - Desktop environment
  - Window manager

## Screenshots

![](./images/ubuntu.png)

![](./images/windows.png)

## Building from Source

### Prerequisites

#### Windows
- A C compiler (GCC, MSVC, etc.)
- Windows SDK

#### Linux
- GCC or Clang
- X11 development libraries
- Basic development tools

### Compilation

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

## Usage

Simply run the executable:

```bash
./c_sys_info
```

The program will display a formatted output with all the system information it could gather.

## Implementation Details

C_SysInfo uses platform-specific APIs to gather system information:

- **Windows**: Uses Windows API functions, WMI queries, and CPUID instructions
- **Linux**: Uses system files in `/proc` and `/sys`, environment variables, and command-line utilities

## Contributing

Contributions are welcome! Feel free to submit pull requests or create issues for bugs and feature requests.

## License

This project is licensed under the GNU General Public License v3.0 (GPLv3) - see the [LICENSE](LICENSE) file for details.
