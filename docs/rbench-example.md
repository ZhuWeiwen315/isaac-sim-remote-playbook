> 历史项目案例；通用方案见 [README](../README.md)。

# Isaac Sim 远程观察与机械臂控制手册

供自己重复使用，也可以把本文件直接交给 coding agent。文档整理于 **2026-11-16**；功能与碰撞验证来自 **2026-11-15** 的 RBench 本地实现。路径、GPU、端口、资产是否齐全每次都要重新确认。

**使用效果：Linux 服务器运行 Isaac Sim/RBench，Windows 浏览器观看画面，通过网页控制 Panda 的 7 个关节和夹爪。** 不需要专家轨迹，Windows 不需要安装 Isaac Sim。

本仓库是操作手册和实现快照，不能独立运行仿真。运行命令必须在安装好 RBench、Isaac Sim、Isaac Lab 和任务资产的服务器上执行。这里实现的是 HTTP/JPEG 网页客户端，**尚未集成官方 Isaac Sim WebRTC Streaming Client**。

## 目录

- [快速启动](#快速启动)
- [Windows 连接](#windows-连接)
- [网页操作与运动语义](#网页操作与运动语义)
- [碰撞设置](#碰撞设置)
- [参数与诊断](#参数与诊断)
- [排障](#排障)
- [给 agent 的调用模板](#给-agent-的调用模板)
- [实现快照与迁移](#实现快照与迁移)
- [已验证范围](#已验证范围)

## 快速启动

### 1. 确认服务器环境

已验证环境：Linux、Isaac Sim 5.1、Isaac Lab、Panda、CPU 物理及 RTX GPU 渲染。Isaac Lab 的具体 API 应以目标 RBench 源码为准，换版本不能直接假定兼容。

历史可运行位置如下，**它们是现场记录，不是其他服务器的默认配置**：

| 项目 | 历史值 |
| --- | --- |
| RBench 目录 | `/share/zhuweiwen-local/projects/RBench-liquid-spill-draft-20261114` |
| Isaac Python | `/share/zhuweiwen-local/envs/rbench-isaac-native/bin/python` |
| 容器图形库目录 | `/share/zhuweiwen-local/projects/sg100-isaac-live/.graphics` |
| 示例任务 | `task 18`，内部 ID `L-EXTRACT-01` |
| 示例端口 | `8093`，实际默认端口为 `8090` |

先查看资源和文件，不要先启动第二个仿真：

```bash
nvidia-smi
ss -ltnp '( sport = :8090 or sport = :8092 or sport = :8093 )'

cd /path/to/RBench
ls rbench/remote_view.py rbench/remote_http.py rbench/remote_web.py \
   rbench/remote_control.py rbench/remote_collision.py scripts/run/remote_view.sh
```

若这些入口不存在，先看[实现快照与迁移](#实现快照与迁移)。不要只安装一个同名 `rbench` 包就假定包含此实现。

### 2. Linux 启动

将路径、GPU 和端口替换为当前机器的值。在已配置好图形环境的服务器上，通常不需要设置 `RBENCH_GRAPHICS_ROOT`。

```bash
cd /path/to/RBench
export RBENCH_ISAAC_PYTHON=/path/to/isaac-environment/bin/python

# 仅历史容器需要；应指向含 system/、nvidia/、vulkan.json、egl.json 的现有目录。
# 不要把这行复制到没有对应目录的机器上。
# export RBENCH_GRAPHICS_ROOT=/path/to/existing/.graphics

bash scripts/run/remote_view.sh \
  --task 'task 18' \
  --gpu-id 2 \
  --device cpu \
  --host 127.0.0.1 \
  --port 8093 \
  --minimal-scene \
  --fps 10 \
  --collision-profile contact
```

`--gpu-id 2` 是示例，要改为实际空闲的 GPU。`--fps 10` 是相机目标频率，默认是 20；物理频率由任务配置决定，历史任务 18 为 200 Hz。相机频率必须整除物理频率，不要为了提高画面帧率降低物理精度。

判断是否就绪：

```text
REMOTE_HTTP_READY ...     只代表 HTTP 页面已可访问
RBENCH_REMOTE_READY ...   代表任务、机器人与相机已就绪
```

首次启动可能要编译着色器，需要等待。页面打开但暂时没有画面，不代表必须重启进程。省略 `--seconds` 会持续运行；短时验证可添加 `--seconds 120`，计时从场景就绪后开始。

默认输出目录为 `outputs/remote_view/<时间戳>/`。也可指定新的空目录：

```bash
bash scripts/run/remote_view.sh --task 'task 18' --minimal-scene \
  --gpu-id 2 --port 8093 --seconds 120 --output /tmp/rbench-view-new-session
```

频繁使用时，若目标 RBench 的 `rbench/env/session.py` 支持 `RBENCH_KIT_CACHE`，可在启动前指定当前 worker 专用的持久缓存目录，减少重复着色器编译：

```bash
export RBENCH_KIT_CACHE="$HOME/.cache/rbench/isaac-remote-worker-1"
```

目录不能包含空白字符；不同并发 worker 使用不同目录。缓存不代替每次运行独立的输出目录，也不要删除其他实例正在使用的缓存。目标版本未实现这个环境变量时，不要假定设置后有效。

### 3. 历史服务器命令

以下适用于原有目录仍存在、环境仍有效且 GPU 2/端口 8093 空闲时：

```bash
cd /share/zhuweiwen-local/projects/RBench-liquid-spill-draft-20261114
export RBENCH_ISAAC_PYTHON=/share/zhuweiwen-local/envs/rbench-isaac-native/bin/python
export RBENCH_GRAPHICS_ROOT=/share/zhuweiwen-local/projects/sg100-isaac-live/.graphics
bash scripts/run/remote_view.sh --task 'task 18' --minimal-scene \
  --gpu-id 2 --port 8093 --fps 10
```

## Windows 连接

### 推荐：SSH 转发

Windows 只需 OpenSSH 客户端及 Edge/Chrome。先确认可以 SSH 登录服务器。

在 PowerShell 中建立隧道并保持窗口打开：

```powershell
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -L 127.0.0.1:8093:127.0.0.1:8093 USER@SERVER
```

在另一个 PowerShell 窗口打开：

```powershell
Start-Process 'http://127.0.0.1:8093/'
```

两边的 `127.0.0.1` 分别指 Windows 本机和 Linux 服务器。浏览器不是在直接访问服务器公网端口。

需要自动开浏览器时，将实现快照中的 `scripts/run/start_rbench_view.ps1` 放到 Windows：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\start_rbench_view.ps1 -SshHost USER@SERVER -LocalPort 8093 -RemotePort 8093
```

`-SshHost` 也可使用已配置的 SSH 别名。历史别名为 `eva12-zhuweiwen`，不保证当前仍有效。

若 Windows 的 8093 已被占用，可用本地 8094 映射服务器的 8093：

```powershell
.\start_rbench_view.ps1 -SshHost USER@SERVER -LocalPort 8094 -RemotePort 8093
```

此时浏览器打开 `http://127.0.0.1:8094/`。SSH 密码与首次主机密钥确认在 SSH 窗口完成。

### 可选：可信局域网直接访问服务器 IP

服务器启动前创建临时连接码，且不要把真实连接码写入仓库：

```bash
export RBENCH_REMOTE_TOKEN="$(openssl rand -hex 16)"
bash scripts/run/remote_view.sh --task 'task 18' --minimal-scene \
  --gpu-id 2 --host 0.0.0.0 --port 8093
```

启动终端会显示带连接码的 URL；在 Windows 浏览器访问 `http://SERVER_IP:8093/` 并输入连接码。直接 IP 使用 HTTP，服务本身未提供 HTTPS；跨网络使用 SSH 转发。非回环监听时，程序要求至少 16 个 ASCII 字符的连接码。

## 网页操作与运动语义

| 控件 | 行为 |
| --- | --- |
| J1–J7 的 − / ＋ | 按选定步长修改对应关节目标 |
| 关节滑块/角度输入 | 设置单关节绝对角度，单位为度 |
| 步长 | 0.5°、1°、5°、10° |
| 关节目标速度 | 页面可选 5°/s、15°/s、30°/s |
| 回到初始姿态 | 按限速回到本次启动姿态，不重置任务和夹爪 |
| 夹爪滑块/开合按钮 | Panda 总开口 0–80 mm，0% 闭合、100% 张开 |
| 停止全部运动 | 取消机械臂与夹爪旧目标，以实测位置保持 |

这些都是**物理关节驱动**。HTTP 线程只更新目标，Isaac 操作在仿真线程执行；不通过每帧修改机械臂或杯子位姿伪造运动。

- 没有专家轨迹或自动避障规划。关节限位取自当前 Panda 的软限位。
- 回位仍可能遇到障碍物；停止按钮不是整个物理世界的暂停键。
- 速度按仿真时间计算。实时倍率 `rtf=0.1` 时，1 秒仿真大约需要 10 秒墙钟时间。
- 页面刷新/重连会同步状态，不会自动回位或重放离线操作。
- **关闭网页或断开 SSH 不会取消服务器已收到的目标。** 断开前需要停止时，应先点击停止。
- 任务成功、失败或普通回合超时不会终止这个交互入口；液体/任务更新仍继续。
- 修改代码后，旧进程不会热更新，需要重启对应实例。

## 碰撞设置

默认使用 `--collision-profile contact`：连续碰撞检测、角运动预测、32 次位置/4 次速度求解，Panda 接触距离 2 mm、物理间距 0.5 mm；圆柱采用凸网格近似，改善薄阀座漏碰。任务 18 的驱动目标每 5 ms 更新一次。

受阻时，关节驱动目标最多偏离实测关节 2°，夹爪总开口驱动误差最多 4 mm，避免误差不断累积。它不是接触力上限，实际运动可能比目标慢。

**杯口保持开放。** 手指从杯口进入空腔是正常行为，杯壁和杯底才应阻挡。不要为了“防穿模”给整个空心杯套一个封口的整体凸包。

保留任务原有角色：任务 18 的分液漏斗、接液杯、支架仍为静态器具，样品烧杯仍可移动，阀门仍用原铰链。静态器具推不动不是碰撞失效。此版本不改变质量、摩擦、资产文件或装配关系，也不模拟玻璃破碎或完整流体反作用力。

对照诊断可使用 `--collision-profile source`；它恢复原场景碰撞参数，但保留本版控制器的限速和误差保护。不要将“球体压力测试通过”解读为所有资产、所有姿态和所有速度绝无数值穿透。

## 参数与诊断

### 常用参数

| 参数 | 作用 |
| --- | --- |
| `--task 'task 18'` | 使用当前 RBench 中对应任务 |
| `--gpu-id N` | 选择渲染 GPU；每次重新检查是否空闲 |
| `--device cpu` | 历史验证的物理设备 |
| `--port 8093` | HTTP 监听端口 |
| `--minimal-scene` | 省略可选房间、背景杂物及随机外观，保留任务器具 |
| `--workcell-only` | 只省略可选房间，保留其他背景设置 |
| `--fps 10` | 相机目标频率；必须整除物理频率 |
| `--width 640 --height 480` | 相机分辨率 |
| `--quality 80` | JPEG 质量，合法范围 1–95 |
| `--arm-speed 15` | 初始关节目标速度，合法范围 0.1–45°/s |
| `--gripper-speed 0.08` | 总开口变化速度，单位 m/s，合法范围 `(0, 0.2]` |
| `--hdr /path/to/local.hdr` | 替换缺失或未下载的 HDR |
| `--camera-position X Y Z` | 相机位置 |
| `--camera-target X Y Z` | 相机目标 |
| `--render-profile source` | 使用任务原始渲染设置 |
| `--check-config` | 仅解析并打印配置，不启动 Isaac 或 HTTP |

全部参数以当前源码 `bash scripts/run/remote_view.sh --help` 为准。不要凭文档为其他 Isaac/RBench 版本假造参数。

### 检查状态

```bash
curl --noproxy '*' -fsS http://127.0.0.1:8093/status
```

启用了连接码时加上 `-H "X-RBench-Token: $RBENCH_REMOTE_TOKEN"`。重点检查 `stale`、`sim_time_s`、`server_fps`、`rtf`、`collision_profile`、关节实测/目标和夹爪实测/目标。`arm_tracking_limited`、`gripper_tracking_limited` 表示驱动误差正在限幅，不单独证明已经发生碰撞。

HTTP 页面能返回 200，不等于画面持续更新；应同时确认 `/status` 的帧序号及仿真时间在推进。

### 日志与输出

| 文件 | 内容 |
| --- | --- |
| `resolved.yaml` | 本次生效的任务、场景和渲染配置 |
| `collision-settings.json` | contact 模式实际覆写的刚体、碰撞体和角色 |
| `session.json` | 退出时的会话摘要，含实时倍率和错误 |
| `failure.txt` | 入口异常时的 Python 栈 |

`max_arm_drift_rad` 沿用旧名称，实际表示相对启动姿态的最大关节位移，手动操作后增大是正常的；跟踪误差另见 `max_arm_tracking_error_rad`。

只读 HTTP 诊断，在 RBench 根目录执行：

```bash
"$RBENCH_ISAAC_PYTHON" scripts/run/probe_remote_view.py \
  --url http://127.0.0.1:8093 --output /tmp/rbench-http-probe-new
```

追加 `--exercise-gripper` 会实际让仿真夹爪闭合、半开、张开；被物体阻挡时诊断可能因无法达到目标而超时。不要把夹持物体时的“无法完全闭合”当作故障。

原生碰撞回归会创建独立测试场景，占用 GPU。它不是连接已有 HTTP 服务的诊断：

```bash
"$RBENCH_ISAAC_PYTHON" -m scripts.run.probe_remote_collisions \
  --gpu-id 2 --output /tmp/rbench-contact-proof-new
```

需要与启动入口相同的图形库环境；该工具要求输出目录尚不存在。普通查看不必运行此测试，也不要在资源繁忙时自动额外启动它。

### HTTP 控制接口（给 agent 集成）

读接口：`GET /status`、`GET /frame.jpg`、`GET /stream`。写接口：`POST /arm`、`POST /gripper`、`POST /stop`。POST 使用 JSON、`Content-Type: application/json`、`X-RBench-Control: 1`；启用连接码时还需要 `X-RBench-Token`。

以下 POST 会真实驱动仿真；关节索引 **0–6** 对应 J1–J7：

```json
{"action":"jog","joint":0,"delta_deg":1}
{"action":"set","joint":0,"angle_deg":0}
{"action":"speed","speed_deg_s":5}
{"action":"home"}
```

以上是分别发送到 `/arm` 的四种请求，不能合并成一个多字段请求。`/gripper` 使用 `{"width_m":0.04}`；`/stop` 使用 `{}`。停止完成前应等待对应的应用序号确认，再提交后续动作。不要在断线重试时自动重复累加 `jog`。

### 退出

先按需要停止机器人目标，再在 Linux 启动终端 Ctrl+C，等待保存 `session.json` 并关闭本次实例。Windows 隧道窗口 Ctrl+C 关闭隧道。只关闭网页不等于关闭仿真。不要用 `pkill python`、`killall` 或杀端口的方式清理其他人的仿真。

## 排障

| 现象 | 优先检查/处理 |
| --- | --- |
| 网页能打开，没有画面 | 等待 `RBENCH_REMOTE_READY`；检查 `/status`、启动日志、GPU、`failure.txt` |
| 停留在旧画面，按钮不可用 | 检查帧序号是否增长；孤立的 HTTP 子进程可能还监听，但 Isaac 已退出 |
| Windows 无法连接 | 先在 Linux 用 curl 验证，再检查 SSH、本地端口和转发映射 |
| `Address already in use` | 确认占用者，选择新端口；同时修改 Windows RemotePort |
| SSH 报额外的转发失败 | SSH 别名可能带有旧 `RemoteForward`；使用无额外转发的别名。不要加 `ClearAllForwardings=yes`，它也会清除本次 `-L` |
| 缺少房间/背景 MDL | 尝试 `--minimal-scene`；只缺房间时可用 `--workcell-only` |
| 文件存在仍报 USD 无法加载 | 看是否为 Git LFS 指针，是否有缺失的嵌套引用；`--check-config` 不等于完整资产依赖验证 |
| 缺少 HDR | 提供已安装的真实 HDR 文件；最小模式只在本地 fallback 存在时自动使用它 |
| Vulkan/EGL/驱动报错 | 确认环境原本能运行 Isaac；历史容器才使用指定 `.graphics` 库，不要直接重装驱动 |
| 低 FPS、动作很慢 | 检查 GPU 并发、显存与 `rtf`；选空闲 GPU，降低相机请求频率/分辨率，保留物理步长 |
| 杯壁仍疑似穿透 | 确认旧进程已重启、`collision_profile=contact`；区分开放杯口、简化碰撞网格与实际穿壁 |
| 漏斗/接液杯推不动 | 当前任务把它们设成静态，不要擅自改为动态或拆掉铰链 |
| 修改文件后行为没变 | 确认运行目录、实际导入路径、解释器和进程启动时间，然后只重启对应实例 |

历史资产限制：2026-11-15 的现场缺少 LabUtopia 房间、部分背景/USD/MDL 和默认 HDR；任务 8 还缺少必需饮水机资产，因此没有通过任务 8 完整原生画面验收。这是当时的环境记录，后续 agent 应重新检查，不要永远沿用“缺失”的结论。

## 给 agent 的调用模板

将下面整段复制给 agent，替换已知信息；未知项让 agent 先从本机现有环境查找。

```text
请按 isaac-sim-remote-playbook/README.md 帮我启动 Isaac Sim/RBench 远程观察与手动控制。

目标：在 Windows 浏览器看到服务器的实时任务画面，手动控制 Panda 7 个关节和夹爪；
不运行专家轨迹。默认使用 contact 碰撞设置，保持资产原有静态/动态角色与装配关系。

已知信息：
- RBench 根目录：<填写或请先查找>
- Isaac Python：<填写或请先查找>
- SSH 主机/别名：<填写；不要索要或记录 SSH 密码>
- 任务：task 18
- GPU：先检查空闲情况，不固定为历史编号
- 端口：先检查，示例 8093
- 图形库：优先沿用已能运行 Isaac 的环境

执行要求：
1. 阅读运行目录的 AGENTS.md，检查 Git/进程/GPU/端口与现有入口文件。
2. 如果已有可用服务，先检查状态；不要擅自重启或结束其他实例。
3. 如果入口缺失，先检查本仓库 reference 中的快照与目标 RBench API 的兼容性。
   只合入远程模块/启动器所需内容，不覆盖正在进行的液体修复、任务配置或资产。
4. 在 RBench 根目录启动；资产不齐时用 --minimal-scene，必需任务资产缺失要明确说明。
5. 等待 RBENCH_REMOTE_READY，用只读 /status 与帧序号确认真实更新。
   不要为诊断而自动运行专家、夹爪动作或另一个原生碰撞测试场景。
6. 给我可复制的 Windows SSH 转发命令和浏览器地址，说明需保持哪个终端开启。
7. 报告 PID、GPU、端口、日志/输出目录、实测 FPS/RTF 与关闭方式。
8. 未在 Windows 实测时明确标为“服务器链路已验证，Windows 待验证”。
9. 此请求不包含提交到原 RBench PR、推送原分支或修改任务资产的授权。
```

需要 agent 只排障时，把第一句改为“请诊断现有远程服务，先不要重启或驱动机器人”，并附上 URL、PID 或日志路径。

## 实现快照与迁移

快照位于 [reference/remote-control-source-2026-11-15.zip](../reference/remote-control-source-2026-11-15.zip)，校验值和来源见 [reference/manifest.json](../reference/manifest.json)。它保留 15 个功能源码、启动器、文档和测试文件，不含完整 RBench、Isaac 安装、资产或凭据。

主要模块：

| 文件 | 责任 |
| --- | --- |
| `rbench/remote_view.py` | 持续任务循环、相机采集、主线程物理驱动 |
| `rbench/remote_http.py` | 独立 HTTP/JPEG 进程、鉴权与有界命令交换 |
| `rbench/remote_web.py` | 自包含网页，无额外前端构建依赖 |
| `rbench/remote_control.py` | 七关节 mailbox、限速、停止确认与误差限制 |
| `rbench/remote_collision.py` | 场景实例的接触设置，不修改源资产 |
| `scripts/run/remote_view.sh` | Linux 环境与启动入口 |
| `scripts/run/start_rbench_view.ps1` | Windows 隧道及自动打开浏览器 |
| `scripts/run/probe_remote_view.py` | HTTP 诊断 |
| `scripts/run/probe_remote_collisions.py` | 独立原生接触回归 |

迁移流程：

1. 将压缩包解到临时目录，对照目标 RBench 已有实现和 API，确认不是旧版本覆盖新版本。
2. 首先比较 `resolve_episode`、`RealtimeEnvironment.prepare`、`SimulationSession.launch`、`world`/`robot`/`SceneManager` 接口。
3. 将需要的远程模块与启动器合入目标 RBench。已有同名文件时先 diff；不要覆盖核心任务、`runtime/environment.py` 或资产。
4. 用目标 Isaac Python 执行 `--help`、`--check-config` 和相关单元测试，再启动短时最小场景。
5. 使用最新任务资产重新做接触检查，不把 2026-11-15 的快照测试结果当成新环境验收。

架构为：浏览器 ⇄ SSH/HTTP ⇄ CPU HTTP/JPEG 进程 ⇄ 有界目标/图像队列 ⇄ Isaac 主线程 ⇄ RTX 相机与关节驱动。图像待处理队列容量为 1，慢接收端跳过旧图像；图像刷新与任务物理循环分离。未来迁移到 WebRTC 时，可以保留物理控制主线程与命令交换层，单独替换图像传输，但需要另做兼容性与网络验收。

此独立仓库不更新原 RBench 的 PR。快照是本地实现的保存，不表示已经合并到上游。

## 已验证范围

2026-11-15 本地任务 18 验证结果：

- 48 项远程控制/液体回归/USD 检查通过；Ruff 检查通过。
- 11 项原生接触检查通过，包含双侧杯壁、开放杯口/底部、真实 Panda 夹持及受阻停止。
- 接触中最大报告瞬态重叠约 0.196 mm；受阻停止后最大关节漂移约 0.076°。
- Linux Chromium 完成 7 关节正反向点动、角度输入、滑块、回位、停止、恢复、刷新重连和移动布局检查。
- 历史空闲条件下约 7 FPS、RTF 0.35；后续 GPU 高并发时约 0.81 FPS、RTF 0.079。它们是不同运行条件下的观察，不是性能保证。
- Windows 实际网络和 PowerShell 在该轮未完成实机验收；所有速度均为仿真时间语义。

详细历史记录包含在快照的 `docs/REMOTE_*VALIDATION.md`。有关 CCD 与圆柱碰撞的参考：

- [Isaac Sim 5.1 物理基础](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/physics/simulation_fundamentals.html)
- [NVIDIA 连续碰撞检测](https://docs.omniverse.nvidia.com/kit/docs/omni_physics/107.2/dev_guide/rigid_bodies_articulations/rigid_bodies.html#configure-continuous-collision-detection-on-a-rigid-body)

维护时分别记录“已实现”“已在目标环境验证”和“待验证”，不要把启动页面成功等同于碰撞、网络或任务完成验收。
