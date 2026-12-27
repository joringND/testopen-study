# Day48 学习笔记：把 mock 接进 CI（GitHub Actions 第二课）

> 日期：2026-12-27（周日）
> 计划阶段：18个月测开计划 · 阶段1 筑基期 · 第 9 周（忙期 Day 编号与日历解绑）
> 范围：GitHub Actions 自动后台启动 `mock_server.py`、轮询等就绪、回归测试、跑完清理
> 结果：CI 五步 + 起停 mock **全绿**（Status: Success，job 耗时 12s，总时长 18s，提交 `a84ecf1`）

---

## 一、今天做了什么

把 Day47 唯一剩下的红（pytest 因缺 mock 退出 1）修成绿。不写新用例，只让 CI 学会自己把被测服务管起来。

| 环节 | 做法 | 最终状态 |
|---|---|---|
| 后台启动 mock | `python mock_server.py > mock_server.log 2>&1 &` | ✅ |
| 轮询等就绪 | 最多 20 次、每次间隔 0.5s 探测 `/status/200`，拿到 200 立刻 `exit 0` | ✅ |
| 回归测试 | `python -m pytest tests -q` | ✅ `87 passed, 1 skipped, 11 xfailed` |
| 跑完清理 | 独立 step 加 `if: always()` 杀后台 mock | ✅ |
| 过程排障 | Git 代理端口错配、Actions `bash -e` 误杀轮询、本地 commit 未 push | 全部解决并入库 |

**与本地执行的本质区别**：本地是"人开两个窗口"，一个常驻 mock、一个跑 pytest；CI 是一台**一次性全新虚拟机**，没有任何人帮它开窗口，所以服务的"出生、就绪确认、死亡"都必须写进流水线。

---

## 二、CI 里接 mock 的三个核心认知

### 2.1 地址 `127.0.0.1:8000` 为什么不用改

mock 和 pytest 跑在**同一台 runner** 上，`127.0.0.1` 指这台机器自身。请求不出本机网卡，不走代理、不上外网，所以代码和 `config/env.json` 一个字都不用改。

### 2.2 后台起服务为什么要轮询就绪，而不是 `sleep 5`

`python mock_server.py &` 发出命令后**立刻返回**，但 Python 进程从启动到绑定 8000 端口需要几十到几百毫秒。如果紧接着发请求，会撞端口未就绪。

| 方式 | 问题 |
|---|---|
| 固定 `sleep 5` | 睡短了服务没起来照样失败；睡长了白白浪费时间；若服务 6 秒才起来，睡 5 秒照样失败 |
| **轮询探测（readiness check）** | 好了就立刻往下走（最快，不空等）；最多等 10 秒还没好就打印服务日志并主动失败 |

### 2.3 跨 step 后台进程不会丢

GitHub Actions 里每个 `run` 只是起一个 shell 子进程。用 `&` 放到后台的进程属于**整台 runner**，不属于那一个 shell。启动它的 step 退出后，mock 继续在后台运行，下一个 `回归测试` step 照样能连到 8000。

---

## 三、启动 mock 那段 bash 逐行翻译表

> **重要区分**：`ci.yml` 里 `run: |` 下面的脚本是 **Linux bash**，跑在 GitHub 的 Ubuntu 机器上——**不是 Windows CMD，也不是 PowerShell**。没学过 PowerShell 完全不影响。这段脚本**不要复制到本地 Windows cmd 里跑**（cmd 不认识 `for ... seq`、`&` 后台、重定向这套语法）。

### 3.1 完整脚本

```yaml
      - name: 启动 mock 并等待就绪
        run: |
          python mock_server.py > mock_server.log 2>&1 &
          echo "mock pid: $!"
          for i in $(seq 1 20); do
            code=$(curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/status/200 || true)
            if [ "$code" = "200" ]; then
              echo "mock 就绪（第 $i 次探测，HTTP $code）"
              exit 0
            fi
            sleep 0.5
          done
          echo "mock 启动超时，最后 30 行服务日志："
          tail -n 30 mock_server.log
          exit 1

      - name: 回归测试
        run: python -m pytest tests -q

      - name: 清理后台 mock
        if: always()
        run: pkill -f "python mock_server.py" || true
```

