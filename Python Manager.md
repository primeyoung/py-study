# Python Manager
## 产品需求、技术架构与开发实施文档

> 项目定位：轻量级、开源、图形化 Python 环境管理器  
> 开发平台：Windows 11 优先  
> 环境引擎：Conda  
> 基础发行版：Miniforge  
> GUI 框架：PySide6  
> 项目许可证：MIT（项目自身代码）  
> 发行方式：绿色便携版（Portable）+ 标准安装版（Installer）

---

# 一、项目介绍

## 1.1 项目定位

Python Manager 是一款面向 Windows 用户的轻量级 Python 环境管理软件。

项目以 Conda 为核心环境管理引擎，以 Miniforge 为基础 Python 发行方案，通过图形化界面帮助用户完成 Python 环境的安装、创建、管理、检测、清理和卸载。

项目借鉴 Anaconda Navigator 的环境管理体验，但不追求复制完整的 Anaconda 功能，而是专注于 Python 环境本身。

核心目标：

**让普通用户无需掌握复杂的命令行操作，也能完成 Python 环境的安装、管理、检测和彻底清理。**

## 1.2 核心设计原则

1. 轻量化：不预装大量不必要的 Python 库。
2. 图形化：核心操作均可通过 GUI 完成。
3. 易用性：降低 Python 环境部署和维护门槛。
4. 稳定性：环境操作有日志、错误提示和恢复机制。
5. 安全性：卸载和清理前必须检测、确认。
6. 开放性：采用开源组件，方便社区二次开发。
7. 可扩展性：预留后续多环境引擎和插件扩展能力。

## 1.3 目标用户

- Python 初学者。
- Windows Python 开发人员。
- AI 应用开发者。
- 需要管理多个 Python 版本的用户。
- 希望清理旧 Python 环境、重新部署的用户。
- 不希望使用命令行管理 Python 的用户。

---

# 二、产品功能规划

## 2.1 功能模块总览

| 模块 | 功能 | 优先级 |
|---|---|---|
| Python 安装 | 安装 Miniforge、初始化环境 | P0 |
| 环境扫描 | 检测当前电脑已有 Python 环境 | P0 |
| 环境管理 | 创建、删除、查看、克隆环境 | P0 |
| 环境检测 | 检查 Python、Conda、Pip 是否正常 | P0 |
| 完整卸载 | 卸载 Python 发行版和清理残留 | P0 |
| 环境变量管理 | 检测和清理 PATH 等配置 | P0 |
| 日志管理 | 操作记录、错误报告 | P0 |
| 绿色便携版 | 解压运行 | P0 |
| 标准安装版 | Windows 安装程序 | P0 |
| 包管理 | 安装、卸载、查询 Python 包 | P1 |
| 环境导入导出 | environment.yml | P1 |
| 镜像源管理 | Conda-forge 镜像配置 | P1 |
| 环境克隆 | 复制已有环境 | P1 |
| 环境修复 | 常见故障诊断与修复 | P1 |
| 环境模板 | AI、Web、数据分析环境 | P2 |
| 自动更新 | 软件版本更新 | P2 |
| 插件系统 | 扩展第三方功能 | P2 |

## 2.2 软件导航结构

建议采用以下导航：

```text
Python Manager
│
├── 总览 Dashboard
│   ├── 软件状态
│   ├── Conda 状态
│   ├── Python 环境数量
│   └── 快捷操作
│
├── 环境扫描 Environment Scan
│   ├── 扫描当前电脑
│   ├── Python 安装列表
│   ├── Conda 发行版列表
│   ├── 虚拟环境列表
│   ├── 环境变量分析
│   └── 扫描报告
│
├── Python 环境 Environments
│   ├── 环境列表
│   ├── 新建环境
│   ├── 删除环境
│   ├── 克隆环境
│   ├── 环境详情
│   └── 环境导入导出
│
├── 环境检测 Health Check
│   ├── Conda 检测
│   ├── Python 检测
│   ├── Pip 检测
│   ├── 依赖检测
│   ├── 路径检测
│   └── 检测报告
│
├── 清理卸载 Cleanup
│   ├── Python 环境卸载
│   ├── Conda 发行版卸载
│   ├── 虚拟环境清理
│   ├── 缓存清理
│   ├── 环境变量清理
│   ├── 注册表残留清理
│   └── 卸载报告
│
├── 软件包 Packages
│   ├── Conda 包管理
│   ├── Pip 包管理
│   └── 包搜索
│
└── 设置 Settings
    ├── Runtime 路径
    ├── 下载源
    ├── 镜像源
    ├── 软件更新
    ├── 日志设置
    └── 关于软件
```

---

# 三、技术架构

## 3.1 技术选型

