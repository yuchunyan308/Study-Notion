# 主流操作系统、服务器、NGINX 与互联网基础设施全景手册

> **文档用途：** 系统梳理 Windows、Linux、服务器、网络、NGINX、数据库、虚拟化、Docker、Kubernetes、云计算和运维安全等基础知识，作为长期学习、查阅和实践的参考资料。  
> **学习定位：** 面向希望从基础概念逐步理解服务器技术，并最终能够在个人电脑上搭建完整 Web 服务环境的学习者。

---

## 目录

- [一、先建立完整的技术体系认知](#一先建立完整的技术体系认知)
- [二、操作系统：Windows、Linux、macOS、Unix](#二操作系统windowslinuxmacosunix)
  - [1. 操作系统负责什么](#1-操作系统负责什么)
  - [2. Windows 操作系统](#2-windows-操作系统)
  - [3. Linux 操作系统](#3-linux-操作系统)
  - [4. macOS、Unix 与 BSD](#4-macosunix-与-bsd)
- [三、服务器：Server 到底是什么](#三服务器server-到底是什么)
  - [1. 服务器的本质](#1-服务器的本质)
  - [2. 服务器硬件组成](#2-服务器硬件组成)
  - [3. 服务器物理形态](#3-服务器物理形态)
  - [4. 服务器按用途分类](#4-服务器按用途分类)
  - [5. 服务器如何工作](#5-服务器如何工作)
- [四、NGINX：Web 服务与流量入口](#四nginxweb-服务与流量入口)
  - [1. NGINX 是什么](#1-nginx-是什么)
  - [2. Web 服务器](#2-web-服务器)
  - [3. 正向代理与反向代理](#3-正向代理与反向代理)
  - [4. 负载均衡](#4-负载均衡)
  - [5. NGINX 工作架构](#5-nginx-工作架构)
  - [6. 安装与常用命令](#6-安装与常用命令)
  - [7. 配置文件结构](#7-配置文件结构)
  - [8. 反向代理配置示例](#8-反向代理配置示例)
  - [9. NGINX、Apache、Caddy、HAProxy 对比](#9-nginxapachecaddyhaproxy-对比)
- [五、Web 网站与应用服务器](#五web-网站与应用服务器)
- [六、数据库：数据存储核心](#六数据库数据存储核心)
- [七、虚拟化技术：一台服务器如何变成多台](#七虚拟化技术一台服务器如何变成多台)
- [八、Docker 与 Kubernetes](#八docker-与-kubernetes)
- [九、计算机网络：服务器之间如何通信](#九计算机网络服务器之间如何通信)
- [十、服务器安全](#十服务器安全)
- [十一、云计算：从自建服务器到云服务](#十一云计算从自建服务器到云服务)
- [十二、完整网站如何部署上线](#十二完整网站如何部署上线)
- [十三、服务器运维与监控](#十三服务器运维与监控)
- [十四、主流服务器软件与技术生态总览](#十四主流服务器软件与技术生态总览)
- [十五、个人服务器实验室：从 Windows 电脑开始](#十五个人服务器实验室从-windows-电脑开始)
- [十六、核心概念速查表](#十六核心概念速查表)
- [十七、官方学习资料与文档入口](#十七官方学习资料与文档入口)
- [十八、总结与推荐学习顺序](#十八总结与推荐学习顺序)
- [附录 A：常见 Linux 命令速查](#附录-a常见-linux-命令速查)
- [附录 B：常见网络端口速查](#附录-b常见网络端口速查)
- [附录 C：实践项目建议](#附录-c实践项目建议)

---

# 一、先建立完整的技术体系认知

如果要系统理解 Windows、Linux、服务器、NGINX，以及它们之间的关系，实际上是在学习一套完整的计算机软件基础设施体系。

这些技术不是相互独立的产品，而是共同组成互联网、网站、云计算、企业系统、数据库和 Web 应用的基础设施。

例如，用户在浏览器中访问一个网站，背后可能涉及：

1. 用户电脑运行 Windows、macOS 或 Linux。
2. 浏览器通过网络向远程服务器发送请求。
3. 服务器运行 Linux 或 Windows Server 等操作系统。
4. NGINX 等 Web 服务软件接收 HTTP/HTTPS 请求。
5. NGINX 将动态请求转发给后端应用程序。
6. 后端程序查询数据库、缓存或其他服务。
7. 处理结果经网络返回浏览器。

## 1. 计算机基础设施的逻辑分层

```text
┌──────────────────────────────────────────────┐
│ 第 8 层：用户应用                             │
│ 浏览器、桌面软件、移动 App、企业管理系统       │
├──────────────────────────────────────────────┤
│ 第 7 层：应用服务                             │
│ 网站后端、API、业务逻辑、应用服务器            │
├──────────────────────────────────────────────┤
│ 第 6 层：Web 服务与反向代理                   │
│ NGINX、Apache、Caddy、负载均衡                │
├──────────────────────────────────────────────┤
│ 第 5 层：数据服务                             │
│ MySQL、PostgreSQL、Redis、MongoDB             │
├──────────────────────────────────────────────┤
│ 第 4 层：运行环境与虚拟化                     │
│ Docker、Kubernetes、虚拟机、JVM、Python        │
├──────────────────────────────────────────────┤
│ 第 3 层：操作系统                             │
│ Windows、Linux、macOS、Unix、BSD              │
├──────────────────────────────────────────────┤
│ 第 2 层：硬件与计算资源                       │
│ CPU、内存、硬盘、GPU、网卡                    │
├──────────────────────────────────────────────┤
│ 第 1 层：网络与通信基础设施                   │
│ TCP/IP、DNS、路由器、交换机、防火墙            │
└──────────────────────────────────────────────┘
```

这是便于学习的逻辑分层，并不是严格的 OSI 或 TCP/IP 协议分层。实际系统中，很多组件会跨越多个层次。例如，数据库可以运行在物理服务器、虚拟机或容器中；NGINX 可以运行在 Linux、Windows 或 BSD 系统上。

## 2. 主要技术分类

| 技术类别 | 代表产品或技术 | 主要作用 |
|---|---|---|
| 桌面操作系统 | Windows、macOS | 个人电脑运行环境 |
| 服务器操作系统 | Ubuntu Server、RHEL、Windows Server | 管理服务器资源 |
| Unix / BSD 系统 | FreeBSD、OpenBSD、Solaris | 多用户、多任务系统环境 |
| Web 服务器 | NGINX、Apache | 处理 HTTP 请求 |
| 应用服务器 | Tomcat、Gunicorn、Uvicorn | 运行应用程序 |
| 数据库 | MySQL、PostgreSQL | 存储和管理业务数据 |
| 缓存系统 | Redis、Memcached | 加速数据访问 |
| 容器平台 | Docker、Podman | 隔离和部署应用 |
| 容器编排 | Kubernetes | 管理容器集群 |
| 云计算平台 | AWS、Azure、阿里云等 | 提供计算、存储和网络资源 |
| 网络服务 | DNS、CDN、VPN | 域名解析、内容加速和网络连接 |
| 安全系统 | 防火墙、WAF、IDS/IPS | 防护网络和系统 |

---

# 二、操作系统：Windows、Linux、macOS、Unix

操作系统（Operating System，简称 OS）是计算机最核心的基础软件之一，负责协调硬件和软件之间的关系，为应用程序提供运行环境。

## 1. 操作系统负责什么

假设电脑同时运行 Chrome 浏览器、Python 程序、微信、文件管理器和音乐播放器。这些程序都需要 CPU、内存、硬盘、网络和其他硬件资源。操作系统负责统一管理和分配这些资源。

| 核心功能 | 具体工作 |
|---|---|
| 进程管理 | 创建、调度、暂停和终止运行中的程序 |
| 内存管理 | 分配内存、管理虚拟内存、进行内存保护 |
| 文件系统 | 管理文件、目录、权限和磁盘空间 |
| 设备管理 | 管理硬盘、键盘、显卡、网卡等设备 |
| 网络管理 | 为应用程序提供网络通信能力 |
| 用户管理 | 管理账户、用户组和访问权限 |
| 安全管理 | 隔离进程、控制资源访问和权限边界 |
| 系统接口 | 向应用程序提供系统调用和 API |

### 操作系统的内部结构

```text
┌──────────────────────────────────────┐
│ 用户空间 User Space                   │
│ 浏览器、桌面应用、命令行工具、服务程序 │
├──────────────────────────────────────┤
│ 系统调用接口 System Calls             │
│ 应用程序向内核申请系统服务的入口       │
├──────────────────────────────────────┤
│ 内核空间 Kernel Space                 │
│ 进程、内存、文件系统、设备、网络管理   │
├──────────────────────────────────────┤
│ 硬件 Hardware                         │
│ CPU、内存、硬盘、网卡、显卡            │
└──────────────────────────────────────┘
```

- **用户空间（User Space）：** 普通应用程序运行的环境。
- **系统调用（System Calls）：** 应用向内核请求服务的标准入口。
- **内核空间（Kernel Space）：** 操作系统核心代码运行的区域。
- **硬件层（Hardware）：** CPU、内存、磁盘和网卡等物理设备。

其中，**内核（Kernel）**是操作系统最核心的部分，负责协调硬件资源，并为上层软件提供基础能力。

## 2. Windows 操作系统

**Microsoft Windows** 是微软开发的操作系统系列，采用 Windows NT 内核体系，广泛用于个人电脑、企业办公、专业软件、游戏和部分服务器环境。

官方网站：[Microsoft Windows](https://www.microsoft.com/windows)

### Windows 主要版本

| 版本 | 定位或说明 |
|---|---|
| Windows 7 | 经典桌面操作系统，已停止常规支持 |
| Windows 10 | 广泛使用的桌面系统，常规支持已结束；部分设备或版本可能适用扩展支持安排 |
| Windows 11 | 新一代主流桌面系统 |
| Windows Server 2016 | 企业服务器操作系统 |
| Windows Server 2019 | 企业服务器操作系统 |
| Windows Server 2022 | 企业服务器操作系统 |
| Windows Server 2025 | 新一代服务器操作系统 |

### Windows 的主要特点

1. **图形界面完善：** 桌面、任务栏、窗口、资源管理器、设置面板等体验成熟。
2. **软件生态丰富：** Office、Adobe、AutoCAD、工业设计软件和大量企业软件支持 Windows。
3. **NT 内核体系：** 提供进程管理、线程调度、虚拟内存、权限管理等机制。
4. **企业管理能力：** 包括 Active Directory、组策略、PowerShell、Hyper-V、IIS 等。

### Windows 相关企业技术

| 技术 | 作用 |
|---|---|
| Active Directory | 企业目录与身份管理 |
| Group Policy | 集中管理 Windows 用户和设备策略 |
| PowerShell | 系统管理和自动化脚本环境 |
| Hyper-V | 微软虚拟化平台 |
| IIS | 微软 Web 服务器平台 |

### Windows 常用命令

在 CMD 或 PowerShell 中运行：

```powershell
# 查看 Windows 版本窗口
winver

# 查看 IP 地址、网关和 DNS 等网络信息
ipconfig

# 查看网络连接和端口占用情况
netstat -ano

# 查看正在运行的进程
tasklist

# 查看磁盘卷
Get-Volume

# 查看系统信息
systeminfo

# 查看系统服务
Get-Service

# 查看正在监听的 TCP 端口
Get-NetTCPConnection -State Listen
```

Windows 不只是桌面操作系统，也可以承担网站、数据库、文件共享、身份认证等服务器任务。

## 3. Linux 操作系统

Linux 是服务器、云计算、超级计算机、嵌入式设备和开发环境中的重要基础。

- Linux 内核最初由 Linus Torvalds 于 1991 年发布。
- Linux Kernel 指 Linux 内核本身。
- Linux Distribution 指以 Linux 内核为基础，组合软件包、工具、系统服务和管理体系形成的完整操作系统发行版。

官方网站：[Linux Kernel](https://www.kernel.org/)

### 主流 Linux 发行版

#### Ubuntu

- 基于 Debian。
- 同时提供桌面版和服务器版。
- 社区和技术资料丰富。
- 常用于云服务器、Web 应用、开发和 Docker 环境。
- 适合作为初学 Linux 的入口之一。

官网：[Ubuntu](https://ubuntu.com/)

#### Debian

- 历史悠久的社区发行版。
- 重视稳定性和自由软件。
- 软件包管理成熟。
- 是 Ubuntu 的上游基础之一。

官网：[Debian](https://www.debian.org/)

#### Red Hat Enterprise Linux（RHEL）

- 面向企业的商业 Linux 发行版。
- 采用商业订阅和企业技术支持模式。
- 常见于企业服务器、数据库和关键业务系统。
- 属于 RPM 软件包生态。

官网：[Red Hat Enterprise Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)

#### Rocky Linux

- 企业级社区 Linux 发行版。
- 与 RHEL 生态兼容。
- 常用于希望使用稳定 RPM 生态的服务器环境。

官网：[Rocky Linux](https://rockylinux.org/)

#### AlmaLinux

- 企业级社区 Linux 发行版。
- 面向 RHEL 兼容生态。
- 适合长期运行的服务器环境。

官网：[AlmaLinux](https://almalinux.org/)

#### Arch Linux

- 采用滚动更新模式。
- 高度自由、可定制。
- 适合希望深入理解 Linux 组件和系统配置的学习者。
- 需要用户主动管理系统和更新。

官网：[Arch Linux](https://archlinux.org/)

### Linux 发行版之间的关系

Linux 发行版可以按软件包生态和发展渊源大致理解为不同家族：

| Debian 系及相关发行版 | Red Hat 系及相关发行版 |
|---|---|
| Debian | Fedora |
| Ubuntu | RHEL |
| Linux Mint | Rocky Linux |
| Kali Linux | AlmaLinux |
| Pop!_OS | CentOS Stream |

这是一种便于理解的家族关系示意，不代表表中所有系统都是简单的直接派生关系。

### Linux 的主要优势

1. **开源：** 可以研究和修改大量系统源代码。
2. **稳定：** 适合长时间运行的服务。
3. **灵活：** 可以根据用途裁剪系统组件。
4. **自动化能力强：** 命令行和脚本工具丰富。
5. **生态完善：** 云计算、容器、Web 服务和开发工具广泛支持。
6. **资源效率：** 可以使用没有图形桌面的精简服务器环境。

## 4. macOS、Unix 与 BSD

### macOS

- 苹果开发的 Mac 电脑操作系统。
- 基于 Darwin。
- Darwin 包含 XNU 混合内核以及 BSD 等技术。
- 面向苹果 Mac 电脑。
- 具备成熟的 Unix 技术基础，并获得 UNIX 03 认证。

官网：[Apple macOS](https://www.apple.com/macos/)

### FreeBSD

- 开源类 Unix 操作系统。
- 网络和存储能力成熟。
- 常见于服务器、网络设备和存储系统。

官网：[FreeBSD](https://www.freebsd.org/)

### OpenBSD

- 重视安全性、代码审计和安全默认配置。
- 常用于对安全配置有较高要求的场景。

官网：[OpenBSD](https://www.openbsd.org/)

### Oracle Solaris

- 企业级 Unix 系统。
- 曾广泛用于大型企业服务器。
- 是传统企业 IT 体系中的重要系统之一。

官网：[Oracle Solaris](https://www.oracle.com/solaris/)

### Linux 与 Unix 的关系

- **Unix：** 起源于 20 世纪 60 年代末至 70 年代初的操作系统体系。
- **Linux：** 1991 年开始开发的类 Unix 内核。
- **BSD：** 源自早期 Unix 的重要分支。
- **macOS：** 使用 Darwin、XNU 和 BSD 等技术，并获得 UNIX 03 认证。

Linux 在设计理念、命令行和系统接口方面与 Unix 有许多相似之处，但 Linux 本身并不是传统意义上的 Unix 系统。

---

# 三、服务器：Server 到底是什么

## 1. 服务器的本质

服务器（Server）不是某一种特定操作系统，也不一定是一种特殊电脑。它本质上是为其他计算机或客户端提供计算、存储、网络、数据处理等服务的设备或软件系统。

例如：

- 网站服务器向浏览器提供网页。
- 微信服务器处理登录验证和消息同步。
- 网盘服务器存储和读取文件。
- 数据库服务器处理查询和数据写入。

需要区分两个概念：

| 概念 | 解释 |
|---|---|
| 物理服务器 | 实际存在的计算机硬件设备 |
| 逻辑服务器 | 运行在物理硬件、虚拟机或容器中的服务实例 |

一台物理服务器可以运行多台虚拟服务器；一项逻辑服务也可以由多个物理节点共同提供。

## 2. 服务器硬件组成

| 硬件 | 作用 |
|---|---|
| CPU | 执行程序、处理计算任务 |
| 内存 RAM | 临时存储运行中的数据 |
| HDD | 大容量机械存储 |
| SSD / NVMe | 高速数据读写 |
| RAID 控制器 | 管理多块磁盘的冗余或性能配置 |
| 网卡 NIC | 服务器网络通信 |
| 电源 PSU | 为硬件供电 |
| 散热系统 | 控制设备运行温度 |
| 主板 | 连接和协调各硬件组件 |

### 服务器 CPU

常见服务器处理器系列：

- Intel Xeon：英特尔服务器处理器系列。
- AMD EPYC：AMD 服务器处理器系列。
- Ampere Altra：Arm 架构服务器处理器系列。
- AWS Graviton：亚马逊云 Arm 架构处理器系列。

服务器 CPU 通常更注重：

- 多核心、多线程能力。
- 大容量内存支持。
- ECC 内存支持。
- 多路处理器配置（取决于平台）。
- PCIe 扩展能力。
- 长时间运行和平台可靠性。

### 服务器内存

ECC（Error-Correcting Code）内存可以检测并纠正一定范围的内存错误，降低内存错误导致系统异常的风险。

常见类型包括：

- DDR4 ECC RDIMM。
- DDR5 ECC RDIMM。
- LRDIMM。

并非所有服务器都使用相同类型的 ECC 内存，必须根据 CPU、主板和平台规格选择。

### 服务器硬盘

| 类型 | 特点 | 常见用途 |
|---|---|---|
| HDD | 大容量、单位容量成本较低 | 文件存储、备份 |
| SATA SSD | 相比机械硬盘速度更快 | 通用业务 |
| NVMe SSD | 高性能、低延迟 | 数据库、高性能计算 |
| 企业级 SSD | 更重视耐久性和可靠性 | 关键业务 |
| SAS HDD/SSD | 常见企业存储接口 | 传统企业存储系统 |

## 3. 服务器物理形态

### 塔式服务器（Tower Server）

- 外观类似大型台式机。
- 适合小型企业或办公室。
- 部署相对简单。
- 扩展较方便。
- 常用于文件共享、内部应用和小型业务系统。

### 机架式服务器（Rack Server）

- 安装在标准服务器机柜中。
- 常见规格包括 1U、2U、4U 等。
- 适合数据中心集中部署。
- 便于统一供电、散热和管理。

### 刀片服务器（Blade Server）

- 多个计算模块安装在统一机箱内。
- 可以共享供电、散热和管理设施。
- 计算密度较高。
- 适合规模化企业数据中心。

### GPU 服务器

- 搭载一块或多块 GPU。
- 用于 AI 训练、推理、科学计算和图像处理。
- 通常需要更强的供电、散热和高速互连能力。

## 4. 服务器按用途分类

| 服务器类型 | 核心职责 | 典型软件或技术 |
|---|---|---|
| Web 服务器 | 提供网页和 HTTP 服务 | NGINX、Apache |
| 应用服务器 | 运行应用业务程序 | Tomcat、Gunicorn、Uvicorn |
| 数据库服务器 | 管理业务数据 | MySQL、PostgreSQL |
| 文件服务器 | 文件共享与存储 | Samba、NFS |
| 邮件服务器 | 邮件收发和投递 | Postfix、Dovecot |
| DNS 服务器 | 域名解析 | BIND、Unbound |
| 缓存服务器 | 高速缓存和数据结构服务 | Redis、Memcached |
| 游戏服务器 | 处理多人游戏逻辑 | 游戏服务端程序 |
| AI 服务器 | AI 训练和推理 | PyTorch、TensorRT |
| 代理服务器 | 转发和管理网络流量 | NGINX、HAProxy |
| 虚拟化服务器 | 运行虚拟机 | Proxmox VE、VMware ESXi、Hyper-V |

以上是按功能分类，不意味着每种服务器都必须使用独立硬件。一台 Linux 服务器可以同时运行 NGINX、Python 应用、Redis 和 PostgreSQL，但生产环境是否需要拆分，要根据负载、安全、可靠性和维护要求判断。

## 5. 服务器如何工作

当用户在浏览器输入：

```text
https://example.com
```

背后大致经历：

1. 浏览器检查本地 DNS 缓存。
2. DNS 将域名解析为 IP 地址。
3. 浏览器与服务器建立网络连接。
4. 通过 TLS 建立 HTTPS 加密通信。
5. 浏览器发送 HTTP 请求。
6. 服务器接收并处理请求。
7. 服务器返回 HTML、CSS、JavaScript、图片等资源。
8. 浏览器解析资源并展示网页。

这就是典型的客户端—服务器架构（Client-Server Architecture）。

---

# 四、NGINX：Web 服务与流量入口

NGINX（读作 Engine X）是一个高性能 Web 服务器、反向代理、负载均衡和缓存软件。它不是操作系统，也不是 Linux 的组成部分，而是可以安装在 Linux、Windows、FreeBSD 等系统上的独立软件。

官方网站：[NGINX](https://nginx.org/)  
官方文档：[NGINX Documentation](https://nginx.org/en/docs/)

## 1. NGINX 是什么

NGINX 主要承担以下职责：

1. **Web 服务器：** 提供 HTML、图片、CSS、JavaScript 等静态资源。
2. **反向代理：** 接收客户端请求，再转发给后端应用。
3. **负载均衡：** 将请求分配给多台后端服务器。
4. **内容缓存：** 缓存资源，减少重复处理和后端压力。
5. **TCP/UDP 代理及邮件代理：** 在相应配置和模块支持下代理其他网络服务。

## 2. Web 服务器

假设有一个网站目录：

```text
mywebsite/
├── index.html
├── about.html
├── style.css
├── app.js
└── images/
    ├── logo.png
    └── banner.jpg
```

这些文件放在服务器上，Web 服务器根据用户请求读取对应资源并发送给浏览器。

一个简单的 NGINX 站点配置：

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/mywebsite;
    index index.html;
}
```

配置含义：

- `listen 80`：监听 HTTP 的 80 端口。
- `server_name`：指定网站域名。
- `root`：网站文件所在目录。
- `index`：设置默认首页文件。

## 3. 正向代理与反向代理

### 正向代理（Forward Proxy）

正向代理主要代表客户端访问外部资源。客户端知道代理的存在，并将请求交给代理服务器，再由代理服务器访问目标网站。

```text
用户电脑
   │
   ▼
正向代理服务器
   │
   ▼
目标网站
```

常见场景：企业网络代理、客户端访问代理等。

### 反向代理（Reverse Proxy）

反向代理主要代表服务端接收客户端请求，再把请求转发给内部的一台或多台后端服务。客户端通常只需要访问统一入口，不需要知道内部应用服务器的具体地址。

```text
浏览器用户
    │
    ▼
NGINX 反向代理
    │
    ├────────► 后端服务器 A
    │
    └────────► 后端服务器 B
```

反向代理的典型过程：

1. 用户访问网站。
2. 请求到达 NGINX。
3. NGINX 根据域名、路径或其他规则判断目标。
4. NGINX 将请求转发给后端服务器。
5. 后端处理业务并返回结果。
6. NGINX 将响应发送给用户。

反向代理可以统一入口、隐藏内部服务地址、集中处理 TLS、路由请求和实施部分访问控制，但它本身不自动保证整个系统安全。

## 4. 负载均衡

当网站访问量上升，单台后端服务器可能出现 CPU 占用过高、内存不足、网络连接过多、响应变慢等问题。可以部署多台后端服务器，并由 NGINX 将请求分发给它们。

```text
              用户请求
                  │
                  ▼
                NGINX
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
      服务 A     服务 B     服务 C
```

常见负载均衡策略：

| 策略 | 工作原理 |
|---|---|
| Round Robin | 轮询分配请求 |
| Least Connections | 优先选择活动连接较少的服务器 |
| IP Hash | 根据客户端 IP 哈希选择后端 |
| Weighted | 根据后端权重分配流量 |

轮询是常见的默认分配方式之一。负载均衡并不等于自动解决全部故障，还要考虑健康检查、会话状态、数据一致性、故障切换和容量规划。

官方资料：[NGINX HTTP Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)

## 5. NGINX 工作架构

NGINX 的重要特点之一是事件驱动和非阻塞 I/O 架构。

主要进程包括：

- **Master Process（主进程）：** 读取配置文件、管理 Worker、执行配置重载和管理工作进程生命周期。
- **Worker Process（工作进程）：** 接收客户端连接、处理 HTTP 请求、读取静态文件、转发请求并返回响应。

```text
                 Master Process
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       Worker 1     Worker 2     Worker 3
          │            │            │
          └────────处理客户端连接────┘
```

事件驱动和非阻塞 I/O 是 NGINX 能够高效处理大量并发连接的重要原因之一。实际性能仍取决于硬件、配置、网络、后端应用和请求类型。

## 6. 安装与常用命令

以 Ubuntu Server 为例：

### 安装

```bash
sudo apt update
sudo apt install nginx -y
```

### 服务管理

```bash
# 启动
sudo systemctl start nginx

# 设置开机启动
sudo systemctl enable nginx

# 查看状态
sudo systemctl status nginx

# 停止
sudo systemctl stop nginx

# 重启
sudo systemctl restart nginx

# 检查配置语法
sudo nginx -t

# 平滑重载配置
sudo nginx -s reload

# 查看版本
nginx -v

# 查看 NGINX 进程
ps aux | grep nginx

# 查看监听端口
sudo ss -lntp
```

修改配置后，建议先运行 `sudo nginx -t` 检查语法，通过后再重载配置。

## 7. NGINX 配置文件结构

常见目录结构如下，不同发行版、软件包来源和安装方式可能有所不同：

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
│   └── example.conf
├── sites-available/
├── sites-enabled/
├── snippets/
└── mime.types

/var/www/
└── html/

/var/log/nginx/
├── access.log
└── error.log
```

| 文件或目录 | 作用 |
|---|---|
| `nginx.conf` | 主配置文件 |
| `conf.d/` | 附加配置目录 |
| `sites-available/` | 可用站点配置，Debian/Ubuntu 系常见 |
| `sites-enabled/` | 已启用站点配置，Debian/Ubuntu 系常见 |
| `snippets/` | 可复用配置片段 |
| `mime.types` | 文件扩展名与 MIME 类型映射 |
| `/var/www/` | 常见网站文件目录 |
| `access.log` | 访问日志 |
| `error.log` | 错误日志 |

## 8. 反向代理配置示例

假设有一个 Python Web 应用运行在：

```text
127.0.0.1:8000
```

希望用户访问 `https://example.com`，由 NGINX 把请求转发给 Python 应用。

HTTP 基础示例：

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

数据流：

```text
浏览器
  │ HTTP 请求
  ▼
NGINX :80
  │ 反向代理
  ▼
Python 应用 :8000
```

如果需要 HTTPS，还要配置 TLS 证书、HTTPS 监听端口和相应的安全参数。生产部署还应考虑 HTTP 到 HTTPS 的重定向、请求体大小、超时、日志和后端健康状态。

## 9. NGINX、Apache、Caddy、HAProxy 对比

| 软件 | 主要定位 | 特点与常见用途 |
|---|---|---|
| NGINX | Web 服务、反向代理、负载均衡 | 静态资源、HTTP 代理、流量入口 |
| Apache HTTP Server | Web 服务器 | 历史悠久、模块体系丰富、`.htaccess` 等配置方式常见 |
| Caddy | Web 服务器、反向代理 | 自动 HTTPS 能力突出，配置相对简洁 |
| HAProxy | 代理和负载均衡 | 专注 TCP/HTTP 流量分发和高可用场景 |

这几种软件的功能存在重叠，并不是必须同时使用或只能四选一。应根据需求、现有技术栈、运维能力和部署规模选择。

官网：

- [NGINX](https://nginx.org/)
- [Apache HTTP Server](https://httpd.apache.org/)
- [Caddy](https://caddyserver.com/)
- [HAProxy](https://www.haproxy.org/)

---

# 五、Web 网站与应用服务器

## 1. 前端、后端、数据库

一个完整的网站通常可以拆分为前端、后端和数据存储三个主要部分。

```text
浏览器 / 客户端
      │
      ▼
前端界面（HTML / CSS / JavaScript）
      │ HTTP / API
      ▼
后端应用（业务逻辑、身份验证、权限、数据处理）
      │
      ▼
数据库 / 缓存 / 文件存储
```

### 前端（Frontend）

前端负责用户看到和操作的部分。

| 技术 | 作用 |
|---|---|
| HTML | 定义网页结构 |
| CSS | 控制网页样式和布局 |
| JavaScript | 实现交互逻辑 |
| TypeScript | 在 JavaScript 基础上增加类型系统 |
| React | 前端 UI 库 |
| Vue | 前端框架 |
| Angular | 前端框架 |

### 后端（Backend）

后端负责业务处理，例如用户注册、登录验证、权限判断、数据查询、订单处理、文件处理和 API 接口。

| 语言 | 常见框架或平台 |
|---|---|
| Python | Django、Flask、FastAPI |
| Java | Spring Boot |
| JavaScript | Node.js、Express、NestJS |
| PHP | Laravel、Symfony |
| C# | ASP.NET Core |
| Go | Gin、Echo |
| Ruby | Ruby on Rails |

### 数据库（Database）

数据库负责保存用户账户、商品信息、订单、交易记录、系统配置和操作日志等数据。

## 2. Web 服务器和应用服务器有什么区别

假设开发了一个 Python 网站：

```text
用户浏览器
    │
    ▼
  NGINX
    │
    ▼
Python 应用服务（Gunicorn / Uvicorn 等）
    │
    ▼
  MySQL
```

- **NGINX：** 接收 HTTP 请求、处理静态文件、反向代理、TLS 终止和流量分发等。
- **Python 应用：** 执行业务逻辑，生成 API 或动态网页响应。
- **MySQL：** 保存业务数据。

Python 应用可以通过 Gunicorn 或 Uvicorn 等服务器运行。

### 常见应用服务器或运行服务

| 软件 | 主要用途 |
|---|---|
| Gunicorn | Python WSGI 应用服务器 |
| Uvicorn | Python ASGI 服务器 |
| uWSGI | Python 应用服务器 |
| Tomcat | Java Servlet/JSP 容器 |
| Node.js | JavaScript 服务端运行环境 |
| Kestrel | ASP.NET Core Web 服务器 |

Web 服务器不一定等于应用服务器，应用服务器也不一定需要额外的 Web 服务器。例如 Uvicorn 本身就能接收 HTTP 请求，只是在生产环境中经常会在前面增加 NGINX 或其他代理，用于统一入口、TLS、访问控制和流量管理。

---

# 六、数据库：数据存储核心

数据库是绝大多数现代应用系统都离不开的基础设施。

## 1. 关系型数据库（SQL）

### MySQL

- 使用广泛。
- 常用于网站和业务系统。
- 属于关系型数据库。
- 提供开源社区版及其他商业产品形态。

官网：[MySQL](https://www.mysql.com/)

### PostgreSQL

- 功能丰富。
- 支持复杂查询和丰富的数据类型。
- 扩展能力强。
- 适合复杂业务和数据系统。

官网：[PostgreSQL](https://www.postgresql.org/)

### Microsoft SQL Server

- 微软数据库产品。
- 企业应用广泛。
- 与 .NET 和微软企业生态结合紧密。

官网：[Microsoft SQL Server](https://www.microsoft.com/sql-server)

### Oracle Database

- 企业级关系型数据库。
- 常见于大型企业核心业务系统。
- 具有成熟的事务、管理和高可用能力。

官网：[Oracle Database](https://www.oracle.com/database/)

### SQL 基础示例

关系型数据库通常采用表格结构。例如用户表 `users`：

| id | username | age |
|---:|---|---:|
| 1 | Zhang | 25 |
| 2 | Wang | 30 |
| 3 | Li | 28 |

查询全部用户：

```sql
SELECT * FROM users;
```

查询年龄大于 25 岁的用户：

```sql
SELECT * FROM users
WHERE age > 25;
```

插入一条用户记录：

```sql
INSERT INTO users (username, age)
VALUES ('Chen', 26);
```

## 2. 非关系型数据库（NoSQL）及其他数据系统

### MongoDB

- 文档型数据库。
- 常使用 BSON 格式保存文档。
- 适合文档结构、字段变化较灵活的数据场景。

官网：[MongoDB](https://www.mongodb.com/)

### Redis

- 内存数据结构存储系统。
- 常用于缓存、会话、计数、队列和其他低延迟数据访问场景。

官网：[Redis](https://redis.io/)

### Apache Cassandra

- 分布式宽列数据库。
- 适合特定的大规模分布式数据场景。

官网：[Apache Cassandra](https://cassandra.apache.org/)

### Elasticsearch

- 搜索和分析引擎。
- 擅长全文检索、日志检索和聚合分析。

官网：[Elastic](https://www.elastic.co/elasticsearch)

## 3. Redis 为什么重要

假设网站有大量用户访问相同的热门数据。如果每次访问都直接查询 MySQL，数据库可能承受大量重复请求。可以增加 Redis 缓存：

```text
用户
  │
  ▼
NGINX
  │
  ▼
后端应用
  │
  ▼
Redis 缓存
  │
  ├── 命中：直接返回缓存数据
  │
  └── 未命中：查询 MySQL，再按策略写入缓存
```

Redis 可以减少部分数据库访问压力并降低响应延迟。但缓存设计需要处理过期策略、数据更新、一致性、缓存击穿、缓存穿透和缓存雪崩等问题，并不是所有数据都应该放入 Redis。

---

# 七、虚拟化技术：一台服务器如何变成多台

## 1. 什么是虚拟机

假设有一台物理服务器：

- 32 核 CPU。
- 128 GB 内存。
- 4 TB SSD。

希望同时运行 Ubuntu Server、Windows Server、Debian 和测试环境。虚拟化技术可以将一台物理服务器划分为多个相互隔离的虚拟计算环境。

每台虚拟机可以拥有：

- 虚拟 CPU。
- 虚拟内存。
- 虚拟硬盘。
- 虚拟网卡。
- 独立的客户机操作系统（Guest OS）。

基本架构：

```text
┌──────────────────────────────────────────┐
│ 虚拟机 A       虚拟机 B       虚拟机 C     │
│ Ubuntu        Windows        Debian       │
├──────────────────────────────────────────┤
│ 虚拟化平台 / Hypervisor                    │
├──────────────────────────────────────────┤
│ 物理 CPU、内存、硬盘、网卡等硬件            │
└──────────────────────────────────────────┘
```

## 2. 主流虚拟化平台

### VMware ESXi

- 企业级虚拟化平台。
- 可以直接运行在服务器硬件上，不需要传统桌面操作系统作为宿主机。
- 常用于企业虚拟化基础设施。

官网：[VMware](https://www.vmware.com/)

### Proxmox VE

- 基于 Debian Linux。
- 集成 KVM 虚拟机与 LXC 容器管理。
- 适合个人实验室和企业虚拟化环境。

官网：[Proxmox](https://www.proxmox.com/)

### Hyper-V

- 微软虚拟化技术。
- 集成于部分 Windows 客户端和 Windows Server 产品。
- 适合 Windows 生态中的虚拟机部署。

文档：[Hyper-V 官方文档](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/)

### KVM

- Linux 内核中的虚拟化基础设施。
- 常与 QEMU、libvirt 配合使用。
- 广泛用于 Linux 虚拟化平台。

项目：[KVM](https://www.linux-kvm.org/)

### VirtualBox

- 桌面虚拟化软件。
- 适合在 Windows、macOS 或 Linux 上运行测试虚拟机。
- 对个人学习和实验较友好。

官网：[VirtualBox](https://www.virtualbox.org/)

## 3. 虚拟机和容器有什么区别

| 对比项 | 虚拟机 VM | 容器 Container |
|---|---|---|
| 隔离方式 | 虚拟化硬件 | 操作系统级隔离 |
| 操作系统 | 通常每台 VM 有独立 Guest OS | 通常共享宿主机内核 |
| 资源占用 | 相对较高 | 通常较低 |
| 启动速度 | 通常较慢 | 通常较快 |
| 隔离边界 | 通常更完整 | 依赖内核机制和配置 |
| 适用场景 | 不同操作系统、完整系统隔离 | 应用部署、微服务、可重复运行环境 |

容器并不是“更小的虚拟机”。它与虚拟机使用不同的隔离机制，两者可以互补，例如在虚拟机中运行容器平台。

---

# 八、Docker 与 Kubernetes

## 1. Docker 是什么

Docker 是容器化应用平台，可以将应用程序及其运行依赖封装成镜像，再通过容器运行。

官网：[Docker](https://www.docker.com/)  
文档：[Docker Docs](https://docs.docker.com/)

### 为什么需要 Docker

传统部署中，开发电脑和服务器可能出现：

- Python 或其他运行时版本不一致。
- 依赖包版本冲突。
- 缺少系统库。
- 环境变量不一致。
- 配置路径和权限不同。

Docker 的思路是将应用程序、依赖和运行环境按约定构建成镜像，让不同环境可以尽量一致地运行该应用。

## 2. Docker 核心概念

| 名称 | 解释 |
|---|---|
| Docker Engine | 容器构建、运行和管理的核心组件 |
| Image | 镜像，应用运行环境的模板 |
| Container | 容器，镜像启动后的运行实例 |
| Dockerfile | 描述如何构建镜像的文件 |
| Docker Hub | 镜像仓库服务之一 |
| Volume | 数据卷，用于持久化或共享数据 |
| Network | 容器网络 |
| Docker Compose | 使用配置文件定义和管理多容器应用 |

## 3. Docker 常用命令

```bash
# 查看 Docker 版本
docker --version

# 下载 NGINX 镜像
docker pull nginx

# 启动 NGINX 容器，并把主机 8080 端口映射到容器 80 端口
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  nginx

# 查看正在运行的容器
docker ps

# 查看全部容器
docker ps -a

# 查看容器日志
docker logs my-nginx

# 停止容器
docker stop my-nginx

# 删除容器
docker rm my-nginx

# 查看本地镜像
docker images
```

启动后，可以在本机浏览器访问：

```text
http://localhost:8080
```

## 4. Docker Compose

如果网站需要 NGINX、Python 后端、MySQL 和 Redis，可以用 Docker Compose 统一定义和管理这些服务。

一个概念性示例：

```yaml
services:
  nginx:
    image: nginx
    ports:
      - "80:80"

  app:
    image: python:3.12
    working_dir: /app
    command: python app.py
    volumes:
      - ./app:/app

  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example

  redis:
    image: redis
```

这是便于理解的示意配置，不能直接视为生产环境模板。实际部署还需要补充应用文件、数据库初始化、持久化数据卷、网络、健康检查、密码管理、资源限制和安全配置。生产环境不应使用示例中的弱密码。

## 5. Kubernetes 是什么

Kubernetes（简称 K8s）是用于管理大规模容器化应用的编排平台。

官网：[Kubernetes](https://kubernetes.io/)  
文档：[Kubernetes Documentation](https://kubernetes.io/docs/)

Docker 主要关注容器镜像和容器运行；Kubernetes 主要解决大量容器和服务如何自动部署、调度、扩缩容和恢复的问题。

### Kubernetes 常见能力

- 自动部署容器。
- 容器故障后按期望状态重建。
- 服务发现。
- 服务负载均衡。
- 水平扩缩容。
- 滚动更新和回滚。
- 配置和密钥管理。

### Kubernetes 核心概念

| 概念 | 解释 |
|---|---|
| Cluster | 集群，由控制平面和工作节点等组成 |
| Node | 节点，承载工作负载的机器 |
| Pod | Kubernetes 中最小的部署和调度单元 |
| Deployment | 管理无状态应用副本和更新 |
| Service | 提供稳定的服务访问入口和发现能力 |
| Ingress | 管理外部 HTTP/HTTPS 访问入口的一类 API 资源，通常需要 Ingress Controller |
| ConfigMap | 管理普通配置数据 |
| Secret | 管理敏感配置数据；仍需配合权限和加密等措施保护 |

Kubernetes 并非所有网站都需要。个人网站或单机应用通常用一台服务器和 Docker Compose 就足够；当服务数量、部署复杂度和规模达到一定程度时，再考虑 Kubernetes。

---

# 九、计算机网络：服务器之间如何通信

服务器、操作系统、NGINX 和数据库最终都需要通过网络通信。网络基础是理解服务器配置的重要前提。

## 1. IP 地址

IP 地址可以理解为网络设备在 IP 网络中的地址。

- IPv4：例如 `192.168.1.100`，由 32 位组成。
- IPv6：例如 `2001:db8::1`，由 128 位组成。

### 公网 IP、私有 IP 和回环地址

| 类型 | 示例 | 用途 |
|---|---|---|
| 公网 IP | 真实可路由的公网地址 | 在互联网中进行路由通信 |
| 私有 IP | `192.168.1.100` | 私有网络内部使用 |
| IPv4 回环地址 | `127.0.0.1` | 访问本机 |
| IPv6 回环地址 | `::1` | IPv6 下访问本机 |

常见私有 IPv4 地址范围：

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

例如，家中电脑为 `192.168.1.100`，NAS 为 `192.168.1.200`，在网络配置正确的情况下，两者可以通过局域网通信。

## 2. 端口（Port）

IP 地址用于定位网络设备，端口用于定位设备上的网络服务或应用程序监听端点。

例如：

```text
192.168.1.100:80
```

表示访问 IP 为 `192.168.1.100` 的设备上的 TCP 80 端口（具体协议仍需明确）。

常见端口见[附录 B：常见网络端口速查](#附录-b常见网络端口速查)。

## 3. TCP 和 UDP

TCP 和 UDP 是常见的传输层协议。

| 对比 | TCP | UDP |
|---|---|---|
| 连接方式 | 面向连接 | 无连接 |
| 可靠性 | 提供可靠、有序的字节流 | 协议本身不保证交付和顺序 |
| 传输开销 | 通常相对较高 | 通常相对较低 |
| 常见用途 | HTTP/1.1、HTTP/2、SSH 等 | DNS、实时音视频、QUIC 等场景 |
| 特点 | 重视可靠传输 | 简单、灵活，适合由上层协议控制可靠性或低延迟场景 |

重要补充：HTTP/3 使用 QUIC，而 QUIC 基于 UDP，并在协议中实现可靠传输、加密和多路复用等能力。因此，不能简单把 UDP 等同于“不可靠的应用体验”。

## 4. DNS：域名解析系统

假设访问：

```text
www.example.com
```

计算机需要通过 DNS 查询域名对应的 IP 地址。

DNS 解析过程中常见角色：

1. **DNS Resolver：** 递归解析器，代表客户端查询 DNS。
2. **Root DNS Server：** 根域名服务器。
3. **TLD DNS Server：** 顶级域名服务器，例如 `.com`。
4. **Authoritative DNS Server：** 权威 DNS 服务器，提供具体域名的权威记录。

常见公共 DNS 服务：

| 服务 | 示例地址 |
|---|---|
| Cloudflare DNS | `1.1.1.1` |
| Google Public DNS | `8.8.8.8` |
| Quad9 | `9.9.9.9` |

### DNS 记录类型

| 类型 | 作用 |
|---|---|
| A | 域名对应 IPv4 地址 |
| AAAA | 域名对应 IPv6 地址 |
| CNAME | 域名别名 |
| MX | 指定邮件服务器 |
| TXT | 文本记录，常用于域名验证和策略配置 |
| NS | 指定权威 DNS 服务器 |
| PTR | 反向 DNS 解析 |
| SRV | 定位特定服务 |

示意记录：

```dns
example.com.  A      203.0.113.10
www           CNAME  example.com.
```

其中 `203.0.113.10` 是文档示例地址，不是实际网站地址。

## 5. HTTP 和 HTTPS

HTTP 是 Web 应用最重要的通信协议之一。一个 HTTP 请求通常包括请求方法、路径、请求头和可选请求体。

请求示例：

```http
GET /index.html HTTP/1.1
Host: example.com
Accept: text/html
```

### 常见 HTTP 方法

| 方法 | 用途 |
|---|---|
| GET | 获取资源 |
| POST | 提交数据或触发处理 |
| PUT | 创建或整体替换资源 |
| PATCH | 部分修改资源 |
| DELETE | 删除资源 |
| HEAD | 获取响应头，不返回响应正文 |

### 常见 HTTP 状态码

| 状态码 | 含义 |
|---|---|
| 200 | 请求成功 |
| 201 | 创建成功 |
| 301 | 永久重定向 |
| 302 | 临时重定向 |
| 400 | 请求错误 |
| 401 | 未认证 |
| 403 | 禁止访问 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |
| 502 | 网关收到无效的上游响应 |
| 503 | 服务暂不可用 |
| 504 | 网关等待上游响应超时 |

HTTPS 是在 HTTP 通信中使用 TLS 保护传输。TLS 主要提供加密、完整性保护和服务端身份验证，在适当配置下也支持客户端身份验证。

## 6. SSH：远程管理服务器

SSH（Secure Shell）是远程登录和管理服务器的重要协议。

例如从 Windows PowerShell 连接局域网中的 Ubuntu 服务器：

```bash
ssh username@192.168.1.200
```

如服务器 SSH 服务运行且网络与防火墙配置允许，即可尝试连接。

### SSH 密钥认证

生成 Ed25519 密钥对：

```bash
ssh-keygen -t ed25519
```

然后将公钥安装到服务器对应用户的 `~/.ssh/authorized_keys` 中。之后可以通过私钥认证，减少密码登录风险。私钥应妥善保管，不要上传到公开仓库或发送给他人。

---

# 十、服务器安全

服务器接入互联网后，可能面对自动化扫描、漏洞利用、暴力破解、恶意请求和配置错误等威胁。

## 1. 防火墙

防火墙负责控制网络流量。Linux 常见工具：

| 工具 | 作用 |
|---|---|
| UFW | Ubuntu 常用的简化防火墙管理工具 |
| firewalld | RHEL 系及其他 Linux 发行版常用的防火墙管理工具 |
| nftables | Linux 内核网络过滤框架 |
| iptables | 传统 Linux 防火墙规则工具，部分系统仍在使用 |

### UFW 示例

```bash
# 允许 SSH
sudo ufw allow 22/tcp

# 允许 HTTP
sudo ufw allow 80/tcp

# 允许 HTTPS
sudo ufw allow 443/tcp

# 查看规则
sudo ufw status

# 启用防火墙
sudo ufw enable
```

**重要提醒：** 远程操作服务器时，必须先确认 SSH 端口已允许访问，并确保当前管理连接不会被自己设置的防火墙规则切断。不同环境还可能有云平台安全组、网络 ACL 等外层访问控制。

## 2. WAF

WAF（Web Application Firewall）即 Web 应用防火墙，主要针对 Web 请求进行检测和过滤。

常见产品或方案：

- Cloudflare WAF。
- ModSecurity。
- AWS WAF。

WAF 可以用于防护或缓解 SQL 注入、XSS 跨站脚本、恶意请求、部分自动化扫描和特定攻击流量。但 WAF 不能替代应用程序自身的安全开发、权限检查、输入验证和补丁更新。

相关网站：

- [Cloudflare WAF](https://www.cloudflare.com/application-services/products/waf/)
- [ModSecurity](https://modsecurity.org/)
- [AWS WAF](https://aws.amazon.com/waf/)

## 3. TLS 证书

网站使用 HTTPS 通常需要配置 TLS 证书。常见证书机构或服务包括：

- Let's Encrypt：提供自动化、免费 TLS 证书。
- DigiCert：数字证书和网络安全服务商。
- GlobalSign：数字证书与身份安全服务商。

网站：[Let's Encrypt](https://letsencrypt.org/)、[DigiCert](https://www.digicert.com/)、[GlobalSign](https://www.globalsign.com/)

### Certbot 示例

在支持的 Ubuntu + NGINX 环境中，可以安装 Certbot：

```bash
sudo apt install certbot python3-certbot-nginx
```

之后根据域名、DNS、网络入口和 NGINX 配置，使用 Certbot 申请并配置证书。证书申请成功还需要关注自动续期和续期测试。

## 4. 服务器日常安全清单

- 及时安装操作系统和应用安全更新。
- 不使用弱密码或重复密码。
- 优先使用 SSH 密钥认证，并妥善保管私钥。
- 日常管理尽量使用普通用户，通过 `sudo` 执行必要的管理操作。
- 只开放必要端口。
- 不要将数据库管理端口直接暴露到公网，除非经过严格的网络访问控制和安全设计。
- 设置定期备份，并定期测试恢复流程。
- 监控异常登录和权限变更。
- 监控 CPU、内存、磁盘和网络状态。
- 对重要配置和应用代码实施版本管理。
- 妥善管理密钥、令牌和数据库密码，避免写入公开代码仓库。

---

# 十一、云计算：从自建服务器到云服务

以前，企业部署网站通常需要采购物理服务器、准备机房、配置网络、安装操作系统、部署应用，并自行维护硬件、备份和故障处理。

现在可以通过云计算平台租用计算、存储、网络和托管服务。

## 1. 主流云计算平台

### Amazon Web Services（AWS）

全球主要云计算平台之一，服务包括 EC2、S3、RDS、Lambda、CloudFront 等。

官网：[AWS](https://aws.amazon.com/)

### Microsoft Azure

微软云平台，提供虚拟机、数据库、AI、企业身份管理等服务。

官网：[Azure](https://azure.microsoft.com/)

### Google Cloud（GCP）

提供计算、存储、数据分析、AI 和 Kubernetes 相关服务。

官网：[Google Cloud](https://cloud.google.com/)

### 阿里云

国内重要云计算平台，提供 ECS、OSS、RDS、CDN、容器服务等。

官网：[阿里云](https://www.aliyun.com/)

### 腾讯云

提供云服务器、对象存储、CDN、数据库和音视频服务。

官网：[腾讯云](https://cloud.tencent.com/)

### 华为云

提供云计算、企业数字化、AI 和云原生相关服务。

官网：[华为云](https://www.huaweicloud.com/)

## 2. 云计算主要服务模式

| 模式 | 全称 | 用户主要负责什么 |
|---|---|---|
| IaaS | Infrastructure as a Service，基础设施即服务 | 操作系统、应用、数据及其配置管理等 |
| PaaS | Platform as a Service，平台即服务 | 主要负责应用代码和业务数据等 |
| SaaS | Software as a Service，软件即服务 | 主要使用和配置软件 |
| FaaS | Function as a Service，函数即服务 | 编写和管理函数逻辑 |

示例：

- **IaaS：** 购买云服务器，自己安装 Ubuntu、NGINX 和数据库。
- **PaaS：** 使用云平台托管的应用运行环境。
- **SaaS：** 直接使用在线邮箱、办公软件或 CRM。
- **FaaS：** 提交一个函数，由云平台按需触发执行。

## 3. 云服务器与传统物理服务器对比

| 对比 | 传统物理服务器 | 云服务器 |
|---|---|---|
| 硬件 | 自行购买或租赁 | 云平台提供底层资源 |
| 部署 | 需要准备硬件和机房条件 | 通常可以快速创建 |
| 扩展 | 受现有硬件限制 | 通常可在线调整规格或扩展资源 |
| 硬件维护 | 主要由使用者或机房服务商负责 | 云平台负责底层基础设施维护 |
| 计费 | 采购或租赁成本 | 按规格、时长或资源用量等计费 |
| 网络 | 自行规划和建设 | 云平台提供虚拟网络等能力 |

云服务器并不意味着不需要运维。系统更新、应用安全、数据备份、账号权限和业务配置等责任，仍然可能由使用者承担。具体责任边界取决于云服务模式。

---

# 十二、完整网站如何部署上线

假设要开发一个个人网站，功能包含首页、用户注册登录、文章管理、图片上传、数据统计和后台管理。

## 1. 典型网站生产架构

```text
用户设备（Chrome / Edge / 手机浏览器）
                  │
                  ▼
             DNS 域名解析
                  │
                  ▼
          CDN / WAF（可选）
             内容加速、安全过滤
                  │
                  ▼
          NGINX 网站入口
       HTTPS / 反向代理 / 路由
                  │
         ┌────────┴────────┐
         ▼                 ▼
      前端资源           后端应用
   HTML/CSS/JS       Python/Java/Node.js
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                 Redis          MySQL
                缓存/会话       业务数据
                    │             │
                    └──────┬──────┘
                           ▼
                 对象存储 / 数据备份
```

这是逻辑架构示意。实际部署可以把服务放在同一台服务器，也可以分布在不同虚拟机、容器、云产品或物理机器上。

## 2. 每种技术的职责

| 技术 | 在网站中的职责 |
|---|---|
| Ubuntu Server | 基础操作系统 |
| NGINX | Web 入口、反向代理、静态资源和流量分发 |
| React / Vue | 前端用户界面 |
| Python FastAPI | 后端业务和 API |
| Gunicorn / Uvicorn | 后端应用运行服务 |
| MySQL | 保存用户、文章等业务数据 |
| Redis | 缓存、会话或其他临时数据 |
| Docker | 应用容器化和部署 |
| Git | 代码版本管理 |
| GitHub | 代码托管和协作 |
| Cloudflare | DNS、CDN 和部分安全服务 |
| TLS | HTTPS 加密通信 |
| 对象存储 | 图片、附件等非结构化文件存储 |

## 3. 一次用户访问的完整流程

假设用户访问：

```text
https://example.com/articles/100
```

可能的处理过程：

1. 浏览器解析域名。
2. 连接 CDN 或服务器入口。
3. 建立 HTTPS 连接。
4. NGINX 接收请求。
5. NGINX 判断请求路径。
6. 静态文件请求由 NGINX 或 CDN 处理；动态请求转发给后端。
7. FastAPI 接收请求并执行业务逻辑。
8. FastAPI 查询 Redis 缓存。
9. 如果缓存未命中，后端查询 MySQL。
10. MySQL 返回文章数据。
11. 后端生成 HTTP 响应。
12. NGINX 将响应返回给用户。
13. 浏览器解析并展示文章。

这个例子把 Linux、NGINX、数据库、网络、后端和 Docker 等技术串联起来。

---

# 十三、服务器运维与监控

服务器部署完成并不意味着工作结束。还需要持续监控、更新、备份和维护。

## 1. Linux 系统监控命令

| 命令 | 作用 |
|---|---|
| `top` | 查看进程及 CPU、内存使用 |
| `htop` | 交互式进程监控工具（需另行安装时） |
| `free -h` | 查看内存使用情况 |
| `df -h` | 查看文件系统磁盘空间 |
| `du -sh` | 查看目录占用空间 |
| `uptime` | 查看运行时间和系统负载 |
| `iostat` | 查看磁盘 I/O 等指标（通常来自 sysstat） |
| `vmstat` | 查看系统资源统计 |
| `ss` | 查看网络连接和监听端口 |
| `journalctl` | 查看 systemd 日志 |

示例：

```bash
# CPU 和进程
 top

# 内存
free -h

# 磁盘空间
df -h

# 查看目录大小
du -sh /var/log

# 查看监听端口
sudo ss -lntp

# 查看系统日志
sudo journalctl -xe
```

## 2. 日志系统

服务器日志有助于排查故障和分析运行情况。常见日志包括：

- 操作系统日志。
- SSH 登录日志。
- NGINX 访问日志。
- NGINX 错误日志。
- 应用程序日志。
- 数据库日志。

实时查看 NGINX 访问日志：

```bash
tail -f /var/log/nginx/access.log
```

实时查看 NGINX 错误日志：

```bash
tail -f /var/log/nginx/error.log
```

日志文件路径可能因操作系统、软件包或自定义配置而不同。

## 3. 常见监控平台

### Prometheus

- 监控数据采集和时序数据存储。
- 支持指标查询和告警规则。
- 常用于云原生和基础设施监控。

官网：[Prometheus](https://prometheus.io/)

### Grafana

- 监控数据可视化。
- 构建仪表盘。
- 连接多种数据源。

官网：[Grafana](https://grafana.com/)

### Zabbix

- 企业基础设施监控。
- 监控服务器、网络设备和服务状态。

官网：[Zabbix](https://www.zabbix.com/)

### Elastic Stack

- 日志采集、检索、分析和可视化。
- 常用于集中式日志管理和故障排查。

官网：[Elastic Stack](https://www.elastic.co/elastic-stack)

---

# 十四、主流服务器软件与技术生态总览

本节将前面的内容压缩为一张技术地图，帮助快速判断某个软件属于哪个类别。

## 1. 操作系统生态

| 技术 | 类型 | 典型用途 |
|---|---|---|
| Windows 11 | 桌面操作系统 | 个人电脑 |
| Windows Server | 服务器操作系统 | 企业 IT、身份和应用服务 |
| Ubuntu | Linux 发行版 | 云服务器、开发和桌面 |
| Debian | Linux 发行版 | 稳定服务器和通用系统 |
| RHEL | Linux 发行版 | 企业服务器 |
| Rocky Linux | Linux 发行版 | 企业服务器 |
| AlmaLinux | Linux 发行版 | 企业服务器 |
| Arch Linux | Linux 发行版 | 高度定制和学习 |
| FreeBSD | BSD 操作系统 | 网络、存储和服务器 |
| macOS | 桌面操作系统 | 苹果电脑 |

## 2. Web 与网络服务生态

| 技术 | 分类 | 核心作用 |
|---|---|---|
| NGINX | Web / 代理 | Web 服务、反向代理、负载均衡 |
| Apache HTTP Server | Web | HTTP 服务 |
| Caddy | Web / 代理 | Web 服务、自动 HTTPS |
| HAProxy | 代理 | 负载均衡 |
| Traefik | 代理 | 动态服务发现、反向代理 |
| Envoy | 代理 | 云原生网络代理 |
| BIND | DNS | 域名解析服务 |
| CoreDNS | DNS | 云原生 DNS |
| OpenSSH | SSH | 远程管理 |
| WireGuard | VPN | 安全网络连接 |
| OpenVPN | VPN | 虚拟专用网络 |

## 3. 编程与应用运行生态

| 技术 | 分类 | 用途 |
|---|---|---|
| Python | 编程语言 | 后端、自动化、AI |
| Java | 编程语言 | 企业系统 |
| Go | 编程语言 | 网络服务、云原生 |
| Node.js | 运行环境 | JavaScript 服务端 |
| PHP | 编程语言 | 网站开发 |
| .NET | 开发平台 | 企业应用 |
| Django | Web 框架 | Python 网站 |
| FastAPI | Web 框架 | Python API |
| Spring Boot | Web 框架 | Java 后端 |
| Express | Web 框架 | Node.js 后端 |
| Tomcat | 应用容器 | Java Web |

## 4. 数据存储生态

| 技术 | 分类 | 主要用途 |
|---|---|---|
| MySQL | 关系型数据库 | 网站业务 |
| PostgreSQL | 关系型数据库 | 复杂业务和数据应用 |
| SQL Server | 关系型数据库 | 微软企业系统 |
| Oracle | 关系型数据库 | 企业核心业务 |
| SQLite | 嵌入式关系型数据库 | 桌面软件、小型应用 |
| Redis | 内存数据存储 | 缓存和数据结构服务 |
| MongoDB | 文档数据库 | 文档型数据 |
| Cassandra | 宽列数据库 | 分布式数据 |
| Elasticsearch | 搜索与分析引擎 | 全文检索、日志分析 |

## 5. 部署与 DevOps 生态

| 技术 | 分类 | 主要用途 |
|---|---|---|
| Docker | 容器平台 | 应用打包和运行 |
| Podman | 容器工具 | 容器构建和管理 |
| Kubernetes | 容器编排 | 容器集群管理 |
| Helm | Kubernetes 包管理工具 | 集群应用部署 |
| Git | 版本控制 | 管理代码变化 |
| GitHub | 代码托管平台 | 项目托管和团队协作 |
| GitLab | DevOps 平台 | 代码、CI/CD 和协作 |
| Jenkins | 自动化工具 | 持续集成和交付 |
| Ansible | 自动化运维 | 配置管理和批量操作 |
| Terraform | 基础设施即代码 | 自动创建和管理云资源 |

---

# 十五、个人服务器实验室：从 Windows 电脑开始

不需要一开始就购买实体服务器，也不需要同时学习所有软件。利用现有 Windows 电脑，就可以搭建个人服务器实验环境。

## 1. 推荐实验环境

```text
Windows 11 主机
      │
      ▼
WSL2 / Hyper-V / VirtualBox
      │
      ├── Ubuntu Server：Linux 命令、系统管理
      │
      └── Docker：容器和应用部署
              │
              ├── NGINX：Web 服务和反向代理
              ├── MySQL：关系型数据库
              ├── Redis：缓存和数据结构服务
              └── Python FastAPI：后端网站应用
```

### 三种环境如何选择

| 工具 | 特点 | 适合用途 |
|---|---|---|
| WSL2 | 在 Windows 中运行 Linux 环境，集成度较高 | Linux 命令、开发和 Docker 工作流 |
| VirtualBox | 完整虚拟机软件 | 学习服务器安装、网络配置和系统隔离 |
| Hyper-V | 微软虚拟化平台 | Windows 专业环境和虚拟机实验 |

建议：

- 初学 Linux 命令：先用 WSL2。
- 想理解完整服务器安装和启动过程：用 VirtualBox 安装 Ubuntu Server。
- 想学习多台服务器组网：创建多个 Linux 虚拟机节点。
- 想学习应用部署：使用 Docker 和 Docker Compose。

## 2. 六阶段学习路线

### 第一阶段：操作系统基础

建议重点：

- 理解操作系统、内核、进程和线程。
- 安装 Ubuntu Server 或配置 WSL2。
- 学习 Linux 目录结构和文件权限。
- 掌握 SSH、用户管理和软件安装。

### 第二阶段：Linux 服务器管理

建议重点：

- 掌握 `systemctl` 和服务管理。
- 学习 IP、DNS、端口、TCP/UDP。
- 学习磁盘、内存、CPU 和日志管理。
- 配置 SSH 远程登录和防火墙。

### 第三阶段：Web 与 NGINX

建议重点：

- 安装 NGINX 并部署静态网站。
- 配置域名和虚拟主机。
- 理解正向代理和反向代理。
- 配置 HTTPS 和反向代理。

### 第四阶段：数据库与后端

建议重点：

- 安装 MySQL 或 PostgreSQL。
- 学习 SQL 基本操作。
- 使用 Python FastAPI 开发 API。
- 连接数据库并实现简单用户系统。

### 第五阶段：Docker 部署

建议重点：

- 理解镜像、容器和数据卷。
- 编写 Dockerfile。
- 使用 Docker Compose 部署多服务。
- 将 NGINX、后端和数据库组合运行。

### 第六阶段：运维与安全

建议重点：

- 学习日志和资源监控。
- 配置自动备份。
- 掌握系统更新和安全配置。
- 理解负载均衡和高可用。

### 学习进度检查表

- [ ] 理解操作系统、内核、进程和线程。
- [ ] 安装 Ubuntu Server 或配置 WSL2。
- [ ] 熟悉 Linux 目录结构和文件权限。
- [ ] 掌握 SSH、用户管理和软件安装。
- [ ] 掌握 `systemctl` 和服务管理。
- [ ] 理解 IP、DNS、端口、TCP/UDP。
- [ ] 学习磁盘、内存、CPU 和日志管理。
- [ ] 配置 SSH 远程登录和防火墙。
- [ ] 安装 NGINX 并部署静态网站。
- [ ] 配置域名和虚拟主机。
- [ ] 理解正向代理和反向代理。
- [ ] 配置 HTTPS 和反向代理。
- [ ] 安装 MySQL 或 PostgreSQL。
- [ ] 学习 SQL 基本操作。
- [ ] 使用 Python FastAPI 开发 API。
- [ ] 连接数据库并实现简单用户系统。
- [ ] 理解 Docker 镜像、容器和数据卷。
- [ ] 编写 Dockerfile。
- [ ] 使用 Docker Compose 部署多服务。
- [ ] 将 NGINX、后端和数据库组合运行。
- [ ] 学习日志和资源监控。
- [ ] 配置自动备份并测试恢复。
- [ ] 掌握系统更新和安全配置。
- [ ] 理解负载均衡和高可用。

---

# 十六、核心概念速查表

| 名称 | 本质 | 一句话理解 |
|---|---|---|
| Windows | 操作系统 | 管理电脑硬件和软件 |
| Linux | 操作系统内核及发行版生态 | 服务器的重要基础 |
| Ubuntu | Linux 发行版 | 一套完整的 Linux 操作系统 |
| Server | 服务端角色或服务器设备 | 为客户端提供服务 |
| NGINX | Web / 代理软件 | 管理进入网站的请求 |
| Apache | Web 服务器 | 提供 HTTP 服务 |
| MySQL | 数据库 | 保存业务数据 |
| Redis | 内存数据存储 | 加速数据访问和提供数据结构服务 |
| Python | 编程语言 | 编写后端业务和自动化程序 |
| FastAPI | Web 框架 | 提供 Python API 服务 |
| Docker | 容器平台 | 打包和运行应用 |
| Kubernetes | 容器编排平台 | 管理大规模容器 |
| SSH | 远程管理协议 | 安全地远程登录和管理服务器 |
| DNS | 网络服务 | 将域名解析为 IP 地址 |
| TCP/IP | 网络协议体系 | 让设备能够通过网络通信 |
| TLS | 安全协议 | 保护网络通信 |
| Git | 版本控制系统 | 管理代码变化 |
| Cloud | 云计算 | 按需使用计算、存储和网络资源 |

---

# 十七、官方学习资料与文档入口

建议优先使用官方文档学习。官方文档通常能提供准确的配置参数、版本说明、命令用法和安全提示。

## 操作系统

- [Windows 官方文档](https://learn.microsoft.com/en-us/windows/)
- [Windows Server 文档](https://learn.microsoft.com/en-us/windows-server/)
- [Ubuntu Server 文档](https://ubuntu.com/server/docs)
- [Linux Kernel 文档](https://www.kernel.org/doc/html/latest/)
- [Debian 文档](https://www.debian.org/doc/)

## Web 和网络

- [NGINX 官方文档](https://nginx.org/en/docs/)
- [Apache HTTP Server 文档](https://httpd.apache.org/docs/)
- [MDN HTTP 文档](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Cloudflare 学习中心](https://www.cloudflare.com/learning/)

## 数据库

- [MySQL 文档](https://dev.mysql.com/doc/)
- [PostgreSQL 文档](https://www.postgresql.org/docs/)
- [Redis 文档](https://redis.io/docs/)
- [MongoDB 文档](https://www.mongodb.com/docs/)

## 容器和云原生

- [Docker 文档](https://docs.docker.com/)
- [Kubernetes 文档](https://kubernetes.io/docs/)
- [Ansible 文档](https://docs.ansible.com/)
- [Terraform 文档](https://developer.hashicorp.com/terraform/docs)

## 云计算

- [AWS](https://aws.amazon.com/)
- [Microsoft Azure](https://azure.microsoft.com/)
- [Google Cloud](https://cloud.google.com/)
- [阿里云](https://www.aliyun.com/)
- [腾讯云](https://cloud.tencent.com/)
- [华为云](https://www.huaweicloud.com/)

---

# 十八、总结与推荐学习顺序

可以把整套技术体系概括为：

- **操作系统**解决计算机资源管理问题。
- **服务器**承担服务提供的角色。
- **网络**解决设备之间如何通信的问题。
- **NGINX**解决 Web 流量入口、请求代理和分发问题。
- **数据库**解决结构化或非结构化数据的存储和管理问题。
- **Docker**解决应用打包、运行隔离和环境一致性问题。
- **Kubernetes**解决大规模容器应用的调度和管理问题。
- **云计算**提供可按需使用的计算、存储和网络资源。
- **监控与安全**保障系统持续、可靠和安全地运行。

推荐学习顺序：

1. **Windows 与 Linux：** 理解操作系统、文件系统、进程和命令行。
2. **计算机网络：** 理解 IP、端口、DNS、TCP、HTTP 和 HTTPS。
3. **Linux 服务器：** 学习远程登录、用户权限、服务管理和日志。
4. **NGINX：** 学习 Web 服务、反向代理、HTTPS 和负载均衡。
5. **数据库与后端：** 学习 MySQL、Redis、Python 和 FastAPI。
6. **Docker：** 学习应用容器化和多服务部署。
7. **云计算与 Kubernetes：** 学习云服务器、云网络、集群和自动化运维。

## 最终实践目标

在自己的 Windows 电脑上，通过虚拟机安装 Ubuntu Server，部署 NGINX、Python、MySQL 和 Redis，再用 Docker Compose 将整套服务组织起来，最终实现一个能够通过浏览器访问的完整网站。

完成这个项目后，Windows、Linux、服务器、NGINX、数据库、网络和 Docker 之间的关系就不再是孤立概念，而是一套能够理解、搭建和维护的技术体系。

---

# 附录 A：常见 Linux 命令速查

## 文件与目录

| 命令 | 作用 | 示例 |
|---|---|---|
| `pwd` | 显示当前目录 | `pwd` |
| `ls` | 列出目录内容 | `ls -lah` |
| `cd` | 切换目录 | `cd /var/log` |
| `mkdir` | 创建目录 | `mkdir project` |
| `touch` | 创建空文件或更新时间 | `touch app.py` |
| `cp` | 复制文件 | `cp a.txt b.txt` |
| `mv` | 移动或重命名 | `mv old.txt new.txt` |
| `rm` | 删除文件 | `rm file.txt` |
| `cat` | 输出文件内容 | `cat nginx.conf` |
| `less` | 分页查看文件 | `less /var/log/syslog` |
| `find` | 查找文件 | `find /etc -name '*.conf'` |

## 用户与权限

| 命令 | 作用 |
|---|---|
| `whoami` | 查看当前用户 |
| `id` | 查看用户 UID、GID 和组 |
| `sudo` | 以授权方式执行管理命令 |
| `useradd` / `adduser` | 创建用户（具体命令因发行版而异） |
| `passwd` | 设置或修改密码 |
| `chmod` | 修改文件权限 |
| `chown` | 修改文件所有者 |
| `groups` | 查看用户所属组 |

## 软件包与服务

| 命令 | 作用 |
|---|---|
| `sudo apt update` | 更新 APT 软件包索引 |
| `sudo apt upgrade` | 升级已安装软件包 |
| `sudo apt install nginx` | 安装 NGINX |
| `sudo apt remove nginx` | 卸载软件包 |
| `systemctl status nginx` | 查看服务状态 |
| `systemctl start nginx` | 启动服务 |
| `systemctl stop nginx` | 停止服务 |
| `systemctl restart nginx` | 重启服务 |
| `systemctl enable nginx` | 设置服务开机启动 |
| `systemctl disable nginx` | 取消服务开机启动 |

## 系统与网络

| 命令 | 作用 |
|---|---|
| `uname -a` | 查看内核和系统信息 |
| `hostnamectl` | 查看或管理主机名 |
| `top` | 查看进程和资源使用 |
| `free -h` | 查看内存 |
| `df -h` | 查看磁盘空间 |
| `du -sh <目录>` | 查看目录大小 |
| `ip addr` | 查看 IP 地址 |
| `ip route` | 查看路由表 |
| `ping <地址>` | 测试网络连通性 |
| `curl <URL>` | 发起 HTTP 等请求 |
| `ss -lntp` | 查看 TCP 监听端口 |
| `journalctl -u nginx` | 查看指定服务日志 |

> 提醒：Linux 命令可能因发行版、软件包版本和权限而略有差异。执行删除、权限修改、防火墙和磁盘操作前，应先确认目标路径和影响范围。

---

# 附录 B：常见网络端口速查

| 端口 | 常见协议或服务 | 用途 |
|---:|---|---|
| 20/21 | FTP | 文件传输控制与数据通道（主动/被动模式行为有所不同） |
| 22 | SSH | 远程登录和管理 |
| 25 | SMTP | 服务器间邮件传输 |
| 53 | DNS | 域名解析，通常使用 UDP，也可能使用 TCP |
| 80 | HTTP | 网页访问 |
| 110 | POP3 | 邮件接收 |
| 143 | IMAP | 邮件接收与管理 |
| 443 | HTTPS | TLS 保护的网页访问 |
| 465 | SMTP over TLS | 邮件提交加密连接的常见端口 |
| 587 | SMTP Submission | 邮件客户端提交邮件的常见端口 |
| 993 | IMAPS | 加密 IMAP |
| 995 | POP3S | 加密 POP3 |
| 3306 | MySQL | MySQL 数据库默认端口 |
| 5432 | PostgreSQL | PostgreSQL 默认端口 |
| 6379 | Redis | Redis 默认端口 |
| 8080 | 常见 HTTP 替代端口 | Web 应用或开发服务常用 |

端口只是约定俗成的默认值。服务可以配置为其他端口；实际排查时应以服务配置和监听状态为准。不要因为端口号常见，就默认该端口一定运行对应服务。

---

# 附录 C：实践项目建议

建议通过连续的小项目逐步掌握知识，而不是一开始就尝试搭建复杂的生产级集群。

## 项目 1：安装并熟悉 Ubuntu Server

目标：

- 在 WSL2 或虚拟机中安装 Ubuntu。
- 练习 Linux 目录、文件、用户和权限。
- 使用 SSH 连接系统。
- 使用 `systemctl` 管理服务。

验收标准：

- 能独立创建用户和目录。
- 能安装、启动和停止一个服务。
- 能查看进程、内存、磁盘和日志。

## 项目 2：用 NGINX 发布静态网站

目标：

- 创建一个包含 HTML、CSS 和图片的简单网站。
- 安装 NGINX。
- 配置网站根目录和域名匹配。
- 查看访问日志和错误日志。

验收标准：

- 浏览器可以访问首页。
- 能够解释 `listen`、`server_name`、`root` 和 `index` 的含义。
- 修改配置后能够检查语法并平滑重载。

## 项目 3：用 Python FastAPI 创建 API

目标：

- 创建一个简单的 Python Web API。
- 实现一个返回 JSON 的接口。
- 在本地启动 Uvicorn。
- 通过浏览器或 `curl` 测试接口。

验收标准：

- 能访问 API 并得到 JSON 响应。
- 能理解应用监听地址和端口。
- 能查看应用运行日志。

## 项目 4：让 NGINX 反向代理 FastAPI

目标：

- FastAPI 在本机某个端口运行。
- NGINX 监听对外 HTTP 请求。
- NGINX 将请求转发给 FastAPI。

验收标准：

- 用户只需访问 NGINX 的入口端口。
- 能解释客户端、代理和后端之间的请求路径。
- 能检查并定位 502、504 等常见网关错误。

## 项目 5：接入 MySQL 和 Redis

目标：

- 在数据库中创建用户或文章表。
- 让后端读写 MySQL。
- 为热点数据增加 Redis 缓存。

验收标准：

- 能完成基本增删改查。
- 能区分数据库持久化数据和缓存数据。
- 能解释缓存命中、未命中和过期。

## 项目 6：使用 Docker Compose 部署完整网站

目标：

- 将 NGINX、后端、MySQL 和 Redis 组织为多个容器。
- 使用 Compose 配置服务、网络和数据卷。
- 掌握日志、重启、停止和更新容器。

验收标准：

- 一条 Compose 命令可以启动整套实验服务。
- 数据库数据在容器重建后仍能按预期保留。
- 能通过日志定位启动失败原因。

---

**文档结束。**
