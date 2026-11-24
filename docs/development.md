# 本地开发、构建与发布

下列命令默认从仓库根目录运行，除非特别注明。

| 模块 | 职责 | 工具链 |
| --- | --- | --- |
| [agent](../agent/) | CLI 采集端、MyGO 桌面端、语音助手 | Go 版本见 [go.mod](../agent/go.mod)（当前要求 1.27.3），MyGO 0.8.3 |
| [firmware](../firmware/) | 设备配网、LVGL 三页、音频通道 | ESP-IDF v6.0.2 |
| [flasher](../flasher/) | Vue 网页刷机工具 | Node 22.12+（22.x）、pnpm 10 |
| [scripts](../scripts/) | 统一版本与发布构建 | Python 3、Bash 及各平台依赖 |

## macOS 桌面开发

macOS 开发与运行要求 **macOS 13+**。开发需要 Go **1.27.3+**（Go 可自动下载对应 toolchain）和 Xcode Command Line Tools。MyGO 原生 UI 使用纯 Go；macOS 硬件传感器使用 cgo，因此开发、测试和构建需保持 `CGO_ENABLED=1`。

```bash
./agent/scripts/dev.sh
```

开发脚本可从任意目录启动；在终端输入 `r` 后按回车重新构建并重启，输入 `q` 后按回车退出，`Ctrl+C` 也可退出并清理开发进程。修改 Go 代码后自动重新构建；编译失败时保留上一版运行，修正后会再次尝试。开发运行前请退出正在推送的正式版，避免重复推送。额外参数会传给 `mygo dev`，例如 `./agent/scripts/dev.sh -lang zh-CN`。

```bash
(cd agent && CGO_ENABLED=1 go test ./...)
```

从仓库根目录打包；默认 Universal，也支持显式选择单架构：

```bash
./agent/scripts/build-dmg.sh
./agent/scripts/build-dmg.sh darwin/arm64
./agent/scripts/build-dmg.sh darwin/amd64
```

