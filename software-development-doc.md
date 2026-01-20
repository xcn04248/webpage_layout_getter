# 网页布局分析自动化工具（Python）软件开发文档

## 1. 目标与范围
本工具用于**输入网页 URL**，自动完成页面加载、分段截图、视觉分析、DOM 结构校验，并生成可被其他 LLM 直接理解的布局文档（如 `page-layout.md`）。文档对齐 `webpage-layout-analysis-workflow.md` 的流程与输出要求，不包含实际代码实现。

## 2. 输入与输出
**输入**
- 必填：`url`（目标网页 URL）
- 可选：配置文件或 CLI 参数（见“配置选项”）

**输出**
- 结构化布局文档：`page-layout.md`
- 可选中间文件：
  - `page-snapshot.md`（accessibility snapshot）
  - `screenshot-XX.png` 或 `content-XX.png`（分段截图）
  - `analysis-XX.md`（单张截图的视觉分析结果）

## 3. 功能需求（与流程对齐）
1. **启动浏览器会话（Playwright Python）**
2. **打开目标 URL**，等待页面稳定加载（默认 3 秒，可配置）
3. **获取 accessibility snapshot** 并存档（`page-snapshot.md`）
4. **分段滚动截图循环**
   - 截图 → 调用视觉模型做分析 → 滚动页面 → 判断是否到底
   - 推荐步长 600–800px，保证一定重叠
5. **DOM 标题层级验证**
   - 当视觉判断不确定时，通过 DOM 查询确认标题层级（H1/H2/H3…）
6. **整合并输出 layout 文档**
   - 生成带 ASCII 框图与结构表格的 `page-layout.md`
7. **验收检查与摘要**
   - 运行覆盖率/标题层级准确率检查并输出摘要
   - 输出一个可读的执行报告（见 16.7）

## 4. 非功能需求
- **鲁棒性**：处理动态加载、懒加载图片、弹窗遮挡、加载超时
- **可复现性**：固定 viewport、等待时间、滚动步长、用户代理
- **可审计性**：保存中间文件，允许复核与重跑
- **可扩展性**：支持自定义分析提示词模板与区块规则

## 5. 架构概览
**组件分层**
- `入口脚本`：读取 URL/配置并调度流程
- `Browser 控制层`：导航、等待、截图、滚动、快照
- `视觉分析层`：调用 Gemini 视觉模型生成结构化描述
- `结构整合层`：合并 snapshot 与视觉结果，产出统一 Schema
- `输出层`：渲染 `page-layout.md/json/html`

**技术依赖**
- Playwright Python SDK（浏览器自动化）
- 视觉模型接口（截图视觉分析，可选 OpenAI Vision/本地模型）

## 6. 模块设计（建议）
| 模块 | 职责 |
|---|---|
| `app_entry` | 单一入口脚本调度 |
| `browser_session` | 页面加载、截图、滚动、快照 |
| `snapshot_parser` | 解析 accessibility snapshot |
| `visual_analyzer` | 调用 Gemini 视觉模型输出结构描述 |
| `schema_builder` | 生成统一 LayoutSchema |
| `renderer` | 输出 MD/JSON/HTML |
| `storage` | 文件路径、命名、写入 |

## 7. 数据流
1. `URL` → `browser_session.navigate`
2. `page.wait_for_timeout` + `accessibility.snapshot` → `page-snapshot.md`
3. 截图循环：
   - `screenshot-XX.png`
   - 视觉模型分析 → `analysis-XX.json` / `analysis-XX.md`
4. `schema_builder` 合并：`analysis-*` + `page-snapshot.md` → `layout.json`
5. `renderer` 输出 `page-layout.md/json/html`

## 8. 接口设计

### 8.1 单一入口脚本
**运行示例**
```
python layout_analyzer.py
```

**输入方式（建议）**
- 交互式输入 URL（stdin）
- 或读取 `config.yaml/json` 中的 `url`

**可配置项（来自配置文件）**
- `out_dir`：输出目录（默认 `./output`）
- `scroll_step`：滚动步长（默认 `800`）
- `wait`：页面等待时间秒数（默认 `3`）
- `max_shots`：最大截图数量（默认 `50`）
- `viewport`：视口大小（例如 `1280x720`）
- `user_agent`：自定义 UA
- `formats`：输出格式（`md/json/html`）

### 8.2 内部接口约定
- `capture_screenshot(index, path)`
- `analyze_screenshot(path, goal)`
- `collect_snapshot(path)`
- `build_schema(snapshot, analyses)`
- `render_outputs(layout_schema, output_dir)`

## 9. 输出格式规范（`page-layout.md`）
**必须包含**
- 页面基本信息（URL、标题、类型）
- 整体结构 ASCII 框图
- 各 Section 的位置与结构（ASCII + 表格）
- 图片资源清单（文件名、位置、内容）
- 颜色方案（用途与 HEX）
- 布局特点总结

