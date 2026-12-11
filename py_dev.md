```markdown
# Harvest 采集分析 · 开发文档

**版本** 1.2 · 2026-12-11
**技术栈** Python 3.10+ · CustomTkinter · Scrapling · asyncio · APScheduler 3.x · PyInstaller
**界面基准** 浅灰画布 `#f5f7f9`、白色卡片、圆角 `12px`、青绿强调色 `#0d9488`、顶部胶囊导航

---

## 1. 项目结构

```
Harvest/
├── main.py                  # 入口：创建主窗口、初始化调度器
├── theme.py                 # 设计令牌（颜色、圆角、字体）
├── paths.py                 # 程序目录 / 配置 / 缓存 / 导出路径
├── config_manager.py        # 配置读写、默认值合并、写权限回退
├── scheduler_service.py     # APScheduler 初始化与任务管理
├── capture_worker.py        # 工作线程 + asyncio + Scrapling 会话
├── ui/
│   ├── app.py               # 主窗口：顶部导航 + 页面容器 + 状态栏
│   ├── page_home.py         # 主页
│   ├── page_export.py       # 导出
│   ├── page_process.py      # 处理
│   ├── page_compare.py      # 对比
│   ├── page_settings.py     # 设置
│   └── widgets.py           # 卡片、胶囊按钮、日志行等复用控件
├── config.json              # 用户配置（首次启动生成）
├── scheduler_jobs.sqlite    # 定时任务持久化（运行时生成）
├── scrapling_cache/         # 自适应选择器与 crawldir
└── exports/                 # 默认导出目录
```

---

## 2. 主题与设计令牌

`theme.py` 集中定义全部视觉常量，UI 代码只引用令牌，不写硬编码颜色。

```python
COLORS = {
    "canvas": "#f5f7f9", "card": "#ffffff",
    "border": "#e2e8f0", "border_soft": "#edf1f5",
    "text": "#0f1b2a", "muted": "#64748b", "muted_light": "#94a3b8",
    "accent": "#0d9488", "accent_dark": "#0f766e", "accent_soft": "#ccfbf1",
    "ok": "#059669", "warn": "#d97706", "danger": "#dc2626",
}
RADIUS = {"card": 12, "sm": 8, "pill": 999}
```

控件映射约定：

| 界面元素 | 实现 | 参数 |
|---|---|---|
| 顶部胶囊导航 | `CTkButton` 组 | `corner_radius=999`，选中 `fg_color=COLORS["text"]` |
| 白色卡片 | 外层 `CTkFrame`(border_soft) + 内层 `CTkFrame`(card) | 内层 `pack(padx=1, pady=1)` 形成 1px 边框 |
| 输入栏 | `CTkEntry` | `fg_color=COLORS["canvas"]`，`border_width=0` |
| 主按钮 | `CTkButton` | `fg_color=COLORS["accent"]`，`hover_color=COLORS["accent_dark"]` |
| 进度条 | `CTkProgressBar` | `progress_color=COLORS["accent"]` |
| 日志列表 | `CTkScrollableFrame` | 每行左侧 6px 圆点按级别着色 |
| 表格 | `CTkScrollableFrame` + 网格 `CTkLabel` | 表头底色 `#fafbfc` |

---

## 3. 路径与配置

### 3.1 程序目录解析

```python
# paths.py
import sys
from pathlib import Path

def get_app_dir() -> Path:
    if getattr(sys, "frozen", False):
        return Path(sys.executable).parent
    return Path(__file__).resolve().parent

def get_config_path() -> Path:        return get_app_dir() / "config.json"
def get_selector_cache_dir() -> Path: return get_app_dir() / "scrapling_cache"
def get_export_dir() -> Path:         return get_app_dir() / "exports"
def get_scheduler_db_path() -> Path:  return get_app_dir() / "scheduler_jobs.sqlite"
```

所有路径默认落在软件解压目录。首次启动若 `config.json` 不存在，从内置 `default_config.json` 复制生成。

### 3.2 写权限回退

启动时在 `get_app_dir()` 下创建临时文件探测写权限；失败则整体回退到 `%APPDATA%/Harvest/`（Windows）或 `~/.harvest/`（macOS/Linux），并在设置页顶部显示一条中性提示条。`config.json`、`scheduler_jobs.sqlite`、`scrapling_cache/`、`exports/` 全部跟随回退后的根目录。

### 3.3 配置结构

```json
{
  "version": 2,
  "capture": {
    "concurrency": 4, "delay_ms": 800, "timeout_sec": 30,
    "user_agent": "Harvest/1.2", "fetch_mode": "http",
    "auto_save_selector": true
  },
  "paths": {
    "selector_cache": "scrapling_cache",
    "export_dir": "exports",
    "scheduler_db": "scheduler_jobs.sqlite"
  },
  "schedule": {
    "enabled": true,
    "jobs": [
      {
        "id": "daily_morning", "name": "每日晨间采集",
        "repo_url": "https://github.com/owner/repo",
        "trigger": "cron", "trigger_args": {"hour": 9, "minute": 0},
        "enabled": true, "misfire_grace_time": 3600, "coalesce": true
      }
    ]
  },
  "ui": {"notify_on_complete": true, "keep_batch_history": true, "log_verbose": true}
}
```

