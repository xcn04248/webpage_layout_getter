# 子任务 05：Section 构建与冲突合并

## 目标
从 DOM 与视觉描述生成 Section，并处理冲突与标注。

## 步骤
1. 解析 `page-snapshot.md` 获取标题层级与主要 DOM 结构
2. 合并 `analysis-XX.json` 内容，按 Section 聚合
3. 冲突处理：DOM 优先，冲突标注“未验证”
4. 输出统一 `LayoutSchema`

## 产出
- `layout.json`（符合 LayoutSchema）

## 完成标准
- 结构完整、可读
- Section 覆盖率 ≥ 95%
