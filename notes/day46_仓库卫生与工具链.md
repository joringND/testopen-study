# Day46 学习笔记：仓库卫生日（tests 分流 + README + flake8）

> 日期：2026-11-30 起 · 跨至 12-07 收尾（忙期分段执行）
> 计划阶段：18个月测开计划 · 阶段1 筑基期 · 第 9 周第 1 天
> 范围：`tests/` 分流、README 补齐、flake8 静态检查
> 结果：`tests/` 28 → 17 个文件；`flake8 --select=F` 16 → 1 条；pytest 恒为 `86 passed, 2 skipped, 11 xfailed`

---

## 一、今天做了什么

不写新功能，只还历史欠账。分三段执行，每段独立可验收。

| 段 | 内容 | 动作量 | 结果 |
|---|---|---|---|
| A | 把 11 个纯 print 脚本移出 `tests/` | 搬 11 个文件 + 改名 | `tests/` 28 → 17；`docs/answers/` 12 个；item 数不变 |
| B | 补 `README.md`（原来只有 1 行标题） | 写 190 行 + 修正 3 处假信息 | 所有路径 `dir` 验证存在 |
| C | `flake8 --select=F` 清理 | 16 条 → 1 条 | 顺带修掉 2 处**从未执行过的幽灵用例** |

三段的价值不在“变干净”，而在于**把“可重复执行”这件事写进了仓库**：README 让任何人都能跑出同样的 86 passed，flake8 让同类问题以后能在本地一眼发现。

---

## 二、CMD 命令手册（今天实际用到的）

Windows cmd 的命令和 Git Bash 差别很大，以下全部是 cmd 写法。PowerShell 里部分命令要加 `&`。

### 2.1 浏览与计数

| 命令 | 用途 | 输出怎么读 |
|---|---|---|
| `dir /b tests\*.py` | 只列文件名（`/b` = bare，去掉表头、大小、日期） | 一行一个文件名，便于肉眼数 |
| `dir /b tests\*.py \| find /c ".py"` | 数文件个数 | 输出一个数字。`/c` = count |
| `type README.md` | 打印整个文件内容 | 中文可能乱码，见 2.3 |
| `type tests\day40_homework.py` | 看单个文件到底是什么内容 | 判断它是练习还是用例 |
| `dir support\paths.py clients\test_api.py` | 一次验证多个路径是否存在 | 存在则列出信息；不存在报“找不到” |
| `dir /b docs\answers` | 确认搬移后的落地结果 | 应看到 12 个文件 |

**要点**：`dir /b` 是最常用的“盘点”工具。想快速知道一个目录里有什么，不要打开资源管理器，直接 `dir /b`。

### 2.2 批量文件操作

**建目录**

```cmd
mkdir docs\answers
```

目录已存在时会报“子目录或文件已存在”，无害，忽略即可。

**批量移动 + 改名（一条命令完成）**

```cmd
for %f in (day01 day02 day03 day04 day08 day09 day10 day29 day31 day40 day41) do move tests\%f_homework.py docs\answers\%f_practice.py
```

拆解：

| 部分 | 含义 |
|---|---|
| `for %f in (...)` | 对括号里每个词循环，当前值存进 `%f` |
| `tests\%f_homework.py` | 源路径，`%f` 被逐个替换 |
| `docs\answers\%f_practice.py` | 目标路径，**同时改了名** |
| `do move A B` | 对每一组执行移动 |

**关键设计**：移动和改名写在一条命令里。如果先 `move` 再 `ren`，中间会存在一瞬间 `docs\answers\day01_homework.py`，这个文件名仍然匹配 `python_files` 里的 `day*_homework.py`，万一此时跑 pytest 会被扫进去。

> **cmd 与 bat 的差别**：交互式命令行用 `%f`，写进 `.bat` 文件必须写 `%%f`。写成 `%f` 会被当成变量替换，报错。

**`move` 和 `copy` 的区别**：`move` 移动（源消失），`copy` 复制（源保留）。整理仓库用 `move`，因为不希望同一份内容存在两处。

**`ren` 一次只能改一个**，不能用通配符批量改。要批量改必须套 `for`。

