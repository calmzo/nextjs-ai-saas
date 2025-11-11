# 基于 Next.js 与 Tailwind CSS 的 AI SaaS 启动模板套件

这是 **AIStarterKit.dev** 的免费开源版本——一个用于构建 AI 驱动 SaaS 应用的全栈启动模板套件，基于 **Next.js** 与 **Tailwind CSS** 精心打造。

![AI Starter Kit](./ai-starter-kit.png)

**AIStarterKit** 内置可即刻使用的核心功能与集成，例如用户认证、Stripe 支付集成、数据库管理、仪表盘，以及无缝的 AI API 集成系统。它能帮助你轻松为客户构建并发布 AI 驱动的 SaaS 解决方案。随附多种示例——如文本、图像、代码、视频与邮件生成器。


### 快速链接

- [✨ 访问官网](https://aistarterkit.dev)
- [📄 官方文档](https://aistarterkit.dev/docs)
- [🚀 在线演示](https://demo.aistarterkit.dev)
- [⚡ 获取专业版](https://aistarterkit.dev/pricing)

如果你正在寻找一款能帮你节省大量时间、让你以 100x 速度上线的 AI SaaS 启动套件，**AIStarterKit** 会是你的不二之选。

## 核心特性

- **Next.js 与 Tailwind CSS：** 现代技术栈，借助 Tailwind v4 与 Next.js 性能实现快速、响应式、可扩展开发与干净的 UI。
- **AI 集成：** 即插即用对接 GPT、Midjourney 与其他 API，迅速构建文本、代码、图像等生成能力。
- **关键集成齐备：** 内置 Stripe、NextAuth、Drizzle ORM 等关键集成——省去繁琐初始化，直接交付核心 AI SaaS 功能。
- **预构建 SaaS 页面：** 包含仪表盘、认证、定价、错误页与博客等——开箱即用，节省数周开发时间。
- **高度可定制：** 模块化代码结构，便于按需调整布局、替换逻辑或新增功能。
- **一键部署至 Vercel 等平台：** 一键部署到 Vercel、Netlify 等 PaaS。仅需配置环境变量并点击部署。
- **终身免费更新：** 一次获取，持续享受更新——新特性、改进与修复，无额外费用。

| ✨ 功能                              | 🎁 AIStarterKit 免费版                | 🔥 AIStarterKit 专业版                     |
|----------------------------------|--------------------------------|--------------------------------------|
| Next.js 页面                       | 静态                             | 动态样板模板                           |
| 组件                               | 有限                             | 与演示一致                             |
| AI 功能                            | 仅演示                           | 完整包含                               |
| AI 应用示例                         | 1 个示例                         | 全部示例（与演示一致）                  |
| 集成（数据库、认证等）              | 未包含                           | 包含                                   |
| 社区支持                           | 包含                             | 包含                                   |
| 高级邮件支持                       | 未包含                           | 包含                                   |
| 终身免费更新                       | 包含                             | 包含
  
## 快速开始

我们使用 npm 作为包管理器。

> 如需使用 Yarn 或其他包管理器，请删除 `package-lock.json` 文件，并使用你选择的包管理器运行下述命令。

1. 安装依赖

   ```bash
   npm install
   ```

2. 将 `.env.example` 重命名为 `.env` 并设置环境变量

3. 启动开发服务器

   ```bash
   npm run dev
   ```

   你的应用模板现在应已运行在 [http://localhost:3000](http://localhost:3000)。

   其他命令：

   ```bash
   npm run build # 构建项目
   npm run start # 启动生产服务器
   ```

## 特性

- [Next.js](https://nextjs.org) 应用路由（App Router）
  - 高级路由、SEO 与性能优化
  - React 服务端组件（RSC）与 Server Actions，支持服务端渲染
- [AI SDK](https://sdk.vercel.ai/docs)
  - 面向大语言模型的统一 API，用于文本生成与工具调用
  - 支持 OpenAI（默认）及其他模型提供商。
