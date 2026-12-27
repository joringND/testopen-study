# Clash Verge 全部节点 Error 排查笔记

> 记录时间：2026-12-22
> 环境：Windows / Clash Verge Rev 2.6.0 / 内核 verge-mihomo / 机场「幽速101」
> 现象：Clash Verge 里所有节点延迟测试全部显示 error

---

## 一、结论速览

| 项 | 判断 |
|---|---|
| Clash Verge 客户端 | 正常（进程、内核、端口、配置校验全部通过） |
| 订阅本身 | 正常（能拉取、未过期、流量充足） |
| **节点线路** | **全部失效**：26 个端点中 25 个 TCP 超时，2 个 CDN 节点隧道也建不起来 |
| 责任方 | 机场侧（IP 被链路拦截），本机无法修复 |
| 处置 | 联系机场换线路；同时关闭指向失效代理的系统代理，先恢复本机上网 |

**一句话**：软件没坏、配置没坏、网络没坏，是机场的节点 IP 被封了。

---

## 二、分层排查模型（核心方法论）

排障最容易犯的错，是一上来就重装软件、重置配置。正确做法是**从上到下逐层验证，找到第一个断掉的环节就停手**。

```
第 1 层  客户端进程        ← 程序活着吗？
第 2 层  内核与端口        ← 代理服务在监听吗？
第 3 层  配置文件          ← 配置语法正确吗？
第 4 层  订阅              ← 能拿到节点列表吗？套餐还有效吗？
第 5 层  DNS 解析          ← 节点域名解析对不对？
第 6 层  节点 TCP 连通     ← 节点服务器的端口能连上吗？  ★ 本次问题在这层
第 7 层  协议隧道          ← 连上之后，代理协议握手能成功吗？
第 8 层  出口与分流        ← 代理开关、规则、DNS 劫持
```

判断要诀：**第 N 层失败，说明 1~N-1 层都是好的**。本次第 1~5 层全部通过，卡在第 6 层，所以问题一定不在你的电脑上。

---

## 三、命令逐条走读

以下命令按排查顺序排列，全部在 PowerShell 中执行。

### 3.1 第 1 层：确认进程活着

```powershell
Get-CimInstance Win32_Process |
  Where-Object { $_.Name -match 'clash|verge|mihomo' } |
  Select-Object Name, ProcessId, ExecutablePath
```

**逐段拆解**

| 片段 | 作用 |
|---|---|
| `Get-CimInstance Win32_Process` | 通过 WMI 取全量进程，比 `Get-Process` 多出 `CommandLine`、`ExecutablePath` 等字段 |
| `Where-Object { $_.Name -match 'clash\|verge\|mihomo' }` | 正则过滤。`-match` 是「包含匹配」，`\|` 在正则里表示「或」 |
| `Select-Object` | 只保留需要的列，避免输出太乱 |

**为什么用 `-match` 而不是 `-eq`**
进程名可能是 `clash-verge.exe`、`verge-mihomo.exe`、`clash-verge-service.exe`，用完全相等会漏。

**本次输出解读**

```
clash-verge-service.exe   5792    ← 后台服务（负责提权、TUN、系统代理）
clash-verge.exe          23296    C:\Program Files\Clash Verge\clash-verge.exe   ← GUI 主程序
verge-mihomo.exe         14572    ← 真正的代理内核
```

三个都在 → **第 1 层通过**。

> 记忆点：Clash Verge 是「GUI + 服务 + 内核」三段式。GUI 挂了不影响代理，内核挂了节点才全 error。

---

### 3.2 第 2 层：确认端口在监听

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object { $_.LocalPort -in 7890,7891,7892,7897,9090,9091,1080,10808,10809 } |
  Select-Object LocalAddress, LocalPort, OwningProcess,
    @{N='Proc';E={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}}
