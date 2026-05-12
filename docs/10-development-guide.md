# 10 - 开发指南

> 环境搭建、调试、测试与 CI/CD 最佳实践

## 环境要求

| 工具 | 最低版本 | 说明 |
|------|----------|------|
| Node.js | 20.x | CI 使用 `node-version: '20'` |
| npm | 10.x | 随 Node.js 安装 |
| React Native CLI | 0.76.x | 主框架版本 |
| Xcode | 15+ | iOS 构建 |
| Android Studio | Hedgehog+ | Android 构建 |
| watchman | latest | Metro 文件监控（推荐） |

## 快速开始

```bash
# 1. 克隆项目
git clone https://github.com/zanezhou08-hub/pinko-wallet-react-native.git
cd pinko-wallet-react-native
git checkout refactor/security-cleanup

# 2. 安装依赖
npm install --legacy-peer-deps

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 填入实际 API 密钥

# 4. iOS（macOS only）
cd ios && pod install && cd ..
npm run ios

# 5. Android
npm run android
```

## NPM Scripts

| 命令 | 用途 |
|------|------|
| `npm start` | 启动 Metro bundler |
| `npm run ios` | 启动 iOS 模拟器 |
| `npm run android` | 启动 Android 模拟器 |
| `npm test` | 运行 Jest 测试 |
| `npm run lint` | 运行 ESLint |
| `npm run pod-install` | 安装 iOS CocoaPods 依赖 |
| `npm run apk` | 构建 Android APK |
| `npm run aab` | 构建 Android AAB |
| `npm run layout-server` | 启动布局开发服务器 |

## 环境变量

项目使用 `.env` 文件管理敏感配置，模板见 `.env.example`：

| 变量 | 用途 |
|------|------|
| `WALLETCONNECT_PROJECT_ID` | WalletConnect v2 项目 ID |
| `INFURA_PROXY_URL` | Ethereum RPC 代理地址 |
| `WALLETCONNECT_RELAY_URL` | WalletConnect relay 服务地址 |
| `BLOCKSTREAM_*_URL` | Bitcoin 区块链数据 API |
| `BLOCKCYPHER_*_URL` | Bitcoin 交易服务 API |
| `MEMPOOL_*_URL` | Bitcoin mempool 数据 API |
| `PINKO_NODE_URL` | Pinko 后端 API 地址 |
| `PINKO_NODE_API_KEY` | Pinko API 密钥 |

⚠️ **安全规则**: `.env` 已在 `.gitignore` 中，绝对不要提交密钥。

## 测试

### 运行测试

```bash
# 全量测试
npx jest --runInBand

# 监视模式
npx jest --watch

# 单个文件
npx jest __tests__/services/StorageService.test.ts
```

### 当前测试覆盖

| Suite | 测试数 | 覆盖模块 |
|-------|--------|----------|
| setup.test.ts | 20 | Jest 环境 / mock / 配置验证 |
| StorageService.test.ts | — | AsyncStorage 封装 |
| PinkoWalletService.test.ts | — | HD 钱包创建与密钥管理 |
| Web3TransactionService.test.ts | — | EVM 交易构建 |
| BitcoinTransactionService.test.ts | — | BTC 交易构建 |
| DateTimeHelper.test.ts | — | 日期工具函数 |
| NumberHelper.test.ts | — | 数值格式化工具 |

### 测试基础设施

- `jest.config.js` — Jest 配置（module mapping, transform, coverage）
- `jest.setup.js` — 全局 mock（AsyncStorage, Reanimated, NetInfo 等）
- `__tests__/setup.test.ts` — 环境验证测试

### 添加新测试

1. 在 `__tests__/` 下创建对应目录结构
2. import 使用 `@/` 路径别名（已配置 `moduleNameMapper`）
3. 需要 mock 的 RN 模块在 `jest.setup.js` 中添加
4. 运行 `npx jest --runInBand` 验证

## 代码质量

### TypeScript

```bash
# 类型检查
npx tsc --noEmit
```

当前状态：**0 errors** ✅

### ESLint

```bash
# lint 检查
npx eslint . --quiet --format unix
```

当前状态：**0 errors** ✅

### ESLint 关键规则

| 规则 | 设置 | 说明 |
|------|------|------|
| `@typescript-eslint/no-unused-vars` | error | `_` 前缀变量允许未使用 |
| `react-hooks/exhaustive-deps` | warn | 依赖完整性检查 |
| `react/react-in-jsx-sx-scope` | off | RN 新 JSX 不需导入 React |
| `jest/no-disabled-tests` | warn | 禁止 `.skip` 遗留 |
| `jest/no-focused-tests` | error | 禁止 `.only` 提交 |

## CI/CD

### GitHub Actions 工作流

文件：`.github/workflows/ci.yml`

**触发条件**：
- `push` 到 `master`, `develop`, `refactor/*`
- `pull_request` 到 `master`, `develop`

**Jobs**：

| Job | 步骤 | 说明 |
|-----|------|------|
| lint-and-typecheck | ESLint + TypeScript | `npm ci --ignore-scripts` → `eslint --quiet --max-warnings 0` → `tsc --noEmit` |
| test | Jest | `npm ci --ignore-scripts` → `jest --runInBand --ci --forceExit` |

**特性**：
- Node.js 20
- `npm ci --ignore-scripts`（跳过 postinstall 脚本，加速安装）
- 并发组 `ci-${{ github.ref }}`，自动取消旧运行

### 本地 CI 预检

```bash
# 提交前运行全量检查
npx eslint . --quiet --max-warnings 0 && \
npx tsc --noEmit && \
npx jest --runInBand --ci --forceExit && \
echo "✅ All checks passed"
```

## Git 工作流

### 分支策略

| 分支 | 用途 |
|------|------|
| `master` | 稳定发布 |
| `develop` | 开发集成 |
| `develop-ui` | UI 开发 |
| `refactor/*` | 重构分支（当前 CI 重构） |
| `feature/*` | 功能分支 |

### Commit 规范

```
[verified] type: description
```

- `[verified]` — 已通过本地检查
- type: `feat`, `fix`, `refactor`, `test`, `chore`, `docs`

## 常见问题

### Metro bundler 缓存问题

```bash
npm start -- --reset-cache
# 或
watchman watch-del ~/Desktop/pinko-wallet-react-native
```

### iOS 构建失败

```bash
cd ios && pod install && cd ..
npm run ios
```

### Android 构建失败

```bash
cd android && ./gradlew clean && cd ..
npm run android
```

### Jest 测试失败

```bash
# 清除缓存
npx jest --clearCache
# 重新运行
npx jest --runInBand
```

## 目录约定

```
src/
├── api/          # 外部 API 集成（每个 API 一个文件）
├── components/   # 可复用 UI 组件
├── config/       # 配置（从 .env 读取）
├── constants/    # 常量（颜色、尺寸等）
├── hooks/        # 自定义 hooks + Zustand store
├── i18n/         # 国际化翻译文件
├── modals/       # WalletConnect modal 组件
├── navigation/   # 导航配置
├── pages/        # 页面组件（按功能分组）
├── services/     # 业务逻辑服务
├── types/        # TypeScript 类型定义
└── utils/        # 工具函数
```
