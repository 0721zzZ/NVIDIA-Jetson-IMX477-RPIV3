# Jetson Orin Nano IMX477 ISP

Jetson Orin Nano 使用 IMX477 摄像头的 ISP 适配包、实测结果、安装方法和
最终效果图。

> **为什么需要这个方案：Jetson Orin Nano 的原生 JetPack 6.2.1 镜像不提供
> IMX477 可直接使用的传感器驱动和 device tree 支持。**
>
> 因此，必须先通过兼容的第三方驱动和 device tree 让 IMX477 在 Orin
> Nano 上枚举。本项目发布的 ISP 文件解决的是 Argus 成像标定和偏色问题，
> 不能代替底层驱动或 device tree。

## Jetson Orin Nano、IMX477 和 ISP 的关系

```text
Jetson Orin Nano（运行 JetPack 6.2.1 的硬件平台）
        │
        ├── 需要匹配 Orin Nano / L4T 的驱动和 device tree
        ▼
IMX477（CSI 图像传感器）
        │
        ├── 枚举成功并向 Argus 输出 RAW 帧后
        ▼
ISP override（白平衡、CCM、LSC 等成像调校参数）
```

- **Jetson Orin Nano** 是运行 JetPack / Argus 的平台。
- **IMX477** 是 CSI 传感器；原生 JetPack 6.2.1 不提供可直接使用的
  Orin Nano IMX477 驱动和 device tree。
- **ISP** 只在 IMX477 驱动成功后负责画质调校；它不能让未枚举的摄像头
  忽然变得可用。

本仓库聚焦的就是这三者的配合：先让 **Jetson Orin Nano 驱动 IMX477**，
再用实测的 **IMX477 ISP** 改善 Argus 输出。

## 结论

RidgeRun/NVIDIA/Leopard Imaging 公开的 IMX477 ISP 标定表虽然来自
JetPack 4.5 时期，但在以下环境中已实测可被 Argus 解析和使用：

| 项目 | 实测环境 |
|---|---|
| 开发板 | NVIDIA Jetson Orin Nano |
| 传感器 | Sony IMX477 CSI/HQ camera |
| JetPack | 6.2.1 |
| Jetson Linux / L4T | R36.4.7 |
| 内核 | `5.15.148-tegra` |
| 抓取模式 | `1920x1080 @ 15 fps` |
| Argus 白平衡 | `wbmode=1` (auto) |

**这是兼容性实测，不是 NVIDIA、RidgeRun 或 Leopard Imaging 对 Orin
Nano / JetPack 6 的官方支持声明。**

ISP override 只调整 Argus ISP 参数，**不包含** IMX477 内核驱动、
device tree 或 Jetson-IO overlay。上游仓库的原驱动补丁面向 Jetson Nano /
Xavier NX 和 JetPack 4.5，不是 Orin Nano / JetPack 6 驱动。在安装本 ISP 前，
摄像头必须已经通过与 Orin Nano 及当前 L4T 匹配的驱动/device tree
正常枚举并输出帧。

## 发布的 ISP 文件

| 文件 | SHA-256 | 说明 |
|---|---|---|
| `li-camera-calibration-files/camera_overrides.isp` | `f3a97192bb2e03e8d99f20387ba7edc85afcdce831111e826d8808943cf4e0b0` | RidgeRun 上游原始文件 |
| `li-camera-calibration-files/camera_overrides.jetson-orin-nano-imx477.isp` | `f555e6a5db44f4cc2c26ff5fe6ce6d04bd1bd4da034bc7b5072387864210867a` | Jetson Orin Nano + IMX477 实测 CCM v2 |

实测版保留上游的 OB、LSC、AWB 和其他 ISP 表，只改动了三行
`colorCorrection.srgbMatrix`：

```text
colorCorrection.srgbMatrix[0] = {1.19200290,-0.15375405, 0.04072765};
colorCorrection.srgbMatrix[1] = {-0.20559000, 1.69073000,-0.45222000};
colorCorrection.srgbMatrix[2] = {-0.31544904,-0.46809734, 1.33055351};
```

这个 CCM 针对一套具体 IMX477 模组、镜头和办公室照明调整。其他镜头、
IR-cut 滤光片、模组或光源可能需要重新标定，不应把该矩阵当作所有
IMX477 的通用值。

## 实测证据

- Argus 成功加载 ISP，`1920x1080 @ 15 fps` 连续抓取 45 帧。
- 上游原始 ISP 在四个办公室中性区域的稳健中位数约为
  `R/G=1.225`、`B/G=1.091`。