| 技术 | 用途 | 选择理由 |
|---|---|---|
| Python | 主开发语言 | 与 Conda 生态一致 |
| PySide6 | GUI | 成熟的桌面应用框架 |
| Conda | 环境管理引擎 | 支持环境和依赖管理 |
| Miniforge | 基础发行版 | 轻量、社区驱动 |
| SQLite | 配置存储 | 无需独立数据库 |
| PyInstaller | 程序打包 | 生成 Windows 可执行文件 |
| Inno Setup | 安装程序 | 制作标准安装包 |
| GitHub Actions | CI/CD | 自动测试和发布 |
| pytest | 自动测试 | 单元测试和集成测试 |

## 3.2 总体架构

```text
Python Manager
│
├── GUI Layer
│   └── PySide6
│
├── Application Layer
│   ├── Environment Service
│   ├── Scan Service
│   ├── Health Check Service
│   ├── Cleanup Service
│   ├── Package Service
│   └── Runtime Service
│
├── Core Layer
│   ├── Conda Engine
│   ├── Python Detector
│   ├── Environment Detector
│   ├── Uninstall Engine
│   ├── Registry Manager
│   ├── PATH Manager
│   └── Process Manager
│
├── Storage Layer
│   ├── SQLite
│   ├── JSON Config
│   └── Logs
│
└── Runtime
    └── Miniforge
        ├── Conda
        ├── Python
        ├── Pip
        └── Environments
```

## 3.3 模块职责

### GUI Layer

负责：

- 页面展示。
- 用户交互。
- 操作状态显示。
- 检测结果展示。
- 错误提示。

### Application Layer

负责：

- 业务流程。
- 调用底层服务。
- 操作权限控制。
- 任务状态管理。
- 结果汇总。

### Core Layer

负责：

- Conda 命令执行。
- Python 环境扫描。
- Python 运行检测。
- 文件及注册表检测。
- 环境卸载。
- PATH 清理。

### Storage Layer

负责：

- 保存软件配置。
- 保存已识别环境信息。
- 保存操作历史。
- 保存扫描结果。
- 保存卸载报告。

---

# 四、Python 环境扫描系统

这是 Python Manager 的核心新增功能。

## 4.1 功能目标

用户安装 Python Manager 后，可以扫描当前 Windows 电脑，自动识别已有的 Python 环境。

扫描范围不仅包括 Conda，还应包含其他常见 Python 安装方式。

目标是回答以下问题：

1. 当前电脑安装了多少个 Python？
2. 每个 Python 的版本是什么？
3. Python 安装在哪里？
4. 哪些 Python 来自 Conda？
5. 哪些 Python 来自官方安装器？
6. 哪些属于虚拟环境？
7. 哪些环境已经失效？
8. 当前系统默认使用哪个 Python？
9. 是否存在多个 Python 路径冲突？
10. 是否存在可以清理的历史残留？

## 4.2 需要识别的环境类型

| 类型 | 检测对象 | 优先级 |
|---|---|---|
| 官方 Python | python.org 安装版本 | P0 |
| Miniforge | Miniforge | P0 |
| Miniconda | Miniconda | P0 |
| Anaconda | Anaconda Distribution | P0 |
| Conda 环境 | Conda envs | P0 |
| venv | Python 虚拟环境 | P0 |
| virtualenv | Virtualenv 环境 | P1 |
| WinPython | 便携式 Python | P1 |
| Microsoft Store Python | Windows 应用商店版本 | P1 |
| uv 管理环境 | uv Python 和虚拟环境 | P1 |
| pyenv-win | pyenv-win 管理的版本 | P2 |
| Embeddable Python | Python 嵌入式发行版 | P2 |

注意：

虚拟环境通常不具备独立卸载程序，不能与完整 Python 发行版混为一谈。

扫描时必须区分：

- Python 发行版。
- Conda 根环境。
- Conda 子环境。
- venv/virtualenv。
- 便携式 Python。
- 项目内部 Python 环境。

## 4.3 扫描数据来源

建议采用多来源扫描，避免仅依赖 PATH。

### A. Windows PATH

检测：

- 用户 PATH。
- 系统 PATH。
- PATH 中的 python.exe。
- PATH 中的 pythonw.exe。
- PATH 中的 Scripts 目录。

### B. Windows 注册表

检测常见 Python 注册信息：

```text
HKEY_CURRENT_USER\Software\Python
HKEY_LOCAL_MACHINE\Software\Python
HKEY_LOCAL_MACHINE\Software\WOW6432Node\Python
```

同时检测 Windows 卸载程序注册信息：

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Uninstall
```

### C. 文件系统

检测常见位置：

```text
%LOCALAPPDATA%\Programs\Python

%LOCALAPPDATA%\Microsoft\WindowsApps

%USERPROFILE%\anaconda3

%USERPROFILE%\miniconda3

%USERPROFILE%\miniforge3

C:\ProgramData\Anaconda3

