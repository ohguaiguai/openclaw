# OpenClaw 启动指南

## 项目概述
OpenClaw 是一个多渠道 AI 网关项目，包含后端 Gateway 服务和前端控制 UI，前端依赖后端运行。

### ⚠️ 建议先启动后端，再启动前端

## 步骤 1：启动后端 Gateway

### 快速启动

```bash
pnpm gateway:dev
```

等待日志显示服务就绪（Gateway 默认监听端口 **18789**）

```yaml
subProjectPath: .
command: pnpm gateway:dev
cwd: .
port: 18789
previewUrl: null
description: 后端 Gateway 服务，跳过 channels 启动，开发模式运行
role: backend
```

## 步骤 2：启动前端 UI

### 快速启动

```bash
pnpm ui:dev
```

**启动后访问**：http://localhost:5173

```yaml
subProjectPath: ui
command: pnpm ui:dev
cwd: .
port: 5173
previewUrl: http://localhost:5173
description: 前端控制 UI，基于 Vite + Lit，开发模式热重载
role: frontend
```
