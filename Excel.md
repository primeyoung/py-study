# Excel 批量处理工具 · 完整开发文档（v2.2）

> 面向对象：需要把本工具**集成进另一套软件**的开发者。
> 文档依据仓库当前源码 `Excel批量处理工具_v2.2/Excel批量处理工具/源码_excel_tool.py`（v2.2，2026-12-07 构建）逐函数整理，接口、常量、正则、异常行为均与源码一致。
> 同时附：界面文案表、拖放实现细节、打包参数、已知坑与整合建议。

---

## 0. 摘要（给整合方的一页速览）

| 项目 | 内容 |
|---|---|
| 产品名 | Excel 批量处理工具（Excel Issue 报告工具） |
| 版本 | v2.2 |
| 形态 | Windows 桌面单文件 exe（PyInstaller onefile，无控制台）+ 可独立运行的 Python 源码 |
| 语言/运行时 | Python 3.14.10（被 exe 内嵌） |
| GUI | Tkinter（clam 主题，蓝白配色）；拖放依赖 `tkinterdnd2` |
| 核心引擎 | **Microsoft Excel COM 自动化**（`pythoncom` + `win32com.client.dynamic.Dispatch`） |
| 辅助库 | `openpyxl`（仅用于“读回结果文件”的兜底路径） |
| 业务输入 | 1 个 `.xlsx/.xls/.xlsm` 导出表（Issues 列表，A1:M1 表头，共 13 列）+ 1 段可选的“昨日描述”文本 |
| 业务输出 | 同目录 `原名_已处理.xlsx`（新增 4 张工作表）+ 两段现成的日报文案 |
| 关键入口 | `run(src_path, tasks, log) -> (out_path, totals_dict)`；`build_compare(...) -> (s1, s2)`；`parse_yday_text(text) -> dict` |
| 硬依赖 | 本机必须安装 **Microsoft Excel**（非 WPS）；32/64 位均可（已做跨位数兼容） |
| 处理耗时 | 588 行约 10~20 秒（取决于 Excel 启动与落盘） |

**最适合整合的两种方式**（详见第 9 章）：
1. **进程级整合（推荐、低改造成本）**：宿主软件用 `subprocess` 调用 exe 的隐藏命令行模式，读取输出文件 + 文本结果。
2. **模块级整合（最灵活）**：把 `源码_excel_tool.py` 作为模块 import，直接调 `run()` / `build_compare()`，把它放进宿主自己的任务队列/进度条里。

---

## 1. 版本与变更历史

| 版本 | 变更要点 |
|---|---|
| v2.0 | 图形界面版；勾选式操作（通用 / 数据1 / 数据2）+ 两个执行按钮 |
| **v2.1** | 修复「无法连接 Excel：`Excel.Application.Version`」——改为 `CoCreateInstance(CLSID_EXCEL, None, CLSCTX_LOCAL_SERVER, IID_IDispatch)` 跨位数创建；32/64 位 Office 通用 |
| **v2.2** | ① 取消“选择要执行的操作”，按钮合并为单个「▶ 开始执行（全部流程）」；② 「3. 填入昨日数据」改为**直接粘贴昨日描述文字**，自动正则解析 6 个数字并实时回显；③ 界面改为蓝白色调（`#eef4fb` 底 / `#ffffff` 卡片 / `#1f6fd0` 主蓝）；④ 修复对比时报 `File is not a zip file`（改为 Excel 关闭前从内存读透视总计，磁盘读取仅作兜底）；⑤ 修复打包漏收 `queue` 与 `tkinterdnd2` 导致“流程不跑”“拖放没反应”；⑥ 自检增加拖放组件检查 |

> 说明：源码中 GUI 标题栏仍为 `Excel 操作工具`，窗口主按钮文案为 `▶ 开始执行（全部流程）`。整合时如需统一品牌名，改 `root.title(...)` 一行即可。

---

## 2. 系统架构

### 2.1 分层

```
┌─────────────────────────────────────────────────────────────┐
│ 表现层  launch_gui()  Tkinter + ttk(clam) + tkinterdnd2      │
│   · 文件区(拖放/选择)  · 昨日数据粘贴区  · 日志区  · 执行按钮 │
├─────────────────────────────────────────────────────────────┤
│ 编排层  worker() → run() → 逐段调用业务动作并回读透视总计    │
├─────────────────────────────────────────────────────────────┤
│ 业务层  common_ops()  pivot1()  pivot2()                     │
│         parse_yday_text()  build_compare()  _delta_text()    │
├─────────────────────────────────────────────────────────────┤
│ 引擎层  _new_excel_app() / _connect_excel()  (Excel COM)     │
│         _pivot_totals_com()  _wait_file_ready()  (openpyxl)  │
├─────────────────────────────────────────────────────────────┤
│ 平台层  pythoncom(COM 初始化/反初始化)  pywin32  文件系统    │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 数据流

```
用户拖动 20261204.xlsx
        │
        ├─ (可选) 粘贴昨日描述文本 ──► parse_yday_text() ──► 6 个整数 / None
        ▼