### 3.2 逐行大白话对照

| 代码 | 人话翻译 |
|---|---|
| `python mock_server.py > mock_server.log 2>&1 &` | 后台起 mock。`>` 把屏幕输出写进日志文件；`2>&1` 把报错也合并进这份日志；`&` 扔后台自己跑，当前命令立刻往下走 |
| `echo "mock pid: $!"` | 打印刚启动的后台进程编号（`$!` = 最近一个后台进程的 PID） |
| `for i in $(seq 1 20); do ... done` | 最多循环 20 次（`seq 1 20` 生成 1 到 20） |
| `code=$(...)` | 把括号里命令的输出结果存进变量 `code` |
| `curl -s` | 安静模式，不刷进度条和多余信息 |
| `curl -o /dev/null` | 把返回的正文丢进"垃圾桶"（Linux 的 `/dev/null` 是黑洞），不关心正文内容 |
| `curl -w "%{http_code}"` | 最后只打印 HTTP 状态码（因为正文被丢弃、杂音被静默，打印出来的就刚好是状态码本身） |
| `if [ "$code" = "200" ]` | 判断变量 `code` 的值是否等于字符串 `200`（注意 bash 的 `[ ]` 内侧必须留空格） |
| `exit 0` | 立刻结束当前 step，退出码 0 = 这一步成功（后面的 sleep 和循环都不用再跑） |
| `sleep 0.5` | 没拿到 200：睡半秒再试下一次 |
| `tail -n 30 mock_server.log` | 看日志最后 30 行（`tail` = 看尾部） |
| `exit 1` | 主动让这步以失败码 1 结束——10 秒都没就绪，绝不让 pytest 接着去撞墙 |

### 3.3 重定向与文件描述符（补 Q1）

- bash 里 **`1` 代表正常输出，`2` 代表报错输出**。
- `> 文件` 把 `1` 写进文件；`2>&1` 把 `2` 合并到 `1` 当前指向的地方——所以两个都进 `mock_server.log`。
- **为什么后台进程必须重定向**：runner 判断一个 step 结束时，会检查它打开的**输出管道是否已彻底关闭**。如果不重定向，后台 mock 的输出还挂在 step 的管道上，相当于"主脚本退出了，但后台进程还攥着对讲机麦克风没松手"。监听端认为频道未释放，会**干等直到任务超时**。
- 重定向到日志文件后，mock 输出改道进文件，不再占用 step 的管道，step 干净结束；而且 mock 若启动即报错（如端口被占），死因也留在日志里可查。

---

## 四、自测与补考要点回顾

| 题 | 结论 | 易错提醒 |
|---|---|---|
| 轮询就绪好处 | 探测到 200 立刻 `exit 0`，省去固定 sleep 空等；同时能容忍服务比预期起得慢（最多等 10s） | — |
| 清理加 `if: always()` | 默认某步非 0 后续 step 会跳过；`if: always()` 保证测试红了也执行清理 | `pkill ... \|\| true` 同理防止"进程已不在"导致清理 step 自己报错 |
| curl 后加 `\|\| true` | 把"这一次探测失败"的退出码兜成 0，避开 `bash -e` 拔电源 | **只忽略单次探测失败**；10 秒 20 次都没通照样走 `exit 1` 报错，真失败不会漏 |
| CI `87/1/11` vs 本地 `86/2` | `tests/day25_homework.py:33` 有 `@pytest.mark.skipif(sys.version_info < (3,10))` | 本地 3.9 满足 `<3.10` 所以跳过；CI 是 3.12 不满足所以执行并通过（`assert True`），多 1 passed 少 1 skipped，总数 99 不变 |

> 自测 Q4 曾把"为什么 87/1 和 86/2 不同"答到了"`|| true`"的题目上——版本差异的答案本身是对的，注意审题分清问的是哪一段。

---

## 五、今天踩的坑（全部已解决）

### 坑 1：Git 报 `Failed to connect ... port 443 via 127.0.0.1`（代理端口漂移）

