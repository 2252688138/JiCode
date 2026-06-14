<p align="center">
  <img src="screenshots/logo.png" alt="JiMaX Logo" width="120">
</p>

<h1 align="center">JiMaX - 极码AI 智能编程助手</h1>

<p align="center">
  <strong>全流程自动化编程工程师助手 | 多技术栈端到端开发平台</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Vue3-4FC08D?style=flat&logo=vuedotjs&logoColor=white" alt="Vue3">
  <img src="https://img.shields.io/badge/Wails-v3-5B9BD5?style=flat" alt="Wails">
  <img src="https://img.shields.io/badge/AI-Powered-FF6B6B?style=flat" alt="AI">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## ✨ 项目简介

JiMaX（极码AI）是一款集成了 AI 辅助编程、代码编辑、文件管理、本地 AI 模型部署的桌面应用程序。为开发者提供一站式智能开发环境，支持从需求分析到代码生成的全流程自动化编程。

### 🎯 核心定位

- **AI 驱动开发**：多模型支持，智能代码生成与优化
- **全流程自动化**：需求拆解 → 代码生成 → 测试验证 → 文档生成
- **本地化部署**：支持 Ollama 本地模型，数据安全可控
- **多技术栈**：Go + Vue3 + Wails 全栈架构

---

## 🚀 核心功能

### 🤖 AI 智能助手

| 功能 | 描述 |
|------|------|
| **多模型支持** | OpenAI、DeepSeek、智谱AI、Ollama 等 |
| **AutoDev** | 全流程自动化编程引擎 |
| **技能系统** | 60+ 可调用技能，支持自定义扩展 |
| **记忆系统** | AI 上下文记忆与学习能力 |
| **Plan 模式** | 智能任务规划与执行 |
| **MCP 服务** | Model Context Protocol 集成 |

### 📝 代码编辑

| 功能 | 描述 |
|------|------|
| **Monaco Editor** | 基于 VS Code 的代码编辑器 |
| **语法高亮** | 100+ 编程语言支持 |
| **智能补全** | AI 驱动的代码建议 |
| **多标签页** | 同时编辑多个文件 |
| **终端集成** | 内置 PowerShell 终端 |

### 📁 文件管理

| 功能 | 描述 |
|------|------|
| **三栏布局** | 直观的文件树导航 |
| **批量操作** | 多文件批量读写删除 |
| **文件监听** | 实时文件系统变更监控 |
| **搜索替换** | 正则表达式支持 |

### 🛠️ 扩展工具

| 工具 | 描述 |
|------|------|
| **视频编辑** | 视频剪辑、转码、预览 |
| **音频处理** | 均衡器、频谱分析 |
| **屏幕录制** | 一键录制屏幕活动 |
| **图片编辑** | 基础图片处理功能 |
| **Git 集成** | 版本控制操作 |
| **数据库** | 数据库管理工具 |

---

## 📸 界面预览

### 代码编辑界面

| 🌙 深色模式 | ☀️ 浅色模式 |
|-------------|-------------|
| ![Dark Code Editor](screenshots/QQ20260614-154728.png) | ![Light Code Editor](screenshots/QQ20260614-154737.png) |

### AI 对话界面

| 🌙 深色模式 | ☀️ 浅色模式 |
|-------------|-------------|
| ![Dark AI Chat](screenshots/QQ20260614-154644.png) | ![Light AI Chat](screenshots/QQ20260614-155317.png) |

---

## 🏗️ 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                      JiMaX Architecture                      │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   Frontend   │    │    Wails     │    │   Backend    │  │
│  │   Vue 3 +    │◄──►│   Bridge     │◄──►│     Go       │  │
│  │   TypeScript │    │              │    │              │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│         │                                       │           │
│         ▼                                       ▼           │
│  ┌──────────────┐                      ┌──────────────┐    │
│  │   Monaco     │                      │  AI Engine   │    │
│  │   Editor     │                      │  (Multi-LLM) │    │
│  └──────────────┘                      └──────────────┘    │
│         │                                       │           │
│         ▼                                       ▼           │
│  ┌──────────────┐                      ┌──────────────┐    │
│  │   Element    │                      │   Skills     │    │
│  │    Plus      │                      │   System     │    │
│  └──────────────┘                      └──────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 技术栈详情

| 层级 | 技术 | 说明 |
|------|------|------|
| **前端框架** | Vue 3 | 组合式 API，响应式设计 |
| **UI 组件** | Element Plus | 企业级组件库 |
| **代码编辑** | Monaco Editor | VS Code 核心编辑器 |
| **桌面框架** | Wails v3 | Go + Web 技术构建桌面应用 |
| **后端语言** | Go 1.21+ | 高性能，强类型 |
| **AI 集成** | OpenAI/DeepSeek/Ollama | 多模型支持 |

---

## 🚀 快速开始

### 系统要求

| 组件 | 最低配置 | 推荐配置 |
|------|---------|---------|
| 操作系统 | Windows 10 64位 | Windows 11 |
| 处理器 | Intel i5 / AMD Ryzen 5 | Intel i7+ / AMD Ryzen 7+ |
| 内存 | 8GB RAM | 16GB+ RAM |
| 磁盘空间 | 2GB 可用 | 5GB+ SSD |
| GPU（可选） | - | NVIDIA GPU（CUDA 加速） |

### 安装方式

#### 方式一：下载安装包（推荐）

1. 访问 [Releases](https://github.com/your-username/JiMaX/releases) 页面
2. 下载最新版本 `JiMaX-Setup-x.x.x.exe`
3. 双击运行安装程序
4. 按照向导完成安装



---

## 📖 文档

| 文档 | 说明 |
|------|------|
| [安装指南](doc/installation.md) | 详细安装步骤 |
| [架构设计](doc/architecture.md) | 项目架构详解 |
| [API 文档](doc/api-overview.md) | API 接口说明 |
| [更新日志](doc/changelog.md) | 版本更新记录 |
| [功能模块](doc/ai-assistant.md) | AI 功能使用 |

---

## 🛠️ 贡献指南

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: Add AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

---

## 📜 许可证

本项目采用 [MIT License](LICENSE) 开源许可证。

---

## 🤝 联系方式

- **GitHub Issues**: [提交问题](https://github.com/your-username/JiMaX/issues)
- **Discussions**: [社区讨论](https://github.com/your-username/JiMaX/discussions)

---

<p align="center">
  <strong>如果 JiMaX 对你有帮助，请给个 ⭐ Star 支持一下！</strong>
</p>

<p align="center">
  <sub>Made with ❤️ by JiMaCode Team</sub>
</p>