run(src, ["通用","数据1","数据2"], log)
        │ 1. 复制源文件 → 原名_已处理.xlsx（原文件只读）
        │ 2. CoInitialize + 启动隐藏 Excel
        │ 3. Open 副本
        │ 4. common_ops → pivot1 → pivot2（在副本里建表）
        │ 5. **趁工作簿开着**读「数据1透视」「数据2透视」的总计 → totals
        │ 6. Save + Close + Quit（并做 zip 完整性等待，失败不阻断）
        ▼
(out, totals) ──► build_compare(out, yday1, yday2, totals=totals)
        ▼
两段日报文案 s1 / s2 ──► 日志区高亮输出（也可被宿主软件抓取）
```

### 2.3 线程模型

- GUI 主线程只做界面；实际处理在 `threading.Thread(daemon=True)` 中执行，避免界面卡死。
- 跨线程日志通过 `queue.Queue` 传递（消息为 `(kind, text)` 二元组，`kind ∈ {"log","ok","err","res","enable"}`），主线程 `root.after(80, _pump_all)` 每 80ms 泵出。
- 子线程内必须 `pythoncom.CoInitialize()`，结束时 `CoUninitialize()`（`run()` 已 `try/finally` 保证）。

---

## 3. 运行环境与依赖

### 3.1 环境要求

| 项 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11（依赖 `shell32`、`user32`、COM） |
| Office | **Microsoft Excel**（实测 16.0）。**WPS 不支持**（透视表 COM 接口不兼容） |
| Office 位数 | 32 位 / 64 位皆可（v2.1 起兼容） |
| Python（源码模式） | 3.10+ 实测通过；当前构建为 3.14.10 |
| 网络 | 不需要 |
| 权限 | 能启动 Excel 的普通用户；若公司有文件加密/防泄密软件，见 10.3 |

### 3.2 Python 依赖

```text
pywin32            # 提供 pythoncom、win32com.client、pywintypes
openpyxl           # 仅兜底读结果文件（读取异常时才会走到）
tkinterdnd2       # 需要拖放时；缺失则自动降级为“只能点选择文件”
```

安装：

```bash
pip install pywin32 openpyxl tkinterdnd2
```

### 3.3 依赖在运行时的探测与降级

- `from tkinterdnd2 import DND_FILES` 失败 → `DND_FILES = "DND_Files"`（字符串常量），并让 `make_root()` 退回普通 `tk.Tk()`，日志提示“拖放组件未加载，请用选择文件按钮”。
- `pywintypes` 缺失时 `_excel_errors()` 用 `pythoncom.com_error` 兜底；两者皆无则用 `Exception`。

---

## 4. 输入规格

### 4.1 Excel 文件

- 扩展名：`.xlsx` / `.xlsm`（另 `.xls` 在文件选择框允许，但透视逻辑建议用 xlsx）
- 文件名建议不含 `已处理` 字样（自动选文件时会跳过含“已处理”的文件），不以 `~$` 开头（Excel 临时文件）。

**数据表定位规则**（`find_data_sheet`）：

1. 优先找名为 `mdiri-ai_SoduWork_20261204_0906` 的工作表（常量 `DATA_SHEET`）；
2. 否则遍历所有表，取 **A1 单元格值 == "编号"** 的第一张表；
3. 都没有 → `RuntimeError("找不到数据表（需要在 Sheet1 表头 A1 为“编号”或存在数据表）")`。

> 整合提示：把常量 `DATA_SHEET` 改成宿主系统的默认表名，或依赖规则 2（A1="编号"）即可复用。

### 4.2 列结构（A1:M1，13 列）

| 列 | 表头 | 类型 | 用途 |
|---|---|---|---|
| A | 编号 | int | 透视“计数”用的值字段（数据1） |
| B | 创建日期 | date | 数据1 / 数据2 的**行字段**；通用操作把格式设为 `m/d` |
| C | 完整创建时间 | datetime | 不参与计算 |
| D | 标题 | str | 不参与计算 |
| E | 链接 | str | 不参与计算 |
| F | 作者 | int/str | 不参与计算 |
| G | 当前状态 | `open` / `closed` | 数据1 的**列字段**；数据2 的筛选条件 |
| H | 完整关闭时间 | datetime | 不参与计算 |
| I | 回复信息 | str | 不参与计算 |
| J | 回复时间 | datetime | 不参与计算 |
| K | 是否回复 | `0` / `1` | 数据2 明细，转成“未回复/已回复” |
| L | 评论数 | int | 不参与计算 |
| M | 标签 | str | 不参与计算 |

硬编码引用点：`A1:M1`（筛选范围）、`Field=7`（G 列=当前状态）、`Cells(r,2)`（B 列日期）、`Cells(r,11)`（K 列是否回复）。**整合时若列位置不同，必须改这三处 + 表头定位逻辑。**

### 4.3 昨日描述文本（可选）

用户直接粘贴人写的两句话，工具用正则抽取 6 个数字（`YDAY_PATTERNS`）：

| 键 | 含义 | 正则 |
|---|---|---|
| `t_total` | 昨日 issues 总数 | `issues共有\s*(\d+)\s*个问题` |
| `t_open` | 昨日 open（数据1 口径） | `open的\s*(\d+)\s*个（昨天` |
| `t_closed` | 昨日 closed | `closed的\s*(\d+)\s*个` |
| `o_open` | 昨日 open（数据2 口径） | `open当前\s*(\d+)\s*个` |
| `o_reply` | 昨日已回复 | `已回复的是\s*(\d+)\s*个` |
| `o_noreply` | 昨日未回复 | `未回复的是\s*(\d+)\s*个` |

注意：正则里用的是**全角括号 `（）`**，与工具自身输出格式一致。若宿主系统用半角括号，需要扩展正则。

示例可用输入：

```
截止当前时间，issues共有588个问题（昨天588个，持平），其中open的22个（昨天22个，持平），closed的566个（昨天566个，持平）。
open当前22个（昨天22个，持平），其中已回复的是16个（昨天16个，持平），未回复的是6个（昨天6个，持平）。
```

解析结果：`{t_total:588, t_open:22, t_closed:566, o_open:22, o_reply:16, o_noreply:6}`；未匹配项为 `None`。

---

## 5. 输出规格

### 5.1 文件

- 路径：源文件同目录，文件名 = `源文件名_已处理.xlsx`（保留原扩展名）。
- 源文件**不被修改**（先 `shutil.copyfile` 到副本，所有操作在副本上做）。
- 新增/覆盖的工作表：

| 工作表 | 由谁生成 | 结构 |
|---|---|---|
| `数据1透视` | `pivot1()` | 数据源 `A1:M{last}`；行=创建日期，列=当前状态（open/closed），值=编号计数；含“总计”行/列；空值显示 `0`；日期不自动分组 |
| `数据2明细` | `pivot2()` | A=创建日期(`m/d`)，B=是否回复（已回复/未回复），仅含 `当前状态=open` 的行 |
| `数据2透视` | `pivot2()` | 数据源 `数据2明细!A1:B{n+1}`；行=创建日期，列=已回复/未回复，值=创建日期计数；空值 `0` |

> 同名表存在时 `get_new_sheet()` 会先删除再新建，因此**可重复执行**（幂等）。

### 5.2 透视总计字典（供程序消费）

```python
totals = {
  "数据1透视": {"open": 24, "closed": 564, "总计": 588},
  "数据2透视": {"已回复": 18, "未回复": 6, "总计": 24},
}
```

读取方式：`_pivot_totals_com(ws)` 在 Excel 内存中定位“行标签”表头行与“总计”行，按列名取值。**这是主路径**，不依赖磁盘。

### 5.3 日报文案

```
截止当前时间，issues共有588个问题（昨天586个，增长2个），其中open的24个（昨天41个，减少17个），closed的564个（昨天545个，增长19个）。
open当前24个（昨天41个，减少17个），其中已回复的是18个（昨天26个，减少8个），未回复的是6个（昨天15个，减少9个）。
```

差分规则（`_delta_text`）：`今日-昨日`；>0 → `增长N个`；<0 → `减少N个`；=0 → `持平`。

---

## 6. 接口清单（可直接复用的函数契约）

> 全部位于 `源码_excel_tool.py` 模块顶层，无类、无全局可变状态，适合直接 import。

### 6.1 `run(src_path, tasks, log=print) -> (out_path, totals)`

处理的唯一编排入口。

| 参数 | 类型 | 说明 |
|---|---|---|
| `src_path` | str | 源 Excel 路径 |
| `tasks` | list[str] | 元素取 `"通用"` / `"数据1"` / `"数据2"`；GUI 固定传三者全量 |
| `log` | callable(str) | 日志回调，默认 `print`；GUI 传自己的队列写函数 |

- 返回：`(结果文件绝对路径, 透视总计 dict)`。
- 抛错：源文件不存在 → `RuntimeError("文件不存在: ...")`；Excel 连不上 → `RuntimeError("无法连接 Excel：...")`；找不到数据表/透视结构异常 → `RuntimeError`。
- 副作用：生成 `_已处理` 副本；启动并退出一个隐藏的 `EXCEL.EXE` 实例。
- 内部顺序固定为 `通用 → 数据1 → 数据2`（即 `tasks` 的顺序不影响）。

### 6.2 `build_compare(xlsx_path, yday1, yday2, log=print, totals=None) -> (s1, s2)`

| 参数 | 说明 |
|---|---|
| `xlsx_path` | 结果文件路径（`totals` 为空时才真正读它） |
| `yday1` | `(昨日总问题, 昨日open, 昨日closed)` |
| `yday2` | `(昨日open, 昨日已回复, 昨日未回复)` |
| `totals` | `run()` 的返回值；给了就完全跳过磁盘读取（**推荐**） |

- 返回两段中文文案。
- 取数优先级：`totals` → openpyxl 读文件（含 3 次重试 + `_wait_file_ready`）→ 失败则 `_read_pivot_via_com()` 用 Excel 打开读一遍兜底。

### 6.3 `parse_yday_text(text) -> dict`

- 返回 6 个键（`t_total/t_open/t_closed/o_open/o_reply/o_noreply`），未匹配为 `None`。
- 纯函数，无 IO，可直接用于宿主 UI 的实时校验。

### 6.4 业务原子函数

| 函数 | 作用 | 依赖 |
|---|---|---|
| `common_ops(wb, log)` | A1:M1 加筛选；B 列日期格式 `m/d` | COM |
| `pivot1(wb, log)` | 生成「数据1透视」 | COM |
| `pivot2(wb, log)` | 筛选 open → 生成「数据2明细」+「数据2透视」 | COM |
| `find_data_sheet(wb)` | 数据表定位（见 4.1） | COM |
| `last_row(ws, col=1)` | A 列最后一行 | COM |
| `get_new_sheet(wb, name)` | 建表（同名先删） | COM |
| `to_reply_text(v)` | `0/""/None→未回复`，`1/True/“已回复”→已回复` | 纯函数 |
| `guess_input_file()` | 依次在 `.soduwork-inputs` → 运行目录 → 桌面找第一个未处理的 xlsx | FS |
| `base_dir()` | exe 模式返回 exe 目录，否则脚本目录 | FS |

### 6.5 命令行接口

```bash
Excel批量处理工具.exe                      # 打开 GUI
Excel批量处理工具.exe 0 文件.xlsx          # 全部：通用+数据1+数据2
Excel批量处理工具.exe 1 文件.xlsx          # 仅通用
Excel批量处理工具.exe 2 文件.xlsx          # 仅数据1
Excel批量处理工具.exe 3 文件.xlsx          # 仅数据2
Excel批量处理工具.exe --selftest [文件.xlsx] # 自检，写 selftest.log，返回码 0/1
```

- 第一个参数命中 `{0,1,2,3}` 才走命令行；否则进入 GUI。
- 文件参数按扩展名识别；未给文件时用 `DEFAULT_FILE_PATH()`（`<base_dir>/.soduwork-inputs/20261204.xlsx`）。

> **整合注意**：命令行模式**不做对比**（不解析昨日文本、不输出文案），只用 `log=print` 打到标准输出，而 exe 是 `console=False`——**stdout 不可见**。因此命令行整合只能拿到“生成的文件”，拿不到对比文案。要拿文案请走模块级整合（9.2），或按 9.3 扩展一个 JSON 输出参数。

### 6.6 自检 `selftest(args)`

依次检查：Python 版本、运行模式、基础目录、5 个依赖（`tkinter/pythoncom/win32com.client/pywintypes/tkinterdnd2`）、Excel COM 可用性（读 `app.Version`）；若给了文件再跑一遍完整流程 + 内置昨日值（`(586,41,545)` / `(41,26,15)`）验证对比。结果写 `<base_dir>/selftest.log`，通过返回 0，失败返回 1。

---

## 7. 业务规则详解

### 7.1 通用（`common_ops`）
1. `AutoFilter.ShowAllData()`（忽略异常）——防止上次筛选残留在副本里影响计数。
2. 若无筛选，则对 `A1:M1` 建 AutoFilter。
3. `B2:B{last}.NumberFormat = "m/d"` → 显示为 `3/11` 形式。

### 7.2 数据1（`pivot1`）
- 数据源 `A1:M{last}`（整表，含 13 列），`SourceType=xlDatabase`。
- 行字段 `创建日期`，列字段 `当前状态`，值字段 `编号` + `Function=xlCount`。
- **关键实现约束**：透视表里同一字段不能同时出现在列区域和值区域，所以值字段必须换成另一个字段（这里用“编号”），否则列字段会被挤掉。
- `ungroup_date_field()`：把自动生成的 `月(...)`/`天(...)`/`年(...)`/`季度(...)` 一律 `Orientation=xlHidden`，再 `DataRange.Ungroup()`，最后把 `创建日期` 设回行字段——保证行标签是**原始日期**而不是“月/天”层级。
- `DisplayNullString=True` + `NullString="0"`。

### 7.3 数据2（`pivot2`）
1. 确保筛选存在，`A1:M1.AutoFilter(Field=7, Criteria1="open")`（G 列）。
2. 遍历 2..last，跳过隐藏行，取 `B`(创建日期) 与 `K`(是否回复)。
3. 取消筛选（`ShowAllData`）。
4. 写 `数据2明细`：A=日期，B=`to_reply_text(v)`；`A2:A{n+1}` 格式 `m/d`。
5. 以明细 `A1:B{n+1}` 建 `数据2透视`：行=创建日期，列=是否回复，值=**创建日期计数**（同样规避同字段冲突）。

### 7.4 `to_reply_text` 归一规则

| 输入 | 输出 |
|---|---|
| `None` | 未回复 |
| `bool` | True→已回复 / False→未回复 |
| `int/float` | `== 1` → 已回复，其余 → 未回复 |
| `"1"` / `"1.0"` | 已回复 |
| `""` / `"0"` / `"0.0"` | 未回复 |
| 含“已回复” | 已回复 |
| 含“未回复” | 未回复 |
| 其他字符串 | 原样返回（会成为一个独立列，需注意数据质量） |

### 7.5 对比（`build_compare`）
- 今日数据来源优先级：`totals`（内存）→ openpyxl（磁盘，重试 3 次 + 完整性等待）→ Excel 重读（兜底）。
- 昨日数据全部存在才生成文案；GUI 侧若发现 6 项任一为 `None`，会输出“昨日数据未识别全（共6项），已跳过对比。”并跳过。

### 7.6 为稳定性做的三道保险（v2.2 核心）

1. **内存优先**：`run()` 在 `wb.Close()` 之前把两张透视表的“总计”读进 `totals` 并返回，对比完全不碰磁盘。
2. **落盘校验**：`_wait_file_ready(path, timeout)` 轮询“文件大小>0 且 `zipfile.testzip()` 无坏成员”，默认 8 秒；超时只打印提示，不影响对比结果。
3. **读文件重试 + COM 兜底**：openpyxl 读失败先重试，仍失败则由 `_read_pivot_via_com()` 打开 Excel 读。

---

## 8. 界面规格（整合时的 UI 参考）

### 8.1 窗口

- `root.title("Excel 操作工具")`；尺寸 `780x760`，最小 `700x660`；背景 `#eef4fb`。
- 纵向四个区块：`1. 文件区` → `2. 昨日数据粘贴区` → 按钮行 → `执行日志/对比结果`。