```

**逐段拆解**

| 片段 | 作用 |
|---|---|
| `-State Listen` | 只看「监听中」的连接。代理必须处于 Listen 才能接客 |
| `-in 7890,7891,...` | 常见代理端口白名单。7897 是 Clash Verge 默认混合端口 |
| `@{N='...';E={...}}` | 计算属性（calculated property），把 PID 翻译成进程名，便于肉眼确认「端口是不是被别的程序占了」 |

**输出解读**

```
127.0.0.1  7897  14572  verge-mihomo
```

端口在、进程对 → **第 2 层通过**。

**延伸知识**
- `7897` 是 **mixed-port**，同时支持 HTTP 和 SOCKS5，浏览器、Git、curl 都能用。
- 只监听 `127.0.0.1` 表示「只允许本机用」。要局域网共享才需要 `0.0.0.0`。

---

### 3.3 第 3 层：找配置文件在哪

```powershell
$dirs = @(
  "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev",
  "$env:LOCALAPPDATA\io.github.clash-verge-rev.clash-verge-rev",
  "$env:APPDATA\clash-verge"
)
foreach($d in $dirs){
  Write-Output "=== $d ==="
  if(Test-Path $d){ Get-ChildItem $d | Select-Object Name, Length, LastWriteTime }
}
```

**为什么列三个路径**
Clash Verge Rev 不同版本、不同安装方式，配置目录位置不一样。一次性全试，省得来回猜。

**本次找到的目录**

```
%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\
├── verge.yaml           ← GUI 自己的设置（代理开关、TUN、端口）
├── profiles.yaml        ← 订阅列表、当前用哪个、每个订阅的流量信息
├── clash-verge.yaml     ← 内核运行配置（合并后生成的）
├── profiles\            ← 每个订阅的实体 YAML
└── logs\                ← 运行日志
```

> **关键区分**：
> - `verge.yaml` = 客户端设置
> - `clash-verge.yaml` = 内核实际跑的配置
> - `profiles\<uid>.yaml` = 单个订阅展开后的节点列表
>
> 排障时改错文件是最常见的事故来源。

---

### 3.4 第 3 层：看日志（最省时间的突破口）

```powershell
$logdir = "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev\logs"
Get-ChildItem $logdir -Recurse -File |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 5 FullName, Length, LastWriteTime
```

**逐段拆解**

| 片段 | 作用 |
|---|---|
| `-Recurse -File` | 递归且只列文件，不列子目录 |
| `Sort-Object LastWriteTime -Descending` | 按修改时间倒序，最新在最上面 |
| `Select-Object -First 5` | 只看最近 5 个，日志动辄几十个 |

**本次日志里的关键三行**

```
[22:25:53] 直接更新失败: ... operation timed out，尝试使用Clash代理更新
[22:26:04] Clash代理更新失败: ... tls handshake eof，尝试使用系统代理更新
[22:26:24] 系统代理更新失败: ... 所有重试均已失败
```

**这组日志的价值**
它已经告诉你三件事：
1. 订阅更新走「直连 → 代理 → 系统代理」三条路，全挂；
2. 直连和系统代理是 **timeout**（无响应）；
3. 走 Clash 代理是 **tls handshake eof**（TLS 握手被打断）。

→ 说明代理链路本身也不通，问题不在「订阅地址写错了」。

**技巧**：拿到日志不要从头读到尾，用 `Select-String` 直接抓骂人的行：

```powershell
Get-Content "logs\latest.log" | Select-String -Pattern "ERROR|WARN|failed|timeout"
```

---

### 3.5 第 4 层：确认当前用的是哪份订阅

```powershell
$p = Get-Content "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev\profiles.yaml" -Raw -Encoding UTF8
[regex]::Match($p, '(?m)^current:\s*(\S+)').Value
```

**逐段拆解**

| 片段 | 作用 |
|---|---|
| `-Raw` | 读成一整个字符串，而不是按行数组。正则跨行匹配必须用 |
| `-Encoding UTF8` | **必须显式指定**，Windows PowerShell 5.1 默认按 GBK 读，中文会变乱码 |
| `(?m)` | 多行模式，让 `^` 匹配每一行的开头 |
| `\s*` | 允许冒号前后有空格 |
| `(\S+)` | 捕获组，取非空白字符（即 uid） |

**本次输出** `current: RNeB5hLizZrB` → 后续所有检查都要针对这个 uid 的文件。

**从订阅里读套餐信息**

```powershell
[regex]::Matches($p, 'uid: (\w+)\s*\r?\n\s*type: remote[\s\S]*?updated: (\d+)') |
  ForEach-Object {
    $uid = $_.Groups[1].Value
    $ts  = [int64]$_.Groups[2].Value
    $dt  = [DateTimeOffset]::FromUnixTimeSeconds($ts).ToLocalTime().ToString("yyyy-MM-dd HH:mm")
    Write-Output "$uid  $dt"
  }
