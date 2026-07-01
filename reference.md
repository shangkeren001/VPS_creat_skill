# 参考文档

## 完整排查案例: RackNerd VPS 被中国移动封锁

### 背景

- VPS: RackNerd, IP 204.44.122.149, 美国洛杉矶
- 协议: VLESS + REALITY (Xray 26.6.1)
- 客户端: v2rayN 7.x (Windows), Clash Verge Rev
- 现象: 中国移动网络下完全无法连接, 教育网(CERNET)正常

### 排查过程

**第一轮: 排除配置问题**
1. 检查 v2rayN 节点参数与服务器配置是否匹配
2. 发现 UUID 字段映射错误(v2rayN 7.x 中 Password=UUID, 非 Id)
3. 修正后仍然连不上

**第二轮: 传输协议实验**
1. RAW TCP → 失败
2. XHTTP → 服务器报错 "REALITY only supports RAW, XHTTP and gRPC"
3. gRPC → 客户端 serviceName 无法正确传递
4. 全部失败

**第三轮: 确认封锁**
1. 从教育网机器连接 → 成功, 排除 GFW 国家级封锁
2. 服务器 `inbound_client_ips` 表有连接记录 → TCP 层通了
3. Xray debug 日志零 REALITY 握手数据 → 应用层数据被丢弃
4. 结论: 中国移动 ISP 级 DPI 按 IP 信誉封锁

**第四轮: 国内中转尝试**
1. Windows portproxy → TCP 能连但数据过不去
2. 独立 Xray 测试 → 同样超时
3. 确认 portproxy 不支持 VLESS+REALITY 长连接

**第五轮: CDN 方案(成功)**
1. 将 VPS VLESS 入站改为 WebSocket + TLS, 端口 443
2. 域名 www.sheyinglao.top 在 Cloudflare 开启小黄云
3. 通过 Cloudflare CDN 代理 → 连接成功, Google 204, YouTube 200
4. 过程中修复了 3x-ui clients=null bug

### 关键教训

1. **端口 443 不够**: 即使改成 443, 如果 IP 被 MITM, REALITY 仍然失败
2. **CDN 才是终极方案**: 隐藏真实 IP 后, ISP 只看到 Cloudflare 流量
3. **portproxy 不可靠**: Windows 原生端口转发对长连接不稳定
4. **3x-ui 客户端管理**: 必须同时操作 clients 表和 client_inbounds 关联表

## 3x-ui 数据库结构

### 核心表

| 表名 | 用途 |
|------|------|
| `inbounds` | 入站配置(端口/协议/传输/流设置) |
| `clients` | 客户端信息(UUID/邮箱/有效期/流量限制) |
| `client_inbounds` | 客户端与入站的关联(client_id ↔ inbound_id) |
| `settings` | 面板全局设置 |
| `client_traffics` | 客户端流量统计 |
| `inbound_client_ips` | 客户端 IP 限制记录 |

### inbounds 表关键字段

| 字段 | 说明 |
|------|------|
| `settings` | JSON, 包含 clients 数组、decryption、fallbacks |
| `stream_settings` | JSON, 包含 network/security/tls/reality/ws 设置 |
| `tag` | 入站标识, 格式 `in-PORT-TYPE` |
| `sniffing` | JSON, 流量嗅探配置 |

### stream_settings REALITY 结构

```json
{
  "network": "tcp",
  "security": "reality",
  "realitySettings": {
    "target": "yahoo.com:443",
    "serverNames": ["yahoo.com", "www.yahoo.com"],
    "privateKey": "...",
    "shortIds": ["abc123", "def456"],
    "settings": {
      "publicKey": "...",
      "fingerprint": "chrome",
      "spiderX": "/"
    }
  }
}
```

### stream_settings WS+TLS 结构

```json
{
  "network": "ws",
  "security": "tls",
  "wsSettings": { "path": "/random", "headers": {} },
  "tlsSettings": {
    "serverName": "domain.com",
    "certificates": [{ "certificateFile": "...", "keyFile": "..." }]
  }
}
```

## VLESS 分享链接参数

| 参数 | 说明 | REALITY | WS+TLS(CDN) |
|------|------|---------|-------------|
| `security` | 安全层 | `reality` | `tls` |
| `sni` | SNI 域名 | 伪装目标(如 yahoo.com) | 真实域名 |
| `fp` | TLS 指纹 | `chrome` | `chrome` |
| `pbk` | REALITY 公钥 | 必需 | 不需要 |
| `sid` | Short ID | 必需 | 不需要 |
| `spx` | SpiderX | 可选 | 不需要 |
| `type` | 传输类型 | `tcp`/`xhttp`/`grpc` | `ws` |
| `path` | WS/gRPC 路径 | 不需要 | 必需 |
| `host` | WS Host 头 | 不需要 | 域名 |
| `flow` | XTLS 流控 | `xtls-rprx-vision` | 不填 |

## Clash vs v2rayN 配置对比

| 维度 | Clash Verge Rev | v2rayN 7.x |
|------|----------------|------------|
| 核心 | mihomo (Clash.Meta) | Xray |
| 配置格式 | YAML | SQLite DB + JSON |
| REALITY 支持 | 原生支持 | 原生支持 |
| TUN 模式 | gvisor stack | WinTUN |
| 订阅 | URL 自动解析 | 手动/剪贴板导入 |
| 节点切换 | 规则/自动选择 | 手动选择 |

两个客户端连接同一节点时参数必须完全一致(UUID/SNI/公钥/ShortID)。
