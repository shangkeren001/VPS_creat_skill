# Claude Code 项目指令

当用户涉及以下话题时，请阅读 `vps-proxy-knowledge.md` 并参考其中的知识：

VPS 代理、Xray、3x-ui、v2rayN、Clash、ISP 封锁、IP 被封、CDN 代理、REALITY、VLESS、中转、翻墙、端口转发。

## 关键规则

1. **诊断优先**: 遇到连接问题先按知识库中的诊断流程排查，不要直接给方案
2. **REALITY MITM**: 如果看到 "received real certificate" 错误，说明 IP 被 ISP 深度封锁，必须用 CDN 方案
3. **3x-ui 数据库**: 修改客户端必须同时操作 `clients` 表和 `client_inbounds` 关联表，否则重启后 clients=null
4. **不用 portproxy**: Windows netsh portproxy 不支持 VLESS 长连接，用 Xray dokodemo-door 替代
5. **CDN 方案**: 推荐 VLESS+WS+TLS 通过 Cloudflare，一劳永逸
