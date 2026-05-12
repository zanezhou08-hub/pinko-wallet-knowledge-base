# 09 - UI 组件体系

> 组件库、主题系统与导航架构

## 组件目录

```
src/components/
├── AckButton.tsx              # 确认按钮
├── AlertService.tsx            # 全局通知服务
├── DelayedRenderContainer.tsx  # 延迟渲染容器
├── LoadingSpinner.tsx          # 加载动画
├── ModalComponent.tsx          # 通用弹窗组件
├── TokenSelector.tsx           # 代币选择器
└── alert/                      # Alert 子组件
```

## 颜色系统

**文件**: `src/constants/PKColors.ts`

```typescript
export const Colors = {
  primary: '#6C5CE7',    // 主色调
  secondary: '#00B894',  // 辅助色
  background: '#FFFFFF', // 背景色
  text: '#2D3436',       // 文字色
  // ...
};
```

### 使用模式
```typescript
import { Colors } from '@/constants/PKColors';
const styles = StyleSheet.create({
  container: { backgroundColor: Colors.background },
});
```

## 布局系统

**文件**: `src/constants/Layout.tsx`

### 安全区域处理
```typescript
import { useSafeAreaInsets } from 'react-native-safe-area-context';

// 获取容器顶部内边距（安全区 + 导航栏）
export const getContainerPaddingTop = (insets: EdgeInsets): number => {
  return insets.top + (Platform.OS === 'ios' ? 44 : 56);
};

// Hook 形式
export const useContainerPaddingTop = (): number => {
  const insets = useSafeAreaInsets();
  return useMemo(() => getContainerPaddingTop(insets), [insets]);
};
```

### 尺寸适配
```typescript
// scaleSize — 按屏幕宽度等比缩放
const scaleSize = (size: number): number => {
  const { width } = Dimensions.get('window');
  return (width / 375) * size;
};
```

## 导航架构

**文件**: `src/navigation/Routes.tsx`, `src/navigation/NavigationService.ts`

### 导航类型
- **Stack**: 页面栈（大部分页面）
- **Bottom Tabs**: 底部标签栏（首页、发现、资产）
- **Drawer**: 侧边抽屉（设置入口）

### NavigationService
```typescript
// 全局导航引用，可在 Service 层使用
class NavigationService {
  navigate(routeName: string, params?: object): void
  goBack(): void
  reset(routeName: string): void
}
```

### BottomTabs 结构
```
┌────────────────────────────┐
│     页面内容区域             │
├──────┬──────┬──────┬──────┤
│ 首页 │ 发现 │ 资产 │ 我的 │
└──────┴──────┴──────┴──────┘
```

**文件**: `src/pages/BottomTabs.tsx`

## 弹窗系统

### 通用弹窗 (ModalComponent)
- 支持 loading、success、error 状态
- 统一的弹窗样式与动画

### WalletConnect 弹窗
- SessionAuthenticateModal — 会话认证
- SessionSendTransactionModal — 交易确认
- SessionSignModal — 消息签名
- SessionSignTypedDataModal — EIP-712 签名

### 其他弹窗
- RenameWalletModal — 重命名钱包
- BitcoinTransactionModal — BTC 交易确认

## Toast 通知

```typescript
import Toast from 'react-native-toast-notifications';

Toast.show('操作成功', { type: 'success' });
Toast.show('发生错误', { type: 'danger' });
```

**文件**: `src/utils/toast.ts` — Toast 工具封装

## SVG 资源

- 使用 `react-native-svg` 渲染 SVG 图标
- SVG 文件放在 `src/assets/` 目录
- 通过 `react-native-svg-transformer` 自动导入

## 国际化

**文件**: `src/i18n/`

```typescript
import { useTranslation } from 'react-i18next';
const { t } = useTranslation();
<Text>{t('wallet.balance')}</Text>
```

## 页面组织

```
src/pages/
├── HomePage/          # 首页相关
│   ├── MnemonicPage/  # 助记词
│   ├── ImportWallet/  # 导入钱包
│   └── QrScanner.tsx  # 扫码
├── TransferPage/      # 转账
│   ├── Transfer.tsx
│   └── TransferSuccess.tsx
├── SettingsPage/      # 设置
│   ├── MoreSettings.tsx
│   └── walletSettings.tsx
├── DiscoverPage/      # 发现
├── FinancePage/       # 资产
└── MultisigWallet*/   # 多签
```

## 组件开发规范

1. 使用 TypeScript 接口定义 Props
2. 使用 `React.FC<Props>` 类型
3. 样式使用 StyleSheet.create
4. 颜色统一使用 Colors 常量
5. 布局统一使用 Layout 工具函数
6. 文本统一使用 i18n 翻译