C:\ProgramData\Miniconda3

C:\Python*

%USERPROFILE%\Envs
```

以上只是候选扫描位置，不应将扫描结果当作安装事实。

### D. Conda 命令

如果检测到 Conda：

```powershell
conda info --json

conda env list --json

conda config --show-sources --json
```

获取：

- Conda 版本。
- Conda 根目录。
- 环境目录。
- 环境列表。
- 软件源配置。

### E. Python 解释器检测

对每一个候选 python.exe 执行：

```powershell
python.exe --version
```

以及：

```powershell
python.exe -c "import sys,json; print(json.dumps({'version':sys.version,'executable':sys.executable,'prefix':sys.prefix,'base_prefix':sys.base_prefix}))"
```

必须使用扫描得到的绝对路径执行，不依赖当前系统 PATH。

## 4.4 扫描结果数据结构

建议统一成以下数据结构：

```json
{
  "name": "Python 3.11",
  "type": "official",
  "version": "3.11.9",
  "executable": "C:/Python311/python.exe",
  "root_path": "C:/Python311",
  "source": "python.org",
  "is_valid": true,
  "is_default": false,
  "is_conda": false,
  "is_virtual_env": false,
  "scan_status": "success"
}
```

建议字段：

| 字段 | 含义 |
|---|---|
| name | 环境名称 |
| type | 环境类型 |
| version | Python 版本 |
| executable | Python 解释器路径 |
| root_path | 环境根目录 |
| source | 来源 |
| is_valid | 是否可正常运行 |
| is_default | 是否为当前默认解释器 |
| is_conda | 是否属于 Conda |
| is_virtual_env | 是否为虚拟环境 |
| scan_status | 扫描状态 |

## 4.5 扫描结果页面

建议采用表格：

| 环境名称 | 版本 | 类型 | 路径 | 状态 |
|---|---|---|---|---|
| Python 3.11 | 3.11.9 | 官方版 | C:\Python311 | 正常 |
| Miniforge | 3.13 | Conda | C:\miniforge3 | 正常 |
| AI-Dev | 3.11 | Conda 环境 | ... | 正常 |
| Web-Dev | 3.12 | venv | ... | 正常 |

支持：

- 全部环境。
- 正常环境。
- 异常环境。
- Conda 环境。
- 官方 Python。
- 虚拟环境。
- 失效路径。

支持按照版本、类型、路径排序。

## 4.6 扫描原则

1. 扫描操作默认只读。
2. 不自动修改系统 PATH。
3. 不自动删除任何文件。
4. 不自动卸载已有 Python。
5. 不扫描用户没有权限访问的目录。
6. 扫描结果需要记录来源和可信程度。
7. 同一解释器从不同来源被发现时需要去重。
8. 不将 WindowsApps 中的 Python 启动别名直接判定为完整 Python 安装。
9. 不将一个 Conda 子环境误判成独立 Conda 发行版。
10. 不把项目内部 venv 误判成可独立卸载的 Python 安装。

---

# 五、完整清理与卸载系统

这是 Python Manager 的另一项核心功能。

## 5.1 功能定位

提供 Windows Python 环境的统一清理和卸载能力。

用户可以先扫描电脑，再选择需要卸载的 Python 环境。

目标：

- 卸载不再使用的 Python 发行版。
- 清理失效虚拟环境。
- 清理旧 Conda 环境。
- 清理 Conda 缓存。
- 清理无效 PATH 配置。
- 清理相关注册表残留。
- 清理旧版本配置文件。
- 生成完整卸载报告。

重要原则：

**完整清理不等于无差别删除所有 Python 相关文件。**

系统必须识别文件归属、环境类型和用户数据，避免误删其他应用依赖的 Python。

## 5.2 卸载对象分类

| 对象 | 处理方式 | 优先级 |
|---|---|---|
| 官方 Python | 调用官方卸载程序 | P0 |
| Miniforge | 调用对应卸载流程 | P0 |
| Miniconda | 调用对应卸载流程 | P0 |
| Anaconda | 调用对应卸载流程 | P0 |
| Conda 子环境 | Conda 删除环境 | P0 |
| venv | 删除对应虚拟环境目录 | P0 |
| virtualenv | 删除对应环境目录 | P1 |
| WinPython | 按便携版处理 | P1 |
| Pip 缓存 | 可选清理 | P1 |
| Conda 缓存 | Conda 清理命令 | P1 |
| 无效 PATH | 选择性清理 | P0 |
| 注册表残留 | 选择性清理 | P0 |
| 用户配置 | 备份后选择性清理 | P0 |

## 5.3 卸载分级

建议设计三种清理模式。

### 模式 A：标准卸载

适合普通用户。

处理：

- 调用原有安装程序的卸载入口。
- 删除用户明确选择的虚拟环境。
- 清理确认无效的 PATH 项。
- 保留用户配置和缓存。

### 模式 B：完整清理

适合重新部署 Python 环境的用户。

处理：

- 卸载选定的 Python 发行版。
- 删除选定的 Conda 环境。
- 清理对应的 Python 安装目录。
- 清理对应的 Pip 缓存。
- 清理对应的 Conda 缓存。
- 清理确认属于目标软件的 PATH 项。
- 清理确认属于目标软件的注册表项。
- 清理用户明确选择的配置目录。

### 模式 C：高级自定义清理

适合高级用户。

允许：

- 自行选择 Python 安装目录。
- 自行选择虚拟环境。
- 自行选择缓存目录。
- 自行选择 PATH 项。
- 自行选择注册表项。
- 导出清理计划。
- 逐项执行删除。

高级模式不得默认勾选系统级目录或不确定归属的文件。

## 5.4 卸载前的安全检测

卸载操作前必须完成：

1. 检查目标 Python 是否正在运行。
2. 检查目标 Conda 环境是否被其他进程使用。
3. 检查目标目录是否属于其他软件。
4. 检查 PATH 是否被其他程序共享。
5. 检查目标环境是否包含用户数据。
6. 检查是否有其他 Python 环境依赖目标目录。
7. 检查是否正在卸载 Python Manager 自己的 Runtime。
8. 生成待删除文件及配置清单。

对于无法确认归属的文件：

- 默认保留。
- 标记为待确认。
- 不允许静默删除。

## 5.5 PATH 清理规则

需要处理：

用户 PATH：

```text
HKEY_CURRENT_USER\Environment
```

系统 PATH：

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
```