```

**逐段拆解**

| 片段 | 作用 |
|---|---|
| `[\s\S]*?` | 跨行任意字符，`?` 是惰性匹配，防止一口气吃到文件末尾 |
| `FromUnixTimeSeconds` | 把 Unix 时间戳转成日期。Clash 的 `updated` 是秒级时间戳 |

**为什么关心 updated**
如果订阅是 3 天前的，说明自动更新一直失败，节点列表可能已经过时。本次是 23:10（刚更新过），所以节点列表是新的——**排除了「订阅太旧」这个可能**。

**套餐信息在这次排查中的价值**

```yaml
extra:
  upload: 1391755
  download: 80621830
  total: 10736344498176      # 约 10 TB
  expire: 1828800419         # 2027-12 到期
```

→ 用了 80 MB / 10 TB，远未超量；也没到期。**排除了「套餐欠费/流量耗尽」**。

这就是分层排查的意义：每验证一层，就砍掉一批可能性。

---

### 3.6 第 5 层：DNS 解析对不对

```powershell
Resolve-DnsName www.101ghost.pw -Type A
Resolve-DnsName gho101.icuvdproduction.org -Type A
```

**参数说明**

| 参数 | 作用 |
|---|---|
| `-Type A` | 只查 IPv4 记录。不加会同时返回 AAAA、CNAME，输出很乱 |
| `-Server 8.8.8.8` | 指定用哪个 DNS 查（后面交叉验证要用） |

**为什么怀疑 DNS**
机场域名常用 Cloudflare 托管。如果解析出的是某个莫名其妙的国家 IP，基本就是被投毒了。

**本次可疑点**

```
www.101ghost.pw        → 46.82.174.69       ← 德国电信 IP 段
gho101...org           → 36.230.61.40       ← 台湾中华电信
gho102...org           → 56.70.50.199       ← AWS
gho103...org           → 142.252.100.66     ← 美国
```

节点 IP 散落在世界各地，看起来很可疑。**但「看起来可疑」不能当结论**，必须交叉验证。

**交叉验证：用加密 DNS（DoH）再查一遍**

```powershell
# 阿里 DoH
Invoke-RestMethod "https://dns.alidns.com/resolve?name=gho101.icuvdproduction.org&type=A"

# 腾讯 DoH
Invoke-RestMethod "https://doh.pub/dns-query?name=gho101.icuvdproduction.org&type=A" `
  -Headers @{accept="application/dns-json"}
```

**为什么用 DoH 验证**
普通 DNS（UDP 53）在传输途中可以被劫持篡改；DoH 走 HTTPS，中间人篡改不了。
**两边结果一致 → 解析是真实的 → 不是 DNS 污染。**

本次两者都返回 `36.230.61.40`（CNAME 到 `uvr-bil-09.ksyungslb.lol`），
说明 IP 本来就是这么多，只是**连不上**。

> 这是一个重要转折：从「怀疑被投毒」变成「怀疑 IP 被封」。两者处置方式完全不同。

---

### 3.7 第 6 层：节点端口到底通不通（核心）

**失败写法**（不要这么用）：

```powershell
Test-NetConnection gho101.icuvdproduction.org -Port 8080
```

`Test-NetConnection` 每个目标要 5~10 秒，20 个节点就是两三分钟，而且输出是一大坨对象，不适合批量。

