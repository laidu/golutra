# golutra 项目上下文

## 项目概述

golutra 是一个新一代多智能体工作空间桌面应用，将现有的 CLI 工具（Claude Code、Gemini CLI、Codex CLI、OpenCode、Qwen Code、OpenClaw）升级为统一的 AI 协作中枢。核心价值是在不迁移项目、不重学命令、不切换终端的前提下，实现多智能体并行执行、自动编排与实时结果追踪。

**技术栈：**
- **前端**：Vue 3 + TypeScript + Vite + Tailwind CSS + Pinia
- **后端**：Rust + Tauri 2.x
- **终端引擎**：xterm.js + portable-pty + wezterm-term
- **平台支持**：Windows、macOS、Linux (AppImage)

**核心功能模块：**
- 多终端会话管理与分屏布局
- 聊天协作与消息编排
- 工作区与项目管理
- 技能商店与插件系统
- 通知与托盘集成

## 构建与运行

### 开发环境

```bash
# 安装依赖
pnpm install

# 仅启动前端开发服务器（浏览器预览）
pnpm dev:frontend

# 启动 Tauri 开发模式（需要 Rust 环境）
pnpm dev:tauri

# 构建 shim 二进制文件
pnpm shim:build
```

### 构建生产版本

```bash
# 构建前端
pnpm build

# 构建 Tauri 应用（需要 Rust 环境）
pnpm build:tauri

# 构建 Linux AppImage (x86_64)
pnpm build:tauri:linux

# 构建 Linux AppImage (ARM64)
pnpm build:tauri:linux-arm64
```

### Linux 构建依赖

在 Linux 上构建需要安装以下系统依赖：

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install -y libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev

# Fedora
sudo dnf install webkit2gtk4.1-devel gtk3-devel libappindicator-gtk3-devel librsvg2-devel

# Arch Linux
sudo pacman -S webkit2gtk-4.1 gtk3 libappindicator-gtk3 librsvg
```

**注意：** Linux 构建需要 Rust 目标工具链：
```bash
# x86_64
rustup target add x86_64-unknown-linux-gnu

# ARM64
rustup target add aarch64-unknown-linux-gnu
```

### 代码质量

```bash
# 运行 ESLint 检查
pnpm lint

# 自动修复 ESLint 问题
pnpm lint:fix

# 格式化代码
pnpm format

# 检查格式
pnpm format:check

