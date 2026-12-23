# M8D

[English](README.md) · **简体中文**

**不用看背屏，也能调 ISO、调曝光补偿、切换个人设定。**

<p align="center">
  <img src="docs/images/shoulder-display.png" width="47%" alt="肩屏实拍，依次显示 ISO、曝光补偿、个人设定和剩余张数">
  <img src="docs/images/shoulder-menu.png" width="48%" alt="Alpha 4 模拟器菜单截图，肩屏显示已展开，下方为 EXIF Mask">
</p>

Leica M8 改版固件 · Alpha 4 · 基于原厂 2.014 · 已在一台 M8 上测试

[功能](#features) · [操作](#controls) · [下载与安装](#download--installation) · [已知问题](#known-issues) · [逆向研究](#research-and-documentation) · [致谢与许可](#credits--license)

## 项目介绍

M8D 让 Leica M8 的肩屏除了显示剩余张数，还能显示当前的拍摄设置。开启增强模式后，按 DELETE 切换 ISO 和曝光补偿，转动后拨轮即可调整。按住 PROTECT 再转动拨轮，就能切换个人设定。

原厂 2.014 的常规 DNG 使用 8 位非线性编码，完整的 14 位 RAW 拍摄模式则隐藏在工程菜单中。M8D 把 JPG fine+RAW 加入常规 SET 菜单，并在机内将 14 位 RAW 数据封装成可直接打开的 DNG。原厂 DNG 和 DNG+JPG 模式仍可使用。

本仓库收录相关逆向笔记。固件通过仓库的 Releases 页面分发。

## Features

### 肩屏与机身信息

- **肩屏显示（Shoulder Display）**　选择「剩余张数（Remaining）」保留原厂显示，或选「增强（Enhanced）」启用 ISO、曝光补偿和个人设定快捷操作。
- **个人设定（User Profile）**　可以直接在肩屏查看当前预设，并用后拨轮切换。手动修改后的工作配置会显示为一条横线。
- **机身统计（Camera stats）**　按 INFO 查看累计拍摄次数、电量档位、机身温度、镜头编码和固件标识 `2.014 / M8D`。

### 14 位 DNG 与回放

- **机内直出**　选择 `SET → Compression → JPG fine+RAW`，每次拍摄保存一张精细 JPG 和一张同名的 14 位 `.DNG`。该选择在关机后保留。
- **逐张记录拍摄参数**　DNG 使用 16 位容器存放 14 位采样，写入拍摄白平衡、曝光信息、Leica MakerNote、色彩矩阵和随 ISO 变化的黑电平。
- **预览与回放**　相机支持拍后自动预览，按 PLAY 浏览和放大时使用同名 JPG。macOS Finder 会采用 DNG 内嵌的 160 × 120 JPEG 显示缩略图。

### EXIF 混淆（EXIF Mask）

在 Photomator 等软件中，部分高 ISO 的 14 位 DNG 会明显偏紫。样片对照显示，只改变 DNG 的机型标识 `UniqueCameraModel` 就可能影响显色，具体原因尚未确认。

EXIF 混淆只改变之后拍摄的 14 位 DNG 中的这一项标识。它独立于肩屏模式，关机后保留。

| 选项 | 写入的 UniqueCameraModel | 何时使用 |
| --- | --- | --- |
| 关闭 · Off（默认） | `M8 Digital Camera` | 希望保留原有机型匹配及 Lightroom 的 Adobe Color 时 |
| 开启 · On | `M8 Digital Camera 14bit` | 遇到高 ISO 偏紫时，可用同一场景试拍对照 |

开关不改变 RAW 像素、黑电平、白电平或普通 `Model` 标签，也不会移除机身序列号。

## Controls

选择 `MENU → 肩屏显示 → 增强`，回到拍摄待机界面即可使用以下快捷键。

| 操作 | 效果 |
| --- | --- |
| 按 DELETE | 在 ISO 与曝光补偿（EV）之间切换 |
| 转动后拨轮 | 调节肩屏当前显示的参数 |
| 按住 PROTECT | 暂时显示个人设定 |
| 按住 PROTECT 并转动后拨轮 | 在原厂默认和三组预设间双向循环，每格立即生效 |
| 按住方向上键 | 暂时显示剩余拍摄张数 |

**肩屏读数**　曝光补偿模式下，`-03` 表示 −1/3 EV，`-10` 表示 −1 EV。个人设定模式下，`0` 表示原厂默认，`1` 至 `3` 表示已保存的预设，`－` 表示手动修改后的工作配置。

**切换预设会替换尚未保存的手动调整。** 已保存的三组预设不会被拨轮操作改写。

INFO 页面可在拍摄待机时单独打开，按 INFO 或 SET 关闭，无需开启肩屏增强。

## Download & Installation

**适用范围**　Alpha 4 基于 Leica M8 原厂 2.014，已在一台 M8 上测试。其他机型和基础固件版本未经确认。刷写中断可能导致相机无法启动。请先阅读[已知问题](#known-issues)。

### 1. 下载与校验

在本仓库的 **Releases → Alpha 4 → Assets** 中选择 `.upd` 固件附件。GitHub 自动生成的 Source code 压缩包只包含仓库文件。

| Alpha 4 校验项 | 值 |
| --- | --- |
| 文件大小 | 5,017,486 字节 |
| SHA-256 | `e683d14b3c01ad13e5065f054fc0a245afd15f7cb1710c3b32333df3c4cf42ea` |

在下载目录中运行以下命令，将文件名替换为实际下载的文件名。**校验值不一致时请勿刷写。**

macOS

```sh
shasum -a 256 M8-2_014-shoulder-alpha-4.upd
```

Windows PowerShell

```powershell
Get-FileHash .\M8-2_014-shoulder-alpha-4.upd -Algorithm SHA256
```

### 2. 准备 SD 卡并更新

1. 将电池充满，备份卡中照片，记下个人设置。升级可能将设置恢复为默认值。
2. 在相机内格式化一张已备份的 SD 卡。关机后取卡，用读卡器连接电脑。
3. 将已校验的固件复制到 SD 卡根目录，将卡上的副本命名为 **`M8-2_014.UPD`**。确认没有重复扩展名或其他升级文件。
4. 安全弹出卡，装回相机并盖好底盖。开机后等待至少 3 秒，出现固件更新提示后确认。
5. 等待相机提示重启。**更新过程中不要关机、拔卡或取出电池。** 收到提示后再关机并重新开机。

原厂更新操作可参阅 [Leica M8 固件更新说明（PDF）](https://leica-camera.com/sites/default/files/Instruction%20Firmware%20Update%20M8_M9_MM_ME_en.pdf#page=1)。该说明只涵盖原厂更新流程。

### 3. 首次使用

1. 在拍摄待机时按 INFO，确认 Firmware 显示 `2.014 / M8D`。这是 M8D 系列标识，具体构建版本以下载文件的 SHA-256 为准。
2. 在 SET 中选择 `Compression → JPG fine+RAW`。试拍一张，确认卡上有同名的 `.JPG` 与 `.DNG`，再按 PLAY 回放并尝试放大。
3. 在 MENU 中选择 `肩屏显示 → 增强`，按 DELETE 切换 ISO 和 EV。
4. 如果不确定是否需要，建议先将 `EXIF 混淆` 保持在“关闭”。

## Known Issues

- **存储与回放**　每张 14 位 DNG 约 21 MB，另需保存 JPG。单独删除卡上的配套 JPG 后，相机可能无法浏览该帧。浏览器依靠文件大小识别 M8D 的 DNG，也可能跳过大小完全相同的第三方 DNG。
- **高 ISO 偏色**　部分软件可能将 14 位 DNG 渲染得偏紫。开启 EXIF 混淆有机会改善显示，但 Lightroom 可能不再提供 Adobe Color。效果取决于软件及版本。
- **肩屏特殊读数**　负 EV 和个人设定横线占用了部分特殊显示值。如果真实剩余张数恰好命中这些值，肩屏可能显示对应符号。
- **固件回退**　Alpha 4 同时修改了 PXA 和 M16C。下方记录了 R1 实机回退测试。回退到旧版 M8D 前建议先关闭 EXIF 混淆，以保留旧版可识别的肩屏设置。

### M16C 回退测试

在一台运行 Alpha 4 的 M8 上，用基于原厂 2.014 的 R1 检测包测试回退。R1 保留原厂 M16C 固件，只修改了 PXA 发送给肩屏的张数。测试时的肩屏数字是检测信号，不代表实际剩余张数。

1. 使用可用空间至少 12 GB 的 16 GB SD 卡，固定 ISO 160。选择 DNG，退出 SET，确认肩屏显示 `106`。这是检测代码正在运行的对照读数。
2. 切换到 JPG basic、1 MP，退出 SET。R1 此时发送 `60010`。原厂 M16C 会显示 `999`，Alpha 4 的肩屏逻辑会显示 `-10`。
3. 如需复核，切回 DNG，检查肩屏是否回到 `106`。如果对照读数不符，仅凭 `999` 无法判断结果。

**实机记录**　DNG 显示 `106`，JPG 显示 `999`，符合原厂 M16C 的显示逻辑。这次测试使用了 R1，未直接测试未修改的原厂包，也未逐字节读回 M16C。

## Research and Documentation

以下笔记按拍摄流程整理，记录原厂行为、Alpha 4 的改动、验证方法和已知边界。文中地址默认是 2.014 的 PXA 虚拟地址，文件偏移按字节从零计算。

| 研究笔记 | 主要问题 |
| --- | --- |
| [01 · RAW 模式与设置保存](docs/research/01-raw-mode.md) | 为什么 JPG fine+RAW 在重启后仍能保留？ |
| [02 · DNG 写入与元数据](docs/research/02-dng.md) | 如何保存完整 14 位采样、白平衡和黑电平？ |
| [03 · JPG 配对与回放](docs/research/03-playback.md) | 手动浏览、自动回放和电脑缩略图分别读取什么？ |
| [04 · 内嵌 JPEG](docs/research/04-jpeg.md) | 缩略图如何放进尾行？V2 如何修正颜色？ |
| [05 · 肩屏、按键与机身通信](docs/research/05-shoulder.md) | 如何显示负 EV、切换个人设定并保留真实张数？ |
| [06 · 菜单、设置与中文](docs/research/06-menu.md) | 两个新增选项如何保存并跟随系统语言？ |
| [07 · 机型识别与机身信息](docs/research/07-camera.md) | EXIF 混淆改了哪些字段？INFO 从哪里读取数据？ |
| [08 · 版本与验证记录](docs/research/08-evidence.md) | 如何识别冻结版本？哪些结论来自实机、样片或模拟器？ |
| [09 · M16C 回退研究](docs/research/09-m16c-restore.md) | R1 在一台 M8 上的实测结果能证明什么？ |

## Credits & License

M8D 原创内容采用 [MIT 许可证](LICENSE)。Leica 固件及其他第三方内容仍适用各自的许可条款。

- [gasdevmco / leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware) · M8D 的起点。原项目实现了 RAW 模式保留、机内 14 位 DNG、机身统计及后拨轮调节。[MIT License](https://github.com/gasdevmco/leica-m8-firmware/blob/main/LICENSE) 适用于该项目的原创部分。
- [WarsawYing / m8-firmware-refresh](https://github.com/WarsawYing/m8-firmware-refresh) · 其[固件空间分配方法](https://github.com/WarsawYing/m8-firmware-refresh/blob/4efb734dc23612ac34f45e21a18a05f9116fbe89/firmware_patch/build_quick.py)启发了 M8D 复用多段 PXA 调试命令地址，为 JPEG 编码和 EXIF 菜单腾出空间。
