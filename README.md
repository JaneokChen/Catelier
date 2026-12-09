[简体中文](README.md) | [English](README.en.md)

# Catelier · AI 图片编辑器

> 一个基于 Next.js 14 与 Fabric.js 的在线图片编辑器，支持文本、形状、图片、自由绘制、滤镜处理，以及通过 Replicate 进行 AI 文生图。

Catelier 的目标是提供一个轻量级的 Canva / Figma 风格设计工具：打开浏览器即可在画布上完成排版、图片处理和 AI 创作，并将作品导出为图片或 JSON 工程文件。

## 🌐 在线体验

无需安装，直接访问 👉 **[https://catelier-canvas.vercel.app/](https://catelier-canvas.vercel.app/)**

## ✨ 功能特性

### 画布编辑

- 基于 [Fabric.js](http://fabricjs.com/) 的可视化画布，支持拖拽、缩放、旋转、多选
- 撤销 / 重做（基于画布 JSON 快照的历史记录）
- 复制 / 粘贴、全选、删除
- 画布自动适配窗口，支持手动放大 / 缩小 / 重置
- 自定义画布尺寸（宽高）与背景颜色

### 元素与样式

- **文本**：文本框、标题 / 副标题 / 段落预设；支持字体、字号、加粗、斜体、下划线、删除线、对齐方式
- **形状**：圆形、矩形、圆角矩形、三角形、倒三角、菱形
- **图片**：从 Unsplash 图库选择，或通过 UploadThing 上传本地图片
- **自由绘制**：可调节画笔颜色与粗细
- **图片滤镜**：内置 20+ 种滤镜（黑白、复古、像素化、模糊、锐化等）
- **样式控制**：填充色、描边颜色 / 粗细 / 虚线、透明度、图层上下移动、复制、删除

### AI 能力

- 在 AI 侧边栏输入提示词，通过 [Replicate](https://replicate.com/) 的 `google/imagen-4` 模型生成图片
- 生成结果可直接插入画布继续编辑

### 文件

- 打开本地 JSON 工程文件
- 导出 JSON（保留可编辑结构）、PNG、JPG、SVG

### 工程化

- Hono + Zod 构建 API，并通过 Hono RPC (`hc`) 提供端到端类型安全的客户端调用
- TanStack Query 管理服务端状态
- TypeScript 严格模式、ESLint、Prettier

## 🛠 技术栈

| 分类 | 技术 |
| --- | --- |
| 框架 | Next.js 14（App Router）、React 18 |
| 语言 | TypeScript |
| 画布 | Fabric.js 5 |
| 样式 | Tailwind CSS、shadcn/ui 风格组件、lucide-react |
| 服务端 | Hono、Zod、Vercel Adapter |
| 数据请求 | TanStack Query |
| AI 生图 | Replicate（`google/imagen-4`） |
| 图片素材 | Unsplash API |
| 文件上传 | UploadThing |
| 包管理 | pnpm |

## 🚀 快速开始

### 环境要求

- Node.js >= 18.17
- pnpm >= 8（推荐；也可使用 npm / yarn，项目使用 `pnpm-lock.yaml`）

### 安装与启动

```bash
# 安装依赖
pnpm install

# 在项目根目录创建 .env.local 并填入下方环境变量
# 启动开发服务器
pnpm dev
```

打开 [http://localhost:3000](http://localhost:3000) 即可进入编辑器。

### 生产构建

```bash
pnpm build
pnpm start
```

## 🔐 环境变量

在项目根目录创建 `.env.local`：

```bash
# 应用地址（Hono RPC 客户端使用）
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Unsplash 图库
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY="your-unsplash-access-key"

# UploadThing 文件上传（新版使用 Token）
UPLOADTHING_TOKEN="your-uploadthing-token"
# 以下为旧版配置，按需保留
UPLOADTHING_SECRET="your-uploadthing-secret"
UPLOADTHING_APP_ID="your-uploadthing-app-id"

# Replicate AI 生图
REPLICATE_API_TOKEN="your-replicate-api-token"

# 认证预留
AUTH_SECRET="your-auth-secret"
```

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | ✅ | 应用访问地址，Hono RPC 客户端基于该地址发起请求 |
| `NEXT_PUBLIC_UNSPLASH_ACCESS_KEY` | ✅ | Unsplash Access Key，用于图库图片 |
| `UPLOADTHING_TOKEN` | ✅ | UploadThing Token，用于图片上传 |
| `UPLOADTHING_SECRET` / `UPLOADTHING_APP_ID` | ⬜ | UploadThing 旧版配置，按需保留 |
| `REPLICATE_API_TOKEN` | ✅ | Replicate API Token，用于 AI 生图 |
| `AUTH_SECRET` | ⬜ | 认证功能预留，目前尚未接入 |

> `.env.local` 已包含在 `.gitignore` 中，请勿提交真实密钥。若密钥曾公开泄露，请立即到对应平台轮换。

## 📜 常用脚本

| 命令 | 说明 |
| --- | --- |
| `pnpm dev` | 启动开发服务器（默认 3000 端口） |
| `pnpm build` | 构建生产版本 |
| `pnpm start` | 启动生产服务器 |
| `pnpm lint` | 运行 ESLint 检查 |

## 📁 项目结构

```text
src/
├── app/
│   ├── page.tsx                     # 首页，直接渲染编辑器
│   ├── layout.tsx                   # 全局布局与 Provider
│   ├── editor/[projectId]/page.tsx  # 按项目 ID 打开编辑器（预留）
│   └── api/
│       ├── [[...route]]/            # Hono 路由入口（images / ai）
│       ├── uploadthing/             # UploadThing 文件上传
│       ├── hello/                   # 健康检查示例接口
│       └── project/[projectName]/   # 项目接口（占位）
├── components/
│   ├── ui/                          # 基础 UI 组件
│   ├── providers.tsx                # 全局 Provider
│   └── hint.tsx                     # 悬浮提示
├── features/
│   ├── ai/api/                      # AI 生图 mutation
│   ├── images/api/                  # Unsplash 图片 query
│   └── editor/
│       ├── components/              # 画布、导航、工具栏、各类侧边栏
│       ├── hooks/                   # useEditor、历史、快捷键、剪贴板等
│       ├── types.ts                 # 编辑器类型与默认值
│       └── utils.ts                 # 滤镜、下载等工具函数
└── lib/
    ├── hono.ts                      # 类型安全 RPC 客户端
    ├── replicate.ts                 # Replicate 实例
    ├── unsplash.ts                  # Unsplash 实例
    ├── uploadthing.ts               # UploadButton / UploadDropzone
    └── utils.ts                     # cn 等通用工具
```

## 🎮 使用指南

### 基本操作

1. 左侧边栏选择 **Image / Text / Shapes / Draw / AI / Settings** 等工具
2. 在画布中添加或编辑元素；选中元素后顶部会显示上下文工具栏
3. 通过顶部 **File → Open** 导入 JSON 工程，通过 **Export** 导出作品
4. 右下角控制缩放，**Reset** 可恢复自适应视图

### 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl / Cmd + Z` | 撤销 |
| `Ctrl / Cmd + Y` | 重做 |
| `Ctrl / Cmd + C` | 复制选中元素 |
| `Ctrl / Cmd + V` | 粘贴 |
| `Ctrl / Cmd + S` | 触发保存回调（当前为占位逻辑） |
| `Ctrl / Cmd + A` | 全选 |
| `Backspace` | 删除选中元素 |

## 🔌 API 接口

Hono 应用挂载在 `/api` 下，服务端类型通过 `AppType` 导出，前端使用 `hc<AppType>` 调用。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/hello` | 健康检查，返回 `{ hello: "world" }` |
| `GET` | `/api/images` | 从 Unsplash 随机获取一组图库图片 |
| `POST` | `/api/ai/generate-image` | AI 文生图，请求体 `{ prompt: string }`，返回 `{ data: string }` |
| `POST` | `/api/uploadthing` | UploadThing 上传端点（`imageUploader`，单文件最大 4MB） |
| `GET` | `/api/project/[projectName]` | 项目信息占位接口 |

## 🧭 已知限制与规划

当前项目仍处于开发阶段，以下能力尚未完善：

- [ ] **项目持久化**：编辑器状态仅保存在内存中，刷新页面会丢失；`/editor/[projectId]` 与项目接口为占位实现
- [ ] **认证**：UploadThing 的 `auth` 目前为假实现，登录 / 用户体系尚未接入
- [ ] **AI 提示词透传**：`/api/ai/generate-image` 已接收 `prompt`，但目前使用固定示例提示词调用模型
- [ ] **SVG 导出**：当前导出逻辑仍基于位图实现，待完善
- [ ] **模板功能**：侧边栏的 Design / Templates 入口尚未实现
- [ ] **去背景与付费墙**：相关入口已在类型与代码中预留
- [ ] **画布尺寸设置**：`Settings` 面板中的部分字段初始化存在已知问题

## 📄 许可证

本项目目前未声明开源许可证。如需用于商业用途或二次分发，请先联系作者确认。

---

如果这个项目对你有帮助，欢迎 Star ⭐ 支持。