**正确写法：用 TcpClient + 自己控制超时**

```powershell
$c = Get-Content "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev\profiles\RNeB5hLizZrB.yaml" -Raw -Encoding UTF8

# 1) 从配置里抽出「域名:端口」组合，去重
$pairs = [regex]::Matches($c, 'server:\s*(gho\d+\.icuvdproduction\.org),\s*port:\s*(\d+)') |
  ForEach-Object { "$($_.Groups[1].Value):$($_.Groups[2].Value)" } |
  Sort-Object -Unique

# 2) 逐个测
foreach($p in $pairs){
  $h, $port = $p.Split(':')
  $ip = (Resolve-DnsName $h -Type A -ErrorAction SilentlyContinue |
         Where-Object { $_.Type -eq 'A' } | Select-Object -First 1).IPAddress

  try {
    $cl = New-Object System.Net.Sockets.TcpClient
    $ar = $cl.BeginConnect($ip, [int]$port, $null, $null)
    if($ar.AsyncWaitHandle.WaitOne(2500)){      # 2500 毫秒超时
      $cl.EndConnect($ar)
      $st = '通'
    } else {
      $st = '超时'
    }
    $cl.Close()
  } catch {
    $st = "拒绝"
  }
  Write-Output ("{0,-30} {1,-16} {2,-6} {3}" -f $h, $ip, $port, $st)
}
```

**逐段拆解（这是本笔记最值钱的一段）**

| 片段 | 作用 |
|---|---|
| `Get-Content ... -Raw` | 整个配置读成字符串，供正则扫描 |
| `[regex]::Matches($c, '...')` | 全局匹配，返回所有命中项（不是只返回第一个） |
| `'server:\s*(gho\d+\.icuvdproduction\.org),\s*port:\s*(\d+)'` | `\s*` 容忍空格；`(\d+)` 抓端口；两个捕获组分别对应域名和端口 |
| `Sort-Object -Unique` | 同一节点常有多个入口（不同协议共用域名），去重减少测试量 |
| `Resolve-DnsName ... -ErrorAction SilentlyContinue` | 解析失败不报红字、继续走，避免一个失败打断整个循环 |
| `New-Object System.Net.Sockets.TcpClient` | 裸 TCP 客户端。**只做三次握手，不发数据**，所以最轻量 |
| `$cl.BeginConnect($ip,$port,$null,$null)` | **异步连接**。这是能设超时的关键 |
| `$ar.AsyncWaitHandle.WaitOne(2500)` | 最多等 2.5 秒。等到 = 连上；等不到 = 超时 |
| `$cl.EndConnect($ar)` | 异步连接必须配对调用，否则异常会被吞掉 |
| `catch { $st = "拒绝" }` | 连接被 RST 时抛异常，这里归类为「拒绝」 |
| `"{0,-30} {1,-16} {2,-6} {3}" -f ...` | 格式化对齐输出，`-30` 表示左对齐占 30 字符 |

**为什么不直接用 `Test-NetConnection`**
它不是不能用，但有三个毛病：慢、不支持自定义超时、批量时输出难处理。TcpClient 方案可以在 3 秒内判死一个目标。

**本次输出（手机热点下，26 个端点）**

```
gho103...  142.252.100.66   18441  超时
gho103...  142.252.100.66   18443  超时
gho105...  43.207.220.115   18441  拒绝
gho201...  104.17.152.30    443    通
gho202...  104.16.134.17    443    通
...
--- 汇总: 通 2 / 不通 25 ---
```

---

### 3.8 最关键的知识点：超时 ≠ 拒绝

这一步是整个排查的**判断核心**，也是很多教程没讲清楚的地方。

| 结果 | 底层发生了什么 | 说明什么 |
|---|---|---|
| **拒绝**（ConnectionRefused / RST） | 对方主机回了 RST 包 | **服务器活着**，只是那个端口没开 |
| **超时**（i/o timeout） | 发出的 SYN 包没有任何回应 | 中间有设备**直接丢弃**了包（防火墙 / GFW / 路由黑洞），或者主机彻底不可达 |
| 域名解析失败 | DNS 没返回记录 | DNS 问题 |

