# 桌面端与命令行采集端

[返回快速入门](../README.md) · [语音助手](voice-agent.md) · [开发与发布](development.md)

## 桌面应用

从 [GitHub Releases](https://github.com/foliageSea/Aemeath/releases) 下载 macOS 13+ Apple Silicon 或 Windows x64 安装包。两者都包含语音原生库，但离线唤醒模型需在应用内另装。macOS 把应用拖入 Applications；Windows 安装程序默认写入当前用户的 `%LOCALAPPDATA%\Programs\Aemeath`，无需管理员权限，可以在系统“已安装的应用”中卸载。

桌面使用 [MyGO](https://mygo.egoist.dev/) 原生 UI 和托盘，不使用 WebView。关闭窗口只隐藏界面；需要停止后台工作时，从托盘退出。桌面和命令行是独立入口，不要让两者同时向同一台设备推送。

- **连接与状态**：在“设置 → 连接”留空设备地址可用 mDNS 自动发现，也可输入 IP 或主机名（端口默认 80）；编辑运行模式、设备地址或额度网关后点击顶部“保存设置”。窗口显示连接状态、最近发送时间、错误与本地采样值。暂停设备推送后，本地性能与已启用的额度采样继续更新。
- **网络代理**：同一设置页提供系统（默认）、手动代理和直连。ESP32 与 Home Assistant 始终直连。代理认证、绕过规则、CLI 参数见[网络代理](voice-agent.md#网络代理)。
- **开机自启**：在设置中启用系统登录项，登录启动时只驻留托盘。macOS 请先把打包应用拖入 Applications。
- **配置与日志**：桌面使用 MyGO 的用户数据和日志目录；macOS 通常是 `~/Library/Application Support/Aemeath/settings.json` 和 `~/Library/Logs/Aemeath/agent.log`。配置以私有权限原子写入；不要分享包含密钥的设置。

## 控制监控台屏幕

- **切页**：设备可左右滑动，窗口和托盘也可切换性能、AI QUOTA、语音三页。按钮只根据设备的实际状态回显；旧固件或未收到上报时显示“页面未知”，仍可发送切页指令。Agent 重启、恢复服务或重新连接不会覆盖当前页。
- **电源与亮度**：标题栏、设置和托盘可亮屏/息屏；在“设置 → 屏幕”调节背光（0–100）。设备保存设置，重启后恢复；Agent 不用本地设置覆盖设备，离线或未收到状态时控件不可用。
- **卡片透明度**：在“设置 → 屏幕 → 设备屏幕”调整性能和订阅额度页的卡片底色（默认 60%，100% 为全透明），不影响背光、文字或图表。仅在固件回报支持时可调，设备自动保存。
- **自定义背景**：选图、裁剪、压缩并预览后上传，三页共用。需要一起升级固件和分区表，不必擦除 NVS。详见[自定义背景](background.md)和[屏幕协议](display-protocol.md)。

## Magpie 订阅额度

监控默认关闭。在“设置 → 连接”启用“额度监控”，填入 Magpie 网关（例如 `http://127.0.0.1:3425`）并保存。启用后每 30 秒轮询 `/v1/magpie/quotas` 和 `/v1/magpie/usage`，不会转发账户邮箱。网关失败时保留最近成功读取的账户列表，不影响性能采样。

桌面“订阅管理”中可拖动排序、隐藏和恢复账户，立即保存并应用。最多向设备发送前 8 个未隐藏账户；网关移除的账户不再显示，原始同名账户重新出现时恢复排序与隐藏偏好。这些偏好不会修改 Magpie 数据。关闭监控会停止请求与推送、清除本地额度缓存，保留网关地址和账户偏好；设备保留旧快照，超过 3 分钟未更新时标记 `stale`。

在设备的 AI QUOTA 页可查看额度窗口的用量、重置倒计时，以及今日和最近 30 天花费与调用数。用量达到 75% 时进度条变黄，达到 90% 时变红。余额账户单独显示币种与余额（未知时显示 `--`），不参与 USED / LEFT 切换。

## 命令行采集端

从仓库根目录进入 `agent` 后运行：

```bash
cd agent
go run ./cmd/aemeath-agent                      # mDNS 自动发现
go run ./cmd/aemeath-agent -addr aemeath.local:80 # 手动指定地址
go run ./cmd/aemeath-agent -dry-run             # 只打印 JSON，不连接
go run ./cmd/aemeath-agent -magpie http://127.0.0.1:3425
```

不传 `-magpie` 或使用 `-magpie ""` 时关闭额度监控。语音配置、独立模式及交互命令见[语音命令行](voice-agent.md#4-命令行)。CLI 自启可用 macOS 的 `~/Library/LaunchAgents` 或 Windows 的 `shell:startup`。

## 采集与网络排障

- **macOS**：首次连接请允许本地网络权限；遇到 `no route to host` 时先检查该权限。Apple Silicon 使用 IOKit 读取温度与 GPU 占用，无需 sudo；源码构建应启用 cgo。
- **Windows**：NVIDIA GPU 走 NVML；CPU 温度和 AMD/Intel GPU 需要后台运行 [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)（建议管理员运行）。缺失的温度数据在监控台显示为 `--`。
- **找不到设备**：确认电脑和设备在同一可信局域网；如果网络不转发 mDNS，手动填写设备 IP。初次配网与重置方法见[固件与刷机](firmware.md#wi-fi-配网)。
