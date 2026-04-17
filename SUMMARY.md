# 音视频开发入门

[前言](README.md)

---

## 第一部分：基础理论篇

- [第一部分导读](part1-basics/part1-intro.md)
- [第1章 音视频开发概述](part1-basics/ch01-overview/ch01-overview.md)
  - [1.1 音视频技术的发展历程](part1-basics/ch01-overview/1.1-history.md)
  - [1.2 音视频开发的应用场景](part1-basics/ch01-overview/1.2-scenarios.md)
  - [1.3 音视频开发技术栈全景图](part1-basics/ch01-overview/1.3-tech-stack.md)
  - [1.4 学习路线与方法建议](part1-basics/ch01-overview/1.4-learning-path.md)
  - [1.5 Linux 开发环境搭建](part1-basics/ch01-overview/1.5-dev-environment.md)
- [第2章 音频基础知识](part1-basics/ch02-audio-basics/ch02-audio-basics.md)
  - [2.1 声音的物理本质](part1-basics/ch02-audio-basics/2.1-sound-physics.md)
  - [2.2 数字音频基本概念](part1-basics/ch02-audio-basics/2.2-digital-audio.md)
  - [2.3 音频的度量](part1-basics/ch02-audio-basics/2.3-audio-measurement.md)
  - [2.4 常见音频格式](part1-basics/ch02-audio-basics/2.4-audio-formats.md)
  - [2.5 音频质量与文件大小的权衡](part1-basics/ch02-audio-basics/2.5-quality-vs-size.md)
- [第3章 视频基础知识](part1-basics/ch03-video-basics/ch03-video-basics.md)
  - [3.1 图像的数字表示](part1-basics/ch03-video-basics/3.1-image-representation.md)
  - [3.2 视频的基本概念](part1-basics/ch03-video-basics/3.2-video-concepts.md)
  - [3.3 常见视频分辨率标准](part1-basics/ch03-video-basics/3.3-resolution-standards.md)
  - [3.4 逐行扫描与隔行扫描](part1-basics/ch03-video-basics/3.4-scan-modes.md)
  - [3.5 HDR 与色彩空间简介](part1-basics/ch03-video-basics/3.5-hdr-colorspace.md)
- [第4章 音视频编解码原理](part1-basics/ch04-codec-principles/ch04-codec-principles.md)
  - [4.1 为什么需要编解码](part1-basics/ch04-codec-principles/4.1-why-codec.md)
  - [4.2 无损压缩与有损压缩](part1-basics/ch04-codec-principles/4.2-lossless-lossy.md)
  - [4.3 音频编解码原理](part1-basics/ch04-codec-principles/4.3-audio-codec.md)
  - [4.4 视频编解码原理](part1-basics/ch04-codec-principles/4.4-video-codec.md)
  - [4.5 主流视频编解码标准](part1-basics/ch04-codec-principles/4.5-video-standards.md)
  - [4.6 硬件编解码与软件编解码](part1-basics/ch04-codec-principles/4.6-hw-sw-codec.md)
  - [4.7 Android 平台编解码器支持情况](part1-basics/ch04-codec-principles/4.7-android-codec-support.md)
- [第5章 音视频封装格式](part1-basics/ch05-container-formats/ch05-container-formats.md)
  - [5.1 封装格式的概念与作用](part1-basics/ch05-container-formats/5.1-what-is-container.md)
  - [5.2 常见封装格式详解](part1-basics/ch05-container-formats/5.2-common-formats.md)
  - [5.3 MP4 结构解析](part1-basics/ch05-container-formats/5.3-mp4-structure.md)
  - [5.4 如何选择封装格式](part1-basics/ch05-container-formats/5.4-format-selection.md)
  - [5.5 元数据与字幕轨道](part1-basics/ch05-container-formats/5.5-metadata-subtitle.md)

---

## 第二部分：核心工具篇

