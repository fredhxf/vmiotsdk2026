# VMIOT SDK 2026 - Zhiwu OS Software Development Kit

[![License](https://img.shields.io/badge/license-Proprietary-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://github.com/fredhxf/vmiotsdk2026)

## Introduction

**VMIOT SDK 2026** is a Software Development Kit for Zhiwu OS developed by **Saishang Communication**. It is a professional **embedded Python runtime platform** that provides complete Python development environment and runtime support for IoT devices. VMIOT SDK enables developers to rapidly develop IoT applications using Python on resource-constrained embedded devices while maintaining real-time performance and high efficiency.

### Key Features

- **AI Auto-Programming** - **Supports AI-assisted automatic programming**, greatly improving development efficiency and lowering barriers to entry
- **Highly Portable** - **Can be ported to any chip platform with sufficient resources**, flexibly adapting to various hardware architectures
- **Embedded Python Runtime Platform** - Lightweight Python runtime environment optimized for embedded devices
- **Real-time Task Scheduling** - Multi-task concurrency and real-time task management
- **Hardware Abstraction Layer** - Unified API for GPIO, ADC, I2C, UART, and other hardware interfaces
- **Network Programming** - Complete network communication protocol stack support
- **File System** - Embedded file system and I/O operation support
- **C Language Extension** - Support for C language module extensions, balancing performance and flexibility
- **Video Processing** - Built-in H.264 video encoding/decoding support
- **GPS Integration** - GPS positioning functionality interface
- **System Reliability** - Watchdog, system reset, and other reliability mechanisms

## AI Auto-Programming

### Revolutionary Development Experience

VMIOT SDK integrates advanced AI automatic programming capabilities, making embedded development more intelligent and efficient:

- **Intelligent Code Generation** - AI automatically generates Python code through natural language descriptions
- **Rapid Prototyping** - From concept to runnable code in just minutes
- **Lower Technical Barriers** - No deep embedded development experience required, AI assists with complex logic
- **Code Optimization Suggestions** - AI analyzes code and provides performance optimization recommendations
- **Error Diagnosis and Fixing** - Automatically identifies code issues and provides solutions
- **Sample Code Learning** - AI recommends the most suitable sample code based on requirements

### AI Programming Application Scenarios

1. **Rapid Prototype Validation** - Quickly implement product prototypes to validate business logic
2. **Education and Training** - Help beginners quickly get started with embedded development
3. **Productivity Boost** - Professional developers can significantly improve coding efficiency
4. **Code Quality Enhancement** - AI assists in generating high-quality, standardized code
5. **Knowledge Accumulation** - AI continuously learns project code, providing increasingly accurate suggestions

## Platform Portability

### Wide Hardware Compatibility

VMIOT SDK was designed with cross-platform portability from the ground up and **can be easily ported to any chip with sufficient resources**:

- **ARM Cortex-M Series** - Mainstream MCUs like STM32, NXP, etc.
- **ARM Cortex-A Series** - High-performance application processors
- **RISC-V Architecture** - Emerging open-source instruction set architecture
- **MIPS Architecture** - Various embedded processors
- **x86 Architecture** - Industrial PCs and gateway devices

### Resource Requirements

Minimum system requirements:
- **RAM**: 128KB or more
- **Flash**: 512KB or more
- **CPU**: 50MHz or higher frequency

Recommended configuration:
- **RAM**: 256KB-1MB
- **Flash**: 1MB-4MB
- **CPU**: 100MHz or higher

### Porting Advantages

1. **Modular Design** - Hardware abstraction layer separated from core runtime, easy to adapt to different platforms
2. **Minimal Dependencies** - Core functionality doesn't depend on specific operating systems, can run on bare metal or RTOS
3. **Standard Interfaces** - Provides standard HAL interface specifications to simplify porting work
4. **Technical Support** - Professional porting guidance and technical support services available

## Quick Start

### System Requirements

- Windows Operating System
- Minimum RAM: 128MB
- Storage: At least 50MB free space

### Installation Steps

1. **Download SDK**
   ```bash
   git clone https://github.com/fredhxf/vmiotsdk2026.git
   cd vmiotsdk2026
   ```

2. **Run VMIOT Manager**
   - Navigate to the `vmiot` directory
   - Double-click to run `vmiotman.exe`
   - Click the "Run" button, if you see "Hello VMIOT" output, the SDK is successfully installed

3. **Run Sample Code**
   - Select an example of interest in the `samples` directory
   - You can open the example directory in `vmiotman.exe` for testing

## Directory Structure

```
vmiotsdk2026/
├── vmiot/                    # SDK Core Directory
│   ├── vmiotman.exe         # VMIOT Manager (IDE)
│   ├── vm.exe               # VMIOT Virtual Machine
│   ├── vmcapi.dll           # C API Dynamic Link Library
│   ├── vmiotextmod.dll      # Extension Module
│   ├── python27.dll         # Python Runtime
│   ├── library.zip          # Python Standard Library
│   ├── libtcc.dll           # TCC Compiler
│   ├── ssvh264.data         # H.264 Codec Data
│   └── sdk/                 # SDK Dependencies
│
├── samples/                  # Sample Code
│   ├── 01 Python Basics/    # Python Programming Fundamentals
│   ├── 02 Task Programming/ # Multi-task and Concurrent Programming
│   ├── 03 Job Programming/  # Job Task Management
│   ├── 04 File and IO/      # File Operations and IO Control
│   ├── 05 Network Programming/ # Network Communication
│   ├── 06 Configuration Management/ # System Configuration
│   ├── 07 System Reset and Watchdog/ # System Reliability
│   ├── 08 VMIOT and C Language/ # C Language Integration
│   ├── 09 VMIOT Advanced Features/ # Advanced Features
│   ├── 10 VMIOT and GPS/    # GPS Positioning Integration
│   ├── 11 VMIOT and Video/  # Video Processing
│   └── 12 Miscellaneous/    # Other Functionality Examples
│
├── doc/                      # Documentation
│   ├── ZhiwuOS_Deep_Dive_2026_v2.9.pdf  # In-depth Tutorial
│   ├── VMIOT_Programming_Manual_v32.pdf # Programming Manual
│   ├── VMIOT_Introduction.pdf          # SDK Introduction
│   ├── Creating_VMIOT_Project.pdf      # Project Creation Guide
│   ├── VMIOTMAN_User_Guide.pdf         # Manager User Guide
│   └── VMIOT_Presentation.pdf          # Product Presentation
│
├── ai_programming_md/       # AI Programming Assistant Docs
└── readme.txt               # Quick Start Guide
```

## Main Function Modules

### 1. Task Management
VMIOT provides powerful multi-task management capabilities, supporting task creation, scheduling, synchronization, and communication.

### 2. Job Programming
The Job module provides batch task processing and scheduled task management functionality.

### 3. Hardware Interfaces
- GPIO Digital Input/Output
- ADC Analog-to-Digital Conversion
- I2C/SPI/UART Communication Interfaces
- PWM Pulse Width Modulation

### 4. Network Features
- TCP/UDP Communication
- HTTP Client/Server
- MQTT Protocol Support
- WebSocket Communication

### 5. File System
- Embedded File System
- Configuration File Management
- Logging System

### 6. System Functions
- Watchdog Timer
- System Reset
- Sleep/Wake-up
- Low Power Management

## Development Guide

### Using VMIOT Manager

VMIOT Manager (vmiotman.exe) is an integrated development environment providing:
- Code Editing
- Project Management
- Debugging Features
- Log Viewing

### Learning from Examples

We recommend studying the sample code in the following order:
1. Python Basics - Master fundamental syntax
2. Task Programming - Understand multi-task mechanisms
3. Job Programming - Learn task scheduling
4. File and IO - Master data persistence
5. Network Programming - Implement network communication
6. Hardware Interfaces - Control external devices

## Application Scenarios

VMIOT SDK is suitable for the following applications:

- **Industrial IoT** - Industrial equipment monitoring, data collection, remote control
- **Smart Agriculture** - Environmental monitoring, automated irrigation, precision agriculture
- **Smart Cities** - Street light management, environmental monitoring, smart parking
- **Smart Home** - Appliance control, security monitoring, energy management
- **Connected Vehicles** - Vehicle tracking, remote diagnostics, in-vehicle terminals
- **Healthcare** - Remote monitoring, medical devices, health monitoring

## Technical Advantages

1. **AI Auto-Programming** - **Supports AI-assisted automatic programming**, revolutionarily improving development efficiency and code quality
2. **Rapid Development** - Python language is concise and easy to use, significantly improving development efficiency
3. **Real-time Performance** - Supports real-time task scheduling to meet industrial control requirements
4. **Resource Efficiency** - Optimized for embedded environments with minimal resource usage
5. **Highly Portable** - **Can be ported to any chip with sufficient resources**, not limited by hardware platform
6. **Easy Extension** - Supports C language extensions for custom modules
7. **Complete Toolchain** - Provides IDE, debugger, simulator, and other development tools
8. **Rich Documentation** - Detailed programming manuals and sample code
9. **Mature and Stable** - Validated in multiple real-world projects

## Documentation Resources

- [Zhiwu OS Deep Dive](doc/智悟OS深入浅出_2026_v2.9.pdf) - Complete system tutorial
- [VMIOT Programming Manual](doc/VMIOT 编程手册v32.pdf) - API reference manual
- [Quick Start](doc/创建VMIOT新项目步骤.pdf) - Project creation steps
- [VMIOTMAN User Guide](doc/VMIOTMAN使用说明.pdf) - IDE usage guide

## Technical Support & Contact

If you encounter any issues while using VMIOT SDK or have business cooperation interests, please feel free to contact us through the following channels:

### Contact Email
- **Technical Support**: fred@svideo.com.cn
- **Business Cooperation**: 1296049833@qq.com

### Issue Reporting
- **GitHub Issues**: [Submit an Issue](https://github.com/fredhxf/vmiotsdk2026/issues)

We will respond to your email as soon as possible to provide professional technical support and services.

## Version History

### v2026 (Current Version)
- Optimized Python runtime performance
- Enhanced network communication stability
- Improved video processing capabilities
- Comprehensive documentation and examples

## License

This SDK is proprietary software of Saishang Communication. Please read and agree to the license agreement before use. Unauthorized commercial use is prohibited.

## About Saishang Communication

Saishang Communication is a high-tech enterprise focusing on IoT operating systems and embedded software development, dedicated to providing reliable software platforms and solutions for industrial IoT, smart hardware, and other fields.

---

**Copyright © 2020-2026 Saishang Communication. All rights reserved.**