**本次数据**：25 个端点是「超时」，只有 1 个是「拒绝」。

如果是机场服务器宕机，会大量出现「拒绝」或域名解析失败。
现在绝大多数是「超时」→ **是链路上被丢包，不是服务器挂了**。

这个结论直接决定了处置方向：**找机场换 IP，而不是重装客户端**。

---

### 3.9 第 6/7 层：确认订阅地址本身是否可达

```powershell
curl.exe -s -o NUL -w "HTTP=%{http_code} time=%{time_total}s ip=%{remote_ip}\n" `
  --max-time 20 "https://ww2.101ghost.pw/gh/<token>"
```

**参数说明**

| 参数 | 作用 |
|---|---|
| `-s` | 静默模式，不输出进度条 |
| `-o NUL` | 丢弃响应体（Windows 上用 `NUL`，Linux 是 `/dev/null`） |
| `-w` | 自定义输出模板。`%{http_code}` 状态码，`%{time_total}` 总耗时，`%{remote_ip}` 实际连的 IP |
| `--max-time` | 整个请求的最长耗时（秒） |

**本次输出** `HTTP=200 time=10.7s ip=104.21.32.1`

→ 订阅能拉（200），但慢到 10.7 秒（Cloudflare 正常应该 200ms 级）。
**慢但活着**，说明域名没被封死，只是链路质量很差。

**这一步的价值**
把「订阅拉不到」和「节点连不上」两件事分开。本次是：订阅能拉，节点连不上。

---

### 3.10 第 7 层：用独立内核单独验证某个节点（高级技巧）

这是本次排查最有说服力的一步：**绕开 Clash Verge，自己起一个最小内核，只装一个节点，看它到底能不能出网**。

```powershell
$tmp = "$env:TEMP\clash_cdntest"
New-Item -ItemType Directory -Force -Path $tmp | Out-Null

$cfg = @"
mixed-port: 17897
mode: global
log-level: info
proxies:
  - { name: 'CDN31', type: vmess, server: gho201.icuvdproduction.org, port: 443, uuid: ..., network: ws, ws-opts: { path: /video1, headers: { Host: video-01.icuvdproduction.org } } }
proxy-groups:
  - { name: PROXY, type: select, proxies: ['CDN31'] }
rules:
  - MATCH,PROXY
"@
[IO.File]::WriteAllText("$tmp\config.yaml", $cfg, (New-Object Text.UTF8Encoding $false))

$p = Start-Process -FilePath "C:\Program Files\Clash Verge\verge-mihomo.exe" `
  -ArgumentList "-d","`"$tmp`"","-f","`"$tmp\config.yaml`"" `
  -PassThru -WindowStyle Hidden `
  -RedirectStandardOutput "$tmp\out.log" -RedirectStandardError "$tmp\err.log"