### 8.2 文案表（LabelFrame 标题）

| 区块 | 标题 |
|---|---|
| 文件区 | ` 1. 把 Excel 文件拖到这里（或点“选择文件”） ` |
| 昨日区 | ` 2. 粘贴昨日数据描述（自动解析，留空则不对比） ` |
| 日志区 | ` 执行日志 / 对比结果 ` |
| 主按钮 | `▶  开始执行（全部流程）` |
| 次按钮 | `清空日志`、`选择文件` |

> v2.2 已删除“选择要执行的操作”勾选区，也只有一个执行按钮——默认全流程。**若宿主软件要做“只跑某一步”，直接调 `run(src, ["数据1"], log)` 即可，无需恢复勾选 UI。**

### 8.3 配色令牌（可直接搬进宿主 UI）

| 名称 | 值 | 用途 |
|---|---|---|
| `BG` | `#eef4fb` | 窗口浅蓝底 |
| `CARD` | `#ffffff` | 卡片白 |
| `BLUE` | `#1f6fd0` | 主蓝（主按钮） |
| `BLUE_DK` | `#1558a8` | 悬停/深蓝（卡片标题字） |
| 正文色 | `#1c2b3a` | 深蓝黑文字 |
| 输入框边框 | `#b8cbe4` | Entry / Text |
| 日志底 | `#f7fafd` | 日志区 |
| 成功 | `#0a7a29` | `ok` 标签 |
| 失败 | `#b00020` | `err` 标签 |
| 结果 | `#123a9c`（加粗） | `res` 标签 |
| 次按钮 | `#dbe7f6` / `#c4d8f0` | 常态 / hover |
| 禁用主按钮 | `#9dbde4` / `#f0f4fa` | 底 / 字 |

