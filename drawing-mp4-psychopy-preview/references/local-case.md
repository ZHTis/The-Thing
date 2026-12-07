# 2026-12-02 本机案例

代码与证据：`/Users/heting/Documents/ChatGPT/范式是假设的验证/output/character400-native-20261202/`，包含record_native.py、encode_verify.py、video_validation.json及原生会话日志。代码依赖本机paradigm目录；复用时先核验路径和当前运行器。

五组各3trial成功，逻辑窗口1000×700，Retina缓冲2000×1400，输出1000×700/30fps无声MP4；静态字/空白/话筒/空白序列真实渲染，计划14.4秒、抓帧间隔约14.62—14.63秒。LSL/NI关闭；未完成400trial全程、实际读音或硬件验收。

0.2.0更新证据：`/Users/heting/Documents/ChatGPT/范式是假设的验证/output/character400-targetmic-20261202/`。首进程05通过、连续06建窗失败（0trial）；06—09改为独立进程。失败会话的finally可打印completed，须以实际trial数和进程退出联合判断。

## 2026-12-02 段落字与拼音

证据和record_native.py/encode_and_verify.py：`/Users/heting/Documents/ChatGPT/范式是假设的验证/output/serial-passage-pinyin-20261202/postflip-retry/`；最终归档报告位于上一级final_verification.json。原生131字符/133flip完整运行，119组字/拼音同帧、12标点无拼音，133个本机LSL事件ID匹配。

翻屏前back-buffer抓帧首字间隔约283.6ms；一次后续Cocoa初始化失败0字符，日志保留。独立进程改为翻屏后front-buffer抓帧，图像身份检查通过；raw flip跨度39.299963秒，间隔299.3497—300.6787ms。此为本机软件/抓帧验证，不证明物理呈现或TTL时序，未录实际语音。