可能涉及的 Python 路径：

```text
C:\Python311

C:\Python311\Scripts

C:\Users\User\miniforge3

C:\Users\User\miniforge3\Scripts

C:\Users\User\miniforge3\Library\bin
```

处理规则：

1. 精确匹配路径，不进行模糊删除。
2. 仅删除明确属于目标安装的路径。
3. 保留其他 Python 安装的路径。
4. 保留用户自定义路径。
5. 修改前备份原始 PATH。
6. 修改后验证环境变量。
7. 使用 Windows 环境变量变更通知机制刷新配置。

不得直接清空整个 PATH。

## 5.6 注册表清理规则

可能涉及：

```text
HKEY_CURRENT_USER\Software\Python

HKEY_LOCAL_MACHINE\Software\Python

HKEY_LOCAL_MACHINE\Software\WOW6432Node\Python
```

以及对应卸载信息：

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Uninstall
```

处理规则：

- 只处理能够确认归属的目标软件注册表项。
- 删除前导出注册表备份。
- 不清理不确定归属的项。
- 不直接删除整个 Python 注册表根目录。
- 保留其他版本和其他软件注册信息。

WindowsApps 和 Microsoft Store 的应用注册信息应通过 Windows 应用卸载机制处理，不得直接删除受系统管理的目录。

## 5.7 Conda 清理

对于 Conda 环境，应优先调用 Conda 自身接口。

删除指定环境：

```powershell
conda env remove -n ai-dev -y
```

清理 Conda 缓存：

```powershell
conda clean --all -y
```

环境导出：

```powershell
conda env export -n ai-dev
```

不得通过直接删除 Conda 环境目录替代正常的 Conda 删除流程，除非 Conda 已损坏并经过明确确认。

## 5.8 卸载执行流程

```mermaid
flowchart TD
    A["启动环境扫描"] --> B["识别 Python 安装"]
    B --> C["识别环境及文件归属"]
    C --> D["用户选择卸载对象"]
    D --> E["生成清理计划"]
    E --> F["展示文件和配置清单"]
    F --> G{"用户确认？"}
    G -->|否| H["取消操作"]
    G -->|是| I["备份配置及注册表"]
    I --> J["执行官方卸载程序或 Conda 卸载"]
    J --> K["清理选定的残留文件"]
    K --> L["清理选定的 PATH 项"]
    L --> M["清理确认归属的注册表项"]
    M --> N["重新扫描电脑"]
    N --> O["生成卸载报告"]