# 运行测试
pnpm test
```

## 项目结构

```
golutra/
├── src/                      # Vue 前端源码
│   ├── app/                  # 应用根组件与全局钩子
│   ├── features/             # 功能模块（终端、聊天、工作区等）
│   │   ├── terminal/         # 终端会话管理与 UI
│   │   ├── chat/             # 聊天界面与状态管理
│   │   ├── workspace/        # 工作区与项目状态
│   │   ├── global/           # 全局设置与主题
│   │   ├── skills/           # 技能系统
│   │   └── notifications/    # 通知预览
│   ├── shared/               # 共享组件与工具
│   │   ├── components/       # 通用 UI 组件
│   │   ├── context-menu/     # 右键菜单系统
│   │   ├── keyboard/         # 快捷键管理
│   │   ├── monitoring/       # 监控与诊断
│   │   ├── tauri/            # Tauri API 封装
│   │   └── utils/            # 工具函数
│   ├── stores/               # Pinia 状态存储
│   ├── i18n/                 # 国际化资源
│   └── styles/               # 全局样式
├── src-tauri/                # Rust 后端源码
│   └── src/
│       ├── terminal_engine/  # 终端引擎（PTY、会话、语义分析）
│       ├── ui_gateway/       # UI 层接口（消息管道、事件端口）
│       ├── orchestration/    # 编排层（消息批处理、发件箱）
│       ├── runtime/          # 运行时（状态管理、IPC、存储）
│       ├── platform/         # 平台适配（窗口、日志、更新）
│       ├── message_service/  # 消息服务
│       └── application/      # 应用层命令
└── assets/                   # 静态资源
```

## 开发约定

### 前端规范

**文件命名：**
- Vue 组件：PascalCase（如 `TerminalPane.vue`、`ChatInterface.vue`）
- TypeScript 文件：camelCase（如 `terminalStore.ts`、`useKeyboard.ts`）
- 类型文件：camelCase（如 `types.ts`）

**代码风格：**
- 使用 TypeScript 严格模式，强制类型导入：
  ```typescript
  import type { SomeType } from './types';
  ```
- Vue 组件使用 `<script setup lang="ts">` 语法
- 避免使用 `any` 类型，ESLint 会报错

**状态管理：**
- 使用 Pinia 进行状态管理，Store 文件位于 `src/features/*/` 或 `src/stores/`
- Store 命名遵循 `useXxxStore` 模式
- 支持热更新（HMR）

**国际化：**
- 所有用户可见文案需通过 `vue-i18n` 管理
- 语言文件位于 `src/i18n/locales/`
- 使用 `i18n.global.t('key.path')` 获取翻译

**路径别名：**
- `@/*` 映射到 `src/*`

### 后端规范（Rust）

**模块组织：**
- 每个子系统有独立的 `mod.rs` 作为入口
- 使用 `pub(crate)` 控制模块可见性
- 文档注释使用 `//!`（模块级）和 `///`（项级）

**Tauri 命令：**
- 命令定义在 `ui_gateway/` 模块
- 使用 `#[tauri::command]` 宏标记
- 通过 `export_commands()` 统一注册

**状态管理：**
- 使用 `app.manage()` 注册全局状态
- 通过 `app.state::<T>()` 获取状态引用

**错误处理：**
- 错误类型定义在 `errors.rs` 中
- 使用 `Result<T, E>` 作为返回类型

### 提交规范

根据 Git 历史记录，提交信息格式如下：
- `feat(scope): 描述` - 新功能
- `fix(scope): 描述` - Bug 修复
- `docs: 描述` - 文档更新
- `chore: 描述` - 杂项（构建、依赖等）

提交信息使用中英文混合，功能描述倾向中文。

## 关键模块说明

### 终端引擎（terminal_engine）

核心组件：
- **session**：终端会话生命周期管理
- **emulator**：终端仿真器（基于 wezterm-term）
- **semantic**：输出语义分析
- **filters**：输出过滤器

关键文件：
- `src/features/terminal/terminalStore.ts`：前端终端状态
- `src/features/terminal/terminalBridge.ts`：Tauri 命令桥接
- `src-tauri/src/terminal_engine/session.rs`：会话管理核心

### 聊天系统（chat）

核心组件：
- **会话管理**：私聊、群聊、频道
- **消息流**：发送、接收、分页加载
- **终端联动**：终端输出同步到聊天

关键文件：
- `src/features/chat/chatStore.ts`：聊天状态管理
- `src/features/chat/chatBridge.ts`：Tauri 命令桥接
- `src/features/chat/types.ts`：类型定义

### 工作区系统（workspace）

核心组件：
- 工作区选择与切换
- 项目成员管理
- 本地持久化

关键文件：
- `src/features/workspace/workspaceStore.ts`
- `src/features/workspace/projectStore.ts`

## 环境变量

| 变量名 | 说明 |
|--------|------|
| `GOLUTRA_Front_DEBUG` | 前端调试模式（`1` 启用） |
| `GOLUTRA_LOG_DIR` | 自定义日志目录（可选） |
| `GOLUTRA_SHIM_PATH` | 自定义 shim 二进制路径（可选，用于调试） |
| `GEMINI_API_KEY` | Gemini API 密钥（可选） |

## 许可证

本项目采用 [Business Source License 1.1 (BSL 1.1)](https://mariadb.com/bsl11) 开源协议。

- 允许将 golutra 作为工具用于商业软件开发
- 用户通过 golutra 产出的代码与交付成果归用户所有
