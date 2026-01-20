# 网页布局分析工作流程指南

**用途**: 视觉分析网页并生成结构化布局文档  
**输出**: Markdown格式的页面布局描述文件，便于其他AI模型理解

---

## 一、任务概述

### 目标
1. 打开目标网页并等待完全加载
2. 分段滚动截图，覆盖页面全部内容
3. 对每张截图进行视觉分析，提取布局信息
4. 获取页面accessibility snapshot用于结构验证
5. 整合所有信息，生成结构化的layout.md文件

### 输出要求
- 图片/视频用文件名表示
- 大段正文内容用段落标题+关键句表示
- 使用ASCII框图展示布局结构
- 格式清晰，便于其他AI模型理解

---

## 二、工具准备

### 必需工具
1. **Playwright MCP** - 浏览器自动化
   - `browser_navigate` - 打开网页
   - `browser_wait_for` - 等待加载
   - `browser_take_screenshot` - 截图
   - `browser_snapshot` - 获取accessibility快照
   - `browser_evaluate` - 执行JS（滚动页面）
   - `browser_close` - 关闭浏览器

2. **look_at** - 图片视觉分析工具

3. **文件操作工具** - 读写markdown文件

---

## 三、详细工作流程

### Step 1: 加载Playwright技能

```
调用 skill 工具，加载 playwright 技能
```

### Step 2: 打开目标网页

```
调用 browser_navigate
参数: url = "目标网页URL"
```

### Step 3: 等待页面加载

```
调用 browser_wait_for
参数: time = 3 (秒)
```

**说明**: 等待3秒确保动态内容加载完成（可根据页面复杂度调整）

### Step 4: 获取页面Accessibility Snapshot

```
调用 browser_snapshot
参数: filename = "page-snapshot.md"
```

**用途**: 
- 获取页面的DOM结构
- 了解页面元素层级关系
- 作为视觉分析的参考验证

### Step 5: 分段截图 + 视觉分析

#### 5.1 截取首屏

```
调用 browser_take_screenshot
参数: filename = "screenshot-01.png"
```

#### 5.2 视觉分析截图

```
调用 look_at
参数: 
  file_path = "截图路径"
  goal = "描述页面该部分的布局结构：header、导航、标题、段落、图片等元素的位置和内容"
```

#### 5.3 滚动页面

```
调用 browser_evaluate
参数: function = "() => window.scrollBy(0, 800)"
```

**关键参数**: 
- `800` = 每次滚动的像素数
- 建议值: 600-800px，确保有一定重叠避免遗漏内容
- 页面较长时可适当增大，但不宜超过1000px

#### 5.4 重复截图+分析+滚动

重复步骤 5.1-5.3，直到到达页面底部

**判断是否到底**: 
- 截图内容开始重复
- 出现footer/版权信息
- browser_evaluate返回的snapshot显示已到底部

### Step 6: 整合分析结果

根据所有截图的视觉分析结果和accessibility snapshot，生成结构化的布局文档。

---

## 四、布局文档模板

```markdown
# [网站名称] - 页面布局文档

**URL**: [页面URL]
**页面类型**: [页面类型描述]
**页面标题**: [页面标题]

---

## 整体结构概览

```
[ASCII框图展示页面主要区块]
```

---

## Section 1: [区块名称]

**位置**: [在页面中的位置]
**背景色**: [颜色描述]

```
[ASCII框图展示区块内部结构]
```

| 元素 | 位置 | 内容 |
|------|------|------|
| [元素名] | [位置] | [内容描述] |

---

## Section N: [区块名称]

[重复上述结构...]

---

## 图片资源清单

| 序号 | 文件名/描述 | 位置 | 内容描述 |
|------|-------------|------|----------|
| 1 | [filename.jpg] | [位置] | [描述] |

---

## 颜色方案

| 用途 | 颜色 | HEX参考 |
|------|------|---------|
| [用途] | [颜色名] | [#XXXXXX] |

---

## 布局特点总结

1. [特点1]
2. [特点2]
...
```

---

## 五、关键注意事项

### 滚动策略

| 场景 | 建议滚动步长 | 说明 |
|------|-------------|------|
| 普通内容页 | 800px | 标准步长 |
| 图片密集页 | 600px | 减小步长确保图片完整 |
| 长文章页 | 800-1000px | 可适当增大 |
| 复杂交互页 | 500-600px | 减小步长捕获更多细节 |

### 视觉分析提示词模板

根据不同区域调整goal参数：

```
# 顶部区域
goal = "描述页面顶部的布局结构：header、导航、banner、主要内容区域等元素的位置和内容"

# 正文区域
goal = "详细描述这部分正文内容的标题、段落和图片"

# 产品/功能区
goal = "描述产品展示区域的布局：产品图片、功能说明、CTA按钮等元素"

# 评价/证言区
goal = "描述用户评价区域的布局结构：评价卡片、用户信息、评价内容等元素"

# 底部区域
goal = "描述页面底部的布局结构：footer、版权信息、链接等元素"
```

### 常见问题处理

| 问题 | 解决方案 |
|------|----------|
| 页面加载慢 | 增加 wait_for 时间到5-10秒 |
| 动态内容未加载 | 使用 browser_evaluate 触发滚动后再截图 |
| 弹窗遮挡 | 使用 browser_click 关闭弹窗 |
| 懒加载图片 | 先滚动到该区域，等待后再截图 |
| 内容遗漏 | 减小滚动步长，增加截图次数 |

---

## 六、完整代码示例

### 1. 初始化并加载页面