产物位于 `agent/build/darwin-universal/`（或 `darwin-arm64/`、`darwin-amd64/`）。默认 ad-hoc 签名；对外分发时可通过 `AEMEATH_SIGN_IDENTITY="Developer ID Application: …" ./scripts/build-dmg.sh` 指定签名，公证选项参见 [MyGO 分发文档](https://mygo.egoist.dev/docs/distribution)。本仓库不包含 Developer ID 或公证凭据。 原生语音库随包分发，可按[语音构建与诊断](voice-agent.md#8-构建与诊断)校验。

## Windows 打包

需要 Go **1.27.3+**、Bash 和 **NSIS 3**（`makensis` 在 PATH 中）。macOS 安装依赖：`brew install nsis`；Debian / Ubuntu：`sudo apt-get install nsis`。无需 Windows SDK、MinGW 或 cgo。

```bash
./agent/scripts/build-windows.sh                # 默认 x64，监控版
./agent/scripts/build-windows.sh windows/arm64   # ARM64，监控版
./agent/scripts/build-windows.sh windows/amd64 -o build/release
```

监控版指定 `CGO_ENABLED=0`，不支持本机音频、离线唤醒或独立语音模式。输出默认在 `agent/build/windows-amd64/` 或 `agent/build/windows-arm64/`；直接运行 `Aemeath.exe` 时需保留同目录资源。安装包文件名为 `aemeath-setup-<版本>-<架构>.exe`，`-o` 相对 `agent` 目录。默认未签名，可用 MyGO 的 `windows.signCommand` 配置签名。

语音版需要目标架构的 MinGW-w64 / llvm-mingw C 编译器，启用 cgo 并带上 sherpa-onnx / ONNX Runtime DLL。GitHub Release 的 Windows x64 安装包使用此构建：

```bash
CC=x86_64-w64-mingw32-gcc bash agent/scripts/build-windows-voice.sh windows/amd64
```

只交叉编译 CLI（不含本机音频与离线唤醒；保留控制台以便查看输出）：

```bash
(cd agent && GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -o aemeath-agent.exe ./cmd/aemeath-agent)
```

## 固件与网页刷机工具

先按[固件构建说明](firmware.md#从源码构建和烧录)生成 `firmware/build/`，再运行：

```bash
cd flasher
pnpm install --frozen-lockfile
pnpm stage  # 从 ../firmware/build 暂存镜像，并生成 public/firmware/manifest.json
pnpm dev    # 默认 http://localhost:5173
pnpm test
pnpm build # 暂存默认固件、类型检查并生成 dist/
```

要使用发版构建（`firmware/build-release/`），先在仓库根目录执行 `bash scripts/build-release.sh firmware`，再从 `flasher` 运行 `pnpm run stage -- --build-dir ../firmware/build-release` 和 `pnpm run build:ui`。后者不会再次暂存默认固件。

## 版本与 GitHub Release

[VERSION](../VERSION) 是版本来源；[版本脚本](../scripts/version.py)同步桌面安装包元数据到 [mygo.json](../agent/mygo.json)，固件的 ESP-IDF `PROJECT_VER` 直接读取根目录版本。以 `0.0.6` 为例（下次发版替换为目标版本）：

```bash
python3 scripts/version.py 0.0.6
python3 scripts/version.py --check --tag v0.0.6
```

提交版本改动后，为该提交创建并**发布** GitHub Release。Tag 使用 `vX.Y.Z` 或 `X.Y.Z`，必须与版本一致。只推送 Tag 或保存 Release 草稿不会触发。两个工作流独立运行：

- [Release 构建](../.github/workflows/release.yml)：并行构建 Windows x64、macOS Apple Silicon、ESP32-S3，全部成功后上传附件及 SHA-256 校验文件。使用仓库 `GITHUB_TOKEN`，无需另配发布密钥。推送 `ci/release-build/**` 只上传 Actions Artifacts，用于试跑；也可在 Actions 手动输入已有 Release Tag 重建，同名附件会被替换。
- [网页刷机部署](../.github/workflows/flasher-pages.yml)：仅在 `release.published`（包括预发布）时检出发布 Tag，构建对应固件与网页并部署到 GitHub Pages。首次配置需把仓库 **Settings → Pages → Source** 设为 **GitHub Actions**，且 `github-pages` 环境须允许发布 Tag 部署。手动重建 Release 附件不会触发 Pages 工作流。

| Release 附件 | 内容 |
| --- | --- |
| `Aemeath-Agent-<版本>-windows-x64-setup.exe` | NSIS 安装包，含语音原生库；默认未签名 |
| `Aemeath-Agent-<版本>-macos-arm64.dmg` | macOS 13+ Apple Silicon，含语音原生库；默认 ad-hoc 签名、未公证 |
| `Aemeath-Firmware-<版本>-esp32s3.bin` | 合并镜像，从 `0x0` 写入；需要保留配置时不要用此镜像 |
| `Aemeath-Firmware-<版本>-esp32s3.zip` | 分区镜像、烧录参数与说明 |

本地可使用同一构建入口生成附件（根目录 `dist/`）。Windows 目标需 NSIS 和 x64 MinGW-w64 C/C++ 工具链；macOS 目标需在 macOS 上安装 Xcode Command Line Tools；固件目标先激活 ESP-IDF：

```bash
bash scripts/build-release.sh windows-x64
bash scripts/build-release.sh macos-arm64
. ~/.espressif/v6.0.2/esp-idf/export.sh  # 按实际安装路径调整
bash scripts/build-release.sh firmware
```

## 验证入口

- [语音验证](voice-validation.md)：Go、本机协议、固件与实板结果。
- [桌宠验证](desktop-pet-validation.md)：自动回归及 macOS / Windows 平台边界。
- [背景验证](background.md#验证范围)：图像处理、存储、HTTP、LVGL 与实板待验项。
