# 远程服务器 → Windows：Isaac Sim 实时画面传输方案

用于任意 Isaac Sim 项目，也可直接交给 agent 执行。服务器运行仿真、渲染和编码，Windows 显示画面，通常无需安装完整 Isaac Sim。本文主要面向 Linux GPU 服务器与 Windows 10/11，更新于 2026-11-16。

本仓库提供通用部署手册与历史参考实现，不是已安装完成的串流软件；不要求 RBench、Panda 或特定任务。

## 选择路线

| 使用条件 | 方案 | Windows 端 | 前提 |
| --- | --- | --- | --- |
| 希望低延迟观看和操作 Isaac 界面 | A：官方 WebRTC | 官方 WebRTC Streaming Client | 支持 NVENC 的 GPU、版本匹配、TCP/UDP 可达 |
| 只有 SSH/TCP 或需要自定义页面 | B：相机 → HTTP/JPEG | Edge / Chrome | 项目接入相机采集和 HTTP 服务 |
| 需要浏览器 WebRTC 视频 | 6.0 官方 Docker Compose 网页端，或定制网页端 | 浏览器 | 核对版本、宿主平台与部署要求 |

优先评估 A；UDP 不可达且已有 SSH 时选择 B。B 需要适配项目，历史 RBench 启动器不能直接用于任意 Isaac 应用。“实时”表示画面持续更新；观看 FPS、网络延迟、仿真实时倍率 RTF 应分别测量。

## 部署前检查

记录 SSH 地址/端口/跳板机、Isaac 版本与安装方式、项目目录与任务入口、GPU/驱动、是否已有服务、Windows 可达地址、UDP 和容器网络条件。

服务器只读检查：

```bash
nvidia-smi
ps -eo pid,args
ss -ltnp
ss -lunp
```

从安装元数据、启动日志和已有脚本确认版本与解释器，先复用已能工作的环境。多 GPU 的 CUDA、Vulkan 和容器编号可能不同，核对实际渲染设备。不要因远程观看而重装环境、终止其他任务或改变资产/物理配置。

## A：官方 WebRTC

```text
服务器 Isaac Sim → GPU 编码 → TCP 信令 + UDP 媒体 → Windows 官方客户端
```

