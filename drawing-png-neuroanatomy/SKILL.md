---
name: drawing-png-neuroanatomy
description: 将物种和切面明确的脑组织局部渲染为解剖照片质感的 PNG 科研示意底图。
compatibility: 需要内置图像生成工具。
metadata:
  the-thing.category: drawing-modeling
---
# 解剖剖面底图

- 选定物种、切面、表面地标和一个有依据的深部结构，再用 image_gen 生成。例如正常成年小鼠背外侧新皮层用平滑弧面，小视野用裁切表达。
- 用画框界定视野：指定皮层上方少量留白、组织延伸出左右边缘、下缘停在深部结构内。照片质感使用天然灰白色差和细哑光纹理；线状纤维、分区描边及电极图层按明确用途单独处理。
- 目视检查表面形态、灰白质过渡与深部组织是否同框；读取 PNG 尺寸。物种、目标与未配准的示意性质随图保存。见[实测案例](references/local-cases.md)。