**报错**：
```
fatal: unable to access 'https://github.com/joringND/testopen-study.git/':
Failed to connect to github.com port 443 via 127.0.0.1 after 2039 ms: Could not connect to server
```

**根因**：
- `via 127.0.0.1` 说明 Git 正走本地代理，而且**连代理端口本身都没连上**（区别于 12-15 的 `unexpected eof`：那次是代理端口连上了、TLS 中途被掐）。
- 查证结果：`~/.gitconfig` 里 `http.proxy` 和 `https.proxy` 还是旧客户端的 `7897` 端口；而 `netstat` 和 `tasklist` 查出当前在跑的是 **`BoostNetCore.exe`**，监听在 **`7892`**。
- 原因：更换了代理工具（从默认 7897 的 Clash Verge 换成 BoostNet），Git 配置没跟着更新。`curl -x http://127.0.0.1:7892 -I https://github.com` 返回 200，证明新端口畅通。

**修复**：
```cmd
git config --global http.proxy http://127.0.0.1:7892
git config --global https.proxy http://127.0.0.1:7892
```

**这套可复用的排查顺序（背下来）**：

| 顺序 | 命令 | 作用 |
|---|---|---|
| 1 | `git config --show-origin --list \| findstr /i proxy` | 看 Git 被指向了哪个代理、配置写在哪个文件里 |
| 2 | `netstat -ano \| findstr :<端口>` | 看这个端口有没有 `LISTENING`（注意：别只用 `findstr "127.0.0.1"` 过滤，否则会漏掉绑定在 `0.0.0.0` 上的监听） |
| 3 | `tasklist /FI "PID eq <PID>"` | 查出监听进程到底是谁家的（本次就是靠它认出 `BoostNetCore.exe`） |
| 4 | `curl.exe -x http://127.0.0.1:<端口> -I https://github.com --max-time 10` | 绕过 Git 直接测这个代理通道通不通，返回 200 才算通 |
| 5 | `git ls-remote origin HEAD` | 只读轻量测试，打印出 commit hash 说明 Git 网络层通了 |

> **重要认知**：浏览器能上 GitHub ≠ Git 能上。浏览器走 Windows 系统代理，Git 只认 `http.proxy` / 环境变量 `HTTP_PROXY` / `HTTPS_PROXY`（或代理客户端开 TUN 模式接管全局）。
> **换代理软件必查端口**，并把 Git 的代理同步改过来。不要用 `http.sslVerify false` 或调 `http.postBuffer` 去绕网络连接错误。

### 坑 2：CI `启动 mock` 那步报 `Process completed with exit code 7`

**退出码 7 是谁的**：curl 的连接失败退出码就是 **7**（端口没通）。这里失败的是探测 `127.0.0.1:8000` 的 curl。

**完整根因链**：
1. GitHub Actions 的 `run` 在 Linux 上默认不是普通 `bash`，而是 **`bash -e {0}`**。
2. `-e`（errexit）规则：**任何一条命令返回非零退出码，立即中止整个脚本**，后面一行都不再执行。
3. 后台 mock 刚发启动指令、Python 还没绑定 8000 端口时，循环第 1 次 curl 就跑出去 → 连不上返回 7。
4. `code=$(curl ...)` 整条赋值的退出码 = curl 的退出码 = **7**。
5. `bash -e` 当场杀死脚本——后面的 `if` 判断、`sleep 0.5`、第 2~20 次重试**一行都没执行**。

**修复**：curl 末尾加 `|| true`：

```yaml
            code=$(curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/status/200 || true)
```

- `A || B` 语义：A 成功则不管 B；A 失败则执行 B。`true` 永远返回退出码 0。
- 加完后：curl 失败（7）→ `true`（0）→ 整条赋值退出码变成 **0**，`-e` 放行 → `code` 为 `000` ≠ `200` → `sleep 0.5` 继续下一轮。
- 真正启动失败不会漏：20 次 × 0.5s = 10s 都没拿到 200，循环结束后照样执行 `tail` 日志 + `exit 1`。

