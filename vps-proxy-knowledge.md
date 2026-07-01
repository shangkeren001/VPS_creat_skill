# VPS 代理搭建与 CDN 抗封锁 — 通用知识库

> 本文档适用于任何 AI 编程助手（Claude Code、Cursor、Windsurf、Copilot 等）。
> 当用户涉及 VPS 代理、Xray、3x-ui、v2rayN、Clash、ISP 封锁、CDN 代理、REALITY、VLESS 等话题时，请参考本文档。

---

## 核心架构

```
客户端 (v2rayN/Clash) → [CDN/中转] → VPS (Xray/3x-ui) → 目标网站
```

- **服务端**: 3x-ui 面板 + Xray 核心，部署在海外 VPS
- **客户端**: v2rayN (Windows) / v2rayNG (Android) / Clash Verge Rev (跨平台)

---

## 封锁诊断流程

当节点连不上时，按以下顺序排查：

### Step 1: 确认服务端状态

```bash
ss -tlnp | grep -E "xray|x-ui"
systemctl status x-ui
journalctl -u x-ui --no-pager -n 20
```

### Step 2: 判断封锁级别

| 现象 | 判断 | 原因 |
|------|------|------|
| 所有 ISP 都连不上 | GFW 国家级封锁 | IP 被 GFW 标记 |
| 移动不行，教育网/联通可以 | ISP 级 DPI 封锁 | IP 信誉差（廉价 VPS 常见） |
| TCP 连得上但握手失败 | DPI 静默丢包 | 应用层被识别并丢弃 |
| REALITY 报 "received real certificate" | ISP 主动 MITM | DPI 劫持 TLS 连接 |

### Step 3: REALITY MITM 检测

关键错误：
```
REALITY: received real certificate (potential MITM or redirection)
```

ISP 拦截连接并真的去连目标网站，返回真实证书。REALITY 检测到非预期证书，判定 MITM。**此 IP 已深度标记，换端口/协议无效，必须换 IP 或用 CDN。**

### Step 4: 传输协议

```
REALITY 支持: RAW (TCP), XHTTP, gRPC
REALITY 不支持: WebSocket → 报错 "only supports RAW, XHTTP and gRPC"
```

---

## 解决方案决策树

```
IP 被封？
├── 换 VPS IP → 选 CN2 GIA/IPLC 线路
├── CDN 代理（推荐）→ VLESS+WS+TLS 通过 Cloudflare
└── 国内中转（临时）
    ├── Linux: iptables DNAT
    ├── Windows: Xray dokodemo-door 或 socat(WSL)
    └── ⚠️ 不用 netsh portproxy（不支持长连接）
```

---

## CDN 方案（推荐，一劳永逸）

### 原理

```
客户端 → Cloudflare IP:443 → 你的 VPS:443
```

ISP 只看到连 Cloudflare，无法封锁。

### 前置条件

1. 域名已托管 Cloudflare
2. DNS 开启小黄云（Proxy status = Proxied）
3. SSL/TLS 模式 "Full" 或 "Full (Strict)"
4. VPS 有 Let's Encrypt 证书

### 服务端 3x-ui 配置

新建 VLESS 入站: 端口 443, 传输 WebSocket, 安全 TLS, SNI=域名, WS Path=随机路径

### 分享链接格式

```
vless://UUID@域名:443?encryption=none&security=tls&sni=域名&fp=chrome&type=ws&path=%2F路径&host=域名#节点名
```

---

## 3x-ui 常见坑

### clients=null Bug

**现象**: `inbounds.settings` 有 clients 但 Xray 配置里 `clients: null`

**原因**: 3x-ui 用独立 `clients` 表 + `client_inbounds` 关联表。只在 settings 里写 clients 不够，必须在关联表注册。

