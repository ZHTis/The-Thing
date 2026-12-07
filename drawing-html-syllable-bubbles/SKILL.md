---
name: drawing-html-syllable-bubbles
description: 从逐字标音生成离线HTML/SVG声韵气泡图，按篇筛选并查看原字频次与来源。
compatibility: Python for data preparation, an HTML/SVG browser, and optional Node.js for interaction checks.
metadata:
  the-thing.category: drawing-modeling
---
# HTML 声韵气泡

- 从同一逐字表生成频次、篇目归属和原字证据。用既有频次矩阵交叉核对；不同汉字数按当前所选文本整体去重。
- 固定声母、韵母坐标与篇目颜色，配篇目ID和单篇筛选。合并圆的半径按总频次平方根缩放，扇区角度按各篇频次占比分配；分别声明单篇与合并视图的固定面积刻度。
- HTML内嵌JSON与原生SVG，保留来源链接与点击明细。将文本通过textContent写入；嵌入JSON时转义闭合脚本标签。
- 用Node最小DOM执行全部筛选与切换，核对统计、空选择、明细及有限坐标；再用实际网页渲染检查排版。两项检查分别记录。
- 本机可用独立Swift WKWebView加载本地文件，经didFinish读取JS状态并takeSnapshot检查网页；保存窗口退出与超时处理。
- 已验证：[42段选文案例](references/local-cases.md)。