**教学反思（实测差异记录）**：备课时在沙箱用普通 `bash`（不带 `-e`）跑通了脚本，没模拟到 GitHub runner 默认 `bash -e` 的规则，导致这条没提前拦住。复现时用 `bash -e -c '...'` 精确重现了 exit 7，加上 `|| true` 后在 `bash -e` 下第 2 次探测拿到 HTTP 200、退出码 0。**以后验证 CI 脚本，模拟环境参数要和 runner 一致（至少 `bash -e`）。**

**1 分钟亲测实验（Windows Git Bash 可跑）**：

```bash
curl -s http://127.0.0.1:9999/status/200; echo "不加 true 的退出码=$?"
curl -s http://127.0.0.1:9999/status/200 || true; echo "加了 true 的退出码=$?"
bash -e -c 'code=$(curl -s http://127.0.0.1:9999/status/200); echo "这行打印不出来——已被 -e 杀掉"'
bash -e -c 'code=$(curl -s http://127.0.0.1:9999/status/200 || true); echo "加了 || true 后 code=$code，循环继续"'
```

（9999 端口无人监听，curl 必返回 7。）

### 坑 3：本地 commit 了，Actions 却没重新跑

- 现象：本地提交了修复，Actions 列表却没有新运行。
- 查远端：`git ls-remote` 发现远端 `main` 还停在旧 hash，新代码根本没推上去。
- 根因：Actions 的触发条件是 **`push` 到 GitHub 的 `main` 分支**，不是本地 `git commit`。在 VSCode 里只点"提交"按钮只是本地 commit，要点"**同步更改 / Sync Changes**"或终端 `git push`。
- 验证铁律：远端没收到提交，流水线不可能跑。判断推没推上去最硬的办法是 `git ls-remote origin refs/heads/main` 对比本地 `git log -1` 的 hash，以及看 push 输出是否有 `旧hash..新hash  main -> main`。

---

## 六、遗留事项（不阻塞当前全绿）

| 项 | 现状 | 计划 |
|---|---|---|
| Node 20 deprecated warning | `checkout@v4`、`setup-python@v5` 触发警告，不影响通过 | 后续统一升 `checkout@v5`、`setup-python@v7` |
| 本地 Python 3.9.13 与 CI 3.12 错位 | 导致两边 passed/skipped 差 1（属预期） | 找时间把本地升到 3.12 对齐 |
| `mock_server.py` 用了 `import cgi` | Python 3.12 只抛 DeprecationWarning，能用；**3.13 将正式删除 `cgi`** | 将来升级 3.13+ 时换 multipart 解析方式，3.12 下不动 |
| BoostNet 端口是否长期固定为 7892 | 已按当前 7892 写入 Git 全局配置 | 若以后换端口或关代理，记得同步改/清 `http.proxy` |

---

## 七、下一步排期提醒

CI 三课计划：**Day47（自动跑 pytest 骨架）✅ → Day48（mock 进 CI）✅ → Day49（报告归档 / 失败可见性）**。

按之前对齐的排期铁律：**CI 接入这 3 天走完后，不再无限加码框架层，接着插入 Linux 2 周 → SQL 2 周 → 性能 2 周**。所以 Day49 是 CI 阶段收官课，之后就轮到 Linux 补空白域了。

---

## 八、收工清单

| 项 | 状态 |
|---|---|
| `ci.yml` 首次加入后台 mock + 轮询 + 清理 | ✅ 提交 `4390c04` |
| Git 全局代理改为 `http://127.0.0.1:7892` | ✅ 本机配置已生效，`git ls-remote` 验证通过 |
| `curl` 探测加 `\|\| true` 修复 `bash -e` 中断 | ✅ 提交 `a84ecf1` |
| GitHub Actions 全绿 | ✅ run #6 `day48fix...` Status: Success，job 12s，总 18s |
| CI pytest 基线确认 | ✅ `87 passed, 1 skipped, 11 xfailed`（99 items） |

**今天一句话总结：**

> 把服务搬进 CI，难的不是启动命令，而是承认"机器不会等你"：端口没好要先探测，探测失败不能被 `-e` 当场拔电源，进程退场要把管道松干净。
