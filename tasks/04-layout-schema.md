# 子任务 04：统一 LayoutSchema（JSON）

## 目标
定义可复用的中间结构，作为所有输出格式的唯一数据源。

## 步骤
1. 定义 `LayoutSchema` 字段（meta/sections/assets/ctas/colors/summary）
2. 约定字段来源与优先级（DOM > 视觉 > 推断）
3. 支持每个字段的来源标记与置信度

## 产出
- `layout_schema.json` 或等价结构说明

## 完成标准
- Schema 覆盖所有输出字段
- 具备来源与置信度标注能力