- [第二部分导读](part2-tools/part2-intro.md)
- [第6章 FFmpeg 入门与实战](part2-tools/ch06-ffmpeg/ch06-ffmpeg.md)
  - [6.1 FFmpeg 简介](part2-tools/ch06-ffmpeg/6.1-introduction.md)
  - [6.2 Linux 下编译安装](part2-tools/ch06-ffmpeg/6.2-build-on-linux.md)
  - [6.3 核心组件](part2-tools/ch06-ffmpeg/6.3-core-components.md)
  - [6.4 命令行基础](part2-tools/ch06-ffmpeg/6.4-cli-basics.md)
  - [6.5 核心库介绍](part2-tools/ch06-ffmpeg/6.5-core-libraries.md)
  - [6.6 FFmpeg 编程实战](part2-tools/ch06-ffmpeg/6.6-programming.md)
  - [6.7 交叉编译 Android 版本](part2-tools/ch06-ffmpeg/6.7-cross-compile-android.md)
  - [6.8 常见问题与调优](part2-tools/ch06-ffmpeg/6.8-tips-and-tuning.md)
- [第7章 交叉编译与 NDK 开发基础](part2-tools/ch07-cross-compile-ndk/ch07-cross-compile-ndk.md)
  - [7.1 交叉编译的概念与原理](part2-tools/ch07-cross-compile-ndk/7.1-cross-compile-concept.md)
  - [7.2 Android NDK 架构详解](part2-tools/ch07-cross-compile-ndk/7.2-ndk-architecture.md)
  - [7.3 CMake 在 NDK 中的使用](part2-tools/ch07-cross-compile-ndk/7.3-cmake-ndk.md)
  - [7.4 ndk-build 与 Android.mk](part2-tools/ch07-cross-compile-ndk/7.4-ndk-build.md)
  - [7.5 JNI 基础](part2-tools/ch07-cross-compile-ndk/7.5-jni.md)
  - [7.6 第三方库交叉编译](part2-tools/ch07-cross-compile-ndk/7.6-third-party-libs.md)
  - [7.7 集成最佳实践](part2-tools/ch07-cross-compile-ndk/7.7-integration-best-practices.md)
- [第8章 音视频开发辅助工具](part2-tools/ch08-dev-tools/ch08-dev-tools.md)
  - [8.1 MediaInfo](part2-tools/ch08-dev-tools/8.1-mediainfo.md)
  - [8.2 Wireshark / tcpdump](part2-tools/ch08-dev-tools/8.2-wireshark-tcpdump.md)
  - [8.3 YUV Player](part2-tools/ch08-dev-tools/8.3-yuv-player.md)
  - [8.4 Audacity](part2-tools/ch08-dev-tools/8.4-audacity.md)
  - [8.5 码流分析器](part2-tools/ch08-dev-tools/8.5-bitstream-analyzer.md)
  - [8.6 VLC 调试功能](part2-tools/ch08-dev-tools/8.6-vlc-debug.md)
  - [8.7 MP4 分析工具](part2-tools/ch08-dev-tools/8.7-mp4-analyzer.md)
  - [8.8 Android 专属调试工具](part2-tools/ch08-dev-tools/8.8-android-debug-tools.md)

---

## 第三部分：Android 音频开发篇

- [第三部分导读](part3-audio/part3-intro.md)
- [第9章 Android 音频采集与播放](part3-audio/ch09-audio-capture-playback/ch09-audio-capture-playback.md)
  - [9.1 Android 音频架构概述](part3-audio/ch09-audio-capture-playback/9.1-android-audio-arch.md)
  - [9.2 音频采集](part3-audio/ch09-audio-capture-playback/9.2-audio-capture.md)
  - [9.3 音频播放](part3-audio/ch09-audio-capture-playback/9.3-audio-playback.md)
  - [9.4 实战：PCM 采集与播放](part3-audio/ch09-audio-capture-playback/9.4-pcm-practice.md)
  - [9.5 音频设备管理](part3-audio/ch09-audio-capture-playback/9.5-device-management.md)
  - [9.6 音频焦点管理](part3-audio/ch09-audio-capture-playback/9.6-audio-focus.md)
  - [9.7 低延迟音频](part3-audio/ch09-audio-capture-playback/9.7-low-latency.md)
