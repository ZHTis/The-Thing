---
name: drawing-mp4-psychopy-preview
description: 将真实PsychoPy短运行的窗口帧编码为MP4，并核对阶段、日志和解码结果。
compatibility: Working PsychoPy GUI runtime and ffmpeg; preserve actual project stimuli.
metadata:
  the-thing.category: drawing-modeling
---
# PsychoPy运行片段MP4

1. 运行真实任务，明确记录节选trial范围及自动开始等测试注入；仅临时关闭LSL/NI，不改正式材料和时序。
2. 在真实marker flip前用getMovieFrame(buffer='back')抓帧，随后执行原flip并记录perf_counter；保存帧与阶段、trial关联。
3. 静态阶段按相邻实测抓帧时刻的间隔生成ffconcat，以ffmpeg编码H.264/yuv420p、30fps；去掉说明页时保留最后ITI到结束页的间隔。
4. 全片解码到null检查错误；核对阶段序列、trials.csv字符与目标读音，并目视检查目标及GO帧。记录分辨率、帧率、时长和hash。

这种视频是实际刺激缓冲帧按运行间隔保持的记录，不是逐帧桌面录屏；抓帧/存图有开销、30fps有量化，不能证明物理刺激或TTL时序。逻辑窗口与Retina像素尺寸分开报告。动态刺激需逐帧采集，不能套用静态阶段保持方法。

本机已验证五组各3trial，见[案例](references/local-case.md)。

- macOS若在同一进程关闭后重建窗口触发Pyglet/Cocoa初始化异常，先保留失败日志，再每任务独立进程重试；完成判据同时核对退出码、trial_count及CSV，不能只读completed字符串。

## 300ms静态字词的抓帧时序

- 本机已验证：先执行真实flip，再用getMovieFrame(buffer='front')采集当前显示帧，可避免翻屏前GPU读回挤占呈现边界；仍须逐帧核对字符身份，确认front buffer没有滞后。
- 编码静态帧的保持时间使用相邻原始软件flip时间差，另存抓帧完成时刻；后者含截图/缩放开销。保留失败和前后复验结果，不把视频30fps当成原生时序精度。
- 同帧拼音用预加载的独立文本对象在一个draw/flip中绘制。按原文偏移核对119组字/拼音及标点空拼音，像素掩膜检查相对位置、居中、前后文字清除与固定图标；字形覆盖还须检查声调和ü。案例与代码见[本机案例](references/local-case.md)。
