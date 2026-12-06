# Airdrop PX4 v1.18 定制补丁清单

本文档记录 `Yan-Yiyang/PX4-Autopilot` 仓库 `airdrop/v1.18` 分支相对官方 `upstream/release/1.18` 基线的全部 cherry-pick 补丁、冲突适配说明、暂缓/跟踪条目以及后续上游版本升级流程。

## 1. 基线与分支约定

- **上游仓库（`upstream`）**：`https://github.com/PX4/PX4-Autopilot.git`（已禁用推送：`git remote set-url --push upstream DISABLED`）
- **Fork 仓库（`origin`）**：`https://github.com/Yan-Yiyang/PX4-Autopilot.git`
- **基线分支 / 提交**：`upstream/release/1.18` @ `226db56fe4`（领先 `v1.18.0` 标签 7 个官方回移提交）
- **定制分支**：`airdrop/v1.18`（仅存放逐条 `git cherry-pick -x` 的独立提交与本清单，禁止 squash）
- **镜像约束**：`main` 与 `release/1.18` 保持与 `upstream` 严格 fast-forward 一致，不合入自定义提交。

### 基线已包含的关键修复（无需 cherry-pick）

相对 `v1.17.0` 升级至 `release/1.18`（`226db56fe4`）自动获得以下修复：

- **`TIMESYNC` 目标寻址修复**：`src/modules/mavlink/mavlink_timesync.cpp` 正确填充 `target_system` 与 `target_component`，消除 `v1.17.0` 返回未初始化 `0xff 0xff` 导致 MAVSDK 丢弃响应的问题。
- **`#27873` / `#29591`（`fe1bd3e03a`）**：修复仿真 `GstCameraSystem` 内存无界增长（因已回移至 `release/1.18`，cherry-pick 为空并跳过）。
- **`#28105` / `#30034`（`838d4d7f7b`）**：支持 `MAV_CMD_DO_SET_MISSION_CURRENT`（`release/1.18` 领先 `v1.18.0`）。
- **`#28877` / `#30183`（`226db56fe4`）**：修复 `gz_bridge` Gazebo 磁力计坐标系与单位（`release/1.18` 领先 `v1.18.0`）。**注意**：使用该基线进行 Gazebo 仿真时，不得再加载旧版磁力计兼容插件 `airdrop::MagnetometerCompat`，避免二次补偿。
- 其他已包含回移：`#26537`（RTL 初始油门）、`#29586`（Cube Orange+ USB 拔出 Hardfault 与共享 `dataman_request`）、`#29641`（Mission 解锁跳过 Home 高度 / Gripper 初始化 / EKF2 侧滑方差 / 手动 origin）、`#29645`（UDP 重连端口恢复）、`#29529`（InvenSense 20-bit IMU FIFO 缩放）、`#27606`（`mavlink start` 信号量重复初始化）、`#28743`（固定翼 Offboard 位置设定点）、`#27013`（多 EKF 切换高度尖峰）、`#28332`（`cuav/fmu-v6x` 固定翼模块配置）、`#29975`（Navigator Return）、`#29913`（GNSS Home 校验）。

## 2. 已合入补丁清单（共 15 个提交 / 13 个 PR）

所有补丁均通过 `git cherry-pick -x` 从 `upstream/main` 移植，保留原始 `(cherry picked from commit <sha>)` 追溯行。当未来上游 `release/1.18`（如 `v1.18.1`）或 `v1.19.0` 已包含等价提交时，对应条目自动淘汰。

