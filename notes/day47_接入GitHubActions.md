# Day47 学习笔记：接入 GitHub Actions（CI 第一课）

> 日期：2026-12-15（周二晚）
> 计划阶段：18个月测开计划 · 阶段1 筑基期 · 第 9 周第 2 天
> 范围：GitHub Actions 流水线打通（拉代码 → 装环境 → flake8 → pytest）
> 结果：五步链路自动跑通；pytest 因 runner 上没有 mock 服务退出 1（预期内，Day48 解决）

---

## 一、今天做了什么

不写新用例，第一次让 GitHub 在每次 push 后自动执行检查。分两段搭骨架，三轮运行排障。

| 段 | 内容 | 结果 |
|---|---|---|
| A | 建 `requirements.txt`，锁定本地已跑通的依赖版本 | 依赖清单入库，CI 可一键装环境 |
| B | 建 `.github/workflows/ci.yml`，定义五步流水线 | push 自动触发，runner 上完整跑一遍 |
| 排障 #1 | 安装 Python 3.9 失败 | 3.9 被新镜像移除 → 改 3.12 |
| 排障 #2 | pytest 收集中断（exit 2） | day23 顶层演示请求 → 包进函数 |
| 排障 #3 | pytest 用例失败（exit 1） | 缺 mock 服务，预期内，留 Day48 |

**今天的核心认知**：本地常驻一个 mock，掩盖了"顶层代码在收集阶段发请求"的问题；CI 是一台干净虚拟机，没有这个掩护，本地被掩盖的问题会被一一照出来。

---

## 二、CI 基础概念（第一次接触必须分清）

### 2.1 四个层级

| 概念 | 是什么 | 本仓库对应 |
|---|---|---|
| **workflow** | 一个 `.yml` 文件 = 一套自动化流程 | `.github/workflows/ci.yml`，`name: CI` |
| **job** | workflow 里的一个任务，跑在一台机器上 | 今天只有 1 个：`check` |
| **step** | job 里的一步，要么 `uses`（用现成动作），要么 `run`（跑命令） | 拉代码 / 装 Python / 装依赖 / flake8 / pytest |
| **runner** | 真正执行的机器，GitHub 提供的干净虚拟机 | `ubuntu-latest`，每次全新、跑完即丢弃 |

### 2.2 触发条件

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

- `push`：往 `main` 推代码就跑
- `pull_request`：给 `main` 提 PR 就跑
- 也可以加 `workflow_dispatch`（在页面上手动点一下才跑），今天没用

### 2.3 为什么本地写死绝对路径、CI 不写死

| 场景 | 解释器从哪来 | 写法 |
|---|---|---|
| 本地 Windows | 机器上有两个 Python（Anaconda + 3.9.13），必须指定全路径 | `C:/Users/lenovo/.../Python39/python.exe` |
| CI Ubuntu | runner 上只有一个 Python，`python` 就是它 | `python -m pytest`，不写路径 |

**结论：路径不要写进代码，让环境自己给。** 本地写死是因为本机有歧义，CI 没有歧义，写死反而会指向不存在的路径。

### 2.4 pytest 退出码语义（今天固化）

排查 CI 红，先看退出码定位层级，再往下查：

| 退出码 | 含义 | 本次对应 |
|---|---|---|
| 0 | 全部通过 | — |
| 1 | 有用例失败（failed / error） | 运行 #3 就是这个 |
| 2 | **收集错误**：import 阶段就崩，没开始跑用例 | 运行 #2 就是这个 |
| 5 | 没收集到任何用例 | — |

> **分界口诀**：2 是"没跑起来"，1 是"跑起来了但没过"。

---

## 三、workflow 文件逐行拆解

### 3.1 `requirements.txt`（仓库根）

```
requests==2.32.5
pytest==8.4.2
pytest-html==4.2.0
flake8
```

- 前三个锁死版本：本地跑通的就是这三个，CI 装同样版本，避免"本地过、CI 挂"
- `flake8` 不锁版本：它是检查工具不是被测对象，跟着最新走能提前发现新问题
- `pytest-metadata` 是 pytest-html 的依赖，会被自动装上，不用单列

### 3.2 `.github/workflows/ci.yml`（最终版）

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: 拉取代码
        uses: actions/checkout@v4

      - name: 安装 Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: 安装依赖
        run: pip install -r requirements.txt

      - name: 静态检查 flake8
        run: |
          python -m flake8 --select=F \
            --per-file-ignores="tests/day21_homework.py:F841" \
            tests support clients conftest.py api_client.py

      - name: 回归测试
        run: python -m pytest tests -q
