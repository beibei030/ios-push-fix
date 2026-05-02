# 📱 iOS Apple APNs 推送修复

解决 iPhone 使用代理后收不到 X (Twitter) / Telegram 推送通知的问题。

## 方法一：添加模块（推荐）

1. 下载 [APNs_Push_Fix.sgmodule](./APNs_Push_Fix.sgmodule)
2. Shadowrocket → 配置 → 模块 → 新建模块 → 粘贴内容 → 保存
3. 设置 → 隧道 → 打开 APNs（不好用就全部打开）
4. 关闭VPN → 开飞行模式等1分钟 → 关飞行模式 → 重开VPN

**模块直链（可粘贴到 Shadowrocket）：**
```
https://raw.githubusercontent.com/beibei030/ios-push-fix/main/APNs_Push_Fix.sgmodule
```

## 方法二：使用完整配置

Shadowrocket 添加以下地址为配置订阅：

```
https://raw.githubusercontent.com/beibei030/ios-push-fix/main/sr_cnip_ad_pushfix.conf
```

> 基于 [Johnshall/Shadowrocket-ADBlock-Rules-Forever](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever) 的 cnip_ad 规则，已添加 APNs 推送修复。

## 原理

Apple Push Notification Service (APNs) 的服务器域名和 IP 段在中国网络环境下可能被干扰，导致推送消息无法到达。将这些流量走代理即可解决。

### 修复的域名
- `push.apple.com`
- `akadns.net`（Apple CDN）
- `apple.com.edgekey.net`

### 修复的 IP 段（Apple 推送服务器）
| 类型 | CIDR |
|------|------|
| IPv4 | 17.249.0.0/16 |
| IPv4 | 17.252.0.0/16 |
| IPv4 | 17.57.144.0/22 |
| IPv4 | 17.188.128.0/18 |
| IPv4 | 17.188.20.0/23 |
| IPv6 | 2620:149:a44::/48 |
| IPv6 | 2403:300:a42::/48 |
| IPv6 | 2403:300:a51::/48 |
| IPv6 | 2a01:b740:a42::/48 |

## ⚠️ 注意

- 梯子挂了的话所有推送都收不到（包括微信）
- Web3 专用机无所谓，主力机慎用
- `no-resolve` 参数防止 DNS 泄露
EOF