- CCM v2 的直接 Argus 验证为 `R/G=0.978`、`B/G=1.005`，
  最大中性偏差约 `2.18%`。
- 正式抓取进程在观察期内 `NRestarts=0`；两路 H.264 WebRTC 发布
  曾同时达到 `publish.active=true`。

### 最终效果图

![Jetson Orin Nano IMX477 with CCM v2](docs/images/orin-nano-imx477-ccm-v2.jpg)

图片为最终 ISP + CCM v2、Argus `wbmode=1`、`1920x1080` 办公室混合光环境下
的直接抓帧。上传的 JPEG 为原始验证帧，没有为了发布再做颜色或色调处理。

上述中性区域不是标准色卡测量，不能代替用 18% 灰卡或 ColorChecker
对每个相机/镜头组合进行的复验。

Argus 仍会报告 `LSC surface is not based on full res`。上游 LSC 的标定尺寸为
`4056x3040`，因此抓帧成功不等于镜头阴影校正已完全匹配当前模组。

## 安装

### 1. 先确认驱动和 Argus

```bash
v4l2-ctl --list-devices
gst-launch-1.0 -e nvarguscamerasrc num-buffers=45 sensor-id=0 \
  ! 'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=15/1' \
  ! fakesink
```

如果这一步失败，应先修复驱动、device tree、CSI 排线或 sensor mode，
不要用 ISP 文件掩盖底层问题。

### 2. 备份并安装

先停止所有占用 Argus 的应用。如果已存在 ISP，必须备份：

```bash
sudo install -d -m 775 /var/nvidia/nvcam/settings
sudo cp -a /var/nvidia/nvcam/settings/camera_overrides.isp \
  /var/nvidia/nvcam/settings/camera_overrides.isp.backup
```

首次安装时原文件可能不存在，此时跳过上面的 `cp` 即可。

```bash
sudo install -o root -g root -m 664 \
  li-camera-calibration-files/camera_overrides.jetson-orin-nano-imx477.isp \
  /var/nvidia/nvcam/settings/camera_overrides.isp
sudo systemctl restart nvargus-daemon.service
```

### 3. 确认文件与加载状态

```bash
sha256sum /var/nvidia/nvcam/settings/camera_overrides.isp
stat -c '%U:%G %a %s %n' /var/nvidia/nvcam/settings/camera_overrides.isp
journalctl -u nvargus-daemon.service -b --no-pager \
  | grep -E 'Found override file|No override file|LSC surface'
```

期望的文件所有者/权限是 `root:root 664`，哈希应为
`f555e6a5db44f4cc2c26ff5fe6ce6d04bd1bd4da034bc7b5072387864210867a`。

使用 `wbmode=1` 重新抓取灰卡和实际场景，检查白平衡、曝光、镜头阴影、
暗部噪声和颜色还原。只看到 `Found override file` 不等于画质已验收。

## 回退

如果有备份：

```bash
sudo install -o root -g root -m 664 \
  /var/nvidia/nvcam/settings/camera_overrides.isp.backup \
  /var/nvidia/nvcam/settings/camera_overrides.isp
sudo systemctl restart nvargus-daemon.service
```

如果安装前没有 ISP override，移除新文件后重启 `nvargus-daemon` 即可恢复
Argus 默认 ISP 行为。

## Jetson Orin Nano IMX477 ISP: English summary

The public JetPack 4.5-era IMX477 calibration tables were successfully parsed
and exercised on a Jetson Orin Nano running JetPack 6.2.1 / L4T R36.4.7. The
included community variant changes only the three sRGB CCM rows and was tested
with Argus auto white balance at 1920x1080, 15 fps. It does not provide a
kernel driver or device tree. Stock JetPack 6.2.1 on Orin Nano does not provide
out-of-the-box IMX477 sensor-driver/device-tree support, so compatible
third-party low-level support must be installed first. Treat the ISP result as
module/lens/lighting-specific, back up any existing override, and validate with
a real gray card before use.

## 来源与归属

- 上游仓库：<https://github.com/RidgeRun/NVIDIA-Jetson-IMX477-RPIV3>
- 上游基线提交：`5803d0d1ffa5273025b7c33c9046b1aa3127523c`
- 原 ISP 文件头保留了 NVIDIA 的版权声明。
- 本 fork 保留上游历史和文件来源；没有为上游 ISP 参数附加新许可证。
