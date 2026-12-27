# Clash Verge 节点全挂排查笔记（速查版）

> 完整逐条走读见同目录 `Clash Verge 节点全挂排查笔记.md`

## 结论
软件正常 / 订阅正常 / 网络正常 → **机场节点 IP 被链路拦截**，本机无法修复。

## 五步自查（第一个失败的即问题所在）

| 步 | 命令 | 判读 |
|---|---|---|
| 1 | `Get-Process clash-verge,verge-mihomo` | 无输出 = 客户端没运行 |
| 2 | `Get-NetTCPConnection -LocalPort 7897 -State Listen` | 无输出 = 内核没监听 |
| 3 | `curl.exe -s -o NUL -w "%{http_code}" --max-time 20 "订阅URL"` | 非 200 = 订阅失效 |
| 4 | `TcpClient` 测节点 `域名:端口` | 超时 = IP 被封；拒绝 = 端口没开 |
| 5 | `Get-ItemProperty "HKCU:\...\Internet Settings" \| Select ProxyEnable` | 1 = 系统代理开着，可能指向黑洞 |

## 三种失败语义

- **超时**：SYN 无回应 → 链路丢包 / 被封
- **拒绝**：收到 RST → 服务器在，端口没开
- **解析失败**：DNS 无记录 → DNS 问题

## 本次关键数据

| 项 | 值 |
|---|---|
| 节点端点 | 26 |
| TCP 超时 | 25 |
| TCP 可连（Cloudflare CDN） | 2 |
| 宽带 vs 手机热点 | 结果完全一致 |
| 订阅拉取 | HTTP 200，10.7 秒（慢但活着） |
| 套餐 | 剩余 9998 GB，2027-12 到期 |