```

## 5.9 卸载报告

每次卸载完成后，生成报告：

```json
{
  "operation": "uninstall",
  "target": "Miniforge",
  "status": "success",
  "removed": [
    "C:/Users/User/miniforge3"
  ],
  "preserved": [
    "C:/Users/User/projects/ai-project/.venv"
  ],
  "registry_cleaned": true,
  "path_cleaned": true,
  "backup_created": true,
  "timestamp": "2026-12-03T15:00:00"
}
```

报告应明确：

- 已卸载内容。
- 已清理内容。
- 保留内容。
- 清理失败内容。
- 备份位置。
- 是否需要重启。
- 是否需要重新扫描。

## 5.10 特别安全要求

以下内容必须作为不可违反的规则：

1. 禁止静默卸载。
2. 禁止未经确认批量删除 Python。
3. 禁止自动删除所有 PATH 中的 Python 路径。
4. 禁止自动删除整个用户目录下的 Python 文件夹。
5. 禁止自动清理其他应用的 Python Runtime。
6. 禁止默认删除项目内的 `.venv`。
7. 禁止将 Windows 系统管理的 Python 启动别名当作普通文件删除。
8. 禁止无备份修改系统级注册表。
9. 禁止删除 Python Manager 自身正在运行的文件。
10. 删除失败时必须保留日志和错误信息。

建议卸载系统采用：

**扫描 → 识别 → 分类 → 预览 → 备份 → 用户确认 → 执行 → 复检 → 报告。**

---

# 六、Python 环境管理模块

## 6.1 环境列表

展示：

- 环境名称。
- Python 版本。
- Conda 版本。
- 环境路径。
- 环境大小（可选估算）。
- 环境类型。
- 运行状态。

## 6.2 创建环境

用户可通过 GUI 选择：

- 环境名称。
- Python 版本。
- 安装位置。
- 是否安装 Pip。

底层命令：

```powershell
conda create -n ai-dev python=3.11 pip -y --json
```

## 6.3 删除环境

支持：

- 删除指定 Conda 环境。
- 删除指定 venv。
- 删除前检测项目引用。
- 删除前确认。
- 保留环境配置导出文件。

base 环境必须设置保护机制，不允许普通用户误删。

## 6.4 环境克隆

```powershell
conda create -n ai-dev-copy --clone ai-dev -y --json
```

## 6.5 环境导出

```powershell
conda env export -n ai-dev
```

## 6.6 环境导入

```powershell
conda env create -f environment.yml
```

---

# 七、环境健康检测模块

## 7.1 检测项目

| 检测项目 | 检测方法 |
|---|---|
| Conda | conda info --json |
| Python | python.exe --version |
| Python 路径 | sys.executable |
| Python 版本 | sys.version |
| Pip | python -m pip --version |
| 标准库 | 导入 json、os、sys |
| 第三方包 | 测试导入 |
| 环境隔离 | sys.prefix 和 sys.base_prefix |
| 文件权限 | 读写测试 |
| 环境路径 | 文件存在及可访问性 |

## 7.2 检测脚本

```python
import sys
import os
import json
import subprocess

result = {
    "python_version": sys.version,
    "python_path": sys.executable,
    "prefix": sys.prefix,
    "base_prefix": sys.base_prefix,
    "json_test": True,
    "pip_test": False
}

try:
    subprocess.run(
        [sys.executable, "-m", "pip", "--version"],
        capture_output=True,
        text=True,
        check=True
    )
    result["pip_test"] = True
except Exception:
    result["pip_test"] = False

