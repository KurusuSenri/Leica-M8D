# 08 · 版本与验证记录

## 研究对象

| 项目 | 值 |
| --- | --- |
| 机型 | Leica M8 |
| 原厂版本 | 2.014 |
| 本地冻结版本 | M8D Alpha 4，2026-12-22 |
| 固件长度 | 5,017,486 字节 |
| 涉及模块 | PXA、M16C、GUI |
| 原厂包 SHA-256 | `99f5254847a92c68086f37b1a4140c359379801b479df12052136abb73f09ed0` |
| Alpha 4 SHA-256 | `e683d14b3c01ad13e5065f054fc0a245afd15f7cb1710c3b32333df3c4cf42ea` |

冻结时从 Alpha 3 分别复建 JPEG V2、Enhanced 菜单、EXIF Mask 和中文资源，四阶段均与各自的归档字节一致。该结果尚不涵盖从原厂固件在全新环境中一键构建的完整流程。

## 证据与边界

Alpha 4 已在一台 Leica M8 上实机测试。以下记录区分整包试用和各项专项测试，未将单台机身的结果外推到其他机型。

| 改动 | 现有证据 | 尚不能确认 |
| --- | --- | --- |
| RAW 模式及 14 位 DNG | 原厂与冻结版二进制差异、实拍文件、写卡模拟 | 不同软件的默认显色是否一致 |
| JPG 浏览及自动回放 | 早期固件实机反馈、四条浏览路径模拟 | 全部卡状态下的删除、配对与编号行为 |
| JPEG V2 | V1 实拍样片、两版编码器模拟、ExifTool 和 LibRaw 提取、Finder 已采用内嵌图 | V2 实机色彩量化对照、写卡耗时 |
| 肩屏、拨轮和个人设定 | 早期 DK39 实机反馈、后续按键与通信模拟 | 不同机身的通信表现 |
| [M16C 回退](09-m16c-restore.md) | 一台 M8 从 Alpha 4 安装 R1 后，DNG 显示 `106`，JPG 显示 `999` | 未修改的原厂包能否直接回退、M16C 全部字节是否与原厂一致 |
| EXIF 混淆 | 字节差异、模拟写卡、改标样片解码 | 最终机型名称在各软件的高 ISO 表现 |
| 双语菜单 | 原厂语言查找、字体和菜单渲染模拟、EEPROM 重载模拟 | 真机系统语言切换和断电后的表现 |
| INFO | 原厂对话框路径分析、模拟器提供机身返回值 | 不同机身返回数据的差异 |

## 技术来源索引

下表列出研究时使用的原始模块名，便于与开发仓库和冻结源码快照互查。这些文件未复制到本笔记目录。部分行为继承自上游 [gasdevmco/leica-m8-firmware](https://github.com/gasdevmco/leica-m8-firmware)，本地 Alpha 系列另有增改。

| 主题 | 对照文件 |
| --- | --- |
| RAW 与 DNG | `m8_rawpatch.py`、`m8_wrapdng.py`、`m8_dngmeta.s`、`m8_savetest.py` |
| 回放 | `m8_jpgplay.py`、`m8_review_trace.py`、`m8_review_ar02.py` |
| JPEG | `m8_preview.c`、`m8_preview.py`、`m8_preview_color_test.py` |
| 肩屏与机身 | `m8_shoulder_menu.s`、`m8_profile_helpers.inc`、`m8_dk39_build.py`、`m8_profile_dash.py`、`m8_bodyprobe.py` |
| 设置和翻译 | `m8_enhanced_menu.py`、`m8_exif_mask.s`、`m8_menu_zh.py`、`m8_setrender.py` |
| EXIF 和 INFO | `m8_mask_save_test.py`、`m8_infostats.s`、`m8_profile_m8d.py` |