### 2.3 查找与匹配：findstr（今天踩了三次坑）

这是今天最值得记住的一节。`findstr` 不是 `grep`，它的语法有一套自己的规矩。

#### 坑 1：空格是 OR，不是“连续字符串”

```cmd
findstr /n "def test_login_cases" tests\day23_homework.py
```

这条**不是**搜「`def test_login_cases` 这个完整串」，而是搜「含 `def` **或** 含 `test_login_cases` 的行」。

实测结果：

```
22:def test_get_user_with_client(client)      ← 因为含 def 被命中
39:def test_login_cases(client, case)         ← 真正目标
```

看到第 22 行会误以为“没删干净”，实际那行只是因为含 `def`。

**要精确整串匹配，用 `/c:`**：

```cmd
findstr /n /c:"def test_login_cases" tests\day23_homework.py
```

`/c` 表示 “literal search string”，把引号里全部内容当成一个整体。

#### 坑 2：不加 `/r` 时 `^` 和 `\|` 是普通字符

```cmd
findstr /n "^import\|^from" tests\day23_homework.py
```

**没有任何输出**。因为不加 `/r` 时，`^` 和 `\|` 被当作字面字符去搜索 `^import\|^from` 这个字符串，当然找不到。

**正确写法（正则模式用空格分隔多个模式）**：

```cmd
findstr /n /r "^import ^from" tests\day23_homework.py
```

输出：

```
3:import requests
4:import json
5:import pytest
17:from api_client import ApiClient
```

**最省事的写法（不用 `/r` 也能用）**：

```cmd
findstr /n "import from" tests\day23_homework.py
```

空格 = OR，搜含 `import` 或 `from` 的行，效果一样，还不用记 `/r`。**日常查 import 用这条就够了。**

#### findstr 用法速查表

| 写法 | 含义 | 典型场景 |
|---|---|---|
| `findstr /n "abc"` | 搜含 `abc` 的行，带行号 | 查某个名字在哪 |
| `findstr /n "a b"` | 搜含 `a` **或** 含 `b` 的行 | 一次查多个关键词 |
| `findstr /n /r "^import ^from"` | `^` 为行首锚点 | 查“以 import/from 开头”的行 |
| `findstr /n /c:"def foo"` | 精确整串 | 查函数是否重复定义 |
| `findstr /i "def"` | 忽略大小写 | 不区分大小写查找 |
| `findstr /s /n "token" *.py` | 递归所有子目录 | 全仓搜索（遇到中文 GBK 文件可能报“写入错误”） |

**与 grep 的根本差别**：grep 天然支持正则和 `|`，findstr 默认是**朴素子串搜索**，正则要加 `/r`。写命令前先想清楚“这里是当字面还是当正则”。

### 2.4 Python 单行命令（`-c`）

不用写脚本文件，直接在命令行跑一段 Python。今天用了三种。

**① 打印文件开头若干字符**

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -c "print(open(r'tests/day23_homework.py', encoding='utf-8').read()[:500])"
```

| 部分 | 说明 |
|---|---|
| `r'...'` | 路径前加 `r` = 原始字符串，反斜杠不当转义符 |
| `encoding='utf-8'` | 必须显式写，Windows 默认 GBK 会崩 |
| `.read()[:500]` | 读全文后切前 500 字符 |

**② 按行号打印某几行**

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -c "ls=open(r'tests/day23_homework.py',encoding='utf-8').readlines();[print(i,l.rstrip()) for i,l in enumerate(ls[19:50],20)]"
```

拆解：

| 表达式 | 含义 |
|---|---|
| `readlines()` | 按行读成列表，每行含换行符 |
| `ls[19:50]` | 第 20 行到第 50 行（列表下标从 0 开始，所以 19 = 第 20 行） |
| `enumerate(..., 20)` | 从 20 开始编号，让打印的行号与文件真实行号一致 |
| `l.rstrip()` | 去掉行尾换行和空格 |

**为什么用 `enumerate(x, start)` 而不是手动加**：保证打印出来的行号就是编辑器里的行号，避免“我这里看到第 26 行你那里说第 27 行”的错位。