| 序号 | 上游 PR | 上游 `main` SHA | `airdrop/v1.18` SHA | 改动文件 | 冲突状态 | 修复摘要 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `#28888` | `7e602f45980e` | `b0bf7cc041` | `src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.cpp` | 无冲突 | 根据 `z_reset_counter` 处理高度阶跃，复位 TECS 高度参考模型 |
| 2 | `#29011` | `2395526999bf` | `2402e26029` | `src/modules/fw_att_control/{CMakeLists.txt,FixedwingAttitudeControl.{cpp,hpp}}` | 无冲突 | 协调转弯计算改用真空速（TAS） |
| 3 | `#29313` | `878877ad0221` | `b3565e7baa` | `src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.cpp` | 无冲突 | 向 TECS 透传 `enforce_low_height_condition` 与 `disable_underspeed_protection` |
| 4 | `#29090` | `93dee7cf5649` | `a52b3047b9` | `src/modules/fw_rate_control/FixedwingRateControl.cpp` | 无冲突 | 手动模式禁用舵面空速缩放 |
| 5 | `#29567` | `dca9883dafdc` | `7981cbde07` | `src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.cpp` | 无冲突 | 航迹角到航向角映射改用真空速（TAS） |
| 6 | `#29525` (1/3) | `31a13c3e9076` | `35f8925ab9` | `src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.{cpp,hpp}` | 无冲突 | TECS 恢复控制时以当前空速初始化斜率限制状态 |
| 7 | `#29525` (2/3) | `67cd1e9ad247` | `2213553c5d` | `src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.cpp` | 无冲突 | 最小空速高于最大空速时优先保障失速保护下界 |
| 8 | `#29525` (3/3) | `8ef87cfe4c98` | `81ef4c5e44` | `src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.cpp` | 无冲突 | 简化 `adapt_airspeed_setpoint` 限幅与斜率限制逻辑 |
| 9 | `#29842` | `f1dae4865ce1` | `5ab7795253` | `src/modules/fw_rate_control/FixedwingRateControl.cpp` | 无冲突 | 着陆后禁用舵面偏转空速缩放 |
| 10 | `#29952` | `d090301e4804` | `201af45a12` | `src/modules/fw_mode_manager/FixedWingModeManager.cpp` | 无冲突 | 降落拉平翼尖防触地保护改用 `terrain_alt` |
| 11 | `#30080` | `c6c766115758` | `1d5ba9f027` | `src/modules/mavlink/mavlink_receiver.cpp` | 无冲突 | 心跳更新 `telemetry_status` 补充 `_tstatus_mutex` 加锁 |
| 12 | `#30103` | `3b9c99fff407` | `7e7829e646` | `src/modules/fw_mode_manager/FixedWingModeManager.{cpp,hpp}` | 最小适配 | 发射爬升率斜坡期间保持全油门 |
| 13 | `#29078` | `f41ad4397e40` | `e2b3660259` | `src/modules/ekf2/{EKF/{ekf.h,ekf_helper.cpp,position_fusion.cpp},test/test_EKF_height_fusion.cpp}`、`src/modules/fw_lateral_longitudinal_control/FwLateralLongitudinalControl.{cpp,hpp}`、`src/modules/vtol_att_control/vtol_type.{cpp,h}` | 最小适配 | EKF2 首次获取 origin 高度时修正高度重置上报，并同步 TECS/VTOL 参考高度（依赖 `#29052`） |
| 14 | `#29883` | `96e2f636609b` | `72f8fc9afa` | `src/modules/uxrce_dds_client/dds_topics.h.em` | 最小适配 | 重置时仅退订自身持有的 uORB 句柄，避免误释放共享 fd 表句柄 |
| 15 | `#29052` | `9dd448d7af27` | `d7717053ab` | `src/modules/ekf2/{EKF/ekf_helper.cpp,test/test_EKF_height_fusion.cpp}` | 无冲突 | 修正 origin 高度变化时 `delta_z` 符号，并停止上报无关地形重置（`#29078` 前置依赖；未来重放时应排在 `#29078` 之前） |

### 冲突最小适配说明

1. **`#30103`（`7e7829e646`）**：`FixedWingModeManager.hpp` 邻近上下文存在 `main` 分支独有声明（`publishTakeoffStatus` / `terminateForParachuteLanding`）。仅合入本 PR 所需的 `getLaunchThrottleMin() const;` 声明与注释，未引入无关接口。
2. **`#29078`（`e2b3660259`）**：EKF2、`FwLateralLongitudinalControl` 与 `vtol_type` 的全部逻辑块均自动合并；`FlightTaskAutoFollowTarget.cpp` 中仅涉及 `main` 独有代码块的注释改动，保留 `release/1.18` 原版本；`test_vtol_quadchute.cpp` 在 `release/1.18` 中不存在，予以移除。
3. **`#29883`（`72f8fc9afa`）**：`release/1.18` 的 `SendTopicsSubs::init(...)` 保留额外参数 `uxrStreamId best_effort_in_stream_id`。在其上方保留 `#29883` 新增的 `SendTopicsSubs()` 构造函数（将 `fds` 初始化为 `ORB_SUB_INVALID`），并维持 `release/1.18` 原 `init(...)` 函数签名与实现一致。

