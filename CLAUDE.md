# CLAUDE.md — Service Space (Nuxt 4)

## Project Overview
Nuxt 4 application using the `app/` directory structure with TypeScript, file-based routing, and Nitro server.

## Tech Stack
- **Framework**: Nuxt 4 (`nuxt ^4.x`)
- **Language**: TypeScript (strict)
- **Runtime**: Node.js / Nitro
- **Styling**: CSS (assets/css/main.css) — add Tailwind or UnoCSS if needed

---

## Directory Structure

```
service-space/
├── app/                        # Client-side application (Nuxt 4 default)
│   ├── app.vue                 # Root component
│   ├── error.vue               # Global error page
│   ├── pages/                  # File-based routing (auto)
│   ├── layouts/                # Layout components
│   │   └── default.vue         # Default layout
│   ├── components/             # Auto-imported Vue components
│   │   └── ui/                 # Reusable UI components
│   ├── composables/            # Auto-imported composables (use*)
│   ├── utils/                  # Auto-imported utility functions
│   ├── middleware/             # Route middleware
│   ├── plugins/                # Vue plugins
│   └── assets/                 # Vite-processed assets
│       ├── css/
│       │   └── main.css
│       └── images/
├── server/                     # Nitro server
│   ├── api/                    # API routes (auto /api/*)
│   ├── routes/                 # Custom server routes
│   ├── middleware/             # Server middleware
│   ├── plugins/                # Nitro plugins
│   └── utils/                  # Server-only utilities (auto-imported)
├── shared/                     # Shared between app & server
│   ├── types/                  # TypeScript interfaces/types
│   │   └── index.ts
│   └── utils/                  # Shared utilities
├── public/                     # Static files (served as-is)
├── nuxt.config.ts
├── tsconfig.json
├── package.json
└── .env.example
```

---

## Coding Conventions

### Components
- ใช้ **PascalCase** สำหรับชื่อไฟล์และ component: `UserCard.vue`, `BaseButton.vue`
- Prefix UI ที่ใช้ซ้ำทั่วแอปด้วย `Base`: `BaseButton`, `BaseInput`, `BaseModal`
- ใช้ `<script setup lang="ts">` เสมอ
- ไม่ต้อง import components (auto-import)

### Composables
- ชื่อไฟล์และฟังก์ชันขึ้นต้นด้วย `use`: `useAuth.ts`, `useCart.ts`
- ไม่ต้อง import composables (auto-import)
- เก็บ state ที่ใช้ร่วมกันด้วย `useState` หรือ Pinia

### Pages & Routing
- ชื่อไฟล์ใช้ **kebab-case**: `about-us.vue`, `user-[id].vue`
- Dynamic routes: `[id].vue`, `[...slug].vue`
- Nested routes: สร้าง folder ชื่อเดียวกับ page + `index.vue`

### API Routes (server/api/)
- ชื่อไฟล์: `users.get.ts`, `users.post.ts`, `users/[id].get.ts`
- ใช้ HTTP method suffix เสมอ (`.get.ts`, `.post.ts`, `.put.ts`, `.delete.ts`)
- ใช้ `defineEventHandler` และ `readBody`, `getQuery` จาก h3

### TypeScript
- กำหนด types ทุก function parameter และ return value
- เก็บ shared interfaces ไว้ที่ `shared/types/index.ts`
- ใช้ `interface` สำหรับ object shapes, `type` สำหรับ unions/primitives

### Naming
| สิ่งที่ตั้งชื่อ | รูปแบบ | ตัวอย่าง |
|---|---|---|
| Component files | PascalCase | `UserCard.vue` |
| Page files | kebab-case | `user-profile.vue` |
| Composable files | camelCase | `useAuth.ts` |
| API route files | kebab-case + method | `get-users.get.ts` |
| CSS classes | kebab-case | `.user-card` |
| TypeScript interfaces | PascalCase | `interface UserProfile` |

---

## nuxt.config.ts Patterns

```ts
export default defineNuxtConfig({
  compatibilityDate: '2025-07-15',
  devtools: { enabled: true },

  // CSS global
  css: ['~/assets/css/main.css'],

  // Runtime config (env vars)
  runtimeConfig: {
    // Server-only (private)
    apiSecret: '',
    // Public (exposed to client)
    public: {
      apiBase: '/api',
    },
  },
})
```

---

## Environment Variables
- ไฟล์ `.env` ห้าม commit ขึ้น git
- ใช้ `.env.example` เป็น template
- เข้าถึงจาก server ด้วย `useRuntimeConfig()` ใน event handler
- เข้าถึงจาก client ด้วย `useRuntimeConfig().public.*`

---

## Data Fetching

```ts
// ใช้ useFetch สำหรับ SSR-friendly fetching
const { data, pending, error } = await useFetch('/api/users')

// ใช้ useAsyncData สำหรับ custom logic
const { data } = await useAsyncData('users', () => $fetch('/api/users'))

// ใช้ $fetch ใน event handlers หรือ actions
const result = await $fetch('/api/users', { method: 'POST', body: payload })
```

---

## State Management
- ใช้ `useState` สำหรับ simple shared state
- ใช้ Pinia สำหรับ complex state (ติดตั้ง `@pinia/nuxt`)
- เก็บ store files ไว้ที่ `app/stores/`

---

## Do / Don't

### DO
- ใช้ `<NuxtLink>` แทน `<a>` สำหรับ internal navigation
- ใช้ `<NuxtImg>` (ต้องติดตั้ง `@nuxt/image`) แทน `<img>`
- ใช้ `definePageMeta()` ใน pages สำหรับ layout, middleware, SEO
- ใช้ `useSeoMeta()` หรือ `useHead()` สำหรับ meta tags
- ใช้ `server/utils/` สำหรับ helper functions ที่ใช้เฉพาะ server

### DON'T
- อย่า import components, composables, utils ด้วยตนเอง (ใช้ auto-import)
- อย่าเก็บ secret keys ใน `runtimeConfig.public`
- อย่าใช้ `process.env` โดยตรงใน app code (ใช้ `runtimeConfig`)
- อย่าสร้าง API logic ใน pages/components โดยตรง (แยกไว้ใน `server/api/`)
