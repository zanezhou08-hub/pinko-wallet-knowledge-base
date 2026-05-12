# 04 - 交易服务

> 各链交易构建、签名与广播

## 架构概览

每条链有独立的 TransactionService，通过统一的 `TransactionService` 进行调度。

```
TransactionService (统一入口)
├── BitcoinTransactionService   — BTC 交易
├── Web3TransactionService      — ETH/ERC-20 交易
├── TronTransactionService      — TRX/TRC-20 交易
├── WallectConnectTransactionService — WC 协议交易
└── XoneTransactionService      — Xone 链交易
```

## 交易流程（通用）

```
1. 构建交易 (buildTx)
   → 查询 nonce/UTXO、估算 gas、设置参数

2. 签名交易 (signTx)
   → 使用私钥对交易进行签名

3. 广播交易 (broadcastTx)
   → 发送到区块链网络

4. 确认状态 (checkStatus)
   → 轮询交易状态直到确认
```

## BitcoinTransactionService

**文件**: `src/services/BitcoinTransactionService.ts`

### UTXO 模型
```typescript
// 1. 获取 UTXO
const utxos = await blockcypherApi.getUTXOs(address);

// 2. 选择 UTXO + 计算找零
// 3. 构建 PSBT
// 4. 签名
// 5. 广播
```

### 关键方法
- `buildTransaction()` — 构建 BTC 原生交易
- `signTransaction()` — 签名
- `broadcastTransaction()` — 通过 BlockCypher 广播

## Web3TransactionService

**文件**: `src/services/Web3TransactionService.ts`

### ethers.js v6 模式
```typescript
// 1. 获取 nonce
const nonce = await provider.getTransactionCount(address);

// 2. 构建 EIP-1559 交易
const tx = {
  to, value, data,
  maxFeePerGas, maxPriorityFeePerGas,
  gasLimit, nonce, chainId
};

// 3. 签名
const signedTx = await wallet.signTransaction(tx);

// 4. 广播
const receipt = await provider.broadcastTransaction(signedTx);
```

### ERC-20 转账
```typescript
const contract = new Contract(tokenAddress, ERC20_ABI, wallet);
const tx = await contract.transfer(toAddress, amount);
```

### 关键方法
- `buildEthereumTx()` — 构建 ETH 转账
- `buildTokenTx()` — 构建 ERC-20 转账
- `estimateGas()` — Gas 估算
- `getTransactionCount()` — Nonce 获取

## TronTransactionService

**文件**: `src/services/TronTransactionService.ts`

### tronweb 模式
```typescript
// 1. 设置私钥
tronWeb.setPrivateKey(privateKey);

// 2. 构建 + 签名 + 广播（一体化）
const tx = await tronWeb.trx.sendTransaction(to, amount);
```

### TRC-20 转账
```typescript
const contract = await tronWeb.contract().at(tokenAddress);
const tx = await contract.transfer(to, amount).send();
```

## WallectConnectTransactionService

**文件**: `src/services/WallectConnectTransactionService.ts`

### WalletConnect 协议交易
- 不直接签名，而是通过 dApp 的 WalletConnect session 发起
- 支持会话内签名、交易发送
- 与 `WalletConnectService` 协同工作

## TransactionService（统一入口）

**文件**: `src/services/TransactionService.ts`

```typescript
// 根据 chainType 分发到对应服务
async sendTransaction(params: {
  chainType: ChainType;
  from: string;
  to: string;
  amount: string;
  tokenAddress?: string;
  // ...
}): Promise<TransactionResponse>
```

## 交易历史

- 各链 API 提供交易历史查询
- 统一格式化为 `OwTransaction` 类型
- `typeText` 字段标识交易类型（Send/Receive/Swap）

## 错误处理

所有交易服务统一处理：
- 余额不足 → 提示用户
- Gas 估算失败 → 使用默认值
- Nonce 冲突 → 自动重试
- 网络超时 → 超时重试机制
- 交易被拒绝 → 用户友好提示

## 相关测试

- `__tests__/services/BitcoinTransactionService.test.ts`
- `__tests__/services/Web3TransactionService.test.ts`
- `__tests__/services/PinkoWalletService.test.ts`
