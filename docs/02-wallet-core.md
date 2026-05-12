# 02 - 钱包核心

> HD 钱包、密钥管理与助记词流程

## 概述

Pinko Wallet 使用分层确定性（HD）钱包架构，支持从单个助记词派生多链多地址。

## HD 钱包派生

### 助记词标准
- **BIP-39**: 助记词生成与恢复（12/24 词）
- **BIP-44**: 多币种路径派生

### 派生路径

| 链 | BIP-44 路径 |
|-----|-------------|
| Bitcoin | `m/44'/0'/0'/0/0` |
| Ethereum | `m/44'/60'/0'/0/0` |
| Tron | `m/44'/195'/0'/0/0` |

### 核心服务文件
- `src/services/PinkoWalletService.ts` — 钱包创建、导入、管理
- `src/services/StorageService.ts` — 密钥持久化存储
- `src/types/Wallet.ts` — `PinkoWallet` 类型定义

## PinkoWallet 类型

```typescript
// src/types/Wallet.ts
interface PinkoWallet {
  id: string;           // 唯一标识
  name: string;         // 钱包名称
  mnemonic?: string;    // 助记词（加密存储）
  chainType: string;    // 链类型
  address: string;      // 当前地址
  privateKey?: string;  // 私钥（加密存储）
  derivationPath: string;
  // ...
}
```

## 密钥管理

### 存储安全
- 私钥使用 AES 加密后存储于 AsyncStorage
- 加密密钥由用户 PIN/生物识别派生
- 助记词仅在创建/恢复时在内存中短暂存在

### StorageService 模式
```typescript
// src/services/StorageService.ts
class StorageService {
  async save(key: string, value: string): Promise<void>
  async load(key: string): Promise<string | null>
  async remove(key: string): Promise<void>
  async saveWallet(wallet: PinkoWallet): Promise<void>
  async loadWallets(): Promise<PinkoWallet[]>
}
```

## 助记词流程

### 创建钱包
1. 生成 12 词 BIP-39 助记词
2. 用户确认备份（MnemonicPage 展示）
3. 派生各链地址
4. 加密存储助记词与密钥

### 恢复钱包
1. 用户输入助记词
2. 验证助记词有效性（BIP-39 校验和）
3. 派生地址并扫描余额
4. 加密存储

### 导入私钥
- 支持直接导入单个链的私钥
- `CryptoPrivateKeyList` 页面管理已导入的私钥
- 导入的私钥同样加密存储

## 地址管理

### 地址列表
- `CryptoAddressList` — 展示各链地址
- 支持地址复制、切换

### 多地址支持
- 每个链支持多个派生地址（通过 index 递增）
- 地址切换时自动更新余额显示

## 相关页面

| 页面 | 路径 | 功能 |
|------|------|------|
| 助记词展示 | `src/pages/HomePage/MnemonicPage/` | 创建后展示助记词 |
| 助记词验证 | 同上 | 用户确认已备份 |
| 导入钱包 | `src/pages/HomePage/ImportWallet/` | 导入助记词/私钥 |
| 地址列表 | `src/pages/HomePage/CryptoAddressList.tsx` | 管理地址 |

## 截屏防护

助记词页面使用 `react-native-capture-protection`：
```typescript
const { protectionStatus, status } = useCaptureProtection();
CaptureProtection.prevent({
  screenshot: true,
  record: true,
  appSwitcher: true,
});
```
