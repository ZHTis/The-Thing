# 2026-12-04 小鼠脑局部冠状面

## 真实图谱切片导出

2026-12-04 实测：使用 tifffile 逐页读取 Allen mouse 25 µm v1.2 的 reference.tiff，并依据 metadata.json 的 asr 方向取冠状面；Pillow 输出 PNG。先断言体积 shape、方向和体素间距，再用组织掩膜内百分位进行显示对比度归一化，保留原始 TIFF。记录零基切片索引、左右显示约定、强度窗口和比例尺；切片索引单独记录，与 bregma 坐标分别核实。参考影像属于图谱数据，图像生成属于示意，两类输出各自标明来源。

代码与验证产物：`/Users/heting/Documents/Codex/2026-07-22/zen/brain-sections-20261204/extract_atlas_section.py`，同目录 `Allen小鼠-真实冠状切面-AP264.png` 及 JSON。PNG 为 1448×1120，双侧完整；放大三倍后 1 mm 标尺长 120 像素。来源：Wang et al. 2020, https://doi.org/10.1016/j.cell.2020.04.007 。25 µm 参考图支持宏观结构预览，细胞树突另需形态数据。

生成提示、物种与范围保存在 `/Users/heting/Documents/Codex/2026-07-22/zen/brain-sections-20261204/小鼠-局部冠状面-生成说明.txt`。同目录 PNG 为 1217 × 1292；目视确认平滑皮层、浅色白质带与下方深部组织同框。来源：[Allen 小鼠参考图谱](https://mouse.brain-map.org/static/atlas)。本图未作标本配准或真实深度测量。
