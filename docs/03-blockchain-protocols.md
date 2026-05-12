# 03 - 区块链协议

> Bitcoin / Ethereum / Tron 多链适配

## 支持的链

| 链 | 类型 | 关键库 | API 源 |
|-----|------|--------|--------|
| Bitcoin (BTC) | UTXO | bitcoinjs-lib | BlockCypher, Blockstream |
| Ethereum (ETH) | Account | ethers.js v6 | Etherscan, Infura |
| Tron (TRX) | Account | tronweb | Tronscan |

## 网络配置

### 配置文件
- `src/config/config.ts` — 网络端点、API Key 等核心配置
- `.env.example` — 环境变量模板

### 网络 ID
```typescript
// 每条链通过 chainType / networkId 标识
type ChainType = 'bitcoin' | 'ethereum' | 'tron';
```

### RPC 端点
- Ethereum: 通过 ethers.js Provider 连接（支持 Infura / 自定义 RPC）
- Tron: 通过 tronweb.setAddress() 配置节点
- Bitcoin: 通过 BlockCypher / Blockstream API 获取数据

## API 集成

### Etherscan API
- **文件**: `src/api/etherscanApi.ts`
- **功能**: ETH 余额、交易历史、代币余额、Gas 价格
- **端点**: `https://api.etherscan.io/api`

### Tronscan API
- **文件**: `src/api/tronscanApi.ts`
- **功能**: TRX 余额、TRC20 代币、交易记录
- **端点**: `https://apilist.tronscanapi.com`

### BlockCypher API
- **文件**: `src/api/blockcyperMainApi.ts`, `src/api/blockcypherTestApi.ts`
- **功能**: BTC 余额、UTXO 查询、交易广播
- **端点**: `https://api.blockcypher.com/v1/btc/main`

### CoinGecko API
- **文件**: `src/api/coingeckoApi.ts`
- **功能**: 实时价格、市值、价格历史
- **端点**: `https://api.coingecko.com/api/v3`

### App API
- **文件**: `src/api/AppApi.ts`
- **功能**: 应用级配置、通知、版本检查

## 地址格式

| 链 | 格式 | 示例 |
|-----|------|------|
| Bitcoin | Base58Check (P2PKH) / Bech32 (P2WPKH) | `1A1zP1...` / `bc1q...` |
| Ethereum | EIP-55 Checksum | `0x742d35Cc...` |
| Tron | Base58Check | `TLa2f6VP...` |

## Gas / Fee 估算

### Ethereum
```typescript
// ethers.js v6
const feeData = await provider.getFeeData();
// maxFeePerGas, maxPriorityFeePerGas, gasPrice
```

### Bitcoin
- 通过 BlockCypher API 获取推荐手续费率
- 支持低/中/高三档

### Tron
- 能量(Energy)与带宽(Bandwidth)估算
- 通过 Tronscan API 获取

## 代币支持

### ERC-20 (Ethereum)
- 通过 Etherscan API 查询代币余额
- 代币列表在 `src/config/` 中维护
- Transfer 页面支持 ERC-20 转账

### TRC-20 (Tron)
- 通过 Tronscan API 查询
- 类似 ERC-20 的接口模式

## 测试网

- 各 API 文件区分 main/test 版本
- Etherscan: `api.etherscan.io` vs `api-sepolia.etherscan.io`
- BlockCypher: `/btc/main/` vs `/btc/test3/`