字体统一 `Microsoft YaHei`，正文 9pt，卡片标题 10pt 粗体，主按钮 10pt 粗体。

### 8.4 交互细节

- **昨日数据实时回显**：`<<Modified>>` 事件里解析，全 6 项命中 → 绿色 `已识别 6 项：...`；缺项 → 红色 `已识别：... ｜ 未识别：...（将无法对比）`。
- **执行中互斥**：`state["running"]` 为真时再次点击直接 return；按钮 `state="disabled"`，完成后由队列 `("enable","")` 恢复并 `root.lift()`。
- **坐标/路径清洗**：`set_file()` 会 `strip('"')`、`strip("{}")`（兼容拖放时带花括号的路径）。
- **自动载入**：启动时先找 `DEFAULT_FILE_PATH()`，不存在则 `guess_input_file()`，命中即写入输入框并记日志。
- **日志标签**：`ok`(绿) / `err`(红) / `res`(蓝粗)。

---

## 9. 与宿主软件整合方案

### 9.1 方案 A：进程外调用（改动最小）

```python
import subprocess, os

exe = r"C:\Tools\Excel批量处理工具.exe"
src = r"D:\data\issues.xlsx"
subprocess.run([exe, "0", src], check=True, timeout=180)
out = os.path.splitext(src)[0] + "_已处理.xlsx"
assert os.path.exists(out)
```