```

### 3.3 不显然的几个语法点

| 写法 | 说明 |
|---|---|
| `uses: actions/checkout@v4` | 用官方现成动作，`@v4` 是版本标签 |
| `runs-on: ubuntu-latest` | 跑在哪种 runner 上；`latest` 会随官方镜像升级漂移（今天 #1 的坑就来自这） |
| `python-version: "3.12"` | 带引号：YAML 里裸写 `3.12` 会被解析成浮点数，带引号才是文本 |
| `run: |` | 竖线表示下面几行是一条多行 shell 脚本 |
| 行尾 `\` | shell 的续行符，和 YAML 的 `\|` 是两套语法，别混 |
| `--per-file-ignores="文件:F841"` | 精确豁免某文件的某条规则，别处照收（Day46 留下的有意保留项） |

### 3.4 目录层级是硬要求

`.github/workflows/ci.yml` 是**两级目录**，`.github` 下面再套 `workflows`。少一层，GitHub 完全看不见这个文件，Actions 页面就是空的。

---

## 四、三轮运行排障记录

### 运行 #1：安装 Python 3.9 失败（exit 后三步全 skipped）

**Annotations 报错：**

> The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

**step 结论：**

| # | Step | 结论 |
|---|---|---|
| 1 | Set up job | ✅ success |
| 2 | 拉取代码 | ✅ success |
| 3 | 安装 Python 3.9 | ❌ failure |
| 4 | 安装依赖 | ⏭ skipped |
| 5 | 静态检查 flake8 | ⏭ skipped |
| 6 | 回归测试 | ⏭ skipped |

**根因：**

1. `runs-on: ubuntu-latest` 现在指向的镜像已经是 **Ubuntu 26.04**
2. Python 3.9 官方在 2025-10 已 **EOL（停止支持）**，新镜像的 Python 清单里不再提供 3.9 x64
3. `setup-python` 找不到 3.9，直接退出失败；后续 step 被自动跳过

**修法：** `python-version: "3.9"` 改成 `"3.12"`，`name` 里的 3.9 同步改成 3.12（日志名要和实际版本一致，否则以后排查被误导）。

**为什么选 3.12：**
- 本地代码全量 `compileall` 编译通过，没有 3.9 专属写法
- requests / pytest / pytest-html 都支持 3.12
- 3.12 是当前长期稳定版，新镜像必然带

**代价（一笔欠账，记下来）：** 本地仍是 3.9.13，CI 变 3.12，两边版本错位。当前代码跨版本无碍，但以后要找时间把本地 Python 升到 3.12 对齐。

**同屏的 warning（本轮不动）：**

> Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-python@v5.

这是弃用警告，**不导致失败**。按"一次只改一个变量"的原则，等主流程变绿后再统一升 action 版本。

### 运行 #2：pytest 收集中断（exit code 2）

**Annotations 报错：**

> Process completed with exit code 2.

**根因：** `tests/day23_homework.py` 的**模块顶层**写了三段演示代码：

| 行 | 顶层代码 | 收集阶段动作 |
|---|---|---|
| L6-8 | `resp1 = requests.post(.../login)` | 发登录请求 |
| L10-12 | `resp2 = requests.post(.../login)` | 再发一次登录请求 |
| L17-19 | `client = ApiClient(...)` + `client.get_user()` | 构造客户端并发请求 |

pytest **收集 = import 文件 = 立刻执行顶层代码**。本地 mock 常驻 8000，顶层请求能通，问题一直被掩盖；CI 是干净 Ubuntu，没有 mock，顶层一执行就 `ConnectionError: 127.0.0.1:8000`，收集中断，退出 2。

**沙箱复现（无 mock）：**

```
95 tests collected, 1 error in 0.22s
pytest exit: 2
```

**修法：** 把三段演示代码包进两个**不以 `test_` 开头**的普通函数：

```python
def demo_token_repeat():
    resp1 = requests.post("http://127.0.0.1:8000/login", ...)
    resp2 = requests.post("http://127.0.0.1:8000/login", ...)

def demo_api_client():
    client = ApiClient("http://127.0.0.1:8000")
    client.get_user()