- [第10章 音频处理进阶](part3-audio/ch10-audio-processing/ch10-audio-processing.md)
  - [10.1 音频重采样](part3-audio/ch10-audio-processing/10.1-resample.md)
  - [10.2 音量控制与增益调节](part3-audio/ch10-audio-processing/10.2-volume-gain.md)
  - [10.3 混音](part3-audio/ch10-audio-processing/10.3-mixing.md)
  - [10.4 回声消除](part3-audio/ch10-audio-processing/10.4-aec.md)
  - [10.5 噪声抑制](part3-audio/ch10-audio-processing/10.5-ans.md)
  - [10.6 自动增益控制](part3-audio/ch10-audio-processing/10.6-agc.md)
  - [10.7 变声与变速不变调](part3-audio/ch10-audio-processing/10.7-pitch-tempo.md)
  - [10.8 音频特效](part3-audio/ch10-audio-processing/10.8-audio-effects.md)
  - [10.9 Android AudioEffect 框架](part3-audio/ch10-audio-processing/10.9-android-audioeffect.md)
  - [10.10 WebRTC AudioProcessing 集成](part3-audio/ch10-audio-processing/10.10-webrtc-apm.md)

---

## 第四部分：Android 视频开发篇

- [第四部分导读](part4-video/part4-intro.md)
- [第11章 Android 视频采集与预览](part4-video/ch11-video-capture-preview/ch11-video-capture-preview.md)
  - [11.1 Camera 架构演进](part4-video/ch11-video-capture-preview/11.1-camera-evolution.md)
  - [11.2 Camera2 API 详解](part4-video/ch11-video-capture-preview/11.2-camera2-api.md)
  - [11.3 CameraX 快速上手](part4-video/ch11-video-capture-preview/11.3-camerax.md)
  - [11.4 Surface 与 Texture](part4-video/ch11-video-capture-preview/11.4-surface-texture.md)
  - [11.5 OpenGL ES 渲染预览](part4-video/ch11-video-capture-preview/11.5-opengl-preview.md)
  - [11.6 实战：采集+预览](part4-video/ch11-video-capture-preview/11.6-camera-preview-practice.md)
  - [11.7 屏幕录制](part4-video/ch11-video-capture-preview/11.7-screen-recording.md)
- [第12章 Android 视频处理与特效](part4-video/ch12-video-processing/ch12-video-processing.md)
  - [12.1 libyuv 图像处理](part4-video/ch12-video-processing/12.1-libyuv.md)
  - [12.2 Shader 编程基础](part4-video/ch12-video-processing/12.2-shader-basics.md)
  - [12.3 GPU 滤镜特效](part4-video/ch12-video-processing/12.3-gpu-filters.md)
  - [12.4 GPUImage-Android](part4-video/ch12-video-processing/12.4-gpuimage-android.md)
  - [12.5 AI 视频处理](part4-video/ch12-video-processing/12.5-ai-video.md)
- [第13章 Android 硬件编解码](part4-video/ch13-mediacodec/ch13-mediacodec.md)
  - [13.1 MediaCodec 架构与生命周期](part4-video/ch13-mediacodec/13.1-mediacodec-arch.md)
  - [13.2 Surface vs ByteBuffer](part4-video/ch13-mediacodec/13.2-surface-vs-buffer.md)
  - [13.3 硬件编码实战](part4-video/ch13-mediacodec/13.3-hw-encoding.md)
  - [13.4 硬件解码实战](part4-video/ch13-mediacodec/13.4-hw-decoding.md)
  - [13.5 MediaMuxer](part4-video/ch13-mediacodec/13.5-mediamuxer.md)
  - [13.6 MediaExtractor](part4-video/ch13-mediacodec/13.6-mediaextractor.md)
  - [13.7 兼容性与踩坑](part4-video/ch13-mediacodec/13.7-compatibility.md)
  - [13.8 FFmpeg + MediaCodec](part4-video/ch13-mediacodec/13.8-ffmpeg-mediacodec.md)

---

## 第五部分：流媒体协议篇

- [第五部分导读](part5-streaming/part5-intro.md)
- [第14章 流媒体传输基础](part5-streaming/ch14-streaming-basics/ch14-streaming-basics.md)
  - [14.1 流媒体传输概述](part5-streaming/ch14-streaming-basics/14.1-overview.md)
  - [14.2 TCP 与 UDP](part5-streaming/ch14-streaming-basics/14.2-tcp-udp.md)
  - [14.3 RTP/RTCP](part5-streaming/ch14-streaming-basics/14.3-rtp-rtcp.md)
  - [14.4 SDP](part5-streaming/ch14-streaming-basics/14.4-sdp.md)
  - [14.5 NAT 穿透](part5-streaming/ch14-streaming-basics/14.5-nat-traversal.md)
