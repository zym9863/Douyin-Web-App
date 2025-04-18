[English] [简体中文](./README.md)

# Douyin Web App

A TikTok-style short video web application built with Nuxt, featuring a homepage, feature overview, and several core modules.

## Project Structure

```
/pages
  ├── index.vue                # Homepage, welcome & intro
  └── features/                # Feature module directory
        ├── index.vue                # Feature overview page
        ├── creator-center.vue       # Creator Center
        ├── intelligent-recommendation.vue # Intelligent Recommendation
        ├── social-interaction.vue   # Social Interaction
        └── video-editing.vue        # Video Editing
```

## Core Features

- **Homepage (index.vue)**: Welcome page, brand slogan, entry to features.
- **Feature Overview (features/index.vue)**: Entry to all core features.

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