官方列出的端口为 TCP 49100（信令）和 UDP 47998（媒体）。检查服务器防火墙、云安全组、NAT 和容器网络，并宣告 Windows 实际可达的服务器地址。建议限制到可信来源。GPU 需要支持 NVENC；容器需暴露 GPU 与编码库。参见 [6.0 官方串流说明](https://docs.isaacsim.omniverse.nvidia.com/6.0.0/installation/manual_livestream_clients.html)。

**普通 SSH `-L` 只能转发 TCP，不能直接承载官方 UDP 视频。** 只有 TCP 连通不足以保证出图；可以评估可路由 UDP 的 VPN，或采用 B。

### 版本对应的启动示例

先确认本机安装目录存在 `isaac-sim.streaming.sh`。以下适用于对应发行包；将目录和 `SERVER_REACHABLE_IP` 替换为现场值。

Isaac Sim 5.1：

```bash
cd /path/to/isaac-sim
./isaac-sim.streaming.sh \
  --/app/livestream/publicEndpointAddress=SERVER_REACHABLE_IP \
  --/app/livestream/port=49100
```

参数依据 [5.1 官方文档](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/manual_livestream_clients.html)。

Isaac Sim 6.0：

```bash
cd /path/to/isaac-sim
./isaac-sim.streaming.sh \
  --/exts/omni.kit.livestream.app/primaryStream/publicIp=SERVER_REACHABLE_IP \
  --/exts/omni.kit.livestream.app/primaryStream/signalPort=49100 \
  --/exts/omni.kit.livestream.app/primaryStream/streamPort=47998
```

参数依据 [6.0 官方文档](https://docs.isaacsim.omniverse.nvidia.com/6.0.0/installation/manual_livestream_clients.html)。其他版本、PIP 或容器安装须核对对应入口，不混用参数。已有项目使用自己的 SimulationApp/Isaac Lab 启动器时，应按其版本接入 streaming experience/扩展；不要额外启动一个没有目标任务的实例冒充项目串流。

### Windows 连接

1. 从 [官方下载页面](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html) 获取适配目标版本的 Windows WebRTC Streaming Client。
2. 等待服务器应用加载完成，首次启动可能需要编译着色器。
3. 客户端连接服务器宣告的同一可达 IP；自定义端口前确认客户端支持的配置方式。
4. 打开目标 USD 或连接实际项目场景，验证连续画面、所需键鼠输入与重连。

官方客户端是桌面应用；服务器 IP 不会自动提供观看网页。

6.0 还提供官方 Docker Compose WebRTC 网页端，可按 [官方网页部署章节](https://docs.isaacsim.omniverse.nvidia.com/6.0.0/installation/manual_livestream_clients.html#web-based-streaming-client-docker-compose) 执行目标版本的配置与启动步骤。该部署支持 Ubuntu 宿主机和 DGX Spark，不支持 Windows/WSL 宿主机；这里的 Windows 是浏览器客户端。网页入口 TCP 8210 不能取代媒体 UDP 端口。官方该版本容器串流要求 host 网络，不能假定仅添加 Docker bridge 的端口映射就能工作。单实例客户端数量和串流方式限制也应核对版本文档，不默认支持多人同时观看。

## B：HTTP/JPEG 网页 + SSH

```text
Isaac 主线程：仿真 / 渲染 / 相机读帧
    ↓ 最新帧有界队列，慢接收端跳过旧帧
CPU 服务：JPEG 编码 / HTTP 页面 / 状态
    ↓ 服务器 127.0.0.1:8093
SSH TCP 隧道 → Windows 127.0.0.1:8093 → 浏览器
```

这是工程接入方案，并非 Isaac 默认 HTTP 功能。新项目需要适配相机 API、渲染和生命周期。本仓库的 [RBench 案例](docs/rbench-example.md) 提供历史实现，不能直接视作通用安装包。

建议为项目实现以下只读接口；它们是接入约定，**不是官方 API**：

| 接口 | 行为 |
| --- | --- |
| `GET /` | 观看页和过期状态 |
| `GET /frame.jpg` | 最新 JPEG，避免缓存旧图 |
| `GET /stream` | 可选 MJPEG；核对代理缓冲/超时 |
| `GET /status` | 就绪、帧序号、仿真时间、FPS、RTF、错误及过期标志 |

建议从 640×480、10 FPS、JPEG 质量 75–80 调试，再按实测调整。headless 仍需启用渲染和项目相机支持。相机/物理操作留在主线程，网络与图像排队不能阻塞仿真；采样调度以目标 API 为准。默认只读观看，关节按钮或滑块是独立可选功能。

### 服务器启动和验证

通过项目实际入口开启画面服务，绑定 `127.0.0.1:8093`。没有适用于所有项目的统一启动命令；agent 应读取源码和 `--help` 后给出现场命令。

若项目实现了上述接口：

```bash
curl --noproxy '*' -fsS http://127.0.0.1:8093/status
curl --noproxy '*' -fsS http://127.0.0.1:8093/frame.jpg -o /tmp/isaac-remote-frame.jpg
```

重复检查帧序号和仿真时间是否增长，确认图像有效。HTTP 返回 200 不代表仿真或画面仍在更新。

### Windows PowerShell

需要 OpenSSH 客户端和浏览器。替换 `USER@SERVER`，保持隧道窗口运行：

```powershell
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -L 127.0.0.1:8093:127.0.0.1:8093 USER@SERVER
```

另开窗口：

```powershell
Start-Process 'http://127.0.0.1:8093/'
```

SSH 非默认端口加 `-p 2222`，跳板机加 `-J USER@BASTION`。若本地端口被占，将映射改为 `127.0.0.1:8094:127.0.0.1:8093`，浏览器访问 8094。

转发目标的回环地址属于 SSH 登录目标。服务位于容器时，先确认宿主机能访问：将容器 HTTP 端口发布到宿主机回环地址，或按实际拓扑调整转发目标。不要混淆 Windows、SSH 宿主机与容器的 localhost。

可信局域网可考虑 IP 直连，但服务需监听对应网卡并提供鉴权；跨网络优先 SSH 或受控 HTTPS。不要公开无鉴权控制接口。

### 性能调整

JPEG/MJPEG 易于通过 TCP 隧道，但带宽开销较高。估算：`单帧 KB × FPS × 8 / 1000 ≈ Mbps`，100 KB × 10 FPS 约 8 Mbps（未计协议开销）。检查 GPU 并发、渲染耗时、编码与网络后，调整图像频率/分辨率，保留必要物理精度。

## 验收与排障

1. 仿真层：正确目标场景、资产与 GPU，仿真时间推进。
2. 传输层：WebRTC 媒体建立，或 HTTP 帧序号持续更新。
3. Windows 层：本机实际持续观看至少 60 秒，记录 FPS、卡顿与重连。
4. 延迟：与 FPS/RTF 分开记录；跨主机时间戳测延迟需校时，未测则标未知。

| 现象 | 检查 |
| --- | --- |
| WebRTC 黑屏 | 应用是否就绪、NVENC、渲染、UDP、宣告地址及容器/NAT |
| TCP 可通但无视频 | TCP 不证明 UDP 连通；核对双端日志与必要抓包 |
| 只有 SSH 可用 | 使用 B，或先验证可路由 UDP 的网络 |
| 网页有页面无画面 | 相机初始化、渲染循环、实际接口与资产日志 |
| HTTP 正常但画面静止 | 仿真是否退出、旧帧、缓存或代理缓冲 |
| Linux 正常 Windows 不通 | SSH、本地端口、跳板机和容器映射 |
| FPS 低或动作慢 | 分开看 FPS/RTF、GPU 并发、编码和网络 |
| 改动不生效 | 解释器、导入路径、运行目录与 PID 启动时间 |

Windows 的 `Test-NetConnection SERVER -Port 49100` 只验证 TCP，不证明 UDP 通畅。

结束时保存需要的状态，在本次启动终端 Ctrl+C 等待退出，再关闭客户端/隧道。仅关闭观看窗口通常不会停止仿真。后台运行需记录会话、PID、日志和停止方式，不批量杀 Python/GPU 进程。

## 给 agent 的通用调用模板

```text
请按 isaac-sim-remote-playbook/README.md，建立远程服务器到本地 Windows 的
Isaac Sim 实时画面传输，默认只读观看，不增加机器人控制、不运行专家轨迹。

已知信息（未知项请检查现有环境）：
- SSH 主机/用户/端口/跳板机：<填写>
- Isaac 版本、安装目录/容器/解释器：<填写或查找>
- 项目目录、目标场景/任务入口：<填写或查找>
- UDP 可达情况：<可以/不可以/未知>
- Windows 观看方式：<官方客户端/浏览器/由你选择>
- 期望分辨率/FPS：<可选>

要求：
1. 读取目标 AGENTS.md，检查环境、Git、现有服务、GPU、端口及网络拓扑。
2. 优先复用可用环境，不结束其他实例、不覆盖未提交改动。
3. 按实际版本官方文档配置 WebRTC；检查 NVENC、TCP/UDP 和宣告 IP。
   不使用普通 SSH -L 冒充 UDP 视频转发。
4. 只有 TCP/SSH 时采用 HTTP/JPEG；有入口先复用，无入口按项目 API 实现只读页面。
   RBench 快照只是案例，先核对接口，不能直接覆盖任意项目。
5. 保持资产、物理和控制器语义，不自动驱动机器人。
6. 在实际目标场景检查持续更新，提供可复制的 Windows 命令和地址。
7. 报告版本、路线、启动命令/目录、PID/GPU/端口、日志、FPS/RTF 与关闭方式。
8. 区分服务器验证和 Windows 实测；未测延迟不要声称通过低延迟验收。
9. 不记录密码/私钥/真实令牌，不自动推送目标项目或修改其 PR。
```

## 参考实现与验证边界

- [AGENTS.md](AGENTS.md)：通用执行约定。
- [RBench 历史案例](docs/rbench-example.md)：专用任务、机械臂控制与碰撞配置。
- [历史源码快照](reference/remote-control-source-2026-11-15.zip) 与 [来源清单](reference/manifest.json)：供迁移比较，不含完整 Isaac 或资产。

本次为文档更新，检查了本地链接、格式和官方版本参数；没有新启动 Isaac 或在 Windows 实测。历史 RBench 验收不能代表其他服务器或官方 WebRTC 已通过验收。

执行前重新查看目标版本的官方文档：

- [5.1 串流说明](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/manual_livestream_clients.html)
- [6.0 串流说明](https://docs.isaacsim.omniverse.nvidia.com/6.0.0/installation/manual_livestream_clients.html)
- [官方下载](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html)
- [容器安装](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_container.html)
