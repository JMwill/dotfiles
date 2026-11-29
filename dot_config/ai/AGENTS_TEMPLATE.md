# [Project Name] — AI Context & Guidelines

> 规则说明：AI 在本工程内读取、编写或修改代码时，优先遵守本文件的入口规范与环境约束。

## 1. 项目定位 (Purpose)
- **核心功能**：一句话说明这个工具/策略的核心解决目标（如：基于 Singlefile 的日期自动重命名工具）。
- **技术栈**：Python 3.12 (uv) / Shell / Docker 等。

## 2. 核心结构与入口 (Layout & Entry)
- **主入口**：`main.py` / `run.py` / `xxx.sh`
- **核心目录**：
  - `core/` 或 `src/`: 核心业务逻辑
  - `data/` 或 `output/`: 数据与运行产物存放处（代码与数据严格分离）
  - `docs/`: 详细说明与文档存放处（除 README 外，文档勿随意散落在根目录）

## 3. 环境、运行与自验命令 (Environment & Commands)
- **虚拟环境**：优先使用项目根目录下的 `.venv`（`source .venv/bin/activate` 或 `uv run`）。
- **启动运行**：`uv run main.py` 或 `python main.py`
- **自检/验证 (交付前必跑)**：`uv run pytest` 或 `python main.py --help`（无测试用例则做语法自检）。
- **依赖管理**：通过 `uv add` 或 `uv pip install`，并同步更新 `requirements.txt` / `pyproject.toml`。

## 4. 本项目特有约定与防坑指南 (Project Gotchas)
- **敏感配置**：Token/密钥必须存放在 `.env`，严禁硬编码进代码或泄露到公共代码库。
- （按需补充 1~2 条当前项目特有的规矩，如：特定代理端口、某缓存文件只增不改等）