```

**逐段拆解**

| 片段 | 作用 |
|---|---|
| `mixed-port: 17897` | 换个端口，**避免和正在运行的 7897 冲突** |
| `mode: global` | 全局模式，所有流量都走代理，排除规则干扰 |
| `New-Object Text.UTF8Encoding $false` | 写 UTF-8 **不带 BOM**。BOM 会让 YAML 解析器把文件头当成内容 |
| `Start-Process -PassThru` | 返回进程对象，拿到 PID 以便后面关掉 |
| `-WindowStyle Hidden` | 不弹黑窗 |
| `-RedirectStandardOutput/Error` | **把内核日志重定向到文件**，这是能不能定位问题的关键 |

> 注意：mihomo 的 `-d` 是工作目录（放 geoip.dat 等），`-f` 是配置文件。两个都要给，且路径要加引号。

**然后通过它发请求**

```powershell
curl.exe -x "http://127.0.0.1:17897" --max-time 25 "https://www.cloudflare.com/cdn-cgi/trace"
```

`-x` 指定代理。`cdn-cgi/trace` 是 Cloudflare 的探针接口，返回纯文本的出口 IP、地区，最轻量。

**本次内核日志**

```
level=info  [TCP] 127.0.0.1:59593 --> www.cloudflare.com:443 using GLOBAL
level=warning [TCP] dial GLOBAL ... error: dial tcp 104.16.123.96:443: i/o timeout
```

**怎么读**
第一行：请求进来了，决策走 GLOBAL 组（即那个 CDN 节点）。
第二行：内核尝试 dial 目标，**i/o timeout** → 隧道没建起来。

TCP 层能握手（Cloudflare 边缘在），但 vmess over WS 一进阶就死 → **节点服务端或中转链路有问题**。

> **这一步的意义**：把「Clash Verge 客户端可能有 bug」这个可能性彻底排除。独立内核、独立配置、独立端口，仍然不通 → 100% 是线路问题。

**收尾：一定要关掉临时进程**

```powershell
Get-Process verge-mihomo | Where-Object { $_.Id -ne 14572 } | Stop-Process -Force
```

用 `-ne 14572` 保留主程序的内核，只杀自己起的测试实例。

---

### 3.11 第 8 层：代理开关与 DNS 劫持

排查到后半段发现一个**更紧急的问题**：系统代理开着，但指向已经挂掉的 7897。

```powershell
# 查系统代理
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" |
  Select-Object ProxyEnable, ProxyServer, ProxyOverride
# 或者用 reg
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /v ProxyEnable
```

**输出解读**

```
ProxyEnable : 1                              ← 系统代理开启
ProxyServer : 127.0.0.1:7897                 ← 全部流量丢给本地代理
```

**后果**：节点全挂时，所有 HTTP 请求都会被送进这个黑洞，**连百度都打不开**（实测 20 秒超时）。

这就是「换网络也没用」的另一个迷惑点——用户以为是热点没网，实际是被代理劫持了。

**验证方法：指定目标 IP，绕开 DNS**

```powershell
$c = New-Object Net.Sockets.TcpClient
$c.Connect('36.152.44.132', 443)   # 百度某个真实 IP
```

能连上 → 物理网络是通的，是代理/ DNS 层的问题。

**DNS 也要核对**

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, ServerAddresses
Resolve-DnsName www.baidu.com -Server 10.192.32.140   # 指定网关 DNS 测试
```

**修复：关掉系统代理**

```powershell
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" `
  -Name ProxyEnable -Value 0

# 验证
curl.exe -s -o NUL -w "baidu HTTP=%{http_code} time=%{time_total}s\n" --max-time 15 "https://www.baidu.com"
```

**输出** `HTTP=200 time=0.48s` → 恢复正常。

> 注意：改注册表只对**新启动**的进程立即生效，已经开着的浏览器可能还缓存旧设置，重启浏览器或重新打开标签页即可。
> 也可以从 Clash Verge 界面里点「系统代理」开关，它还会同步内部状态，比改注册表更干净。

---

### 3.12 补充：换网络做对照实验

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0" | Select-Object InterfaceAlias, NextHop, RouteMetric
```

**为什么看默认路由**
确认流量到底从哪块网卡出去。`RouteMetric` 越小优先级越高。

本次：

```
WLAN   10.192.32.140   0      ← 手机热点，优先
VPN01  10.0.0.0      100      ← 某个 VPN 虚拟网卡
```

`WLAN` metric=0，说明确实走的是手机热点，对照实验有效。

**对照结论**

| 环境 | 通 | 不通 |
|---|---|---|
| 家里宽带 | 2（CDN） | 25 |
| 手机热点 | 2（CDN） | 25 |

**两种完全不同的运营商，结果一模一样** → 与本地网络无关。

> 这是排障里最有价值的一招：**控制变量**。如果换环境后现象变化，说明是环境问题；不变，说明是服务端问题。

---

## 四、判断逻辑总结

### 4.1 怎么从现象推到结论

