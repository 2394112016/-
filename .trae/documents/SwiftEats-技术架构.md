## 1. 架构设计

```mermaid
flowchart TB
  U["用户（浏览器/移动端 WebView）"] --> FE["前端（Next.js App Router）"]
  FE --> UI["UI 层（shadcn/ui + Tailwind）"]
  FE --> S["状态层（Zustand）"]
  FE --> D["数据层（Mock Repository）"]
  FE --> API["API 封装层（预留真实请求入口）"]
  API --> RH["Route Handlers（/api/*，可替换为真实后端）"]
  RH --> M["Mock 数据（内存/JSON）"]
```

## 2. 技术说明
- 前端框架：Next.js 15 + React + TypeScript（App Router）
- 样式方案：Tailwind CSS
- 组件体系：shadcn/ui（Radix UI）+ lucide-react
- 状态管理：Zustand（购物车、优惠、订单）
- 表单与校验：React Hook Form（用于优惠码/可扩展地址编辑）
- 动效：CSS transitions + 轻量页面进入动效（必要时使用 framer-motion，若项目中已引入）
- 数据策略：Mock 数据驱动 UI；API 层保留真实接口替换点
- 部署：Vercel（默认），兼容 GitHub 托管

## 3. 路由定义（App Router）
| 路由 | 目的 |
|---|---|
| / | 首页（搜索、分类、餐厅列表、底部 Tab） |
| /store/[storeId] | 店铺详情（分组 Tabs、商品列表、购物车） |
| /checkout | 结算付款 |
| /orders | 订单列表 |
| /me | 我的 |

## 4. API 定义（预留对接位置）
说明：当前实现使用 mock repository；后续可将 API 层切换为真实后端请求（fetch/axios）。

### 4.1 类型定义（TypeScript）
```ts
export type Category = {
  id: string
  name: string
  icon: "pizza" | "burger" | "sushi" | "milkTea" | "fried"
}

export type Store = {
  id: string
  name: string
  coverImageUrl: string
  rating: number
  ratingCount: number
  deliveryFee: number
  deliveryEtaMin: number
  deliveryEtaMax: number
  distanceKm: number
  tags: string[]
  announcement?: string
  isFavorite: boolean
}

export type MenuGroup = {
  id: string
  storeId: string
  name: string
  items: MenuItem[]
}

export type MenuItem = {
  id: string
  storeId: string
  groupId: string
  name: string
  description: string
  price: number
  imageUrl?: string
}

export type CartItem = {
  itemId: string
  quantity: number
}

export type Coupon = {
  id: string
  title: string
  amountOff: number
  minSpend: number
  code?: string
}

export type Order = {
  id: string
  storeId: string
  storeName: string
  totalPaid: number
  createdAt: string
  status: "pending" | "delivering" | "completed" | "canceled"
  items: Array<{
    itemId: string
    name: string
    unitPrice: number
    quantity: number
  }>
}
```

### 4.2 API 端点（未来可接后端）
| 方法 | 路径 | 用途 |
|---|---|---|
| GET | /api/stores | 获取附近餐厅列表（支持排序/筛选） |
| GET | /api/stores/:id | 获取店铺信息 |
| GET | /api/stores/:id/menu | 获取店铺菜单分组与商品 |
| POST | /api/cart/validate | 校验购物车/价格/库存（可选） |
| POST | /api/orders | 创建订单 |
| GET | /api/orders | 获取订单列表 |

## 5. 数据模型

### 5.1 ER 图（逻辑模型）
```mermaid
erDiagram
  STORE ||--o{ MENU_GROUP : "has"
  MENU_GROUP ||--o{ MENU_ITEM : "has"
  ORDER ||--o{ ORDER_ITEM : "contains"
  STORE ||--o{ ORDER : "receives"

  STORE {
    string id
    string name
    float rating
    int ratingCount
    float deliveryFee
  }

  MENU_GROUP {
    string id
    string storeId
    string name
  }

  MENU_ITEM {
    string id
    string storeId
    string groupId
    string name
    float price
  }

  ORDER {
    string id
    string storeId
    float totalPaid
    string status
    string createdAt
  }

  ORDER_ITEM {
    string orderId
    string itemId
    int quantity
    float unitPrice
  }
```

### 5.2 目录结构约定（实现阶段落地）
- app/: 路由与页面（App Router）
- components/: 公共组件（Header、Tabs、卡片、Stepper、EmptyState、Skeleton 等）
- lib/mock/: mock 数据与 repository（可替换为真实请求）
- lib/api/: API 封装（fetch 封装、错误处理、类型导出）
- store/: Zustand stores（cart、orders、ui）
- styles/: 全局样式与主题变量（Tailwind + CSS variables）
