# VPS 代理搭建与 CDN 抗封锁

自建 VPS 代理被封诊断与 CDN 绕过方案的完整知识库，支持多种 AI 编程助手。

## 文件说明

| 文件 | 用途 |
|------|------|
| `vps-proxy-knowledge.md` | 核心知识库（所有工具通用） |
| `CLAUDE.md` | Claude Code 项目指令 |
| `.cursorrules` | Cursor 规则文件 |
| `.windsurfrules` | Windsurf 规则文件 |
| `SKILL.md` | QoderWork Skill 定义 |
| `reference.md` | 补充参考（3x-ui 数据库结构、案例细节） |

## 各工具使用方法

### Claude Code
将整个仓库 clone 到你的项目目录下，Claude Code 会自动读取 `CLAUDE.md`。

### Cursor
clone 后打开项目，Cursor 会自动加载 `.cursorrules`。

### Windsurf
clone 后打开项目，Windsurf 会自动加载 `.windsurfrules`。

### QoderWork / Qoder CLI
将 `SKILL.md` 和 `reference.md` 复制到 `~/.qoderworkcn/skills/vps-proxy-cdn-anti-block/`：
```bash
cp SKILL.md reference.md ~/.qoderworkcn/skills/vps-proxy-cdn-anti-block/
```

### 其他 AI 助手
将 `vps-proxy-knowledge.md` 作为上下文提供给 AI 即可。

## 知识覆盖

- ISP 封锁诊断流程（GFW / DPI / MITM）
- REALITY MITM 检测与应对
- Cloudflare CDN 代理方案（VLESS+WS+TLS）
- 3x-ui 面板常见坑（clients=null、config 覆盖）
- 国内中转方案（iptables / dokodemo-door / socat）
- v2rayN 7.x / Clash Verge Rev 客户端配置
- 商业机场 vs 自建 VPS 对比
