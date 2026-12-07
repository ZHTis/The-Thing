# 2026-12-07 当前窗口的鼠脑冠状面

- 文件：`/Users/heting/Documents/ChatGPT/手搓但是会点火/鼠脑剖切预览-20261207/mouse-coronal-preview.blend`；完整脚本内嵌为 `section_preview_source.py`。
- Blender 5.2：当前窗口 Python 控制台执行，副本前侧被清除，后侧保留；界面目视确认真实双侧冠状影像与轮廓贴合。原 root 和 root.001 隐藏保留。文件约 6.6 MB，图像已打包。
- 数据：Allen mouse 25 µm v1.2，asr，零基 AP 索引264。原对象默认导入倍率1e-4，当前世界坐标为 (AP, ML, -DV)×1e-4，切面 x=0.66；这是显示尺度，不是物理米单位。索引不当作 bregma 坐标。
- 来源：Wang et al. 2020, https://doi.org/10.1016/j.cell.2020.04.007 。脚本直接读取本地图谱 reference.tiff 与 annotation.tiff，组织内1–99.5百分位归一化显示。
- 边界：已验收固定冠状面视窗预览与保存；未验收任意倾角重采样、实时拖动联动、真实植入坐标或最终渲染图片。
