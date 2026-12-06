# 云瞰 VMS (OpenVINO) — Home Assistant Add-on

OpenVINO 变体，**支持 Intel iGPU 推理加速**。如果你的 HA 主机是 J4125 / N100 /
N305 / Core i3-12100 等带 UHD 6xx / Iris Xe / Arc iGPU 的机型，请装这个加载
项；纯 CPU 推理请用并列的「云瞰 VMS」加载项。

- 镜像：`registry.cn-hangzhou.aliyuncs.com/yunkan/yunkan-openvino:0.7.8`
- 架构：仅 `amd64`
- 网络：`host_network`（WebRTC / RTSP / mDNS 多端口必需）
- 设备：`/dev/dri:/dev/dri:rwm`（Intel iGPU render node 透传）
- 持久化：HA 自动管理 `/data`（容器内软链到 `/app/data`）；录像可放到 NAS / 其它盘，见「录像存放位置」

## 为什么用 OpenVINO

| 机型 | CPU EP yolo26n | OpenVINO GPU yolo26n |
| --- | --- | --- |
| J4125 (UHD 600 / Gen9.5) | ~0.5 fps @1440p | ~3–4 fps |
| N100 (UHD Gen12) | ~2 fps | ~10–15 fps |
| Core i3-12100 (UHD 730) | ~4 fps | ~20+ fps |

实测以 main stream `2560×1440` + yolo26n + 单摄像头为参考；多摄像头共享一个
iGPU，吞吐按摄像头数线性掉。

## 端口

与 CPU 加载项**完全一致**，所以**两者不能同时启用**（端口会冲突）。

| 端口 | 协议 | 用途 | 局域网要开吗 |
| --- | --- | --- | --- |
| 23406 | TCP | 网页控制台 + App 接口 + 直播（总入口） | 必须 |
| 23515 | UDP + TCP | 实时画面低延迟通道 | 建议，不开会降级为 HLS（延迟约 2.5 秒） |
| 23880 | TCP | RTSP，供外部播放器直连 | 可选 |
| 24214 | TCP | 内部流媒体服务 | 不用开 |
| 23443 | TCP | 公网直连（HTTPS），默认关闭 | 只在启用外网访问时开 |

外网访问的配置方式与 CPU 加载项一致，见那份 README 的「外网访问」一节，或
<https://yun-kan.com/docs/remote-access>。

## 选项

| key | 默认 | 说明 |
| --- | --- | --- |
| `timezone` | `Asia/Shanghai` | 容器时区 |
| `recordings_path` | 空 | 录像存放位置，见下方「录像存放位置」 |

OpenVINO 设备目标 (`AUTO` / `CPU` / `GPU` / `NPU`) 不通过加载项选项暴露——镜像
默认 `detection.device_type = "AUTO"`，由 OpenVINO 自己挑可用的最快设备
（iGPU 透传成功就走 GPU，否则降级 CPU）。AUTO 已经能覆盖 99% 的场景，
要强制走某个设备请用独立 docker compose 部署并自挂 `config.toml`。

## 检查 iGPU 是否透传成功

加载项启动后看日志：

```
INFO  | detection | skyview.services.detection.runtime.onnx_session:352 - ONNX session loaded: ... runtime=openvino providers=['OpenVINOExecutionProvider', ...]
```

`providers` 里有 `OpenVINOExecutionProvider` 就说明 OpenVINO 已生效；如果只有
`CPUExecutionProvider` 说明 `/dev/dri` 没透进来或 i915 内核模块没加载，HA
主机 `lsmod | grep i915` 检查一下。

## 录像存放位置

默认录像存在加载项内部（HA 系统盘的数据分区）。录像动辄几百 GB，建议放到 NAS 或单独的盘：

1. HA「设置 → 系统 → 存储 → 添加网络存储」，用途选「媒体」，名称比如 `nas`，填 NAS 的 SMB / NFS 共享。
2. 加载项「配置」里把 **录像存放位置**（`recordings_path`）填成 `/media/nas/yunkan`，保存后重启加载项。

也可以填 `/share/yunkan` 或 `/media/yunkan`，录像会放在 HA 的 share / media 文件夹里（仍在系统盘上，
但不进加载项备份）。

- **换位置会搬旧录像**：启动时先把已有录像、事件截图、人脸样本完整复制到新位置，核对无误才切换，
  之后删除旧位置的那份。录像多时这次启动要等一会儿，进度在加载项「日志」里。中途失败（空间不够、
  网络存储掉线）会继续用原位置，下次启动从断点接着复制。清空该选项就搬回内部存储。
- **网络存储没挂上时加载项不启动**：日志会说明原因。这是为了不把录像悄悄写到 HA 系统盘上、把系统盘写满。
  等网络存储恢复后重启加载项即可；不再用这块存储的话清空选项再重启。
- **存储空间上限**按录像实际所在的那块盘计算，网页后台「存储」页的「录像最多占用」照常生效。

## 备份

HA 备份本加载项时只包含配置、数据库、人脸 / 宠物样本等恢复必需的数据，**不含录像、事件截图、
缓存和日志**，备份不会随录像增长而变大。另外：

- 录像放在 HA 网络存储上时，HA 的完整备份也不会包含它。
- 录像放在 `/share/yunkan`、`/media/yunkan` 这种本地文件夹时，HA **完整备份**里的「共享」/「媒体」
  文件夹会把它们打包进去；不想要的话，备份时取消勾选这两个文件夹，或改用网络存储。
- 恢复备份后，事件列表还在，但历史录像和事件截图需要靠原来的存储（如 NAS）里的文件。

## 首次启动 / License / OTA / 故障排查

与 CPU 加载项完全相同，详见姊妹加载项「云瞰 VMS」README 对应章节，这里不重复。

## 已知限制

- 仅 amd64。Apple Silicon Mac mini / 树莓派等不支持。
- iGPU 必须是 Intel Gen9 (Skylake / Apollo Lake) 或更新；Bay Trail / Cherry
  Trail 等 Gen8 之前的不行。
- AMD APU / NVIDIA GPU 走这个加载项**不会有任何加速**，HA 加载项里也不方便
  挂 NVIDIA runtime。CUDA / TensorRT 部署请用独立 docker compose。
- 与 Frigate 等同样依赖 iGPU 的加载项共享 `/dev/dri`，并发跑会互相挤压
  Execution Unit 时间片。
