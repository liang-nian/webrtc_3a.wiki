# WebRTC 3A

## 中文

这个工程用来把 WebRTC 语音前端的整条音频链路按自己的理解整理一遍。链路是 48 kHz 上的 AEC3、NS、AGC2：采集、3A、编码、网络、解码、播放，各模块吃什么、吐什么。后面两篇是这条链路里的分频。QMF 是 32 kHz 上的两带分析综合。三分频是 48 kHz 上把 10 ms 全带拆成三带。

两篇分频都按同一条路写下来：公式推导、对应代码、手算实例、仿真，再加一段补充。推导按自己的理解做了简化。代码、仿真图和数值在 [webrtc_3a](https://github.com/liang-nian/webrtc_3a) 仓库的 `dev/band3` 分支，和这里的笔记对得上。图中的标题和坐标轴是中文，英文页面在正文里给出对应说法。

按这个顺序读：

1. [WebRTC 3A](WebRTC-3A) — 近端采集到远端播放的整条链路，以及 APM 里 AEC3、NS、AGC2 的顺序和数据格式
2. [QMF 二分频](QMF) — 两带完美重构条件，以及 WebRTC 用全通和差做的分析综合
3. [三分频](三分频) — 48 kHz 上的余弦调制三分频，以及把 48 点原型收成 4 点短 FIR 的上下采

## English

This project writes down the whole audio path of the WebRTC speech front end, following my own reading of it. The path is AEC3, NS, and AGC2 at 48 kHz: capture, the 3A, encode, the network, decode, and playout, and what each block takes in and puts out. The next two pages are the band splits on that path. The QMF page is two-band analysis and synthesis at 32 kHz. The three-band page splits a 10 ms full-band block into three bands at 48 kHz.

Both band-split pages are written along the same line: a derivation, the code that implements it, a worked numerical example, a simulation, and one extra note. The derivations are simplified, following my own reading. The code, figures, and numbers live on the `dev/band3` branch of the [webrtc_3a](https://github.com/liang-nian/webrtc_3a) repository and match these notes. Titles and axis labels on the figures are Chinese; the English pages give the corresponding wording in the text.

Suggested reading order:

1. [WebRTC 3A](WebRTC-Audio-Pipeline) — the whole path from near-end capture to far-end playout, and the order and data formats of AEC3, NS, and AGC2 inside the APM
2. [Two-Band QMF](Two-Band-QMF) — the perfect-reconstruction condition for two bands, and the allpass sum-and-difference analysis and synthesis used in WebRTC
3. [Three-Band Split](Three-Band) — the cosine-modulated three-band split at 48 kHz, and the downsampling and upsampling that fold the length-48 prototype into short 4-tap FIRs
