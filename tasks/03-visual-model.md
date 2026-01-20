# 子任务 03：Gemini 视觉模型接入

## 目标
对每张截图调用 Gemini Vision，输出结构化描述（JSON + 文本）。

## 步骤
1. 设计提示词模板（标题/段落/图片/按钮/徽章）
2. 调用 Gemini Vision API，上传截图 + prompt
3. 输出保存为 `output/analysis/analysis-XX.json` 与 `analysis-XX.md`
4. 失败重试（最多 2 次），失败标记“未分析”

## 产出
- `analysis-XX.json` 结构化描述文件
- `analysis-XX.md` 可读版描述

## 完成标准
- 对至少 90% 截图成功生成描述
- 失败截图有明确标记