```

- `demo_*` 不被 pytest 当用例收集，函数体里的请求只有被手动调用时才执行
- 顶层只留：`import`、`users.json` 数据加载、两个真正的用例

**验证结果：**

| 检查 | 结果 |
|---|---|
| `pytest tests --collect-only` | 退出 0，**99 collected**（与本地基线 99 items 一致） |
| flake8 `--select=F` | 退出 0 |
| `demo_*` 是否被误当用例 | 没有，未进入收集项 |

### 运行 #3：用例失败（exit code 1，预期内）

**Annotations 报错：**

> Process completed with exit code 1.

**沙箱无 mock 复跑全量：**

```
57 failed, 26 passed, 1 skipped, 11 xfailed, 4 errors in 5.03s
pytest exit: 1
```

**数字拆解（总数 99，和本地基线一致）：**

| 类别 | 数量 | 说明 |
|---|---|---|
| 26 passed | 不碰网络的纯本地逻辑用例 | 没有 mock 也能过 |
| 11 xfailed | 历史预期失败用例 | 和本地基线一致，不变 |
| 57 failed + 4 errors | 全部 `ConnectionError` 连 8000 | 缺 mock 导致，不是代码问题 |

**这就是 Day47 的终点状态**：CI 链路本身是通的，唯一缺的是被测服务没在 runner 上启动。接 mock 进 CI 是 Day48 的内容。

---

## 五、关键机制复习

### 5.1 收集阶段不该有副作用

pytest 收集文件时会 import 它，顶层语句立刻执行。所以：

- **顶层**：import、常量、数据加载、fixture 定义、test 函数定义
- **函数体内**：任何发请求、读写文件、打印演示结果的代码

判断标准：打开文件扫一眼，顶层除了定义和加载，不该出现"会产生外部影响"的语句。

### 5.2 skipped 是被连累，不是"跑过没测"

Actions 的 job 内 step 默认串行。某一步退出码非 0，整个 job 立刻判失败，后面 step 标记 `skipped`，**压根没执行**。看 CI 结果时，从上往下找**第一个** `failure`，它后面的 `skipped` 都是被连累的，不用逐个看。

### 5.3 本地环境会掩盖问题，CI 会照出来

本地长期常驻 mock、固定解释器、已有 logs 目录，这些"一直存在的东西"让顶层请求、缺目录、路径歧义都不会报错。CI 每次是全新机器，没有这些掩护，凡是依赖本地环境而没写进仓库的问题，都会在 CI 暴露。

### 5.4 排查顺序

1. 先看退出码：2 查收集阶段（import/语法/顶层副作用），1 查用例执行（服务/断言/数据）
2. 再从上往下找第一个 failure step
3. 失败 step 日志展开到红底/红字最后几行
4. 本地复现同样环境（沙箱/干净目录），不要凭猜改

---

## 六、踩坑记录

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | Actions 页面找不到入口 | 停在 Code 标签 | 顶部导航 Code 旁边的 **Actions** 标签 |
| 2 | 点开 run 看不到日志全文 | 未登录 | 右上角 Sign in，用推送代码的账号登录 |
| 3 | `fatal: unable to access ... TLS connect error: unexpected eof while reading` | 本地到 GitHub 的 TLS 被中途掐断（代理/防火墙/抖动），服务端正常 | 先重试；查 `git config --get http.proxy`；换命令行 push 对比；必要时切热点 |
| 4 | 改了 Python 版本漏改 step 名 | 只改了 `python-version` | `name` 同步改，避免日志名与实际版本不符 |
| 5 | 3.9 在新镜像报 not found | 3.9 EOL + Ubuntu 26.04 移除 | 升到 3.12；不固定旧镜像拖延 |
| 6 | 收集阶段整体归零（exit 2） | 顶层演示请求在 import 时执行 | 包进非 `test_` 函数，顶层只留定义 |
| 7 | GitHub API 限流、job 页面日志异步加载 | 未鉴权 + 前端渲染 | step 结论从页面 job 行的图标/名称看；明细靠本地复跑 |

> 注：`TLS unexpected eof while reading` 不是仓库问题，也不要用 `http.sslVerify false` 或调大 `http.postBuffer` 去绕——那是关掉证书校验，治标不治本。

---

## 七、遗留事项与 Day48 预告

### 7.1 今天遗留（不阻塞主流程）

| 项 | 说明 | 计划 |
|---|---|---|
| Node 20 deprecated warning | checkout@v4 / setup-python@v5 旧版 | 主流程变绿后统一升新版（checkout@v5、setup-python@v7） |
| 本地 Python 3.9.13 与 CI 3.12 错位 | 版本不一致 | 找时间把本地升到 3.12 对齐 |
| day23 思考题原文 | 演示代码移函数时精简了 print | 原文在 Day23 笔记与 git 历史里，不影响功能 |

### 7.2 Day48：把 mock 接进 CI

要解决"runner 上没有 8000 端口服务"，标准三步：

1. **后台起服务**：pytest 之前用后台进程启动 `python mock_server.py`
2. **等就绪**：轮询 `/status/200`，端口通了再跑用例，避免服务还没起就发请求
3. **跑完清理**：用例结束后杀掉后台进程，不留垃圾

已确认不用改的点：`mock_server.py` 写死 `127.0.0.1:8000` 在 CI 里反而能用——服务和用例跑在同一台 runner，地址天然一致。

---

## 八、收工清单

| 项 | 状态 |
|---|---|
| `requirements.txt` 入库 | ✅ 提交 `8beffe0` |
| `.github/workflows/ci.yml` 入库（首版 3.9） | ✅ 提交 `8beffe0` |
| CI Python 3.9 → 3.12（解决 Ubuntu 26.04 移除 3.9） | ✅ 提交 `d7ac0f4` |
| day23 演示代码移入 `demo_*` 函数（解决收集中断 exit 2） | ✅ 提交 `346d748` |
| flake8 step 绿 | ✅ 能走到 pytest 执行即证明通过 |
| 五步链路自动跑通 | ✅ 拉代码 → 装环境 → 装依赖 → flake8 → pytest |
| pytest 缺 mock 退出 1 | ✅ 预期内，留 Day48 |

**今天一句话总结：**

> CI 不是另一个测试环境，而是一面镜子——它把你本地"一直存在所以从没注意"的东西照出来。写 CI 练的不是 YAML 语法，是让代码摆脱对本地环境的隐性依赖。