print(json.dumps(result, ensure_ascii=False))
```

## 7.3 检测结果

分为：

- 正常：所有核心项目通过。
- 警告：存在非关键问题。
- 异常：Python 或 Conda 无法正常工作。
- 未知：无法确定环境状态。

检测结果应提供详细错误信息及修复建议。

---

# 八、GUI 界面设计

## 8.1 整体风格

建议：

- 简洁现代。
- 轻量化。
- 类似 Windows 11 设置界面。
- 支持浅色和深色模式。
- 操作区域清晰。
- 避免复杂的多级菜单。

## 8.2 主界面

```text
┌──────────────────────────────────────────────┐
│ Python Manager                  设置    关于 │
├──────────────┬───────────────────────────────┤
│              │                               │
│  总览        │  Python 环境总览               │
│              │                               │
│  环境扫描    │  Python 环境：3               │
│              │  Conda 状态：正常             │
│  Python 环境 │  检测状态：正常               │
│              │                               │
│  环境检测    │  ┌─────────────────────────┐  │
│              │  │ 环境名称  版本  状态    │  │
│  清理卸载    │  │ base      3.13  正常    │  │
│              │  │ ai-dev    3.11  正常    │  │
│  软件包      │  │ web-dev   3.12  正常    │  │
│              │  └─────────────────────────┘  │
│              │                               │
│              │  [新建环境] [扫描] [检测]     │
│              │                               │
└──────────────┴───────────────────────────────┘
```

## 8.3 环境扫描页面

需要展示：

- 扫描进度。
- 发现的环境数量。
- 环境来源。
- Python 版本。
- 环境路径。
- 是否正常。
- 是否可以卸载。

提供操作：

- 重新扫描。
- 查看详情。
- 检测环境。
- 导出扫描报告。
- 选择卸载。

## 8.4 清理卸载页面

建议采用三步操作：

第一步：选择卸载对象。

第二步：查看将要删除的内容。

第三步：确认执行并生成报告。

必须区分：

- 必须删除。
- 可选删除。
- 建议保留。
- 无法确认归属。

---

# 九、绿色版和安装版

## 9.1 绿色便携版

目录建议：

```text
PythonManager-Portable/
│
├── PythonManager.exe
│
├── runtime/
│   └── miniforge/
│
├── config/
│   └── settings.json
│
├── data/
│   └── environments.db
│
├── logs/
│
├── cache/
│
└── licenses/
```

特点：

- 解压即用。
- 不要求系统预装 Python。
- 不强制修改系统 PATH。
- 运行时和配置尽量独立。
- 支持迁移。
- 支持卸载和清理。

注意：便携版迁移后必须执行路径检测，不能假定 Conda 环境目录可直接移动。

## 9.2 标准安装版

建议路径：

```text
%LOCALAPPDATA%\Programs\PythonManager
```

运行环境：

```text
%LOCALAPPDATA%\PythonManager\Runtime
```

用户配置：

```text
%APPDATA%\PythonManager
```

日志：

```text
%LOCALAPPDATA%\PythonManager\Logs
```

下载缓存：

```text
%LOCALAPPDATA%\PythonManager\Cache
```

## 9.3 Runtime 分离原则

GUI 和 Python Runtime 必须独立管理。

更新 Python Manager 时：

- 不应默认删除现有 Conda 环境。
- 不应默认重装 Miniforge。
- 不应覆盖用户配置。
- 应保留用户环境。
- 卸载软件时允许选择是否同时卸载 Runtime。

---

# 十、项目目录结构

```text
python-manager/
│
├── README.md
├── DEVELOPMENT_PLAN.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── THIRD_PARTY_NOTICES.md
├── pyproject.toml
│
├── docs/
│   ├── architecture.md
│   ├── installation.md
│   ├── portable-edition.md
│   ├── environment-management.md
│   ├── environment-scanning.md
│   ├── environment-health-check.md
│   ├── cleanup-and-uninstall.md
│   ├── security.md
│   └── licensing.md
│
├── src/
│   └── python_manager/
│       │
│       ├── main.py
│       │
│       ├── core/
│       │   ├── conda_engine.py
│       │   ├── process_manager.py
│       │   ├── environment_manager.py
│       │   ├── package_manager.py
│       │   ├── runtime_manager.py
│       │   ├── python_detector.py
│       │   ├── environment_scanner.py
│       │   ├── uninstall_engine.py
│       │   ├── registry_manager.py
│       │   └── path_manager.py
│       │
│       ├── services/
│       │   ├── environment_service.py
│       │   ├── scan_service.py
│       │   ├── health_checker.py
│       │   ├── cleanup_service.py
│       │   ├── backup_service.py
│       │   ├── report_service.py
│       │   ├── config_service.py
│       │   └── log_service.py
│       │
│       ├── ui/
│       │   ├── main_window.py
│       │   ├── dashboard.py
│       │   ├── scan_page.py
│       │   ├── environment_page.py
│       │   ├── health_page.py
│       │   ├── cleanup_page.py
│       │   ├── package_page.py
│       │   └── settings_page.py
│       │
│       ├── models/
│       │   ├── environment.py
│       │   ├── scan_result.py
│       │   ├── cleanup_plan.py
│       │   ├── health_report.py
│       │   └── uninstall_report.py
│       │
│       ├── database/
│       │   └── database.py
│       │
│       └── resources/
│           ├── icons/
│           └── styles/
│
├── installer/
│   ├── build_portable.py
│   ├── build_installer.py
│   └── setup.iss
│
├── tests/
│   ├── test_conda_engine.py
│   ├── test_environment.py
│   ├── test_python_detector.py
│   ├── test_environment_scanner.py
│   ├── test_health_checker.py
│   ├── test_cleanup_service.py
│   ├── test_uninstall_engine.py
│   └── test_runtime_manager.py
│
├── scripts/
│   ├── dev_setup.ps1
│   └── build.ps1
│
└── .github/
    └── workflows/
        ├── test.yml
        └── release.yml
