# 01 - 项目架构

> Pinko Wallet 项目结构与技术栈概览

## 技术栈

| 类别 | 技术 |
|------|------|
| 框架 | React Native (0.76.x) |
| 语言 | TypeScript 5.x |
| 状态管理 | Zustand (via `src/hooks/Store.ts`) |
| 导航 | @react-navigation/native v6 |
| 钱包连接 | @walletconnect/modal-react-native v2 |
| 加密 | ethers.js v6, bitcoinjs-lib, tronweb |
| 推送 | Firebase Cloud Messaging |
| 国际化 | react-i18next |
| 样式 | React Native StyleSheet + 常量颜色系统 |
| 测试 | Jest + React Native Testing Library |
| 代码检查 | ESLint + TypeScript |

## 目录结构

```
pinko-wallet-react-native/
├── src/                        # 应用源码
│   ├── api/                    # 外部 API 集成（Etherscan, Tronscan 等）
│   ├── assets/                 # SVG 图标与静态资源
│   ├── components/             # 可复用 UI 组件
│   │   ├── alert/              # AlertService 通知组件
│   │   └── ...                 # AckButton, LoadingSpinner 等
│   ├── config/                 # 配置（网络、代币、环境变量）
│   ├── constants/              # 常量（颜色、布局、字符串）
│   ├── contexts/               # React Context providers
│   ├── hooks/                  # 自定义 Hooks + Zustand Store
│   ├── i18n/                   # 国际化资源文件
│   ├── modals/                 # 全局弹窗（WalletConnect 会话等）
│   ├── navigation/             # 导航配置与 NavigationService
│   ├── pages/                  # 页面组件（按功能分组）
│   │   ├── HomePage/           # 首页、助记词、扫码
│   │   ├── TransferPage/       # 转账相关页面
│   │   ├── SettingsPage/       # 设置页面
│   │   └── ...                 # 发现、资产、多签等
│   ├── services/               # 业务逻辑服务
│   ├── types/                  # TypeScript 类型定义
│   └── utils/                  # 工具函数
├── __tests__/                  # Jest 测试套件
│   ├── services/               # 服务层单元测试
│   └── utils/                  # 工具函数测试
├── .github/workflows/          # CI/CD 配置
├── android/                    # Android 原生代码（勿随意修改）
├── ios/                        # iOS 原生代码（勿随意修改）
├── assets/                     # 启动屏等静态资源
└── server/                     # 开发服务器
```

## 关键入口点

- **`index.js`** — React Native 入口，注册 App 组件
- **`src/App.tsx`** — 根组件，配置导航容器、Provider、I18n
- **`src/navigation/Routes.tsx`** — 路由定义与页面映射
- **`src/hooks/Store.ts`** — Zustand 全局状态 Store

## 构建配置

| 文件 | 用途 |
|------|------|
| `tsconfig.json` | TypeScript 编译配置（strict 模式） |
| `babel.config.js` | Babel 转译配置（含 alias） |
| `metro.config.js` | Metro 打包器配置 |
| `jest.config.js` | Jest 测试配置 |
| `.eslintrc.js` | ESLint 规则 |
| `.env.example` | 环境变量模板 |

## 依赖分类

### 区块链
- `ethers` — Ethereum 交互
- `bitcoinjs-lib` — Bitcoin 交易构建
- `tronweb` — Tron 网络交互
- `@walletconnect/modal-react-native` — WalletConnect v2

### 状态与导航
- `zustand` — 轻量状态管理
- `@react-navigation/native` + stack/tab/drawer — 导航
- `react-native-screens` — 原生屏幕优化

### UI
- `react-native-toast-notifications` — Toast 通知
- `react-native-svg` — SVG 渲染
- `react-native-gesture-handler` — 手势处理
- `react-native-reanimated` — 动画

### 基础设施
- `@react-native-async-storage/async-storage` — 本地存储
- `firebase` — 推送通知
- `react-i18next` — 国际化
- `axios` — HTTP 请求

## 路径别名

项目配置了 `@/` 别名指向 `src/`：

```js
// tsconfig.json & babel.config.js
"@/*": ["src/*"]
```

使用示例：`import { Colors } from '@/constants/PKColors'`
