# testopen-study

手工测试转测试开发的逐日学习仓库。每天推进一组可运行的用例，或一个练习。

当前进度：第 46 个学习单元（框架分层阶段收尾）。

---

## 环境

| 项 | 值 |
|---|---|
| Python | 3.9.13 |
| 解释器 | `C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe` |
| 依赖 | requests · pytest · pytest-html · pytest-metadata |

安装依赖：

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -m pip install requests pytest pytest-html
```

> **不要使用裸 `pytest`。**
> 本机 PATH 里有一个 Anaconda 的 `pytest.exe`，它会用自己的 site-packages 和旧版 iniconfig 去读 `pytest.ini`，遇到中文注释就抛 `UnicodeDecodeError: 'gbk' codec can't decode byte`。
> 一律写成完整解释器路径 + `-m pytest`。`-m` 的作用是让**当前这个解释器**去找 pytest 模块，绕开 `pytest.exe` 的路径选择。

---

## 目录结构

```
testopen-study/
├── pytest.ini              pytest 配置：testpaths / pythonpath / markers / 日志
├── conftest.py             只做装配，用 pytest_plugins 挂三个插件
├── api_client.py           对外薄壳（ApiClient = TestApi），内部实现已迁到 clients/
├── mock_server.py          本地 mock 服务，监听 127.0.0.1:8000
├── run_tests.bat           一键跑全量并生成 HTML 报告
├── README.md
│
├── support/                框架装配层（都被 pytest_plugins 加载）
│   ├── paths.py            所有绝对路径的唯一出处
│   ├── env_config.py       --env 参数 + env_name / base_url
│   ├── api_fixtures.py     client / check_client / make_token
│   └── reporting.py        失败落盘 + 报告内嵌 + 终端汇总
│
├── clients/                客户端分层
│   ├── http_session.py     传输层：连接、超时、日志、last_exchange
│   └── test_api.py         业务层：login / get_user / get_order / get_vip / echo
│
├── config/
│   └── env.json            环境地址映射：{"test": ..., "pre": ...}
│
├── data/                   用例数据（users.json / cases.json / login_cases.json / downloaded.txt）
├── tests/                  全部用例（17 个文件，99 个 item）
├── docs/answers/           每日练习与复盘作答，pytest 不扫描
│
├── notes/                  每日学习笔记
├── logs/                   运行日志（自动生成，不入库；.gitkeep 占位）
```

根目录下另有一批 `day01_variable.py` ~ `day27_echo_test.py` 的早期练习脚本，属于历史遗留（`testpaths` 限定为 `tests`，因此 pytest 不会扫描它们），尚未整理。

---

## 快速开始

### 第 1 步：启动 mock 服务

**单开一个命令行窗口**，这个窗口在跑测试期间不要关：

```cmd
cd /d D:\Desktop\my_python\learn\testopen-study
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" mock_server.py
```

看到监听 `8000` 端口的提示即为成功。

> **每次修改 mock_server.py 后必须 Ctrl+C 停掉再重启。**
> mock 把 `LATEST_TOKEN` 和 `/flaky` 调用计数放在进程内存里，不重启就会继续用旧 token，导致接口一律 401。

### 第 2 步：跑全量

