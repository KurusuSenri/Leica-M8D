# 07 · 机型识别与机身信息

## EXIF Mask 对 DNG 的影响

部分高 ISO 样片在 Finder 和 Photomator 中明显偏紫。早期测试在同一张 ISO 640 样片上仅替换 UniqueCameraModel，部分候选名称能明显改变渲染。这个对照支持“机型匹配影响解码”的判断。软件内部是否沿用原厂 8 位 DNG 的黑电平算法仍未得到证实。

| 标签 | 关闭 | 开启 |
| --- | --- | --- |
| Model，272 | M8 Digital Camera | M8 Digital Camera |
| UniqueCameraModel，50708 | M8 Digital Camera | M8 Digital Camera 14bit |
| 字符串长度，含结束符 | 18 字节 | 24 字节 |
| 字符串相对 IFD0 的位置 | +624 | +1960 |

原槽无法容纳更长的名称。写入程序在逐张元数据完成后、JPEG 生成前检查设置。开启时写入新字符串，并在 IFD0 +258 和 +262 更新长度与文件偏移。下一张照片仍从原始模板开始生成，因此关闭后可恢复原值，旧照片不受影响。

这里的“混淆”只改变 DNG 的机型匹配标识。白平衡、色彩矩阵、黑白电平、RAW 像素、配套 JPG 和内嵌 JPEG 不随开关变化。Lightroom 可能不再匹配 Adobe Color。需要原机型配置时优先关闭。

### 已确认与待验证

- 模拟器以 ISO 1250 完整走过写卡流程，并逐字节核对标签变化范围。无缩略图的分支也测试了开关组合。
- ISO 160 实拍文件的改标副本可被 LibRaw 打开，ExifTool 读出的 Model 和 UniqueCameraModel 符合预期。
- 该副本不能证明高 ISO 问题已解决。早期候选名称与最终名称不同，不能将效果直接外推。理想对照应使用同一张高 ISO 文件，保持像素、曝光和白平衡一致，同时记录软件版本和可选配置文件。

## INFO 页的数据来源

按 INFO 调出 Camera stats。PXA 的 0x44F68 按键分支进入自定义页面，复用原厂机身数据对话框。绘制时经 0x3E238 发送命令 0x33，读取返回缓冲区。INFO 或 SET 关闭页面并恢复原对话框行为。

| 显示项 | 来源 | 解读 |
| --- | --- | --- |
| Shots taken | 返回数据 +0xE4，4 字节 | 机身报告的累计拍摄次数 |
| Battery | +0xC8，1 字节 | 电量档位，无精确百分比 |
| Temperature | +0xC4，4 字节 | 机身返回的摄氏温度 |
| Lens code | +0xDD，1 字节 | 镜头编码，页面不推断镜头名称 |
| Firmware | 自定义显示字符串 | 2.014 / M8D |

读取失败时页面提示 Body data unavailable。INFO 中的版本文字与固件升级版本分开，Alpha 4 是归档名称。
