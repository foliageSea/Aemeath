# 固件、网页刷机与配网

适用于 Waveshare **ESP32-S3-Touch-LCD-4B**（ESP32-S3、16 MB Flash，480×480 ST7701 屏幕、GT911 触摸）。硬件资料见[开发板说明](../ESP32-S3-Touch-LCD-4B.pdf)。

## 网页刷机（无需 ESP-IDF）

1. 用支持 Web Serial 的桌面 Chrome / Edge 打开[网页刷机工具](https://foliageSea.github.io/Aemeath/)，通过 USB-C 数据线连接设备。
2. 点击“连接”，选择对应串口。网页会检查芯片型号和可识别的 Flash 容量；如果没有读到容量，请自行确认是 16 MB 版本。
3. 点击“开始刷入”。发布镜像下载后先校验 SHA-256，写入后做 MD5 校验，完成后设备重启。用“串口日志”（115200）查看启动输出。

默认分区烧录只写 bootloader（`0x0`）、分区表（`0x8000`）和 app（`0x10000`），保留 NVS 中的 Wi-Fi 与屏幕设置。保留配置时不要勾选“整片擦除”，也不要改用合并镜像：合并镜像从 `0x0` 写入，可能覆盖间隙中的 NVS；整片擦除还会删除已上传的背景。离线刷机可下载 [Release](https://github.com/foliageSea/Aemeath/releases) 的固件 ZIP，按其中的分区烧录说明操作。网页“本地文件”也可按对应偏移刷自建镜像。

连接失败时先关闭串口监视器等占用串口的程序。若无法自动进入下载模式，按住 BOOT、短按 RESET、松开 BOOT 后重连。

## Wi-Fi 配网

1. 首次开机时，根据屏幕二维码加入 `Aemeath-XXXX` 热点。若手机没有弹出配网页，打开 `http://192.168.4.1`。
2. 在配网页选择 Wi-Fi 并保存。让设备和运行 Agent 的电脑进入同一局域网。
3. 联网后设备发布 `aemeath.local` 与 `_aemeath._tcp`。可访问 `http://aemeath.local/` 重新配网；设备运行时长按 BOOT 3 秒会清除 Wi-Fi 配置并回到配网模式。

设备 HTTP 和 WebSocket 面向可信局域网，不提供配对鉴权。不要将端口映射到公网。

## 从源码构建和烧录

使用 ESP-IDF **v6.0.2**，先加载安装目录中的 `export.sh`，再从仓库根目录运行：

```bash
. ~/.espressif/v6.0.2/esp-idf/export.sh  # 按实际安装路径调整
cd firmware
idf.py build
idf.py -p /dev/cu.usbmodem11101 flash monitor  # 替换为开发板串口
```

监视器用 `Ctrl+]` 退出。背景功能需要同时更新固件和分区表，不能只烧录 app。页面回显、卡片透明度与语音也需要相应版本的 Agent 和固件；详见[屏幕协议](display-protocol.md)、[自定义背景](background.md)与[语音手册](voice-agent.md)。发布包和刷机站的构建方式见[开发与发布](development.md)。