- [第15章 主流流媒体协议](part5-streaming/ch15-streaming-protocols/ch15-streaming-protocols.md)
  - [15.1 RTMP](part5-streaming/ch15-streaming-protocols/15.1-rtmp.md)
  - [15.2 HLS](part5-streaming/ch15-streaming-protocols/15.2-hls.md)
  - [15.3 HTTP-FLV](part5-streaming/ch15-streaming-protocols/15.3-http-flv.md)
  - [15.4 DASH](part5-streaming/ch15-streaming-protocols/15.4-dash.md)
  - [15.5 SRT](part5-streaming/ch15-streaming-protocols/15.5-srt.md)
  - [15.6 协议对比](part5-streaming/ch15-streaming-protocols/15.6-protocol-comparison.md)
- [第16章 WebRTC 实时通信](part5-streaming/ch16-webrtc/ch16-webrtc.md)
  - [16.1 架构概览](part5-streaming/ch16-webrtc/16.1-architecture.md)
  - [16.2 核心组件](part5-streaming/ch16-webrtc/16.2-core-components.md)
  - [16.3 信令服务器](part5-streaming/ch16-webrtc/16.3-signaling-server.md)
  - [16.4 Android SDK 集成](part5-streaming/ch16-webrtc/16.4-android-integration.md)
  - [16.5 一对一通话实战](part5-streaming/ch16-webrtc/16.5-p2p-call.md)
  - [16.6 多人会议架构](part5-streaming/ch16-webrtc/16.6-multi-party.md)

---

## 第六部分：播放器开发篇

- [第六部分导读](part6-player/part6-intro.md)
- [第17章 播放器核心原理](part6-player/ch17-player-principles/ch17-player-principles.md)
  - [17.1 播放器架构设计](part6-player/ch17-player-principles/17.1-architecture.md)
  - [17.2 核心模块](part6-player/ch17-player-principles/17.2-core-modules.md)
  - [17.3 音视频同步策略](part6-player/ch17-player-principles/17.3-av-sync.md)
  - [17.4 缓冲区管理](part6-player/ch17-player-principles/17.4-buffer-management.md)
  - [17.5 Seek 与关键帧](part6-player/ch17-player-principles/17.5-seek.md)
- [第18章 Android 播放器开发实战](part6-player/ch18-android-player/ch18-android-player.md)
  - [18.1 项目架构设计](part6-player/ch18-android-player/18.1-project-architecture.md)
  - [18.2 FFmpeg 解封装与解码](part6-player/ch18-android-player/18.2-native-demux-decode.md)
  - [18.3 OpenGL ES 视频渲染](part6-player/ch18-android-player/18.3-native-video-render.md)
  - [18.4 音频播放](part6-player/ch18-android-player/18.4-native-audio-playback.md)
  - [18.5 音视频同步实现](part6-player/ch18-android-player/18.5-av-sync-impl.md)
  - [18.6 JNI 接口封装](part6-player/ch18-android-player/18.6-jni-interface.md)
  - [18.7 播放控制](part6-player/ch18-android-player/18.7-playback-control.md)
  - [18.8 字幕渲染](part6-player/ch18-android-player/18.8-subtitle-render.md)
  - [18.9 硬解集成](part6-player/ch18-android-player/18.9-hw-decode-integration.md)
  - [18.10 性能优化](part6-player/ch18-android-player/18.10-performance.md)
  - [18.11 开源播放器分析](part6-player/ch18-android-player/18.11-opensource-analysis.md)

---

## 第七部分：直播系统篇

- [第七部分导读](part7-live-streaming/part7-intro.md)
- [第19章 直播系统架构设计](part7-live-streaming/ch19-live-architecture/ch19-live-architecture.md)
  - [19.1 整体架构](part7-live-streaming/ch19-live-architecture/19.1-overall-arch.md)
  - [19.2 推流端设计](part7-live-streaming/ch19-live-architecture/19.2-android-pusher-design.md)
  - [19.3 服务端架构](part7-live-streaming/ch19-live-architecture/19.3-server-arch.md)
  - [19.4 拉流端设计](part7-live-streaming/ch19-live-architecture/19.4-android-player-design.md)
  - [19.5 延迟优化](part7-live-streaming/ch19-live-architecture/19.5-latency-optimization.md)
  - [19.6 连麦互动](part7-live-streaming/ch19-live-architecture/19.6-co-hosting.md)
