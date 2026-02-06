# Vue3 项目结构模板

## 📁 标准目录结构

```
project-name/
├── public/                 # 静态资源
│   ├── favicon.ico
│   └── index.html
├── src/
│   ├── assets/            # 资源文件
│   │   ├── images/        # 图片
│   │   ├── styles/        # 全局样式
│   │   └── icons/         # 图标
│   ├── components/        # 公共组件
│   │   ├── common/        # 通用组件
│   │   └── business/      # 业务组件
│   ├── views/             # 页面组件
│   │   ├── Home.vue
│   │   └── About.vue
│   ├── router/            # 路由配置
│   │   └── index.ts
│   ├── stores/            # 状态管理
│   │   ├── user.ts
│   │   └── app.ts
│   ├── api/               # API 接口
│   │   ├── user.ts
│   │   └── request.ts
│   ├── utils/             # 工具函数
│   │   ├── format.ts
│   │   └── validate.ts
│   ├── types/             # 类型定义
│   │   └── index.ts
│   ├── composables/       # 组合式函数
│   │   └── useAuth.ts
│   ├── App.vue            # 根组件
│   └── main.ts            # 入口文件
├── tests/                 # 测试文件
├── package.json
├── vite.config.ts
├── tsconfig.json
├── .gitignore
└── README.md
```

---

## 📝 文件说明

### 核心文件

#### main.ts - 应用入口
```typescript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'
import './assets/styles/main.css'

const app = createApp(App)

app.use(createPinia())
app.use(router)

app.mount('#app')
```

#### App.vue - 根组件
```vue
<template>
  <div id="app">
    <RouterView />
  </div>
</template>

<script setup lang="ts">
// 全局逻辑
</script>

<style>
/* 全局样式 */
</style>
```

---

## 🎯 组件组织

### components/ 结构

```
components/
├── common/              # 通用组件（可复用）
│   ├── Button.vue
│   ├── Input.vue
│   └── Modal.vue
├── business/            # 业务组件
│   ├── UserCard.vue
│   └── TweetForm.vue
└── layout/              # 布局组件
    ├── Header.vue
    ├── Footer.vue
    └── Sidebar.vue
```

### 命名规范

**组件文件**：PascalCase
```
UserProfile.vue
TweetList.vue
LoginForm.vue
```

**组件使用**：PascalCase
```vue
<UserProfile />
<TweetList />
<LoginForm />
```

---

## 🔧 API 组织

### api/ 结构
```
api/
├── request.ts          # Axios 配置
├── user.ts             # 用户相关 API
├── auth.ts             # 认证相关 API
└── types.ts            # API 类型定义
```

### request.ts 示例
```typescript
import axios from 'axios'

const request = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
})

request.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    return config
  },
  (error) => {
    return Promise.reject(error)
  }
)

export default request
```

### user.ts 示例
```typescript
import request from './request'

export const getUserInfo = () => {
  return request.get('/user/info')
}

export const updateProfile = (data: UserInfo) => {
  return request.put('/user/profile', data)
}
```

---

## 💾 状态管理

### stores/ 结构
```
stores/
├── user.ts             # 用户状态
├── app.ts              # 应用状态
└── index.ts            # 导出所有 store
```

### user.ts 示例
```typescript
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useUserStore = defineStore('user', () => {
  const token = ref<string>('')
  const userInfo = ref<UserInfo | null>(null)

  const setToken = (newToken: string) => {
    token.value = newToken
  }

  const setUserInfo = (info: UserInfo) => {
    userInfo.value = info
  }

  const logout = () => {
    token.value = ''
    userInfo.value = null
  }

  return {
    token,
    userInfo,
    setToken,
    setUserInfo,
    logout,
  }
})
```

---

## 🛣️ 路由配置

### router/ 结构
```
router/
├── index.ts            # 路由配置
└── routes.ts           # 路由定义
```

### index.ts 示例
```typescript
import { createRouter, createWebHistory } from 'vue-router'
import type { RouteRecordRaw } from 'vue-router'
import Home from '@/views/Home.vue'

const routes: RouteRecordRaw[] = [
  {
    path: '/',
    name: 'Home',
    component: Home,
  },
  {
    path: '/about',
    name: 'About',
    component: () => import('@/views/About.vue'),
  },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

export default router
```

---

## 🎨 样式组织

### assets/styles/ 结构
```
assets/styles/
├── main.css            # 主样式
├── variables.css       # CSS 变量
├── reset.css           # 重置样式
└── components.css      # 组件样式
```

### 使用 CSS Modules
```vue
<template>
  <div class="container">
    <h1 class="title">标题</h1>
  </div>
</template>

<style scoped>
.container {
  padding: 20px;
}

.title {
  font-size: 24px;
  color: var(--primary-color);
}
</style>
```

---

## 🧪 测试结构

### tests/ 结构
```
tests/
├── unit/               # 单元测试
│   └── components/
│       └── Button.spec.ts
├── integration/        # 集成测试
│   └── user.spec.ts
└── e2e/                # E2E 测试
    └── login.spec.ts
```

---

## 📦 环境变量

### .env 文件
```bash
# .env.development
VITE_API_URL=http://localhost:3000
VITE_APP_TITLE=开发环境

# .env.production
VITE_API_URL=https://api.example.com
VITE_APP_TITLE=生产环境
```

### 使用
```typescript
const apiUrl = import.meta.env.VITE_API_URL
```

---

## 📋 项目检查清单

### 初始化
- [ ] 使用 `npm create vue@latest` 创建
- [ ] 配置 TypeScript
- [ ] 配置 ESLint/Prettier
- [ ] 配置 Git

### 开发
- [ ] 建立组件目录结构
- [ ] 配置路由
- [ ] 配置状态管理
- [ ] 配置 API 请求

### 优化
- [ ] 路由懒加载
- [ ] 组件懒加载
- [ ] 图片优化
- [ ] 代码分割

---

## 🔗 相关资源

- **Vue3 官方文档**：https://vuejs.org
- **Vite 文档**：https://vitejs.dev
- **Pinia 文档**：https://pinia.vuejs.org

---

**更新日期**：2025-02-04
**适用版本**：Vue 3.x + Vite + TypeScript
