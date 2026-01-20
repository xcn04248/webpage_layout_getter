# 子任务 02：浏览器与滚动截图

## 目标
使用 Playwright Python 打开页面、截取分段截图并生成 snapshot。

## 步骤
1. 启动浏览器与页面（viewport/UA 可配置）
2. 打开 URL，等待加载（默认 3s）
3. 获取 `accessibility.snapshot`，保存为 `page-snapshot.md`
4. 进入滚动循环：
   - 截图保存到 `output/screenshots/content-XX.png`
   - `page.evaluate("window.scrollBy(0, step)")`
   - 终止条件：`scrollHeight` 连续两次不变 或 达到 `max_shots`
5. 记录每次截图的滚动位置和时间戳（用于复核）

## 产出
- 截图序列
- snapshot 文件
- 元数据（可选：json）

## 完成标准
- 覆盖页面主要区块
- 无明显重复或遗漏