- 优点：宿主无需 Python 环境、无需 Office COM 细节，隔离性强（Excel 崩了不影响宿主）。
- 缺点：拿不到实时日志与对比文案（见 6.5 说明）；`--selftest` 可作为“环境体检”调用（返回码 0/1 + `selftest.log`）。
- 建议：整合前在宿主侧先跑一次 `--selftest` 判断 Excel 是否可用。

### 9.2 方案 B：模块级集成（推荐用于要“实时进度 + 文案”的场景）

```python
import sys, threading
sys.path.insert(0, r"C:\Tools")
import 源码_excel_tool as tool          # 或重命名为 excel_tool 后 import

def job(src, yesterday_text, on_log):
    yday = tool.parse_yday_text(yesterday_text)
    ok = all(v is not None for v in yday.values())
    out, totals = tool.run(src, ["通用", "数据1", "数据2"], log=on_log)
    if ok:
        s1, s2 = tool.build_compare(
            out,
            (yday["t_total"], yday["t_open"], yday["t_closed"]),
            (yday["o_open"], yday["o_reply"], yday["o_noreply"]),
            log=on_log, totals=totals)
        return out, s1, s2
    return out, None, None

threading.Thread(target=job, args=(src, txt, print), daemon=True).start()
```

- 注意：`run()` 内部自带 `CoInitialize/CoUninitialize`，**调用方无需再初始化 COM**；但若宿主在 STA 线程池中调用，建议放在独立线程里执行（与 GUI 版一致）。
- 若宿主本身用 Jupyter/异步框架，避免在主事件循环线程里阻塞调用 10~20 秒。

