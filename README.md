[简体中文] [English](./README_EN.md)

# 抖音 Web 应用

一个基于 Nuxt 的抖音（TikTok）风格短视频 Web 应用，包含首页、功能页及多项核心功能模块。

## 项目结构

```
/pages
  ├── index.vue                # 首页，欢迎与简介
  └── features/                # 功能模块页面目录
        ├── index.vue                # 功能总览页
        ├── creator-center.vue       # 创作者中心
        ├── intelligent-recommendation.vue # 智能推荐
        ├── social-interaction.vue   # 社交互动
        └── video-editing.vue        # 视频剪辑
```

## 核心功能

- **首页（index.vue）**：应用欢迎页，展示品牌口号、引导进入功能区。
- **功能总览（features/index.vue）**：展示所有核心功能入口。

---

Look at the [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction) to learn more.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.
