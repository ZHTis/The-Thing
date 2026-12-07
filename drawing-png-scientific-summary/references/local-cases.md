# 本机历史案例与来源

以下为整理前已记录的案例及代码位置，原样保留以便追溯。它们不是随技能安装的依赖；其他机器需定位自己的项目文件。本次整理没有重新运行这些案例，也不新增验证结论。

## Case 1

- 已验证案例：`/Users/heting/Documents/readGripData/analysis_tools/render_candidate_overview.py`，输出 `candidate_overview.png` 与同名 CSV。

## Case 2

- 已验证代码：/Users/heting/Documents/grip_psychopy/tools/plot_candidate_maps.py；10 图前段分面和全图/局部双视图均已目视检查。

## Case 3

- 已验证代码：`/Users/heting/Documents/grip_psychopy/tools/analyze_grip_quality.py`；实际五段记录图已目视检查，缺号、回绕、重置及真实序号端点交叉核验通过。

## Case 4

- 已验证代码：`/Users/heting/Documents/paradigm/assets/word_library/render_semantic_balance.py`；PNG 为3840×3600、240 DPI，已目视检查。

## Case 5

- 已验证代码：`/Users/heting/Documents/ChatGPT/范式是假设的验证/ttl_lsl_check/check.py` 和 `plot.py`；PNG 已目视检查。

## Case 6

- 同步检查可拆成首事件归零的累计漂移、残差直方图（±绝对残差P95带）、阶段×trial残差热图及标签覆盖图；热图色标以0居中并固定范围。独立图注用 figure text 的 va="top" 并预留底部空间，避免多行文字从基线向上侵入横轴标签。已验证：`/Users/heting/Documents/ChatGPT/范式是假设的验证/ttl_lsl_check/alternatives.py`。

## Case 7

- 已验证代码与官方读取来源：`/Users/heting/Documents/1120实验记录C57派特塞/1120频谱分析/analyze_spectra.py`；同目录 `importrhdutilities.py` 来自 https://github.com/Intan-Technologies/load-rhd-notebook-python 。分组及通道热图已目视检查。

## Case 8

- 先验证中文字体与外侧标签无裁切，再导出 PNG/SVG。已验证代码：`/Users/heting/Documents/summaries/1127 素材/build.py`。

## Case 9

- 2026-12-01：`/Users/heting/Documents/ChatGPT/纠缠不清的对照组/work/plot_psd_channel_bands.py` 从已保存逐通道 Welch PSD 生成19道和最低阻抗10道的均值与最小值～最大值条带PNG。对应 `outputs/功率谱预览/channel_band_metadata.json` 保存来源、通道集合及显示参数；逐频点均值与边界、通道筛选及输入缓存未改动已核验，PNG已目视检查。

## Case 10

- 2026-12-01：`/Users/heting/Documents/ChatGPT/纠缠不清的对照组/work/publish_report_assets.py` 与 `work/verify_low10.py` 核验共用对照记录及8张报告图，生成带来源ID的新图片路径。6张STFT与旧对照版本的哈希、尺寸均有变化，发布副本与当前生成图逐一同哈希；代表PNG已目视检查。用户此前看到旧图，缓存是可能原因，未直接验证客户端缓存行为。完整重建入口为同目录 `rebuild_report_figures.py`。

## Case 11

- 2026-12-01：`/Users/heting/Documents/ChatGPT/纠缠不清的对照组/work/annotate_report_figures.py` 与 `report_annotation_specs.py` 在Matplotlib原生STFT／PSD图上按数据坐标加框；8张基础图重建像素一致、标注范围外像素未变，元数据保存在 `outputs/舱内环境噪声报告/红框标注/annotation_manifest.json`。按用户反馈取消2.2全部框及2.3的B框，当前8图中7图有框。PNG已目视检查，报告图注更新的幂等性及图源哈希已核验。

## Case 12

- 2026-12-01：同项目 `work/plot_rms_time.py` 生成10张逐通道时间RMS图与一张总览；`work/plot_rms_mean.py` 生成全部9条件的10道均值±SD图。时间图为2秒Hann窗、1秒步长、0～500 Hz PSD梯形积分开方，末窗对齐记录终点。90组常规窗口的平均PSD与既有Welch一致，窗RMS平方均值开方与原汇总RMS一致；2210行窗口数值、通道集合、源记录、图链接与样本SD分母9已核验。所有通道在总览中目视检查，代表单图与均值图已检查。SD下界小于0时完整显示误差棒，说明该界限不是实际负RMS。

## Case 13

- 2026-12-02：/Users/heting/Documents/paradigm/assets/character_library/汉字3500/visualize_readings.py 从4098条字音关联生成带调/去调前20条形图、含缺失的读音数分布及多音点阵。PNG已目视核验。supplement_readings.py以单字标题匹配排除chǎngzi等整词，保留原文索引和行号。来源 https://github.com/pwxcoo/chinese-xinhua ，现代读音适用性待审核。

## Case 14

- 2026-12-02：`/Users/heting/Documents/paradigm/assets/sentence_library/vocalmind_v1/plot_character_frequency.py` 从100句候选中文生成117字、118字音项的声韵频次PNG（3960×5280）；“了”分le/liao两个格，合计675字符位置。按格容量动态行高，渲染文字框重叠0，整图与局部已目视检查。来源和注音修订在同目录`frequency_visualization/`，原文件名与015长、019得的候选注音有分歧，未作音频核验。


## Case 15

- 2026-12-04：`/Users/heting/Documents/paradigm/assets/sentence_library/phonetic_passages_v1/plot_passage_coverage.py` 用Pillow生成42张逐篇频次PNG、1张扇区总图和7张完整缩略索引。单图共用12次最大频次刻度，合并图最大221次；42×399频次与既有矩阵逐格一致。输出在同目录`passage_visualization/`及`/Users/heting/Documents/summaries/1204素材/选文逐篇声韵覆盖/`；总图与P003图已目视核对，材料标音保留待人工审核状态。
