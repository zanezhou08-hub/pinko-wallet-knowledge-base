# 05 - WalletConnect 集成

> WalletConnect v2 协议集成与会话管理

## 概述

Pinko Wallet 作为 WalletConnect v2 Wallet 角色，支持 dApp 连接、交易签名与消息签名。

## 关键依赖

```json
{
  "@walletconnect/modal-react-native": "2.x",
  "@walletconnect/ethereum-provider": "2.x"
}
```

## 核心文件

| 文件 | 功能 |
|------|------|
| `src/services/WalletConnectService.tsx` | WC 服务核心（初始化、会话管理） |
| `src/services/WallectConnectTransactionService.ts` | WC 协议交易处理 |
| `src/hooks/useInitializeWalletKit.ts` | WalletKit 初始化 Hook |
| `src/hooks/useWalletKitEventsManager.ts` | 事件监听管理 |
| `src/modals/SessionAuthenticateModal.tsx` | 会话认证弹窗 |
| `src/modals/SessionSendTransactionModal.tsx` | 交易确认弹窗 |
| `src/modals/SessionSignModal.tsx` | 消息签名弹窗 |
| `src/modals/SessionSignTypedDataModal.tsx` | EIP-712 签名弹窗 |

## 初始化流程

```typescript
// useInitializeWalletKit.ts
const walletKit = await WalletKit.init({
  projectId: WALLETCONNECT_PROJECT_ID,
  metadata: {
    name: 'Pinko Wallet',
    description: 'React Native Crypto Wallet',
    url: 'https://pinko.app',
    icons: ['https://pinko.app/icon.png'],
  },
});
```

## 会话生命周期

### 1. 握手 (Handshake)
```
dApp 发起连接请求
  → onSessionProposal 事件触发
  → SessionAuthenticateModal 展示 dApp 信息
  → 用户确认/拒绝
  → approveSession({ accounts, chains, methods, events })
```

### 2. 活跃会话 (Active Session)
```
dApp 发起请求
  → onSessionRequest 事件触发
  → 根据 method 路由到对应 Modal:
     - eth_sendTransaction → SessionSendTransactionModal
     - personal_sign → SessionSignModal
     - eth_signTypedData → SessionSignTypedDataModal
  → 用户确认 → 签名/发送 → 返回结果
```

### 3. 会话终止
```
用户主动断开 或 dApp 断开
  → onSessionDelete 事件触发
  → 清理本地会话数据
```

## 支持的方法

| 方法 | 描述 | Modal |
|------|------|-------|
| `eth_sendTransaction` | 发送交易 | SessionSendTransactionModal |
| `personal_sign` | 签名消息 | SessionSignModal |
| `eth_signTypedData_v4` | EIP-712 结构化签名 | SessionSignTypedDataModal |
| `eth_chainId` | 获取链 ID | 直接返回 |

## FloatingWindow（WC 浮窗）

- **文件**: `src/modals/FloatingWindow.tsx`
- 持久显示当前 WC 会话状态
- 支持从浮窗快速切换到会话详情
- 支持断开会话

## 安全考虑

1. **用户确认**: 所有签名/交易操作需用户明确确认
2. **信息展示**: 清晰展示 dApp 名称、请求内容、金额
3. **会话控制**: 用户可随时查看和断开活跃会话
4. **空值保护**: walletKit 实例可能为 null（初始化失败时）

## ethers.js v6 适配

WC 集成已适配 ethers v6 签名模式：
```typescript
// 签名交易
const signer = new ethers.Wallet(privateKey, provider);
const signedTx = await signer.signTransaction(tx);
```

## 自定义 RPC 支持

支持用户配置自定义 RPC 节点，用于：
- Nonce 获取
- Gas 价格估算
- 交易广播