加载时与默认值做字段级合并，缺失字段自动补全，避免旧版本配置导致崩溃。设置页的路径项支持相对路径（相对 `get_app_dir()`）与绝对路径，加载时统一 `resolve()`。

---

## 4. 五个页面

### 4.1 主页

- **采集输入栏**：`CTkEntry` + “开始采集”按钮，回车与按钮共用同一 handler。
- **采集状态**：按钮点击后切换为“停止采集”，向工作线程发送停止标志。
- **KPI 卡**：已采集页面数、有效条目、异常数、耗时；耗时由 `after(1000)` 独立计时器维护。
- **日志列表**：`CTkScrollableFrame` 逐条追加并自动滚底；定时触发的日志首行标注 `[定时]`。
- **最近记录**：每次采集完成写入 `batches/<timestamp>.json` 摘要，表格展示近 24 小时，摘要含 `trigger_source` 字段（`"manual"` 或 `"scheduled:<job_id>"`）。

### 4.2 导出页

- 三种格式：CSV（标准库 `csv`）、JSON/JSONL（Scrapling `result.items.to_json()` / `.to_jsonl()`）。
- 导出目录默认 `get_export_dir()`，设置中可改。
- 导出前检查目标目录存在且可写，失败时在页内显示 `danger` 色提示条，不弹窗。

### 4.3 处理页

- **流水线步骤条**：`CTkFrame` + `CTkLabel` 手动绘制，当前步骤用 `accent` 圆点 + `accent_soft` 外圈光晕。
- **规则开关**：`CTkSwitch`，变更即写入配置 `processing` 节点。
- **字段映射表**：`CTkScrollableFrame` 网格布局，行级“编辑”打开 `CTkToplevel` 弹窗选择源字段。

### 4.4 对比页

- 两个批次选择器用 `CTkOptionMenu`，选项来自 `batches/` 摘要文件名。
- 差异在 Python 侧计算，`diff_up` / `diff_down` / `diff_same` 分别用 ok / danger / muted 文字色。结果不持久化。

### 4.5 设置页

- 配置文件路径展示 + “打开所在文件夹”（`os.startfile` / `subprocess.Popen` 按平台分发）。
- 采集参数：并发、间隔、超时、UA、fetch_mode，保存时校验数值范围。
- 路径自定义：选择器缓存目录、导出目录各配“浏览…”按钮（`tkinter.filedialog.askdirectory`），选完写回并立即生效。
- 定时任务管理区：任务列表、启用开关、新建/编辑/删除、下次触发时间预览。
- 写权限回退提示条仅在实际回退时显示。

---

## 5. Scrapling 集成

### 5.1 取数模式

| 场景 | 调用 |
|---|---|
| 常规页面 | `FetcherSession(impersonate="chrome")` |
| 反爬站点 | `StealthyFetcher.fetch(solve_cloudflare=True)` |
| JS 渲染 | `DynamicFetcher.fetch(network_idle=True)` |
| 多页/深度采集 | `Spider` 子类，`start_urls` + `async parse` |

### 5.2 会话生命周期

每个采集批次创建一次会话，批次内复用，结束关闭。手动与定时采集共用同一套会话管理逻辑。

### 5.3 自适应选择器

`page.css(selector, auto_save=True)` 首次保存签名，后续 `adaptive=True` 在改版后重定位。签名存储目录固定为 `get_selector_cache_dir()`，随软件目录迁移。

---

## 6. 异步架构

Tk 主循环是单线程的，采集逻辑必须放在独立线程中运行。手动采集与定时采集**共用同一个入口** `start_capture(url, trigger_source)`。

```
主线程（Tk 事件循环）
    ├── 手动点击“开始采集” ──┐
    ├── 定时触发（调度线程）─┤──> trigger_queue
    │                        ▼
    └── after(100) 轮询 ui_queue ← 工作线程 threading.Thread
                                    └── asyncio.run(capture_main(...))
                                          ├── Scrapling 会话采集
                                          └── ui_queue.put(("progress"|"log"|"done", ...))
```

约束：**所有 CTk 控件更新只在主线程发生**。工作线程与调度线程只负责 `put()` 消息，不触碰 UI 对象。

```python
# capture_worker.py
import asyncio, threading, queue
from scrapling.fetchers import FetcherSession

def start_capture(url, trigger_source, ui_queue, config, stop_event):
    def worker():
        asyncio.run(_capture(url, trigger_source, ui_queue, config, stop_event))
    threading.Thread(target=worker, daemon=True).start()

async def _capture(url, source, ui_queue, config, stop_event):
    async with FetcherSession(impersonate="chrome", timeout=config["timeout_sec"]) as s:
        try:
            page = await s.fetch(url)
            items = page.css(config["selector"], auto_save=True)
            ui_queue.put(("done", source, len(items)))
        except Exception as e:
            ui_queue.put(("log", "err", f"{url}: {e}"))
```

