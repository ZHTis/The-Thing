---
name: drawing-blend-atlas-section
description: 在已打开的 Blender 中制作图谱脑网格的固定剖切预览，贴合同位置的参考切片并保存 blend 文件。
compatibility: 需要 Blender、可用的原生窗口控制，以及该 Blender Python 中的 numpy 和 tifffile。
metadata:
  the-thing.category: drawing-modeling
---
# 图谱脑的固定剖切预览

1. 在当前窗口读取源网格的 matrix_world、bounds 与图谱 orientation、resolution。OBJ 导入旋转和原点修正应计入坐标对应；实际边界对齐后再切割。
2. 保留原对象，仅隐藏；在副本网格上应用源世界变换，再用 bmesh.ops.bisect_plane 清除平面一侧。
3. 从 reference.tiff 取对应页，以 annotation>0 作透明掩膜；图像底向上翻行写入 bpy.data.images，并按体素间距设置平面几何和 UV。用 Emission/Transparent 混合材质及材质预览显示。
4. 观察切口轮廓、上下和双侧方向、纹理贴合与保留脑体。将图像 pack，把脚本存入 Text 数据块，另存新 blend。

当前方法是固定切面；平面运动、图像重采样和网格重切需分别实现后验证，才能称为联动工具。控制台切换回来后先清空输入再粘贴，避免续接上一条命令。已验证案例与原始来源见[案例](references/local-cases.md)。
