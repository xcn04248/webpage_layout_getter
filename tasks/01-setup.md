# 子任务 01：环境与依赖

## 目标
在 macOS + venv 下完成可运行环境与依赖安装。

## 步骤
1. 初始化 venv（`python -m venv .venv`）
2. 安装依赖：
   - `playwright`
   - `google-generativeai` 或官方 Gemini SDK
   - `pydantic`/`pyyaml`（可选：配置解析与校验）
3. 安装 Playwright 浏览器：`playwright install`
4. 设置环境变量 `GEMINI_API_KEY`

## 产出
- 可启动的虚拟环境
- 依赖清单（requirements.txt）

## 完成标准
- Playwright 可启动浏览器
- Gemini API 连接可用（健康检查）