**③ 按行号精确删除（脚本改文件）**

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -c "p=r'tests/day23_homework.py';ls=open(p,encoding='utf-8',newline='').readlines();print('=== 即将删除 26-33 ===');[print(i,repr(l.rstrip())) for i,l in enumerate(ls[25:33],26)];open(p,'w',encoding='utf-8',newline='').writelines(ls[:25]+ls[33:]);print('=== 完成, 行数',len(ls),'->',len(ls)-8)"
```

核心逻辑：

```python
ls[:25] + ls[33:]     # 保留前 25 行（第1-25行） + 第 34 行往后 → 跳过 26-33
```

| 参数 | 为什么必须 |
|---|---|
| `newline=''`（读和写都要） | 不做换行符转换。Windows 文件是 `\r\n`，不加这个写入时会变成 `\r\r\n` |
| 先 `print` 再写 | 让操作者看到即将删除的内容，删错能及时发现 |
| 用 `repr()` | 把隐藏字符（`\r`、尾空格）显出来 |

**为什么用脚本而不是手动删**：今天同一个文件手动删了两次都没生效（没保存 / 改错副本）。**脚本直接读写磁盘，绕开编辑器状态**。这是最可靠的一类操作。

**风险控制**：改之前文件在 Git 里，删错了一条命令回滚：

```cmd
git checkout tests/day23_homework.py
```

### 2.5 Git 卫生命令（本次最核心的一组）

| 命令 | 用途 | 关键点 |
|---|---|---|
| `git status --short` | 看一眼当前工作区状态 | 输出为空 = 干净。跑完 pytest 后仍为空，说明产物没被跟踪 |
| `git ls-files` | 列出**所有被 Git 跟踪的文件** | 用它查“哪些产物混进了仓库” |
| `git ls-files \| grep -Ei "logs/\|artifacts/\|report"` | 过滤出可疑产物 | Git Bash 里可用；cmd 里没有 grep，改用 `findstr` |
| `git rm --cached <file>` | 从**索引**里摘掉，本地文件保留 | 这是“退出跟踪”标准动作，不会删硬盘文件 |
| `git add -f <file>` | 强制添加被 `.gitignore` 拦下的文件 | 专门用于 `.gitkeep` |
| `git show --name-status <commit>` | 看某次提交改了哪些文件、什么类型 | 行首 `M`=修改 `A`=新增 `D`=删除 `R100`=100%相同改名 |
| `git log --oneline -2` | 看最近两次提交 | 确认推送成功、提交信息是否清晰 |
| `git checkout <file>` | 撤销工作区对某文件的修改 | 改错时的保命命令 |

#### 今天最重要的一条 Git 知识

`.gitignore` **只对从未被跟踪的文件生效**。

一个文件一旦进过 `git add`，它就"已跟踪"，`.gitignore` 对它完全无效。所以：

| 状态 | `.gitignore` 有用吗 | VSCode 面板里 |
|---|---|---|
| 从未 `add` 过（untracked） | ✅ 有，被忽略 | **不显示**，想点也点不到 |
| 曾 `add` 过（tracked） | ❌ 无效 | 照旧显示，带 `+` 可点 |

`logs/run.log` 就是这种状态：`.gitignore` 里明明写了 `logs/`，但它早于 `.gitignore` 入库，所以规则管不到它，每次 `git add .` 都跟着进提交。

**退出跟踪的标准三步**：

```cmd
git rm --cached logs/run.log
type nul > logs\.gitkeep
git add -f logs\.gitkeep
```

| 步骤 | 作用 |
|---|---|
| `rm --cached` | 摘索引，文件还在硬盘上 |
| `type nul > x` | 建 0 字节空文件（cmd 的 touch） |
| `add -f` | 绕开 ignore 强制添加占位文件 |

**为什么需要 `.gitkeep`**：Git **不跟踪空目录**。`logs/` 目录能在仓库里存在，全靠 `run.log` 占位。一摘掉它，别人 clone 下来就没有 `logs/`，一跑 pytest 就报 `log_file` 目录不存在。`.gitkeep` 是约定俗成的占位空文件。

`.gitignore` 里要给它开例外：

```gitignore
logs/*
!logs/.gitkeep
```

先全忽略，再显式放行一个。

**验收判据**（这才是真验收）：

```cmd
python -m pytest tests -q
git status --short
```

跑完测试后 `git status` **必须为空**。因为 `run.log` 肯定被重写了，但它是 untracked 且被忽略，不该出现在状态里。如果还冒出 `M logs/run.log`，说明摘除没生效。

---

## 三、flake8 专题

### 3.1 它是什么

flake8 不是单一工具，它是三个工具的**包装器**，一次调用跑完三套检查：

| 组件 | 职责 | 错误码前缀 |
|---|---|---|
| **pyflakes** | 逻辑问题：没用的 import、未定义的变量、重复定义 | `F` |
| **pycodestyle**（原 pep8） | 排版风格：行太长、空格不对、空行不够 | `E` / `W` |
| **mccabe** | 圈复杂度：函数太复杂 | `C` |

所以看到 `F401` 就知道是 pyflakes 报的，看到 `E501` 就知道是 pycodestyle 报的。

### 3.2 安装与调用

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -m pip install flake8
```

调用（用 `-m` 走当前解释器，和 pytest 同理）：

```cmd
"C:/Users/lenovo/AppData/Local/Programs/Python/Python39/python.exe" -m flake8 --select=F tests support clients conftest.py api_client.py
```

**参数说明**：

| 参数 | 含义 |
|---|---|
| `--select=F` | 只跑 F 系列（pyflakes 逻辑检查），忽略 E/W 风格 |
| `--select=F401` | 只跑 F401 一种，更精细 |
| `--select=F401,F811` | 跑两种，逗号分隔 |
| `--exclude=.git,__pycache__` | 排除目录 |
| `--max-line-length=100` | 放宽行长度（默认 79） |
| `-v` | 显示检查了哪些文件 |

**注意**：不加 `--select` 时，flake8 会把 E/W 全报出来。今天如果直接裸跑，17 个历史用例能刷出几百条 `W291 trailing whitespace`，一下午就没了。所以**第一次上 flake8，必须先用 `--select=F` 限定范围**。

### 3.3 为什么要 `--select=F`

F 和 E/W 是**两种完全不同性质**的问题：

| | F 系列 | E/W 系列 |
|---|---|---|
| 性质 | 真错误（逻辑问题） | 风格偏好 |
| 例子 | 用了未定义变量、同名函数覆盖 | 行尾多一个空格、两个空行变三个 |
| 会不会导致 bug | 会 | 不会 |
| 该不该现在修 | 该，尤其 F821/F811 | 不必，可批量格式化时统一处理 |
| 噪音量 | 少量，逐条可判断 | 历史代码里成百上千 |

所以策略是：**F 系列当错误修（必须），E/W 系列当格式（将来一次性格式化）。**

### 3.4 F 系列代码表（今天遇到的 + 常遇到的）

| 代码 | 含义 | 危险度 | 怎么处理 |
|---|---|---|---|
| `F401` | import 了但没使用 | 低（浪费） | 删掉那行 import |
| `F811` 重定义 import | 同一模块 import 两遍 | 低（浪费） | 删掉重复那份 |
| **`F811` 重定义函数** | 后面同名函数**覆盖**前面的 | **高（用例静默消失）** | **必须判断保留哪个** |
| `F821` | 使用了未定义的名字 | **高（运行即崩）** | 必修，通常是删多了 import |
| `F841` | 局部变量赋值了但没用 | 低 | 通常保留（调试残留） |
| `F402` | import 被循环变量覆盖 | 中 | 改循环变量名 |
| `F403` | 用了 `from x import *` | 中 | 改显式 import |
| `F404` | `from __future__` 不在文件开头 | 中 | 移到最前 |

今天实测分布：

```
F401   8 条
F811   7 条   （其中 2 条是函数重定义 → 真问题）
F841   1 条   （故意保留）
F821   0 条   （最好的情况）
```

### 3.5 F811 重定义函数：今天抓到的真实事故

**机制**：Python 模块里定义两个同名函数，后一个直接覆盖前一个。前一个从此不存在，**没有任何警告**（除非静态检查）。

如果被覆盖的是 `def test_xxx`，那条用例就**从来没被执行过**。

**实测两处**：

| 文件 | 幸存版本 | 被覆盖版本（从未执行） |
|---|---|---|
| `tests/day28_homework.py` | line 76，只 `assert resp.status_code==200` | line 5，带 `assert data["code"] == 0` 的严格版 |
| `tests/day23_homework.py` | line 51，一行断言 | line 35，有中间变量 `resp` 的版本 |

day28 这处最可惜：**严格断言被自己的精简版覆盖了，实际一直在跑弱断言**。

**为什么两周没发现**：因为 `collected 99 items` 这个数字一直是正常的。同名函数只算一个，总数不变，所有指标都显示"健康"。

**修复时的关键判据**：

> 删掉一个 `def test_xxx` 后，**item 数一个都没少** —— 这恰好证明它一直是幽灵。

这个判据比任何日志都可靠。如果删了同名用例后 item 数变少，说明你删的是**幸存的那个**，删错了。

**判断保留哪个**：

| 场景 | 保留策略 |
|---|---|
| 两版功能等价（只是写法不同） | 留更像"最终答案"的那份（通常是后写的那份） |
| 两版断言强度不同 | **留断言更强的**，删弱的 |
| 两版测不同场景 | 这是命名冲突，不是重复，必须改成两个不同名字 |

### 3.6 flake8 的局限（必须知道）

flake8 **只做静态文本分析，不运行代码**。所以：

| 它能发现 | 它不能发现 |
|---|---|
| 未使用的 import | 逻辑错误的断言（`assert 1 == 1`） |
| 未定义的变量名 | 类型不匹配（那需要 mypy） |
| 同名函数覆盖 | 用例语义重复（两条用例测同一件事） |
| 明显的语法问题 | mock 没启动、token 过期 |

**不要误以为"flake8 通过 = 代码没问题"**。它只是把最低级的错误拦在了提交前。

### 3.7 退出码与 CI（Day47 要用）

flake8 的退出码：

| 退出码 | 含义 |
|---|---|
| `0` | 没有发现问题 |
| `1` | 发现了问题 |

这就是 CI 门禁的基础。在 GitHub Actions 里写一行：

```yaml
- run: python -m flake8 --select=F tests support clients conftest.py api_client.py
```

如果有 F 类问题，退出码 1，这一步变红，整个 workflow 失败。**不需要写任何判断逻辑，退出码本身就是判据。**

### 3.8 配置文件（将来新项目用）

不想每次都敲 `--select=F`，可以在项目根建 `.flake8` 文件：

```ini
[flake8]
select = F
exclude = .git,__pycache__,docs,artifacts,logs
max-line-length = 100
```

之后直接 `python -m flake8 .` 就按这份配置跑。

**注意**：`.flake8` 里**不要写中文注释**。flake8 读配置时用系统默认编码，Windows 上是 GBK，今天已经在 `pytest.ini` 上踩过一次同类问题（`UnicodeDecodeError: 'gbk' codec`）。

---

## 四、今天两次判断失误（我的问题，记录下来）

这两次都是同一个根因：**看片段就下结论**。

### 失误 1：把 `import json` 当成重复 import 删掉

flake8 只报了 `day23:22 F811 redefinition of unused 'pytest' from line 4` —— **只有第 22 行这一条**。

我看到"第 22 行是重复"，就推断"21-23 整块都是重复 import"，让用户把三行一起删。但第 21 行的 `import json` 是**文件里唯一的一份**，删掉直接导致：

```
NameError: name 'json' is not defined
collected 95 items / 1 error
Interrupted: 1 error during collection
```

**整场中断，95 个用例一个都没跑。**

正确做法：

```cmd
findstr /n "json" tests\day23_homework.py
```

先确认这个名字在文件里还有没有第二个来源。只有一处 import + 若干 `json.load` → 说明它是唯一来源，碰不得。

### 失误 2：把完整版当成简版

`day35_homework.py` 有两个 `assert_structure`。我用 `sed -n '1,6p'` 看了前 6 行，看到：

```python
def assert_structure(data, schema):
    assert set(data.keys()) == set(schema.keys()), \
        f"字段不符: ..."
```

就判断"顶部这个是简版，只有 key 集合检查"。实际那个函数有 6 行，**后两行 `for` + `isinstance` 被 `sed` 的 6 行上限截掉了**。顶部那个其实也是完整版。

结果无害（两版等价，删哪个都行），但判断依据是错的。

**教训**：

| 错误模式 | 正确做法 |
|---|---|
| 把 flake8 的行号当成"一整块" | 报哪行就是哪行，删之前确认整块内容 |
| 用 `head` / `sed` 看片段就下结论 | 用 `grep -A<n>` 看完整函数体，或直接打印全段 |
| 说"删第 X 到 Y 行" | 先把 X-Y 打印出来，让内容自己说话 |

---

## 五、踩坑记录

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | `dir /b test\*.py` 报"系统找不到指定的文件" | 目录名少一个 `s` | `tests` |
| 2 | `findstr /n "^import\|^from"` 无输出 | 不加 `/r`，`^` 和 `\|` 被当字面字符 | `findstr /n /r "^import ^from"` 或 `findstr /n "import from"` |
| 3 | `findstr "def test_login_cases"` 多出一行 | **空格 = OR**，含 `def` 的行都被命中 | 精确匹配用 `/c:"def test_login_cases"` |
| 4 | 删 import 后 `collected 95 items / 1 error` | 删了唯一来源的 `import json` → 收集阶段 NameError | 加回 `import json`；**收集阶段任何错误都会让整场归零** |
| 5 | 手动删同名函数两次都没生效 | 编辑器没保存 / 改的不是同一个文件 | 用脚本按行号删；查看用 `findstr` 看磁盘真实内容，不看编辑器显示 |
| 6 | `git status` 里一直有 `M logs/run.log` | `.gitignore` 对已跟踪文件无效 | `git rm --cached logs/run.log` + `.gitkeep` 占位 |
| 7 | 新 clone 下来跑 pytest 报 `logs` 目录不存在 | Git 不跟踪空目录 | 用 `logs/.gitkeep` 占位 |
| 8 | `python -m flake8` 报 `No module named flake8` | 没装 | `python -m pip install flake8` |

---

## 六、明天的入口问题

Day47 要接 CI，第一课的**核心矛盾**已经埋好了：

> CI 里没有你的 Windows 机器，也没有 `C:/Users/lenovo/.../Python39/python.exe`。

今天 README 里写的那些命令，全部依赖这个绝对路径。在 GitHub Actions 的 Ubuntu 容器里，这个路径不存在，`python3` 是系统自带的。

所以明天第一件事是回答三个问题：

| 问题 | 为什么重要 |
|---|---|
| 为什么当初要写死绝对路径？ | 因为本机有两个 Python（Anaconda 和 3.9），必须指定 |
| 换到 CI 后还需要写死吗？ | 不需要——CI 环境只有一个 Python，`python3` 就是它 |
| 怎么让同一份代码在两边都能跑？ | 这是明天的核心作业 |

先想清楚这三条，明天开工会快很多。

---

## 七、收工清单

| 项 | 状态 |
|---|---|
| `tests/` 28 → 17 个文件 | ✅ 提交 `8af2224` |
| `docs/answers/` 12 个（11 搬 + 原 day45） | ✅ 全部 `R100` 改名识别 |
| `README.md` 190 行初版 | ✅ 提交 `9c268fb` |
| README 3 处假信息修正 | ✅ 提交 `96a8f23` |
| `.gitignore` 补 `report.html` + `logs/*` 例外 | ✅ 提交 `833f9aa`（产物退出跟踪） |
| `conftest.py` 死 import 清理 | ✅ 提交 `602184b` |
| flake8 F 类 16 → 1 | ✅ 提交 `afe7ee9` |
| 2 处幽灵用例修复 | ✅ 同日提交 |
| pytest 恒为 `86 passed, 2 skipped, 11 xfailed` | ✅ 每一步都验证过 |

**今天一句话总结**：

> 代码跑错了会报错，文档写错了只能被下一个人坑。所以“写文档”和“跑 lint”比写代码更能训练严谨性——它们不给你犯错的机会，只给你发现错误的机会。
