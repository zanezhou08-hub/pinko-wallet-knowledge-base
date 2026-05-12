# Pinko Wallet Knowledge Base

> Pinko Wallet 开发知识库 — 架构、协议、安全与最佳实践

## 知识模块

| # | 模块 | 文件 | 描述 |
|---|------|------|------|
| 1 | [项目架构](docs/01-project-architecture.md) | 项目结构与技术栈概览 |
| 2 | [钱包核心](docs/02-wallet-core.md) | HD 钱包、密钥管理与助记词流程 |
| 3 | [区块链协议](docs/03-blockchain-protocols.md) | Bitcoin / Ethereum / Tron 多链适配 |
| 4 | [交易服务](docs/04-transaction-services.md) | 各链交易构建、签名与广播 |
| 5 | [WalletConnect](docs/05-walletconnect-integration.md) | WalletConnect v2 集成与 session 管理 |
| 6 | [多签钱包](docs/06-multisig-wallets.md) | 多签创建、管理与交易流程 |
| 7 | [安全机制](docs/07-security-mechanisms.md) | 密钥保护、截屏防护与环境安全 |
| 8 | [状态管理](docs/08-state-management.md) | Zustand store 设计与数据流 |
| 9 | [UI 组件体系](docs/09-ui-components.md) | 组件库、主题系统与导航架构 |
| 10 | [开发指南](docs/10-development-guide.md) | 环境搭建、调试、测试与 CI/CD |

## 快速开始

```bash
# 克隆知识库
git clone https://github.com/zanezhou08-hub/pinko-wallet-knowledge-base.git

# 克隆主项目
git clone https://github.com/zanezhou08-hub/pinko-wallet-react-native.git
```

## 维护说明

- 每个模块独立维护，修改一个不影响其他
- 模块编号保持不变，内容可随时更新
- 建议与代码变更同步更新相关模块