### 9.3 方案 C：扩展命令行以输出 JSON（需改代码，10 行内）

给 `main()` 加一个参数，把对比结果写成 JSON，供任意语言整合：

```python
# 建议新增：exe 0 文件.xlsx --yesterday "昨日文本" --json 结果.json
import json
def main_no_gui(src, yday_text, json_out):
    yday = parse_yday_text(yday_text)
    out, totals = run(src, ["通用","数据1","数据2"], log=print)
    payload = {"output": out, "totals": totals}
    if all(v is not None for v in yday.values()):
        s1, s2 = build_compare(out,
            (yday["t_total"], yday["t_open"], yday["t_closed"]),
            (yday["o_open"], yday["o_reply"], yday["o_noreply"]),
            totals=totals)
        payload.update({"summary1": s1, "summary2": s2, "yesterday": yday})
    with open(json_out, "w", encoding="utf-8") as f:
        json.dump(payload, f, ensure_ascii=False, indent=2)
    return 0
```

这样任何语言都能通过“进程 + 文件”拿到结构化结果，落地成本最低且不动现有逻辑。

### 9.4 三种方案对比

| 维度 | A 进程外 | B 模块级 | C 进程外+JSON |
|---|---|---|---|
| 宿主需要 Python | 否 | 是 | 否 |
| 实时日志 | 否 | 是 | 否（可改造为标准输出抓取） |
| 对比文案 | 否 | 是 | 是（文件） |
| 崩溃隔离 | 强 | 弱 | 强 |
| 改造成本 | 0 | 低 | 低（约 10~20 行） |

### 9.5 宿主侧健壮性建议