主线程 `poll_ui_queue` 消费消息，更新进度条、日志、KPI 卡。

---

## 7. 定时爬取

### 7.1 调度器初始化

使用 `BackgroundScheduler` + `SQLAlchemyJobStore` 持久化到 `get_scheduler_db_path()`。在 Tk 主窗口控件全部创建完毕后启动，通过 `after(0, init_scheduler)` 触发，避免 UI 未就绪时任务回调已运行。

```python
# scheduler_service.py
from apscheduler.schedulers.background import BackgroundScheduler
from apscheduler.jobstores.sqlalchemy import SQLAlchemyJobStore

def init_scheduler(config, trigger_queue):
    scheduler = BackgroundScheduler(
        jobstores={"default": SQLAlchemyJobStore(
            url=f"sqlite:///{get_scheduler_db_path()}")},
        timezone="Asia/Shanghai",
        job_defaults={"max_instances": 1, "coalesce": True,
                      "misfire_grace_time": 3600},
    )
    for job in config["schedule"]["jobs"]:
        if job["enabled"]:
            scheduler.add_job(
                _scheduled_callback, trigger=job["trigger"],
                id=job["id"], args=[job["id"], trigger_queue],
                replace_existing=True,
                misfire_grace_time=job["misfire_grace_time"],
                **job["trigger_args"],
            )
    scheduler.start()
    return scheduler

def _scheduled_callback(job_id, trigger_queue):
    # 调度线程中执行，只投递信号，不触碰 UI
    trigger_queue.put(("scheduled", job_id))
```

### 7.2 触发到执行的链路

```
APScheduler 调度线程
  └── _scheduled_callback(job_id) → trigger_queue.put(...)
        └── 主线程 poll 消费
              └── 读取 job 的 repo_url → start_capture(url, f"scheduled:{job_id}", ...)
                    └── 工作线程 asyncio.run + 独立 crawldir
```

### 7.3 crawldir 隔离

Scrapling `Spider` 的 `crawldir` 用于断点恢复。定时运行每次必须使用独立目录，防止上次断点被下次加载：

- 定时：`scrapling_cache/scheduled/<job_id>/<YYYYMMDD_HHMMSS>/`
- 手动：`scrapling_cache/manual/<YYYYMMDD_HHMMSS>/`

保留最近 N 次（可配置），更早的目录在批次清理时删除。

### 7.4 任务管理操作

| 操作 | 实现 |
|---|---|
| 新建/编辑 | 弹窗配置 URL、trigger、参数、enabled、grace_time → 写入 `config.json` 的 `schedule.jobs` + `scheduler.add_job(..., replace_existing=True)` |
| 启用/停用 | `scheduler.pause_job(id)` / `resume_job(id)`，同步更新配置 `enabled` |
| 删除 | `scheduler.remove_job(id)`，从配置数组移除 |
| 下次触发预览 | 主线程周期性读取 `scheduler.get_job(id).next_run_time`，禁止跨线程直接读取 |

启动时以 `config.json` 为权威来源，对 `enabled: true` 的任务用显式 `id` + `replace_existing=True` 重新注册，`scheduler_jobs.sqlite` 保留运行状态。

### 7.5 软件未运行时的边界

`BackgroundScheduler` 依附于软件进程，软件关闭后定时任务不触发。Harvest 的处理方式：

1. 每个任务配置 `misfire_grace_time`，软件重启后若当前时间在错过触发的宽限窗口内则补跑一次；`coalesce=True` 保证多次错过只补一次。
2. 设置页定时任务区顶部显示中性说明：“定时任务需要软件保持运行才能触发。关闭期间错过的任务，重新打开后按宽限时间决定是否补跑。”
3. 不注册系统服务或 Windows 任务计划，保持解压即用的交付形态。

### 7.6 关闭流程

主窗口关闭事件中：

```python
scheduler.shutdown(wait=False)
stop_event.set()      # 通知工作线程退出
```

持久化存储保证未完成任务定义不丢失。

---

## 8. 打包

PyInstaller `--onedir` 模式（`--onefile` 会解压到临时目录，配置文件无法稳定留在软件目录）：

```bash
pyinstaller --onedir --windowed --name Harvest \
  --add-data "default_config.json:." \
  --hidden-import scrapling \
  --hidden-import apscheduler.schedulers.background \
  --hidden-import apscheduler.jobstores.sqlalchemy \
  --hidden-import sqlalchemy \
  main.py
```

生成文件夹中 `Harvest.exe` 与 `config.json`、`scheduler_jobs.sqlite`、`scrapling_cache/`、`exports/` 并列，整个文件夹拷贝即可迁移。

---

## 9. 依赖

```
customtkinter>=5.2
scrapling[fetchers]>=0.4
apscheduler==3.11.2
apscheduler[sqlalchemy]
sqlalchemy>=2.0
```

`asyncio`、`queue`、`threading`、`json`、`pathlib`、`csv` 为标准库，无需声明。
```
