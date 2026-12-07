---
name: drawing-pdf-scientific-report
description: 将包含中文、科学图与LaTeX公式的Markdown报告排成A4 PDF，并检查图页和公式。
compatibility: Python with ReportLab, Pillow, pypdf, pdfplumber and Matplotlib; Poppler pdftoppm.
metadata:
  the-thing.category: drawing-modeling
---
# 科研报告 PDF

- 用已保存的Markdown与原始科研PNG排版，先按用户最新要求核对纳入图表。
- ReportLab嵌入经验证的CJK TrueType字体，正文用CJK换行。按图宽高选择A4竖向或横向模板，保持图片比例，给图注预留空间。
- 缺少完整TeX环境时，可将Mathtext支持的公式按360 DPI渲染并按72/360缩放嵌入。先规范命令的大括号，长公式按关系式换行。分段条件须保留完整语义，PNG公式需要目视检查。
- 模板切换只在下一内容页之前插入一次分页，避免图页间产生空白页。表题与下一段保持同页，段落关闭孤行。
- 核验图片路径／数量、正文抽取、文字边界和来源哈希。用pdftoppm渲染全部页，检查总览及公式、散点、密集刻度代表页。
- 已验证代码及范围见[本机案例](references/local-cases.md)。
