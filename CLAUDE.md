# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

Thunder 是一个 Rust 应用程序，从群晖 NAS 套件中提取迅雷远程下载服务，使其能在标准 Linux 发行版（包括 OpenWrt、Alpine 和 Docker）上运行。通过模拟群晖 DSM 环境来运行迅雷二进制文件。

**支持平台：** x86_64 和 aarch64，glibc 和 musl

## 构建命令

```bash
# 构建 release 版本
cargo build --release

# 不使用 mimalloc 构建（mimalloc 是默认特性）
cargo build --release --no-default-features

# 构建 deb 包（需要 cargo-deb）
cargo deb

# 构建 rpm 包（需要 cargo-generate-rpm）
cargo generate-rpm
```

## 架构

### 核心组件

- **src/main.rs**：使用 clap 的 CLI 入口。定义命令：`install`、`uninstall`、`run`、`start`、`stop`、`log`、`ps`。包含 `InstallConfig`（持久化到 `/etc/.thunder`）和 `ServeConfig`（运行时配置）。

- **src/install.rs**：`XunleiInstall` 和 `XunleiUninstall` 结构体。负责下载/解压迅雷二进制文件、创建群晖兼容层（synoinfo.conf、authenticate.cgi）以及设置目录权限。

- **src/daemon.rs**：使用 `daemonize` crate 管理守护进程。PID 文件位于 `/var/run/thunder.pid`。

- **src/serve/**：HTTP 服务器实现
  - **mod.rs**：`Serve` 协调两个线程 - 后端（迅雷启动器）和前端（Web 代理）
  - **backend.rs**：启动迅雷启动器二进制文件（`xunlei-pan-cli-launcher`），配置相应的环境变量
  - **frontend.rs**：基于 Axum 的 Web 服务器，将请求代理到迅雷 CGI（`xunlei-pan-cli-web`），通过 JWT 令牌处理认证
  - **auth/**：使用 murmur hash 的 JWT 令牌生成/验证

- **src/asset/**：处理迅雷二进制资源
  - **thunder.rs**：从群晖或本地文件下载并解压 SPK 包
  - **libc.rs**：（仅 musl）处理 glibc 兼容库加载

- **src/constant.rs**：所有路径常量和平台特定配置。关键路径：
  - 套件基础目录：`/var/packages/pan-xunlei-com`
  - 配置目录：`/opt/thunder`
  - 下载目录：`/opt/thunder/downloads`
  - 默认 Web 端口：5055

### 运行流程

1. `install`：下载迅雷 SPK，解压二进制文件到 `/var/packages/pan-xunlei-com/target`，创建群晖兼容性符号链接
2. `run`/`start`：通过 bind mount 挂载下载目录，启动后端 launcher 进程，启动前端 Axum 服务器
3. 前端将 Web UI 请求代理到迅雷 CGI，设置适当的环境变量以模拟 DSM

### 主要依赖

- **axum/axum-server**：支持 TLS 的 HTTP 服务器
- **nix**：Unix 系统调用（mount、signals、permissions）
- **daemonize**：后台进程管理
- **clap**：支持环境变量的 CLI 参数解析
- **tokio**：HTTP 服务器的异步运行时