```

---

# 十一、数据库设计

建议使用 SQLite。

## 11.1 environments 表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INTEGER | 主键 |
| name | TEXT | 环境名称 |
| version | TEXT | Python 版本 |
| path | TEXT | 环境路径 |
| type | TEXT | 环境类型 |
| source | TEXT | 环境来源 |
| status | TEXT | 环境状态 |
| created_at | TEXT | 创建时间 |

## 11.2 scan_records 表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INTEGER | 主键 |
| scan_time | TEXT | 扫描时间 |
| environment_count | INTEGER | 发现环境数量 |
| valid_count | INTEGER | 正常环境数量 |
| invalid_count | INTEGER | 异常环境数量 |
| report_path | TEXT | 报告路径 |

## 11.3 cleanup_records 表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | INTEGER | 主键 |
| target | TEXT | 卸载目标 |
| operation | TEXT | 操作类型 |
| status | TEXT | 操作状态 |
| backup_path | TEXT | 备份位置 |
| removed_items | TEXT | 删除内容 |
| preserved_items | TEXT | 保留内容 |
| created_at | TEXT | 操作时间 |

## 11.4 app_settings 表

保存：

- Runtime 路径。
- 下载源。
- 镜像配置。
- 默认环境路径。
- 主题设置。
- 日志设置。
- 自动更新设置。

---

# 十二、开源许可证与合规

## 12.1 项目许可证

建议 Python Manager 自身采用 MIT License。

允许：

- 个人使用。
- 修改源代码。
- 二次开发。
- 商业使用。
- 再分发。

要求保留版权声明和许可证文本。

## 12.2 第三方组件

| 组件 | 许可证方向 | 注意事项 |
|---|---|---|
| Conda | BSD 3-Clause | 保留版权及许可证 |
| Miniforge | BSD 3-Clause | 核对安装器和所含组件 |
| PySide6 | LGPLv3 / GPLv3 或商业许可 | 动态链接并履行 LGPL 义务 |
| SQLite | Public Domain | 确认实际发行组件 |
| PyInstaller | GPL with Exception | 遵守许可证例外条款 |
| Inno Setup | 按使用版本核对 | 检查再分发条件 |

## 12.3 合规要求

1. 不直接使用 Anaconda 专有代码。
2. 不使用 Anaconda 品牌和官方图标冒充官方产品。
3. 不默认依赖 Anaconda 商业仓库。
4. 不将第三方许可证统一替换成 MIT。
5. 为所有发布版本生成依赖清单。
6. 保留第三方版权声明。
7. 对安装器和打包后的二进制逐项核对许可证。
8. 正式发布前进行许可证审查。

建议目录：

```text
licenses/
├── LICENSE
├── THIRD_PARTY_NOTICES.md
├── dependency-licenses.json
└── components/
```

---

# 十三、开发路线图

采用六阶段开发方式。

## 阶段一：基础工程

任务：

- 初始化 GitHub 仓库。
- 搭建 PySide6 项目。
- 配置 Conda CLI 调用。
- 实现主窗口。
- 实现日志系统。
- 实现配置管理。

验收：

程序可以启动，并能够检测已有 Conda。

## 阶段二：Python 环境扫描

任务：

- 检测系统 PATH。
- 检测注册表。
- 检测常见 Python 安装目录。
- 检测 Conda 发行版。
- 检测 venv 和 virtualenv。
- 获取 Python 版本及解释器路径。
- 识别重复环境。
- 生成扫描报告。

验收：

能够识别常见 Windows Python 安装方式，并区分发行版和虚拟环境。

## 阶段三：Python 环境管理

任务：

- 安装 Miniforge。
- 创建 Conda 环境。
- 删除 Conda 环境。
- 查询环境。
- 克隆环境。
- 导入导出环境。

验收：

用户能够通过 GUI 管理 Conda 环境。

## 阶段四：环境健康检测及完整卸载

任务：

- 检测 Conda。
- 检测 Python。
- 检测 Pip。
- 检测标准库。
- 检测路径。
- 生成健康报告。
- 识别卸载对象。
- 生成清理计划。
- 备份 PATH 和注册表。
- 执行选择性卸载。
- 清理残留文件。
- 清理环境变量。
- 清理注册表。
- 执行卸载后的复检。

验收：

能够安全扫描、选择性卸载 Python 环境，并生成完整清理报告。

## 阶段五：两种发行版本

任务：

- PyInstaller 打包。
- 制作绿色便携版。
- Inno Setup 制作安装版。
- 实现 Runtime 分离。
- 实现安装和卸载测试。
- 测试中文和空格路径。

验收：

在没有预装 Python 的 Windows 11 电脑上能够正常安装和运行。

## 阶段六：开源发布

任务：

- 完善 README。
- 完善开发文档。
- 完善第三方许可证清单。
- 编写贡献指南。
- 配置 GitHub Actions。
- 自动构建。
- 发布 Release。
- 收集社区反馈。

验收：

其他用户可以独立下载、安装、使用和参与项目开发。

---

# 十四、自动化测试与验收标准

## 14.1 环境扫描测试

至少测试：

- 只有官方 Python。
- 只有 Miniforge。
- 只有 Anaconda。
- 同时安装多个 Python。
- 多个 Conda 发行版。
- 多个虚拟环境。
- Python 不在 PATH 中。
- PATH 存在无效路径。
- Python 已删除但注册表残留。
- WindowsApps Python 启动别名。

## 14.2 卸载测试

至少测试：

- 官方 Python 正常卸载。
- Miniforge 正常卸载。
- Conda 子环境删除。
- venv 删除。
- 多版本 Python 共存时选择性卸载。
- PATH 存在多个 Python 时选择性清理。
- 注册表存在多个版本时选择性清理。
- 用户配置保留。
- 用户数据保留。
- 卸载失败后恢复。
- Python Manager 自身 Runtime 卸载。

## 14.3 发行版测试

至少测试：

- Windows 11 全新系统。
- Windows 11 已安装 Python。
- Windows 11 已安装 Anaconda。
- Windows 11 已安装 Miniforge。
- 中文用户名。
- 中文路径。
- 路径包含空格。
- 普通用户权限。
- 网络下载失败。
- 软件升级。
- 软件卸载。

## 14.4 发布验收标准

| 项目 | 验收标准 |
|---|---|
| 程序启动 | 正常 |
| Python 扫描 | 能识别主要发行版 |
| 环境管理 | 创建和删除正常 |
| 环境检测 | 能识别常见异常 |
| 卸载保护 | 不误删其他环境 |
| 清理报告 | 能准确记录结果 |
| 绿色版 | 可以独立运行 |
| 安装版 | 可以独立安装 |
| 日志系统 | 可以定位操作错误 |
| 许可证 | 发布文件齐全 |

---

# 十五、后续扩展方向

第一版不建议加入太多额外功能，但应保留扩展空间。

## P2 扩展

### 环境模板

提供：

- Python 基础环境。
- AI 开发环境。
- FastAPI 环境。
- Django 环境。
- 数据分析环境。

### 环境迁移

支持：

- 导出环境配置。
- 在新电脑重建环境。
- 环境配置备份。
- 环境迁移检查。

### 多平台支持

未来支持：

- Windows 11。
- Windows 10（视测试和依赖支持情况）。
- Linux。
- macOS。

### 插件系统

允许第三方扩展：

- 环境检测规则。
- 环境模板。
- 包管理工具。
- 诊断工具。

---

# 十六、项目开发约束

以下规则应作为项目全局开发规范。

1. 不重复开发 Conda 已有的环境管理能力。
2. 优先使用 Conda CLI 的 JSON 接口。
3. 不依赖模拟终端操作实现核心功能。
4. 所有耗时任务必须异步执行。
5. GUI 不直接处理底层 Conda 命令。
6. 所有系统修改操作必须有日志。
7. 所有卸载操作必须提供预览。
8. 不确定归属的文件默认保留。
9. 不允许自动修改整个系统 PATH。
10. 不允许自动删除所有 Python 注册表项。
11. 不允许默认删除用户项目中的虚拟环境。
12. 不允许软件升级时自动删除 Runtime。
13. 不允许在没有确认的情况下执行不可逆操作。
14. 环境扫描默认只读。
15. 重要操作应支持取消、超时和失败恢复。
16. 对 Windows 注册表、PATH 和文件系统操作必须设计独立测试。
17. 发布前必须执行第三方许可证审查。

---

# 十七、第一版 MVP 最终范围

为了避免项目开发失控，第一版只实现以下功能。

| 模块 | 功能 |
|---|---|
| 基础 | GUI、配置、日志 |
| Runtime | Miniforge 下载、安装、检测 |
| 扫描 | 当前电脑 Python 环境扫描 |
| 管理 | Conda 环境创建、删除、列表 |
| 检测 | Python、Conda、Pip 健康检测 |
| 清理 | 选择性卸载和残留清理 |
| 系统 | PATH 和注册表安全清理 |
| 报告 | 扫描报告、检测报告、卸载报告 |
| 发行 | 绿色版和标准安装版 |

第一版暂不开发：

- Notebook。
- Spyder。
- 数据库管理。
- Web 服务管理。
- AI 模型管理。
- 插件市场。
- 在线社区。
- 多平台 GUI。

---

# 十八、项目最终目标

Python Manager 不追求成为另一个大型 Python 科学计算平台。

它要解决的是 Windows 用户使用 Python 时最基础、最常见的环境问题：

1. 电脑里已经安装了哪些 Python？
2. 哪个 Python 环境正在使用？
3. Python 是否可以正常运行？
4. 如何安装一个干净的 Python 环境？
5. 如何创建和管理多个 Python 环境？
6. 如何检测和修复环境问题？
7. 如何安全卸载旧 Python？
8. 如何清理残留配置和环境变量？
9. 如何在不影响其他软件的情况下重新部署 Python？

**最终产品愿景：**

让 Python 环境像普通 Windows 软件一样，能够安装、查看、检测、管理、清理和卸载。

---

**文档版本：** v1.1  
**文档状态：** 开发规划  
**目标平台：** Windows 11  
**核心引擎：** Conda / Miniforge  
**GUI：** PySide6  
**项目许可证：** MIT（项目自身代码）  
**发行方式：** Portable + Installer  
**核心新增能力：** 全电脑 Python 环境扫描 + 安全完整清理卸载