**规范**
- 图片/视频仅用文件名表示
- 大段正文用标题+关键句表述
- ASCII 框图用于结构清晰化

## 10. 文件命名约定
- `page-layout.md`：最终布局文档
- `page-layout.json`：结构化输出
- `page-layout.html`：可视化输出
- `page-snapshot.md`：accessibility snapshot
- `screenshot-01.png` / `content-01.png`：分段截图
- `analysis-01.json`：单图视觉分析结果
- `analysis-01.md`：单图可读描述

## 11. DOM 标题层级验证
在视觉判断不确定时，需使用 DOM 查询：
- 通过页面文本定位元素
- 向上查找最近的 `h1–h6`
- 把验证结果写入布局文档（避免层级误判）

**示例（Playwright Python）**
```python
text = "But everything changed when I made a fascinating discovery while reviewing historical medical literature on Edema and Lymphoedema."
el = page.get_by_text(text, exact=True).first
heading = el.evaluate("node => { const h = node.closest('h1,h2,h3,h4,h5,h6'); return h ? { tagName: h.tagName, outerHTML: h.outerHTML } : null; }")
```

## 12. 视觉模型接入（Gemini）

### 12.1 接入方式
- 使用 Gemini Vision 接口上传截图，返回结构化描述
- 支持图片 + 提示词（prompt）组合请求

### 12.2 输入输出约定
- 输入：`screenshot-XX.png` + `goal`（区域分析提示词）
- 输出：结构化描述 JSON（`analysis-XX.json`）+ 可读版（`analysis-XX.md`）

### 12.3 提示词模板（示例）
```
目标：描述页面该部分的布局结构
要求：包含标题、段落、图片、按钮、徽章、强调样式
输出：分点列出，避免冗长
```

### 12.4 可靠性建议
- 对同一张图允许最多 2 次重试
- 若失败，记录为“未分析”并继续流程

## 13. 错误处理
| 场景 | 处理策略 |
|---|---|
| 页面加载超时 | 增加等待时间并重试 |
| 弹窗遮挡 | 尝试自动关闭或记录提示 |
| 懒加载图片 | 先滚动再截图 |
| 视觉模型失败 | 重试并标记该段为未分析 |
| DOM 校验失败 | 在输出中标注“未验证” |

## 14. 测试计划
- **单元测试**：模块输入输出校验（命名、路径、模板渲染、去重逻辑）
- **集成测试**：固定 URL 生成输出，断言覆盖率 ≥ 95%、标题层级准确率 ≥ 95%
- **回归测试**：固定滚动步长与输出模板一致性，输出结构无缺段
- **异常测试**：超时、断网、404、弹窗遮挡、视觉模型失败重试
- **融合策略测试**：DOM 与视觉冲突时是否正确标注“未验证/待确认”

## 15. 验证与质量检查
- 布局文档是否覆盖所有区块
- ASCII 框图是否与内容匹配
- 图片清单与实际截图数量一致
- 关键标题的 DOM 级别已验证

## 16. 改进版规范与验收标准

### 16.1 成功标准（量化）
- **覆盖率**：主要区块覆盖率 ≥ 95%（按 Section 数量计）
- **标题层级准确率**：抽查不少于 5 个标题，准确率 ≥ 95%
- **输出可读性**：`page-layout.md` 结构完整，无明显缺段

### 16.2 融合与冲突处理
- **优先级**：DOM 结构（snapshot）> 视觉描述 > 推断
- **冲突策略**：有冲突时，标注“未验证/待确认”并保留两者
- **模板化合并**：按 Section 顺序合并，确保每段都有“标题+结构+要素”

### 16.3 滚动终止与去重规则
- **终止条件**：连续两次滚动 `document.body.scrollHeight` 不变化
- **兜底条件**：达到 `max_shots` 或内容重复率 > 70%
- **去重策略**：基于截图 hash 或关键文本相似度判定重复

### 16.4 输出结构与覆盖策略
- **目录结构**：`/output/page-layout.md`、`/output/page-layout.json`、`/output/page-layout.html`、`/output/page-snapshot.md`、`/output/screenshots/*`、`/output/analysis/*`
- **覆盖策略**：默认不覆盖，若已存在则自动加时间戳后缀

### 16.5 性能/成本预算
- **最大截图数**：默认 50（可配置）
- **单页超时**：默认 5 分钟
- **视觉模型成本**：按截图数线性增长，建议控制在 30 张以内

### 16.6 合规与安全
- **登录墙/隐私内容**：检测到登录或敏感信息时停止分析并提示用户
- **robots/条款提示**：在输出中标注“需确认合法性/授权”

### 16.7 执行摘要输出模板
```
Run Summary
- URL: <input>
- Total screenshots: <n>
- Scroll step: <px>
- Coverage: <percent>
- Heading accuracy: <percent>
- Sections: <count>
- Visual model failures: <n>
- Output: page-layout.md
```