- 同一时刻只允许一个任务（Excel COM 并发易冲突），用队列串行。
- 任务超时设 180s 以上（首次启动 Excel + 588 行 + 落盘等待）。
- 处理前检查目标 `_已处理.xlsx` 是否被 Excel 打开（打开会保存失败）。
- 任务结束后清理残留 `EXCEL.EXE`（可选：只清理自己启动的实例，`run()` 已在 `finally` 里 `Quit`）。

---

## 10. 异常处理与已知坑

### 10.1 错误对照表

| 现象/异常 | 根因 | 处理 |
|---|---|---|
| `AttributeError: Excel.Application.Version` | 32 位 Office + 64 位 Python，注册表视图不匹配，`Dispatch` 返回空壳 | v2.1 已修：`CoCreateInstance(..., CLSCTX_LOCAL_SERVER, IID_IDispatch)` + `dynamic.Dispatch` |
| `zipfile.BadZipFile: File is not a zip file` | Excel `Save()` 异步，磁盘文件未写完 | v2.2 已修：内存读 totals 为主，落盘校验+重试+COM 兜底 |
| 点开始执行“流程不跑” | 打包时漏收 `queue`（源码曾用动态导入） | 改为显式 `import queue as _q`，并加 `hiddenimports` |
| 拖文件没反应 | 打包漏收 `tkinterdnd2` | spec 里 `collect_all('tkinterdnd2')` + `hiddenimports`，自检项新增该依赖 |
| `找不到数据表` | 无 `DATA_SHEET` 且 A1 不是“编号” | 检查表头 |
| `透视表缺少列「open」` | 数据里没有 open/closed 或列名不符 | 检查 G 列取值 |
| 保存失败 | 目标文件正被 Excel 打开 | 关闭后重试 |

### 10.2 Excel 连接的三级策略（`_connect_excel`）

1. `CoCreateInstance(CLSID_EXCEL, None, CLSCTX_LOCAL_SERVER, IID_IDispatch)` → `dynamic.Dispatch` → **探活 `app.Version`**；
2. 同上但用 ProgID `"Excel.Application"` 作为 CLSID 参数；
3. 退路 `win32.Dispatch("Excel.Application")` + 探活。

全部失败 → `RuntimeError` 附带三条排查建议（装 Excel、手工启动一次、重跑）。`_new_excel_app()` 会重试 3 次，并设置 `Visible=False / DisplayAlerts=False / ScreenUpdating=False`（已有可见实例时 `Visible` 不可改，异常被忽略）。

### 10.3 环境类坑

- **WPS**：不支持，必须 Microsoft Excel。
- **文件加密/防泄密软件**：会让 Excel 落盘延迟数秒到数十秒 → 已由 7.6 的三道保险兜住，日志出现“结果文件校验未通过（不影响对比结果）”属正常。
- **受保护的视图 / 宏已禁用**：先关闭这些拦截，否则 COM 打开只读或受限。
- 残留 `EXCEL.EXE` 进程会导致新实例卡顿，必要时清理。

---

## 11. 打包与发布

### 11.1 spec 关键点（当前 `Excel批量处理工具.spec`）

```python
from PyInstaller.utils.hooks import collect_all
hiddenimports = ['win32timezone', 'tkinterdnd2']
tmp_ret = collect_all('tkinterdnd2')   # datas/binaries/hiddenimports 全收
# EXE: console=False（无控制台）、upx=True、name='Excel批量处理工具'
```

### 11.2 构建命令

```bash
pip install pyinstaller pywin32 openpyxl tkinterdnd2
pyinstaller --clean --noconfirm Excel批量处理工具.spec
# 产物：dist/Excel批量处理工具.exe（约 17 MB，单文件自解压，首次启动 3~5 秒）
```

### 11.3 发布前自检

```bash
dist\Excel批量处理工具.exe --selftest 示例数据\20261204.xlsx
cat selftest.log
```

期望内容包含：

```
[OK] 依赖 tkinter / pythoncom / win32com.client / pywintypes / tkinterdnd2
[OK] Excel COM 可用，版本 16.0
[OK] 完整流程处理成功: ..._已处理.xlsx
[OK] 对比功能正常：
自检结果: 通过
```

### 11.4 升级注意

- 新增第三方依赖 → 必须同步到 `hiddenimports`（动态 import 的库 PyInstaller 识别不到）。
- 改了源码后务必重跑 11.3，并在 GUI 里确认日志出现“拖放已就绪”。

---

## 12. 测试要点（回归清单）