```python
# 伪代码示意

# 1. 加载技能
skill(name="playwright")

# 2. 打开页面
browser_navigate(url="https://example.com/page")

# 3. 等待加载
browser_wait_for(time=3)

# 4. 获取结构快照
browser_snapshot(filename="page-snapshot.md")
```

### 2. 分段截图循环

```python
# 伪代码示意

screenshot_count = 1
while not reached_bottom:
    # 截图
    browser_take_screenshot(filename=f"content-{screenshot_count:02d}.png")
    
    # 视觉分析
    look_at(
        file_path=screenshot_path,
        goal="详细描述这部分正文内容的标题、段落和图片"
    )
    
    # 滚动
    browser_evaluate(function="() => window.scrollBy(0, 800)")
    
    screenshot_count += 1

# 关闭浏览器
browser_close()
```

### 2.1 标题层级（H1/H2/H3）DOM验证

```javascript
// Playwright browser_run_code 示例
async (page) => {
  const text = "But everything changed when I made a fascinating discovery while reviewing historical medical literature on Edema and Lymphoedema.";
  const el = await page.getByText(text, { exact: true }).first();
  return await el.evaluate(node => {
    const h = node.closest('h1,h2,h3,h4,h5,h6');
    return h ? { tagName: h.tagName, outerHTML: h.outerHTML } : null;
  });
}
```

**用途**: 当视觉判断不确定时，直接确认该文案对应的HTML标题层级。

### 3. 生成布局文档

```python
# 伪代码示意

# 整合所有分析结果
layout_content = generate_layout_markdown(
    snapshot=page_snapshot,
    visual_analyses=all_analyses
)

# 写入文件
write(filePath="page-layout.md", content=layout_content)
```

---

## 七、输出质量检查清单

在完成布局文档后，检查以下项目：

- [ ] 页面所有主要区块都已覆盖
- [ ] 每个区块都有ASCII框图展示结构
- [ ] 所有图片都已列入资源清单
- [ ] 重要文字内容（标题、关键段落）都已记录
- [ ] CTA按钮和链接都已标注
- [ ] 颜色方案已总结
- [ ] 布局特点已归纳

---

## 八、进阶技巧

### 1. 并行处理

可以同时发起多个独立的工具调用：
- 截图 + 获取snapshot 可并行
- 多个look_at分析可并行（如果有多张待分析图片）

### 2. 分阶段处理长页面

对于特别长的页面（如本次案例），可以：
1. 第一轮：快速滚动（步长1500px+），了解页面整体结构
2. 第二轮：针对重要区域细致滚动（步长600-800px）

### 3. 中间文件管理

- 截图文件：按顺序命名（content-01.png, content-02.png...）
- 分析结果：可保存为中间文件便于后续整合
- 最终文档：统一输出到layout.md

### 4. 复用模式

对于同类型网站（如电商产品页、博客文章页），可以：
1. 建立该类型的标准模板
2. 针对性调整分析提示词
3. 复用相同的区块命名规范

---

## 九、本次任务执行记录

### 目标网站
- URL: https://thegrounding.co/pages/adv-ly1-gm
- 类型: 产品推广 Advertorial 长页面

### 执行统计
- 总截图数: 19张
- 滚动步长: 800px
- 页面等待时间: 3秒
- 输出文件: page-layout.md

### 后续复核
- 分区复核Section 5-10并修正细节
- 用browser_snapshot + DOM定位确认标题层级
- 更新评论区结构、信任徽章与图片清单

### 主要区块识别
1. 顶部提示栏 (Header Bar)
2. 更新警告栏 (Alert Bar)
3. 主标题区 (Hero Section)
4. 文章正文 (Article Content) - 5个子区块
5. 用户评价区 (Testimonials)
6. 购买引导区 (Purchase CTA)
7. 保障说明区 (Guarantee)
8. 最终促销横幅 (Final Promo Banner)
9. 社交评论区 (Comments Section)
10. 页脚声明 (Footer/Disclaimer)

### 遇到的问题及解决

| 问题 | 解决方案 |
|------|----------|
| 首次滚动步长过大导致内容遗漏 | 改用800px步长重新扫描 |
| 动态加载的图片未显示 | 增加等待时间 |
| 部分内容被吸底CTA遮挡 | 在分析时注意排除固定元素 |
| 需要确认标题层级(H1/H2/H3) | 用browser_snapshot查看heading level，必要时用DOM定位确认 |

### 补充校验流程（分区复核）

1. 逐Section滚动到目标区域（例如Section 5-10）
2. 对该区域截图并用look_at细化描述
3. 对照page-layout.md逐条核对文本/图片/徽章/CTA
4. 使用browser_snapshot确认语义结构（heading level）
5. 必要时用DOM验证（closest('h1,h2,h3,h4,h5,h6')）
6. 更新page-layout.md并同步图片资源清单

---


## 十、快速启动命令

复制以下内容作为任务提示词：

```
打开这个页面 [URL] 等这个页面加载完 
然后视觉查看这个页面
目标是把页面的layout在一个md文件中画出来
图片/视频可以用文件名表示
正文的大段内容可以用段落标题内容表示
其他特殊内容你可以自由发挥
务必让你输出的内容能让其他大模型轻易看懂

注意事项：
1. 使用800px步长分段滚动
2. 每次滚动后截图+视觉分析
3. 确保覆盖页面全部内容
4. 输出结构化的markdown布局文档
5. 标题层级不确定时，用browser_snapshot或DOM定位确认
```

---

*文档版本: v1.1*  
*创建日期: 2026-01-20*  
*适用场景: 任意网页的布局分析与文档化*
