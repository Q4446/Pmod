# 🚀 Pmod - 本地大模型一体化管理平台 (Pmod Desktop Local Agent)

<div align="center">

[![Release](https://img.shields.io/badge/Release-v1.1.0-blue.svg)](https://github.com/Q4446/Pmod)
[![Model Driver](https://img.shields.io/badge/Model%20Driver-CSUNX233%2FSparkle--Qwen27b--Kvmem--ninfer-8a2be2.svg)](https://github.com/CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer)
[![License](https://img.shields.io/badge/License-Apache%202.0%20%26%20NVIDIA%20CUDA%20EULA-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-orange.svg)](#)
[![QQ Group](https://img.shields.io/badge/QQ交流群-1128130199-red.svg)](https://qun.qq.com/universal-share/share?ac=1&authKey=O9lTkl%2B56Zf8U%2BMSk3UrLK7HmOIJZlhbfESHPi1PUSo2PBHzH6o003oDOf9UAJFg&busi_data=eyJncm91cENvZGUiOiIxMTI4MTMwMTk5IiwidG9rZW4iOiJ5a1M5T0dmeFBKVDg2bnRYaHJkcFhTYXh5NjJWcUtDdHlpNk1HZWdUT2FqZDJkTUMzci9EUFFPVU55b1ZCL01yIiwidWluIjoiNzg1MDI5NDk3In0%3D&data=qDBRJgG4lwWBURR5AYk5mFRku441wXmLM2AdJqE-E6ZIaL3X6ljAIp2woaaHgY6TQIqsfXnGPEhGUGW5m-KjXw&svctype=4&tempid=h5_group_info)

**Pmod** 是专为大语言模型本地高性能推理、长上下文长程思维、多模态语音协同及多智能体开发设计的桌面级一体化管理平台与智能对话工作台。

</div>

> [!IMPORTANT]
> **底层模型与驱动支持仓库**：  
> 本平台核心依赖并无缝驱动以下模型与高性能推理引擎架构仓库：  
> 🔗 **[https://github.com/CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer](https://github.com/CSUNX233/Sparkle-Qwen27b-Kvmem-ninfer)**  
> 该仓库提供了专为 RTX 30 / 40 / 50 系 GPU 深度调优的 **NInfer C++ 原生推理引擎（已同步至 v1.2.0）**、**KVMem 显存/宿主内存分层调度架构**与 **MTP3 投机加速**。

---

## 📖 快速上手教程 (3 步即可运行)

为了方便新用户从零快速跑通本地大模型与智能对话工作台，请遵循以下 3 步：

### 步骤 1：下载本项目安装包并安装
1. 前往 GitHub 仓库右侧的 [Releases 页面](https://github.com/Q4446/Pmod/releases/latest)；
2. 下载最新发布安装包（内含 CUDA 13 运行时、FFmpeg 媒体库、便携式 Node.js 环境及 DSH 智能体协同套件，引擎驱动与大模型均可在软件内在线一键下载）；
3. 双击安装包，根据向导一键安装至任意磁盘目录，安装完成后直接由桌面快捷方式启动 Pmod。

---

### 步骤 2：在软件内在线下载模型与对应显卡驱动
Pmod 已全面接入**国内魔搭高速在线清单 (`download-manifest.json`)**，无需手动寻找海外链接，打开软件的 **「模型」** 页面即可一键下载并自动校验：

1. **显卡引擎驱动（自动识别硬件架构，支持独立更新）**：
   - **RTX 50 系 (`Blackwell · sm_120a`)**：`50-ninfer-engine.zip`（已内置官方 `v1.2.0` 引擎支持）
   - **RTX 40 系 (`Ada Lovelace · sm_89`)**：`40-ninfer-engine.zip`
   - **RTX 30 系 (`Ampere · sm_86`)**：`30-ninfer-engine.zip`
2. **推荐大模型权重（`.ninfer` 单文件容器）**：
   - 📥 **在线下载通道**：[魔搭社区 (ModelScope) 官方仓库](https://www.modelscope.cn/models/fuduji/pmod-gpt-sovits/files)（客户端内直接高速断点续传）

| 量化档位 | 适用显存容量 | 特点说明 |
|:---|:---|:---|
| **IQ3_XXS** ⭐ (黄金推荐) | **12 GB 及以上显卡** | 推理速度、长上下文与精度的最佳黄金平衡点 |
| **IQ2_S** 🎯 (均衡轻量) | **10 GB ~ 12 GB 显存** | 高压缩兼顾语言细节，适合主流 10G/12G 显卡 |

> [!TIP]
> **什么是 `.ninfer` 单文件容器？**  
> 每个 `.ninfer` 都是自包含完整权重容器，内部已封装着文本塔（64 层，4:1 混合注意力）、视觉塔、MTP 投机头、分词器及多模态资源。**下载单个 `.ninfer` 文件即可独立运行**，无需额外下载或挂载其他繁杂补丁！

---

### 步骤 3：在 Pmod 中配置并加载模型
1. 启动桌面端 **Pmod**；
2. 首次进入时，在「对话」待命首页点击 **「选择本地模型文件 (.ninfer)」**（或在左侧导航切换至「模型」配置页，点击「浏览本地文件」）；
3. 选中您刚刚下载好的 `.ninfer` 模型文件；系统将自动穿透二进制即时解析其架构（如 Qwen 27B）、层数（64层）及量化精度（如 IQ3_XXS）；
4. 点击界面顶栏或中央的 **「启动模型」** 按钮：
   - 引擎将在约 10 秒内完成显存快速映射与初始化；
   - 启动完成后，界面自动无缝切换至全功能智能对话工作台；
   - 同时后台自动开放标准 OpenAI Compatible API 代理网关（默认 `http://127.0.0.1:1236/v1`），可直接在 VS Code、Cursor 或 Claude Code 等客户端中无缝接入！

---

## 📸 功能界面全景展示

### 1. 智能对话工作台 (沉浸式智能体协同环境)
内置深度集成的智能体工作台，原生支持多轮深度思考推理、工作区环境绑定、工具调用及流式代码输出，让本地大模型发挥最强研发与交互能力。

![智能对话工作台](docs/images/02-chat.png)

---

### 2. 就绪待机与生态接口引导
启动前 GPU 处于零功耗休眠待命状态。内置标准 OpenAI Compatible API 代理网关（默认 `:1236` 端口），可无缝对接 VS Code、Cursor、Claude Code 等主流开发工具与客户端生态。

![就绪待机与生态接口引导](docs/images/01-standby.png)

---

### 3. 推理性能与会话统计面板
全周期监控大模型运行状态，实时捕获平均生成速率 (tok/s)、首字时延 (TTFT)、思考耗时与 KV 缓存命中率。提供直观的波动走势图、Token 构成堆叠分析与轮次级诊断参数。

![推理性能与会话统计面板](docs/images/03-stats.png)

---

### 4. 引擎配置、模型配置与显卡驱动配置
系统自动穿透二进制解析模型架构、参数体量及量化精度；自适应嗅探显卡硬件架构（深度适配 RTX 50 系 Blackwell 与 Ada 架构），并支持显存与系统内存分层 KV 缓存调度。

![引擎模型与显卡驱动配置](docs/images/04-model-config.png)

---

### 5. 显存管理与多卡进程智能调度
实时探针嗅探 Windows 当前独显物理显存与核显共享显存分配，分类列出所有占用进程，支持将各类后台应用一键迁移调度至核显，为本地大模型释放最大的极致显存空间。

![显存管理与多卡进程智能调度](docs/images/05-vram-manager.png)

---

## 🌟 核心架构与技术亮点

- **现代高颜值客户端**：基于 Tauri 2.0 (Rust) + Vue 3.5 构建，极低系统资源占用，支持深浅色主题与 Material Design 3 多套配色；
- **分层 KV 缓存调度 (KVMem)**：支持 GPU 原生显存与系统宿主内存协同驱动，从容承载 256K 超长上下文长程思维；
- **双模量化支持**：原生支持 `nvfp4`（NVIDIA Blackwell / Ada 架构 TensorCore 硬件加速）与 `rk4v4`（极低显存占用压缩格式）；
- **全动态硬件自适应嗅探**：实时读取本机显卡型号与物理显存容量（支持 8G / 12G / 16G / 24G+ 等各类显卡），自动匹配 RTX 30/40/50 系架构驱动，杜绝写死；
- **在线动态配置与版本更新**：基于独立的 `download-manifest.json`（模型、30/40/50 驱动、语音包清单）与 `version.json`（应用版本更新），优先直连国内魔搭节点，支持模型、驱动与客户端的一键检查更新与断点续传。

---

## 📁 目录架构说明

```text
Pmod/
├── desktop/               # 桌面客户端源码工程 (Tauri 2.0 + Vue 3.5 + TypeScript)
│   ├── src/               # Vue 3 前端界面源码 (仪表盘、状态机、图表、配置面板)
│   ├── src-tauri/         # Tauri 2.0 Rust 后端核心 (进程守护、VRAM 探针、在线清单与下载器)
│   ├── package.json       # 前端依赖配置
│   └── vite.config.ts     # Vite 构建配置
├── docs/                  # 项目文档与高清界面截图
│   └── images/            # README 演示图集
├── runtime/               # 独立运行时支持库
│   ├── engine/            # Ninfer 推理引擎与 CUDA/FFmpeg 动态库
│   ├── node/              # 便携式 Node.js 运行时
│   ├── logs/              # 运行日志输出目录
│   ├── cache/             # 运行时缓存与 Playwright 资源
│   ├── temp/              # 临时转储与运行时会话
│   └── dsh-home/          # DSH 智能体沙盒隔离目录
├── integrations/          # 守卫与智能体生态
│   ├── cache_guard.mjs    # Cache Guard 安全代理总线
│   └── dsh/               # DSH (DeepSeek Harness) 智能体环境与补丁
├── config/                # 配置文件
│   ├── local.json         # 本地实际运行参数 (包含模型路径、端口、显存池及已装版本记录)
│   ├── example.json       # 标准默认配置模版
│   └── download-manifest.json # 在线下载资源清单模板 (模型、30/40/50 驱动与语音环境)
├── version.json           # 云端版本号与发布更新清单
├── scripts/               # 运维与自动化工具
│   ├── build-inno-installer.ps1  # Inno Setup 一键独立离线安装包编译器
│   ├── configure-dsh.mjs         # DSH 运行环境与补丁配置器
│   ├── get-gpu-process-vram.ps1  # GPU 显存精准嗅探脚本
│   └── common.ps1                # 基础运维函数库
├── start.cmd / start.ps1  # 快捷启动服务脚本
├── stop.cmd / stop.ps1    # 快捷优雅停止所有服务脚本
└── LICENSE                # 开源许可证
```

---

## 🛠️ 构建与打包指南

### 1. 前端编译
```powershell
cd desktop
pnpm install
pnpm build
```

### 2. 编译 Release 版桌面端程序
```powershell
cd desktop/src-tauri
cargo build --release
```
编译产物将生成在 `desktop/src-tauri/target/release/Pmod.exe`。

### 3. 一键制作独立发布安装包 (Inno Setup)
本工程集成了全自动化安装包生成脚本，自动收集推理引擎、CUDA DLLs、Node 运行时、DSH 智能体包并对配置进行脱敏清洗：
```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-inno-installer.ps1
```
打包成功后，将在 `dist/` 目录下生成独立安装包：
- 文件名：`dist/Pmod-Setup-v1.0.0.exe`
- 特点：内含全套离线引擎与运行时环境，直接在任意新电脑安装即可运行。

---

## 🚀 启动与运行

- **桌面图形化运行**：直接双击运行编译出的 `Pmod.exe` 或通过安装包安装后由桌面快捷方式启动；
- **命令行快捷启动**：
  ```powershell
  .\start.cmd
  ```
  停止服务：
  ```powershell
  .\stop.cmd
  ```

---

## 🔐 Code Signing Policy（代码签名声明）

Free code signing provided by [SignPath.io](https://signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

- **Team Roles (Committers / Reviewers / Approvers)**: The repository maintainers of [`Q4446/Pmod`](https://github.com/Q4446/Pmod).
- **Build Pipeline**: Official signed Windows binaries are built solely from this public repository on GitHub-hosted runners via [`.github/workflows/release-signpath.yml`](.github/workflows/release-signpath.yml).
- **Privacy Policy**: Pmod Studio is a local-first AI desktop application. User conversations, local files, knowledge bases, and generated media remain on the local machine and are not transmitted to remote servers unless explicitly configured by the user (e.g., third-party API providers or user-initiated model downloads).

> 本项目官方 Windows 发布版由 [SignPath.io](https://signpath.io/) 提供免费开源代码签名，证书由 [SignPath Foundation](https://signpath.org/) 颁发。所有签名产物均通过 GitHub 托管 Runner 自动构建并可追溯；软件默认本地离线运行，不会在未经用户明确配置的情况下上传本地对话、文件或生成内容。

---

## 👨‍💻 作者与交流群

- **作者**：复读机
- **作者 QQ**：`785029497`
- **官方交流群**：`1128130199`
- **一键加入官方交流群**：[点击直接加入 QQ 群](https://qun.qq.com/universal-share/share?ac=1&authKey=O9lTkl%2B56Zf8U%2BMSk3UrLK7HmOIJZlhbfESHPi1PUSo2PBHzH6o003oDOf9UAJFg&busi_data=eyJncm91cENvZGUiOiIxMTI4MTMwMTk5IiwidG9rZW4iOiJ5a1M5T0dmeFBKVDg2bnRYaHJkcFhTYXh5NjJWcUtDdHlpNk1HZWdUT2FqZDJkTUMzci9EUFFPVU55b1ZCL01yIiwidWluIjoiNzg1MDI5NDk3In0%3D&data=qDBRJgG4lwWBURR5AYk5mFRku441wXmLM2AdJqE-E6ZIaL3X6ljAIp2woaaHgY6TQIqsfXnGPEhGUGW5m-KjXw&svctype=4&tempid=h5_group_info)
