# 08 - 状态管理

> Zustand Store 设计与数据流

## 状态管理选型

Pinko Wallet 使用 **Zustand** 作为全局状态管理方案，原因：
- 轻量（~1KB）
- 无 Provider 包装
- TypeScript 友好
- 支持 selector 优化渲染

## Store 结构

**文件**: `src/hooks/Store.ts`

```typescript
interface AppState {
  // 钱包状态
  wallets: PinkoWallet[];
  currentWallet: PinkoWallet | null;
  
  // 用户设置
  language: string;
  currency: string;
  
  // 价格数据
  prices: Record<string, number>;
  
  // 交易状态
  pendingTransactions: Transaction[];
  
  // Actions
  setWallets: (wallets: PinkoWallet[]) => void;
  setCurrentWallet: (wallet: PinkoWallet) => void;
  // ...
}
```

## 数据流模式

```
用户操作 / 网络响应
    ↓
Service 层（业务逻辑）
    ↓
Store Action（更新状态）
    ↓
React 组件（自动重渲染）
```

### 典型示例

```typescript
// Service 层
async function createWallet(name: string) {
  const wallet = await PinkoWalletService.create(name);
  useStore.getState().setWallets([...useStore.getState().wallets, wallet]);
  return wallet;
}

// 组件层
const wallets = useStore(state => state.wallets);
```

## Selector 模式

Zustand 支持细粒度 selector，避免不必要的重渲染：

```typescript
// ✅ 好 — 只在 currentWallet 变化时重渲染
const wallet = useStore(state => state.currentWallet);

// ❌ 差 — 任何状态变化都重渲染
const store = useStore();
```

## 持久化

- Zustand 状态通过 `AsyncStorage` 持久化
- `StorageService` 负责序列化/反序列化
- 钱包列表、设置等关键数据持久化
- 价格等临时数据不持久化

## 局部状态 vs 全局状态

| 状态类型 | 管理方式 | 示例 |
|----------|----------|------|
| UI 临时状态 | useState | loading, modal visible |
| 表单状态 | useState | 输入框值 |
| 跨页面状态 | Zustand Store | 当前钱包, 价格 |
| 持久化状态 | Zustand + AsyncStorage | 钱包列表, 语言 |

## 常见 Store 使用场景

### 切换钱包
```typescript
const { currentWallet, setCurrentWallet } = useStore();
setCurrentWallet(wallets[0]);
```

### 价格更新
```typescript
const { prices, setPrices } = useStore();
// 从 CoinGecko API 获取后更新
setPrices(newPrices);
```

### 语言切换
```typescript
const { language, setLanguage } = useStore();
setLanguage('zh-CN');
i18n.changeLanguage(language);
```

## 与 React Navigation 集成

- Store 状态变化不会直接触发导航
- 使用 `NavigationService.navigate()` 进行编程式导航
- 页面参数通过 `useRoute().params` 传递

## 注意事项

1. **不要在 Store 中存储大对象**: 交易历史等数据从 API 实时获取
2. **避免循环更新**: Store action 不应触发另一个 Store action
3. **异步 action**: 使用 async/await，不要在 Store 中进行复杂异步操作
4. **调试**: Zustand 支持 devtools，开发时可启用