```
所有节点 error
   ├─ 进程在吗？        在 → 排除客户端未启动
   ├─ 端口在听吗？      在 → 排除内核没跑
   ├─ 配置校验过吗？    过 → 排除配置语法错误
   ├─ 订阅能拉吗？      能（200）→ 排除订阅地址失效
   ├─ 套餐有效吗？      有效 → 排除欠费/超量
   ├─ DNS 对吗？        对（DoH 交叉验证一致）→ 排除投毒
   ├─ 节点端口通吗？    ✗ 25/26 超时  ← 卡在这里
   ├─ 换网络变吗？      不变 → 排除本地宽带
   └─ 独立内核实测？    ✗ 隧道 i/o timeout → 排除客户端 bug
                              ↓
                    结论：机场节点 IP 被链路拦截
```

### 4.2 三类失败语义速查

| 现象 | 含义 | 谁来修 |
|---|---|---|
| 全部节点 error + 订阅能拉 | 节点 IP 被封 | 机场 |
| 全部节点 error + 订阅拉不到 | 订阅域名被封 / 订阅过期 | 机场或续费 |
| 个别节点 error | 单节点故障 | 换节点即可 |
| 节点正常但网页打不开 | 系统代理/TUN 没开，或规则/DNS 问题 | 本地 |
| 全部超时 + 连百度也不行 | 系统代理指向失效代理（黑洞） | 本地，先关代理 |

---

## 五、本次处置与结论

### 结论

1. **Clash Verge 客户端完全正常**，不需要重装、不需要重置配置。
2. **订阅正常**：能拉取、未到期、流量剩 9998 GB。
3. **节点全部失效**：26 个端点中 25 个 TCP 超时；2 个 CDN 节点 TCP 可连但协议隧道建不起来。
4. **责任在机场**：需要他们更换节点 IP 或提供备用线路。
5. **本机处置**：关闭指向失效代理的系统代理，恢复日常上网。

### 给客服的话术（可直接复制）

> 所有节点 TCP 连接超时，家里宽带和手机热点都测过，结果完全一样；
> 订阅能正常拉取（HTTP 200），节点域名是 gho101–301.icuvdproduction.org，全部连不上；
> 两个 CDN 节点 TCP 能握手但隧道 i/o timeout。请给新的订阅地址或备用线路。

### 后续

- 机场恢复前，不要反复重装客户端——不会有用。
- 恢复后在 Clash Verge 首页重新打开「系统代理」或「TUN 模式」。
- 若 48 小时未恢复，建议换机场（IP 被批量标记后恢复周期常以周计）。

---

## 六、下次自查 SOP（5 分钟版）

按顺序执行，第一个失败的就是问题所在：

```powershell
# ① 客户端活着吗
Get-Process clash-verge, verge-mihomo | Select-Object Id, ProcessName

# ② 端口在听吗
Get-NetTCPConnection -LocalPort 7897 -State Listen

# ③ 订阅能拉吗（把 URL 换成你的）
curl.exe -s -o NUL -w "%{http_code} %{time_total}s\n" --max-time 20 "https://你的订阅地址"

# ④ 节点通吗（抽查 3 个）
Test-NetConnection gho101.icuvdproduction.org -Port 8080 -InformationLevel Quiet

# ⑤ 系统代理是不是指向黑洞
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" |
  Select-Object ProxyEnable, ProxyServer

# ⑥ 不看代理，物理网络通不通
curl.exe --noproxy "*" -s -o NUL -w "%{http_code}\n" --max-time 10 "https://www.baidu.com"
```

**判读表**

| ①②③④ | ⑤ | ⑥ | 结论 |
|---|---|---|---|
| 都通 | — | — | 节点正常，查规则/分流 |
| ④ 不通 | 开 | 关 | 节点被封 + 代理黑洞，先关代理 |
| ④ 不通 | 关 | 通 | 纯节点问题，找机场 |
| ③ 不通 | — | 通 | 订阅地址失效，找机场要新链接 |
| ⑥ 不通 | 关 | 关 | 物理网络问题，查网卡/路由/热点 |

