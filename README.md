<!--
使用方法：
1. 把本文件内容整体替换 zhoucan01/zhoucan01 仓库里的 README.md（在 GitHub 网页上直接编辑即可）
2. 把【】里的占位内容替换成真实信息
3. 不要放 GitHub 统计图卡片（你当前公开贡献较少，图会很难看）
-->

# Hi, I'm zhoucan01 👋

**【中文名】 · 【学校】在读 · RoboMaster【战队名】战队 · 哨兵/电控 方向**

> RoboMaster 哨兵机器人开发者，上下位机通吃：ROS 2 导航/决策（上位机）+ STM32 电控（下位机）。
> 正在求职【嵌入式软件 / 机器人软件 / 自动驾驶软件】方向。

![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![C++](https://img.shields.io/badge/-C%2B%2B-00599C?logo=cplusplus)
![STM32](https://img.shields.io/badge/-STM32-03234B?logo=stmicroelectronics)
![CMake](https://img.shields.io/badge/-CMake%2FNinja-064F8C?logo=cmake)
![Navigation2](https://img.shields.io/badge/-Navigation2-green)
![BehaviorTree](https://img.shields.io/badge/-BehaviorTree.CPP-yellow)
![Gazebo](https://img.shields.io/badge/-Gazebo-orange)

---

## 🛠️ 技能栈

| 方向 | 内容 |
| --- | --- |
| **机器人导航（上位机）** | ROS 2 Humble、Navigation2、Costmap 插件开发、BehaviorTree.CPP、点云 SLAM/定位（Point-LIO 系、Livox）、Gazebo 仿真（rmoss） |
| **嵌入式（下位机）** | STM32F4/F3（HAL / FreeRTOS）、CAN / RoboMaster 裁判系统协议、云台/底盘控制、超级电容/无线充电控制、Keil → CMake+Ninja 工具链重构 |
| **工程化** | Git 分支管理、GitHub CI（colcon / pre-commit / docker）、文档驱动调试（每个项目带 README / 设计文档） |

## 📌 精选项目

### 1. [ros_ws](https://github.com/zhoucan01/ros_ws) — 哨兵 ROS 2 导航 + 决策工作区
RoboMaster 哨兵上位机全链路：**点云定位 → NAV2（自研隧道代价层插件）→ 行为树决策**，Gazebo 仿真与真机同构运行。
自研 `sentry_bt`（行为树决策节点，含分层设计文档）、`algo_master`（决策主节点）、`pb_nav2_plugins` 自定义代价层。
→ 演示视频：🎬【放 B 站链接 / 仓库内 demo.mp4】

### 2. [sentry_cmake_version](https://github.com/zhoucan01/sentry_cmake_version) — STM32 电控固件 Keil→CMake 重构
把 Keil MDK 大型工程完整迁移到 **CMake + Ninja（GCC / Clang 双工具链）**：EKF 姿态估计、麦克纳姆/全向底盘、云台随动、裁判系统、Nautilus Vision 通信等。
→ 代表"把别人留下的工程废墟重构到能 CI"的能力。

### 3. [wireless_power](https://github.com/zhoucan01/wireless_power) — STM32F334 超级电容 / 无线充电切换控制
HRTIM 高精度 PWM + 双通道 MOS 无缝切换（死区处理、软启动、PID 重初始化），带设计文档（`README_switch_change.md`）。

### 4. [mqtt_demo](https://github.com/zhoucan01/mqtt_demo) — Windows 下从零构建 Paho MQTT C++ 示例
MinGW-w64 + CMake 从源码构建 Eclipse Paho（C/C++），跑通 pub/sub 与 Python broker（amqtt）联调。

## 🏆 经历与成绩

- 【学校 · 战队 · 赛季】——【你的角色，如：哨兵导航负责人 / 电控负责人】
- 【成绩：分区赛 / 国赛名次】
- 【其他：技术栈迁移、带队、开源等】

## 📮 联系我

- 邮箱：【3068395661@qq.com】
- 【B 站 / 知乎 / 博客（可选）】

---

*保持更新中：赛季代码沉淀见上方仓库，欢迎 Star / 交流。*