- [第20章 Android 直播实战项目](part7-live-streaming/ch20-live-practice/ch20-live-practice.md)
  - [20.1 项目架构](part7-live-streaming/ch20-live-practice/20.1-project-architecture.md)
  - [20.2 推流客户端](part7-live-streaming/ch20-live-practice/20.2-android-pusher.md)
  - [20.3 SRS 服务端](part7-live-streaming/ch20-live-practice/20.3-srs-server.md)
  - [20.4 播放端](part7-live-streaming/ch20-live-practice/20.4-android-player.md)
  - [20.5 美颜滤镜](part7-live-streaming/ch20-live-practice/20.5-beauty-filter.md)
  - [20.6 弹幕系统](part7-live-streaming/ch20-live-practice/20.6-danmaku.md)
  - [20.7 质量监控](part7-live-streaming/ch20-live-practice/20.7-monitoring.md)

---

## 第八部分：进阶与优化篇

- [第八部分导读](part8-advanced/part8-intro.md)
- [第21章 音视频质量评估](part8-advanced/ch21-quality-assessment/ch21-quality-assessment.md)
  - [21.1 视频质量指标](part8-advanced/ch21-quality-assessment/21.1-video-quality.md)
  - [21.2 音频质量指标](part8-advanced/ch21-quality-assessment/21.2-audio-quality.md)
  - [21.3 主观质量评价](part8-advanced/ch21-quality-assessment/21.3-subjective-mos.md)
  - [21.4 ABR 策略](part8-advanced/ch21-quality-assessment/21.4-abr.md)
  - [21.5 编码参数调优](part8-advanced/ch21-quality-assessment/21.5-encoding-tuning.md)
- [第22章 性能优化与问题排查](part8-advanced/ch22-performance-optimization/ch22-performance-optimization.md)
  - [22.1 优化方法论](part8-advanced/ch22-performance-optimization/22.1-methodology.md)
  - [22.2 CPU 优化](part8-advanced/ch22-performance-optimization/22.2-cpu-optimization.md)
  - [22.3 内存优化](part8-advanced/ch22-performance-optimization/22.3-memory-optimization.md)
  - [22.4 线程模型优化](part8-advanced/ch22-performance-optimization/22.4-threading-model.md)
  - [22.5 功耗优化](part8-advanced/ch22-performance-optimization/22.5-power-optimization.md)
  - [22.6 卡顿分析](part8-advanced/ch22-performance-optimization/22.6-jank-analysis.md)
  - [22.7 首帧优化](part8-advanced/ch22-performance-optimization/22.7-first-frame.md)
  - [22.8 弱网优化](part8-advanced/ch22-performance-optimization/22.8-weak-network.md)
  - [22.9 问题排查手册](part8-advanced/ch22-performance-optimization/22.9-troubleshooting.md)
- [第23章 新趋势](part8-advanced/ch23-trends/ch23-trends.md)
  - [23.1 AI 在音视频中的应用](part8-advanced/ch23-trends/23.1-ai-av.md)
  - [23.2 AV1 在 Android 上的前景](part8-advanced/ch23-trends/23.2-av1-android.md)
  - [23.3 Android 新 API 演进](part8-advanced/ch23-trends/23.3-android-new-apis.md)
  - [23.4 沉浸式音视频](part8-advanced/ch23-trends/23.4-immersive-av.md)
  - [23.5 低延迟技术发展](part8-advanced/ch23-trends/23.5-low-latency-future.md)

---

## 附录

- [附录A 术语表](appendix/appendix-a-glossary.md)
- [附录B FFmpeg 命令速查](appendix/appendix-b-ffmpeg-cheatsheet.md)
- [附录C 交叉编译脚本模板](appendix/appendix-c-cross-compile-scripts.md)
- [附录D MediaCodec 格式速查](appendix/appendix-d-mediacodec-formats.md)
- [附录E API 版本兼容对照](appendix/appendix-e-api-compat.md)
- [附录F 推荐学习资源](appendix/appendix-f-resources.md)
- [附录G 面试题与解析](appendix/appendix-g-interview.md)