| # | 场景 | 预期 |
|---|---|---|
| 1 | 拖入示例 `20261204.xlsx` | 输入框载入绝对路径，日志“已载入文件” |
| 2 | 空昨日框 + 开始执行 | 三道操作完成，输出文件，无对比段落 |
| 3 | 粘贴标准两句话 | 绿字“已识别 6 项”，执行后输出两段对比文案 |
| 4 | 粘贴缺项文本 | 红字提示未识别项，执行后提示“已跳过对比” |
| 5 | 重复执行同一文件 | 三张表被覆盖重建，不报错（幂等） |
| 6 | 目标文件正在 Excel 打开 | 报“保存失败/文件被占用”，日志有原因 |
| 7 | 输入非 Excel 文件拖放 | 弹窗“请拖入 Excel 文件” |
| 8 | 执行中再点按钮 | 无响应（互斥生效） |
| 9 | open 为 0 行 | 数据2 明细为空，透视仍生成；对比正常出 0 |
| 10 | 昨日与今日数字相同 | 全部显示“持平” |
| 11 | 无 tkinterdnd2 环境 | 日志“拖放组件未加载”，选择文件仍可用 |
| 12 | `--selftest 文件.xlsx` | 返回码 0，`selftest.log` 全 OK |

---

## 13. 二次开发指引

### 13.1 常见改动点

| 需求 | 改哪里 |
|---|---|
| 换默认数据表名 | 常量 `DATA_SHEET` |
| 表列位置不同 | `A1:M1` 范围、`AutoFilter(Field=7)`、`Cells(r,2)`、`Cells(r,11)`，以及 `A1="编号"` 定位规则 |
| 增加一种透视维度 | 仿 `pivot1()` 复制一个函数，并在 `run()` 的 `tasks` 分支里注册 |
| 增加输出列（如“优先级”） | `pivot2()` 的明细写入段落 + 透视列字段 |
| 换配色/品牌 | `launch_gui()` 顶部颜色常量与 `style.configure` |
| 文案措辞 | `build_compare()` 里 `s1`/`s2` 的格式串 |
| 支持半角括号的昨日文本 | 扩展 `YDAY_PATTERNS` 正则（`（` → `[（(]`） |
| 支持 .csv 输入 | 需先转 xlsx（当前不支持 CSV） |

### 13.2 代码约定

- 纯函数（`to_reply_text`、`parse_yday_text`、`_delta_text`）不碰 COM，便于单测。
- 所有 COM 调用都包了 `try/except` 只在“可选增强”处（如 `ShowAllData`、`Visible`）。
- 日志一律走传入的 `log` 回调，不直接 `print`（`selftest` 除外，它同时写文件）。

---

## 14. 附录

### 14.1 Excel COM 常量（源码内定义）

```python
xlUp = -4162          # End(xlUp)
xlDatabase = 1        # PivotCaches().Create SourceType
xlRowField = 1        # PivotField.Orientation
xlColumnField = 2
xlHidden = 0
xlCount = -4112       # DataField.Function
xlDataField = 4
```

### 14.2 文件清单

```
Excel批量处理工具_v2.2/Excel批量处理工具/
├─ Excel批量处理工具.exe          # 发布产物（约 17 MB）
├─ 源码_excel_tool.py             # 完整源码（本档依据，1045 行）
├─ Excel批量处理工具.spec          # PyInstaller 配置
├─ 使用说明.md                     # 面向最终用户
├─ 示例数据/20261204.xlsx          # 588 行真实样例（A1:M1 = 13 列表头）
├─ selftest.log                    # 自检输出
├─ build/  dist/                   # 构建中间目录与产物副本
```

### 14.3 关键常量速查

| 常量 | 值 |
|---|---|
| `DATA_SHEET` | `mdiri-ai_SoduWork_20261204_0906` |
| `DEFAULT_FILE_PATH()` | `<base_dir>/.soduwork-inputs/20261204.xlsx` |
| 输出后缀 | `_已处理` |
| 工作表名 | `数据1透视` / `数据2明细` / `数据2透视` |
| 窗口尺寸 | `780x760`（最小 `700x660`） |
| 日志泵间隔 | 80 ms |
| 落盘等待超时 | GUI 路径 8 s；openpyxl 路径 10 s（重试 3 次，间隔 0.5s×尝试次数） |

### 14.4 术语表

| 术语 | 含义 |
|---|---|
| issues | GitHub Issue 列表，本工具处理的业务对象 |
| open / closed | Issue 当前状态（G 列） |
| 是否回复 | K 列 0/1，表示是否有人回复过 |
| 数据1 | 全表按“创建日期 × 当前状态”的计数透视 |
| 数据2 | 仅 open 的 Issue 按“创建日期 × 是否回复”的计数透视 |
| 昨日数据 | 前一天生成的同样两段描述文字，用于算增量 |
| totals | `run()` 从 Excel 内存读出的透视总计字典 |