---

## 七、命令速查表

| 目的 | 命令 |
|---|---|
| 查进程 | `Get-CimInstance Win32_Process \| Where-Object { $_.Name -match 'clash\|mihomo' }` |
| 查监听端口 | `Get-NetTCPConnection -State Listen \| Where-Object { $_.LocalPort -eq 7897 }` |
| 查 DNS | `Resolve-DnsName 域名 -Type A` |
| 指定 DNS 查 | `Resolve-DnsName 域名 -Server 8.8.8.8 -Type A` |
| DoH 查询 | `Invoke-RestMethod "https://dns.alidns.com/resolve?name=域名&type=A"` |
| 测端口（快） | `TcpClient.BeginConnect()` + `WaitOne(ms)` |
| 测端口（简单） | `Test-NetConnection 主机 -Port 端口 -InformationLevel Quiet` |
| 测 HTTP | `curl.exe -s -o NUL -w "%{http_code} %{time_total}s\n" --max-time 20 URL` |
| 走代理测 | `curl.exe -x "http://127.0.0.1:7897" URL` |
| 绕过代理 | `curl.exe --noproxy "*" URL` |
| 查系统代理 | `Get-ItemProperty "HKCU:\...\Internet Settings" \| Select ProxyEnable,ProxyServer` |
| 关系统代理 | `Set-ItemProperty "HKCU:\...\Internet Settings" -Name ProxyEnable -Value 0` |
| 查默认路由 | `Get-NetRoute -DestinationPrefix "0.0.0.0/0"` |
| 查 DNS 服务器 | `Get-DnsClientServerAddress -AddressFamily IPv4` |
| 抓日志错误 | `Get-Content 日志 \| Select-String "ERROR\|WARN\|timeout"` |
| 独立内核 | `verge-mihomo.exe -d <目录> -f <配置>` |

---

## 八、踩坑记录

| 坑 | 现象 | 解决 |
|---|---|---|
| **PowerShell 读文件编码** | 用 `Get-Content` 不指定 `-Encoding UTF8`，中文全变乱码，回写后把 JSON/YAML 写坏 | 读写配置文件一律显式 `-Encoding UTF8`；写文件用 `[IO.File]::WriteAllText` + `UTF8Encoding($false)` |
| **Test-NetConnection 太慢** | 批量测 20 个节点要几分钟 | 改用 `TcpClient.BeginConnect` + `WaitOne(2500)` |
| **curl 退出码 35** | 请求失败时整条命令返回 35，前面的 `Write-Output` 有时看不到 | 把 curl 单独放一条命令；或 `; exit 0` 收尾 |
| **临时内核端口冲突** | 复用 7897 会和主内核抢端口 | 测试实例换 17897 等冷门端口 |
| **没关测试进程** | 留下 `verge-mihomo` 僵尸进程 | 用 `-ne <主进程PID>` 精确杀 |
| **只改注册表不刷新** | 关掉系统代理，浏览器仍走旧代理 | 重启浏览器；或从 Clash Verge 界面开关，它会主动通知系统 |
| **把「超时」当成「服务器挂了」** | 误判成机场宕机，去等它自己恢复 | 超时=链路丢包；拒绝=端口没开。语义不同，处置不同 |

---

## 九、这次学到的方法论

1. **分层验证，从上到下**。找到第一个断点就停，不要一次改十个地方。
2. **控制变量**。换网络、换客户端、换端口，每次只变一个。
3. **看日志找「骂人的行」**，不要通读。
4. **失败类型比失败本身更重要**。超时 / 拒绝 / 解析失败，三种含义完全不同。
5. **交叉验证**。可疑的 DNS 结果，用 DoH 再查一遍；可疑的客户端，用独立内核再跑一遍。
6. **先止血再根治**。节点问题短期修不了，但「系统代理指向黑洞」这个次生灾害可以马上解决。

---

*本笔记基于 2026-12-22 的真实排查过程整理，命令可直接复用于同类网络排障。*
