# Aemeath — 性能监控台与爱弥斯语音 Agent

[![Listed on Awesome MyGo](https://awesomemygo.dev/badge.svg)](https://awesomemygo.dev/apps/aemeath)

Aemeath 是 macOS / Windows 上的原生桌面应用，可将电脑性能与 Magpie 订阅额度显示在 Waveshare **ESP32-S3-Touch-LCD-4B** 的 480×480 触摸屏上。内置爱弥斯语音助手支持离线唤醒、按住说话和文字对话，有无开发板都能使用。

[下载发布版本](https://github.com/foliageSea/Aemeath/releases) · [网页刷机](https://foliageSea.github.io/Aemeath/) · [文档索引](docs/README.md)

## 界面预览

![Aemeath 桌面端性能监控概览](docs/images/aemeath.webp)

## 开始使用

从 [GitHub Releases](https://github.com/foliageSea/Aemeath/releases) 下载 **macOS 13+ Apple Silicon** 或 **Windows x64** 安装包。安装包已包含语音原生运行库；离线唤醒模型需要在应用内另行安装。Intel Mac、Windows ARM64 和源码构建见[开发与发布](docs/development.md)。

| | 独立模式 | 设备模式（默认） |
| --- | --- | --- |
| 硬件 | 只需电脑 | Waveshare ESP32-S3-Touch-LCD-4B，和电脑在同一局域网 |
| 录音 | 电脑系统默认麦克风 | ESP32 麦克风 |
| 播放 | 电脑系统默认扬声器 | 默认 ESP32 扬声器，也可切换到电脑 |
| 监控台 | 不连接设备 | 性能、订阅额度、语音三页；可切页、调背光、调整卡片透明度和更换背景 |

### 无需 ESP32：独立模式

1. 打开“设置 → 连接 → 运行模式”，选择“独立模式”并保存。
2. 在系统声音设置中选好默认麦克风与扬声器，允许 Aemeath 访问麦克风。
3. 按下方步骤配置助手。若只想使用桌宠，可跳过语音配置和联网服务。

### 使用 ESP32 监控台：设备模式

1. 用[网页刷机工具](https://foliageSea.github.io/Aemeath/)刷入发布固件，再按屏幕二维码完成 [Wi-Fi 配网](docs/firmware.md#wi-fi-配网)。保留原配置时不要整片擦除。
2. 打开桌面端，保持“设备模式”。设备地址留空会自动发现；找不到时可在“设置 → 连接”手动填写 IP。
3. 仅使用性能监控不需要模型或 API Key；要显示订阅额度，请按 [Magpie 说明](docs/desktop.md#magpie-订阅额度)开启额度监控。也可用[命令行采集端](docs/desktop.md#命令行采集端)代替桌面端，不要让两者同时向同一台设备推送。

### 启用爱弥斯语音助手

1. 在“设置 → 助手”启用语音助手并填写 OpenAI 兼容对话服务。
2. 在“设置 → 语音”配置 MiMo ASR 和 MiMo 或 Fish 语音合成，点击“保存设置”，先在“声音试听”检查播放效果。
3. 按住 **F8** 说话、松开发送，或在“语音助手”页直接输入文字。需要语音唤醒时，在“离线唤醒”安装模型；默认唤醒词是“你好小爱”，等提示音结束后再提问。

离线唤醒不上传待机音频；语音对话仍需访问配置的 ASR、LLM 和 TTS 服务。快捷键、播放位置、历史重播、长期记忆和 Home Assistant 接入见[语音助手使用说明](docs/voice-agent.md)。

## 爱弥斯桌宠

桌宠可离线显示、挥手、跳跃、拖动与散步；现有助手就绪后可同步状态和短回复，不新增录音或收费调用。右键角色或打开托盘中的“爱弥斯桌宠”进行设置与找回。见[桌宠使用说明](docs/desktop-pet.md)。

## 更多文档

| 想了解 | 阅读 |
| --- | --- |
| 桌面设置、命令行与订阅额度 | [桌面与采集端](docs/desktop.md) |
| 刷机、Wi-Fi 配网、屏幕背景 | [固件与刷机](docs/firmware.md) · [自定义背景](docs/background.md) |
| 从源码运行、构建安装包、发版 | [开发与发布](docs/development.md) |
| 架构、设备协议、验证范围 | [文档索引](docs/README.md) |