## 3. 暂缓、跟踪与排除条目

### 已合入上游 `main` 但暂缓（避免破坏纯上游 cherry-pick 基线）

- **TECS 三联包（`#29009` `b4134d75f205` → `#26859` `fe0662edb1e7` → `#29429` `f010eb1e9d5b`）**：`release/1.18` 与 `#29009` 之间 `src/lib/tecs/` 存在 22 个中间重构提交（输入结构体 API 重构 `d52ff17430`、绝对俯仰角重构 `88cf23685e`、`TECSTest` 重写 `b6cad3e151` 等），直接 cherry-pick 冲突严重。待升级至包含上述重构的上游版本（如 `v1.19.0`）时自然吸收。
- **SiK 低带宽数传流控（`#28714` `14586c2d91`）**：因 `main` 中间 MAVLink 重构在 `mavlink_ftp.{cpp,h}`、`mavlink_log_handler.h`、`mavlink_main.{cpp,h}` 5 个文件产生冲突；高带宽数传链路（如 HM30）无此瓶颈，暂缓至后续版本。

### 持续跟踪（上游仍为 Open，暂不合入稳定分支）

待上游评审合并后按需评估追加：

- `#29348`：低于下滑道时跟踪下滑道
- `#30171`：TECS STE 误差滤波忽略 `NaN`
- `#30148`：同高度新航点重启高度 FOH
- `#30079`：`MavlinkMissionManager` 传输锁按实例隔离
- `#30084`：`Mavlink::_streams` 跨线程加锁重构
- `#29650`：无空速计防空中误判着陆
- `#30078`：ULog 流指针线程安全
- `#28527`：围栏检查计入盘旋半径

### 明确排除

- **`#29775`**：破坏性俯仰前馈改动，需重调所有机型俯仰增益。
- **`#29355`**：上游已关闭未合入。
- **`#26032`**：大型 SIH CI 特性包，不作为独立修复回移。

## 4. 后续上游升级流程

当上游发布新补丁版本（如 `v1.18.1`）或更新 `release/1.18` 时：

```bash
# 1. 拉取上游最新分支与标签
git fetch upstream --tags

# 2. 更新只读镜像分支（仅 fast-forward）
git checkout release/1.18
git merge --ff-only upstream/release/1.18
git push origin release/1.18 --tags

# 3. 对比已淘汰(-)与仍需保留(+)的补丁
#    注：有最小冲突适配的提交（#30103 / #29078 / #29883）需人工对照上游提交记录确认是否已回移
git cherry -v upstream/v1.18.1 airdrop/v1.18

# 4. 小版本重建分支并按顺序重放仍需保留的提交
git checkout -B airdrop/v1.18 upstream/v1.18.1
git cherry-pick -x <remaining-upstream-sha-1> <remaining-upstream-sha-2> ...

# 5. 更新 AIRDROP_PATCHSET.md、同步子模块并完成 SITL/单元测试验证
git submodule sync --recursive
git submodule update --init --recursive

# 6. 推送并打 annotated tag
git push --force-with-lease origin airdrop/v1.18
git tag -a v1.18.1-airdrop.1 -m "PX4 v1.18.1 + Airdrop 固定翼修复补丁集"
git push origin v1.18.1-airdrop.1
```

跨主/次版本升级（如 `v1.19.0`）时，新建 `airdrop/v1.19` 分支，保留 `airdrop/v1.18` 作为只读历史。

## 5. 实机部署前注意事项

- `v1.18` 手动 RC 接管逻辑已改为按**打杆速率**触发，试飞前需在地面站复核接管阈值参数。
- 实机升级前使用 `Tools/migrate_param_file.py` 迁移旧 `.params` 参数文件，并在地面完成舵面方向、空速计、拉平保护、起飞油门与遥控接管全检。
- 若板型涉及 `#30019`（`SENS_EN_THERMAL=1` 且无传感器 ID 异常加热）或同时启用 MAVLink 签名与转发（`#29987`），需在地面预先核验。