**另开一个窗口**：

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -m pytest tests -q
```

预期输出最后一行：

```
86 passed, 2 skipped, 11 xfailed in ~3s
```

- `2 skipped` 是当前未实现的用例占位
- `11 xfailed` 是有意挂起的历史用例（`@pytest.mark.xfail(strict=False, reason=...)`），保留供日后复习

### 第 3 步：生成 HTML 报告

```cmd
run_tests.bat
```

脚本会自动生成 `report_<env>_<时间戳>.html` 并打开。

---

## 常用命令

| 目的 | 命令 |
|---|---|
| 跑全量 | `<py> -m pytest tests -q` |
| 只跑冒烟 | `<py> -m pytest tests -m smoke -v` |
| 跑单个文件 | `<py> -m pytest tests/day37_homework.py -v` |
| 只收集不执行 | `<py> -m pytest tests --co -q` |
| 失败时看完整输出 | 加 `-s`（关闭输出捕获） |
| 失败时看短轨迹 | 加 `--tb=short` |
| 一键出报告 | `run_tests.bat` |
| 跑预发环境 | `run_tests.bat pre` |

把 `<py>` 替换为上面的完整解释器路径。

---

## 环境切换

`--env test`（默认）或 `--env pre`。地址来自 `config/env.json`：

```json
{"test": "http://127.0.0.1:8000", "pre": "http://pre.api.example.com"}
```

用例里通过 `base_url` fixture 取地址，**不要在用例里写死域名**。

> `pre` 是占位地址（假域名），实际不可达。两种入口行为不同：
>
> - `run_tests.bat pre` —— 脚本内只跑 `tests\day37_homework.py`，预期 `2 passed, 1 skipped`
> - 手动 `pytest tests --env pre` —— 全量跑，接口类用例会大面积失败，这是预期行为，不是 bug
---

## 运行产物（均不入库）

| 位置 | 内容 |
|---|---|
| `report_*.html` | HTML 报告，可重新生成 |
| `artifacts/*.json` | 失败现场：URL、请求头、请求体、响应码、响应体、耗时 |
| `logs/run.log` | 运行日志，含每次请求的 method / path / status / cost |

这三个位置已加入 `.gitignore` 并从 Git 索引中摘除。本地文件照常生成，只是不再提交。

---

## 常见问题

**Q1：`UnicodeDecodeError: 'gbk' codec can't decode byte`**
走错解释器了。看 trace 第一行，如果是 `d:\anaconda3\Scripts\pytest-script.py`，说明用的是 PATH 里的 Anaconda。改用完整路径 + `-m pytest`。

**Q2：`collected 0 items`**
两种可能：
- 给目录时，pytest 会用 `python_files` 过滤文件名；给文件时不过滤。`tests/` 里的文件必须匹配 `test_*.py` / `*_test.py` / `day*_homework.py` 三者之一。
- 如果给了显式路径却仍 0 items，检查路径是否拼错（例如 `test` 少了 `s`）。

**Q3：`ERROR: file or directory not found: xxx` 然后整场中止**
pytest 在收集阶段遇到不存在的路径会**直接放弃整场**，而不是跳过。看到这条要检查传进去的路径列表。

**Q4：接口全返回 401**
mock 服务没重启，内存里的 `LATEST_TOKEN` 还是旧的。Ctrl+C 重启即可。

**Q5：`log_file` 报目录不存在**
`logs/` 必须预先存在。仓库里用 `logs/.gitkeep` 占位。如果 `logs/` 被删干净，手动 `mkdir logs` 一次。

**Q6：`PytestUnknownMarkWarning`**
markers 没在 `pytest.ini` 的 `markers` 段登记。当前已登记 `smoke` 和 `full`。新增 marker 时必须同步登记。

**Q7：`INTERNALERROR` 而不是用例失败**
说明是 pytest 钩子（hook）里的异常，不是用例的断言失败。用例失败有 `TestReport` 承载，钩子异常没有容器接，只能冒到 session 层。优先排查 `support/reporting.py`。

**Q8：`-q` 好像不起作用**
`pytest.ini` 里有 `addopts = -v`，命令行 `-q` 与之相互抵消。要安静用 `-qq`。

**Q9：改了 `support/api_fixtures.py` 里的 fixture，但没生效**
检查是否有同名 fixture 定义在更高层级（根 `conftest.py` > 插件）。同名时高层级静默覆盖，不报错。

---

## 验收标准

任何人照这份 README 操作，在未安装额外依赖的 Python 3.9 环境上，应该得到：

```
86 passed, 2 skipped, 11 xfailed
```