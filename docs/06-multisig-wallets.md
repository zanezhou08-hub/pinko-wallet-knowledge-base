# 06 - 多签钱包

> 多签创建、管理与交易流程

## 概述

Pinko Wallet 支持多签钱包功能，允许多个参与者共同管理资产。

## 核心文件

| 文件 | 功能 |
|------|------|
| `src/services/MultiSigWalletService.ts` | 多签钱包服务（创建、签名、广播） |
| `src/pages/MultisigWalletCreatScreen.tsx` | 创建多签钱包页面 |
| `src/pages/MultisigWalletDetailScreen.tsx` | 多签详情页面 |
| `src/pages/MultisigWalletNetworkScreen.tsx` | 多签网络选择页面 |

## MultiSigWallet 参数

```typescript
interface MultiSigWalletParam {
  id: string;
  name: string;
  owners: string[];        // 参与者地址列表
  threshold: number;       // 所需签名数
  chainType: string;       // 支持的链
  networkName: string;     // 网络名称
  createdBy: string;       // 创建者地址
  contractAddress?: string;// 合约地址（如果已部署）
}
```

## 多签创建流程

```
1. 选择网络 (MultisigWalletNetworkScreen)
   → 选择支持多签的链

2. 配置参数 (MultisigWalletCreatScreen)
   → 设置钱包名称
   → 添加参与者地址 (owners[])
   → 设置签名阈值 (threshold)

3. 构建多签合约
   → MultiSigWalletService.createWallet()
   → 部署多签合约到链上

4. 记录本地
   → 保存多签钱包信息到 StorageService
```

## 交易流程

```
1. 发起交易
   → MultiSigWalletService.proposeTransaction()
   → 构建交易数据

2. 收集签名
   → 各参与者使用私钥签名
   → MultiSigWalletService.signTransaction()

3. 执行交易
   → 当签名数达到阈值时
   → MultiSigWalletService.executeTransaction()
   → 广播到链上
```

## 网络支持

- 支持通过 `networkName` 参数选择不同网络
- 网络列表从服务端或本地配置获取
- 代币列表按网络筛选

## 页面导航

```
MultisigWalletNetworkScreen（网络选择）
  → MultisigWalletCreatScreen（创建）
  → MultisigWalletDetailScreen（详情/管理）
```

## Gas 费用处理

- `gasPrice` 从链上实时获取
- 创建多签合约需要支付部署 Gas
- 交易执行时执行者支付 Gas
- `sendToChain` 方法处理签名参数与 Gas 设置

## 安全要点

1. 阈值验证：签名数必须达到阈值才能执行
2. 参与者验证：仅 owners 列表中的地址可以签名
3. 重放保护：使用 nonce 防止交易重放
4. 参数类型安全：所有参数经过 TypeScript 类型检查
