# 07 - 安全机制

> 密钥保护、截屏防护与环境安全

## 安全架构层次

```
┌─────────────────────────────────────┐
│         应用层安全                    │
│  截屏防护 / 剪贴板保护 / 防调试      │
├─────────────────────────────────────┤
│         存储层安全                    │
│  AES 加密 / SecureStorage / Keychain│
├─────────────────────────────────────┤
│         传输层安全                    │
│  HTTPS / WalletConnect 加密通道      │
├─────────────────────────────────────┤
│         密钥层安全                    │
│  HD 派生 / 助记词隔离 / 私钥加密      │
└─────────────────────────────────────┘
```

## 密钥保护

### 助记词安全
- 助记词仅在内存中短暂存在（创建/恢复时）
- 确认后立即从内存清除
- 不记录到日志（已删除所有 console.log）
- 加密后存储于 AsyncStorage

### 私钥加密
```typescript
// StorageService 使用 AES 加密
const encrypted = encrypt(privateKey, userPassword);
await AsyncStorage.setItem(`key_${walletId}`, encrypted);
```

### 密钥隔离
- 每个钱包独立加密
- 不同链的密钥分开存储
- 导入的私钥与 HD 派生私钥统一管理

## 截屏防护

使用 `react-native-capture-protection` 库：

```typescript
// 助记词页面
const { protectionStatus, status } = useCaptureProtection();
CaptureProtection.prevent({
  screenshot: true,    // 禁止截屏
  record: true,        // 禁止录屏
  appSwitcher: true,   // 应用切换器模糊
});
```

**应用场景**: 助记词展示、私钥查看、交易确认

## 环境安全

### .gitignore 规则
```
*.keystore          # Android 签名文件
*.p12               # iOS 证书
.env                # 环境变量
.env.local          # 本地环境变量
GoogleService-Info*.plist  # Firebase 配置
google-services.json       # Firebase 配置
```

### .env.example
项目提供 `.env.example` 模板，实际密钥通过环境变量注入：
```
# 区块链 API
ETHERSCAN_API_KEY=
INFURA_PROJECT_ID=
WALLETCONNECT_PROJECT_ID=
COINGECKO_API_KEY=

# Firebase
FIREBASE_API_KEY=
FIREBASE_PROJECT_ID=
```

### 日志安全
- 已删除所有 401 处 `console.log`
- 仅保留 `console.warn` 和 `console.error`
- 防止敏感信息泄露到日志

## WalletConnect 安全

1. **会话认证**: 用户必须确认 dApp 连接请求
2. **交易确认**: 每笔交易需用户明确确认
3. **信息展示**: 清晰展示请求来源、金额、Gas
4. **会话控制**: 用户可随时断开会话

## 传输安全

### HTTPS
- 所有 API 通信使用 HTTPS
- 不允许明文 HTTP 连接

### WalletConnect
- 协议层加密
- 会话密钥独立
- 支持会话更新与过期

## 常见安全风险与缓解

| 风险 | 缓解措施 |
|------|----------|
| 助记词泄露 | 截屏防护 + 内存及时清除 |
| 私钥泄露 | AES 加密存储 + 不记录日志 |
| 中间人攻击 | HTTPS + 证书校验 |
| 重放攻击 | Nonce 机制 |
| 钓鱼 dApp | WC 会话信息完整展示 |
| 设备丢失 | 生物识别 + PIN 锁定 |

## 最佳实践

1. **永远不要**在代码中硬编码密钥或 API Key
2. **永远不要**将助记词写入日志或剪贴板
3. 使用 TypeScript strict 模式防止类型错误
4. 定期更新依赖以修复安全漏洞
5. CI/CD 中不包含敏感信息
