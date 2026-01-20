# 开发任务拆解

## 项目背景
- 目标：独立 Python 工具，输入 URL，输出 `page-layout.md`（支持 JSON/HTML）
- 运行环境：macOS + venv，可联网
- 视觉模型：Gemini API（apikey）
- 范围：仅公开网页

## 任务结构
1. 环境与依赖
2. 浏览器与滚动截图
3. 视觉模型接入（Gemini）
4. 统一 LayoutSchema（JSON）
5. Section 构建与冲突合并
6. 多格式输出（MD/JSON/HTML）
7. 运行摘要与日志
8. 测试与样例验证

## 交付物
- 单一入口脚本（venv 内运行）
- `page-layout.md` + 选配 `page-layout.json`/`page-layout.html`
- 中间文件目录：`output/screenshots`、`output/analysis`、`page-snapshot.md`
- 运行摘要（Run Summary）

## 里程碑
- M1：基础浏览器流程 + 截图循环
- M2：Gemini 视觉分析 + 结果落盘
- M3：Schema + Section 合成
- M4：多格式输出 + 运行摘要
- M5：基础测试与样例验证

## 依赖与风险
- 需稳定的 Gemini API 配额与网络
- 页面懒加载/弹窗可能影响截图覆盖
- 长页面可能触发成本或时长过高（需滚动上限）
- 单入口脚本需承担参数/配置读取与输出管理
