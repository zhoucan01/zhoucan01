# Hi, I'm zhoucan01 👋

**周灿** · 武汉工程大学在读 · RoboMaster「鹦鹉螺 Nautilus」战队 · 哨兵 / 电控方向

> RoboMaster 哨兵机器人开发者：ROS 2 导航 / 决策（上位机）+ STM32 电控（下位机），
> 也独立做过带 LVGL 触屏 / Wi-Fi / OTA 的完整物联网设备固件（双 MCU 架构）。
> 求职方向：嵌入式软件 / 机器人软件 / 自动驾驶软件。

![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![C++](https://img.shields.io/badge/-C%2B%2B-00599C?logo=cplusplus)
![STM32](https://img.shields.io/badge/-STM32-03234B?logo=stmicroelectronics)
![ESP32](https://img.shields.io/badge/-ESP32-E7352C?logo=espressif)
![CMake](https://img.shields.io/badge/-CMake%2FNinja-064F8C?logo=cmake)
![Navigation2](https://img.shields.io/badge/-Navigation2-green)
![BehaviorTree](https://img.shields.io/badge/-BehaviorTree.CPP-yellow)
![LVGL](https://img.shields.io/badge/-LVGL-purple)

---

## 🛠️ 技能栈

| 方向 | 内容 |
| --- | --- |
| **机器人导航（上位机）** | ROS 2 Humble、Navigation2、Costmap 插件开发、BehaviorTree.CPP、点云 SLAM / 定位（Point-LIO 系、Livox）、Gazebo 仿真（rmoss） |
| **嵌入式（MCU 固件）** | STM32F1/F3/F4（HAL / FreeRTOS）、ESP32-S3（ESP-IDF）、电机/舵机/泵类控制、传感器采样、CAN / USART / Modbus / 裁判系统协议、Keil → CMake+Ninja 重构 |
| **物联网与产品化** | LVGL 触屏 UI、Wi-Fi / BLE、MQTT / HTTP / NTP、**双分区 OTA 升级与失败回滚**、产品级故障/预约/自清洁等状态机流程 |
| **工程化** | Git 分支管理、GitHub Actions 工作流、CMake/Ninja 构建脚本、文档化调试习惯（每个项目带 README / 设计文档，含万字入门文档） |

## 📌 项目

### 1. [ros_ws](https://github.com/zhoucan01/ros_ws) — 哨兵 ROS 2 导航 + 决策工作区
RoboMaster 哨兵上位机全链路：**点云定位 → NAV2（自研隧道代价层插件）→ 行为树决策**，Gazebo 仿真与真机同构运行。
自研 `sentry_bt`（行为树决策节点，含分层设计文档）、`algo_master`（决策主节点）、`pb_nav2_plugins` 自定义代价层。
→ 演示视频：🎬【放 B 站链接 / 仓库内 demo.mp4】

### 2. [sentry_cmake_version](https://github.com/zhoucan01/sentry_cmake_version) — STM32 电控固件 Keil→CMake 重构
把 Keil MDK 大型工程完整迁移到 **CMake + Ninja（GCC / Clang 双工具链）**：EKF 姿态估计、麦克纳姆 / 全向底盘、云台随动、裁判系统、Nautilus Vision 通信等。
→ 体现"把历史 Keil 工程迁移到现代 CMake 构建、让代码可复现可维护"的工程能力。

### 3. [zhidou_stm32](https://github.com/zhoucan01/zhidou_stm32) — 豆腐机控制板固件（STM32F103C8T6）
真实产品固件：双步进电机（微步进正弦波）、多路泵 / 舵机控制、WS2812（SPI+DMA）、TMUX1308 扩展 IO、温度 / 电压 / 电流采样、编码器测速、通信协议（CRC16）。
配套 **1800+ 行从零技术文档**（时钟 / GPIO / TIM / ADC / SPI / USART / DMA / 中断 / 任务调度逐项讲解）。

### 4. [zhidou_esp32](https://github.com/zhoucan01/zhidou_esp32) — 豆腐机智能主控（ESP32-S3）
与 STM32 控制板组成双 MCU 系统：**LVGL 触屏 UI + 制豆腐 / 豆浆工艺自动化 + 预约 / 故障处理状态机**，
Wi-Fi / BLE / MQTT / HTTP / NTP 联网能力，以及 **双分区 OTA 升级 + 自检回滚**（含 300+ 行 OTA 设计 / 测试 / 排障文档）。

### 5. [wireless_power](https://github.com/zhoucan01/wireless_power) — STM32F334 超级电容 / 无线充电切换控制
HRTIM 高精度 PWM + 双通道 MOS 无缝切换（死区处理、软启动、PID 重初始化），带核心函数设计文档。

## 🏆 经历与成绩

- 武汉工程大学「鹦鹉螺 Nautilus」RoboMaster 战队，2025 / 2026 赛季
  - 2025 赛季：哨兵负责人
  - 2026 赛季：副队长
- RoboMaster 联盟赛：2025 亚军 · 2026 冠军
- RoboMaster 超级对抗赛：连续两年进入国赛，2025 赛季哨兵单项全国第六

## 📮 联系我

- 邮箱：3068395661@qq.com

---

*赛季代码与嵌入式实践持续沉淀中，欢迎 Star / 交流。*
*赛季代码持续沉淀中，欢迎 Star / 交流。*