**修复**:
```python
import sqlite3, time
conn = sqlite3.connect('/etc/x-ui/x-ui.db')
cur = conn.cursor()
now = int(time.time() * 1000)
# systemctl stop x-ui 先
cur.execute("INSERT INTO clients (email,uuid,enable,created_at,updated_at) VALUES (?,?,1,?,?)",
            (email, uuid, now, now))
client_id = cur.lastrowid
cur.execute("INSERT INTO client_inbounds (client_id,inbound_id,flow_override,created_at) VALUES (?,?,'',?)",
            (client_id, inbound_id, now))
conn.commit()
# systemctl start x-ui
```

### 服务端无 sqlite3 CLI

用 Python3 的 `sqlite3` 模块。操作前先 `systemctl stop x-ui` 释放 WAL 锁。

### x-ui 覆盖 config.json

x-ui 重启从 DB 重新生成 config.json。改 DB 或停 x-ui 后用 `xray run -config` 跑独立配置。

### 面板 API

```bash
/usr/local/x-ui/x-ui setting -show
# port: 28499, webBasePath: /xxx/  → HTTPS
```

---

## 客户端要点

### v2rayN 7.x 数据库

| 字段 | 含义 |
|------|------|
| `Password` | VLESS UUID（不是 `Id`） |
| `TransportExtra` | JSON 对象 `{"RawHeaderType":"none","Host":"","Path":""}` |
| `StreamSecurity` | `"reality"` |
| `ShortId` | 单独字段 |

路径可能变化，用 Glob 搜索 `guiNDB.db`。

### TUN 模式

劫持所有流量含 SSH。SSH 到 VPS 前先切到能用节点或关 TUN。

---

## 中转方案

### Linux iptables（推荐）

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -t nat -A PREROUTING -p tcp --dport PORT -j DNAT --to VPS_IP:PORT
iptables -t nat -A POSTROUTING -j MASQUERADE
```

### Windows Xray dokodemo-door

```json
{"inbounds":[{"port":PORT,"protocol":"dokodemo-door","settings":{"address":"VPS_IP","port":PORT,"network":"tcp"}}],
 "outbounds":[{"protocol":"freedom"}]}
```

NSSM 注册服务: `nssm install xray-relay xray.exe run -config relay.json`

### socat (WSL/Linux)

```bash
sudo socat TCP-LISTEN:PORT,fork,reuseaddr TCP:VPS_IP:PORT
```

---

## 商业机场 vs 自建

| 维度 | 商业机场 | 自建 VPS |
|------|---------|---------|
| 线路 | CN2/IPLC | 普通国际出口 |
| 端口 | 443 | 常非标准 |
| IP | 干净，被封即换 | 廉价段常标记 |
| 流量 | 多用户混杂 | 单人易识别 |

**抗封锁关键**: 443 端口 + CDN 隐藏 IP + 好信誉 VPS。

---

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
2. XHTTP → 服务器报错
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
2. 域名在 Cloudflare 开启小黄云
3. 通过 Cloudflare CDN 代理 → 连接成功
4. 过程中修复了 3x-ui clients=null bug

### 关键教训

1. **端口 443 不够**: 即使改成 443, 如果 IP 被 MITM, REALITY 仍然失败
2. **CDN 才是终极方案**: 隐藏真实 IP 后, ISP 只看到 Cloudflare 流量
3. **portproxy 不可靠**: Windows 原生端口转发对长连接不稳定
4. **3x-ui 客户端管理**: 必须同时操作 clients 表和 client_inbounds 关联表

---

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
    "settings": { "publicKey": "...", "fingerprint": "chrome", "spiderX": "/" }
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

---

## VLESS 分享链接参数

| 参数 | REALITY | WS+TLS(CDN) |
|------|---------|-------------|
| `security` | `reality` | `tls` |
| `sni` | 伪装目标(如 yahoo.com) | 真实域名 |
| `fp` | `chrome` | `chrome` |
| `pbk` | 必需(REALITY 公钥) | 不需要 |
| `sid` | 必需(Short ID) | 不需要 |
| `type` | `tcp`/`xhttp`/`grpc` | `ws` |
| `path` | 不需要 | 必需(WS 路径) |
| `host` | 不需要 | 域名 |
| `flow` | `xtls-rprx-vision` | 不填 |

---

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
