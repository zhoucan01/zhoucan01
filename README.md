# Hi, I'm zhoucan01 👋

**周灿** · 武汉工程大学在读 · RoboMaster「鹦鹉螺 Nautilus」战队 · 哨兵 / 电控方向

> 嵌入式软件方向：MCU 固件（STM32 / ESP32 + FreeRTOS）、电机与运动控制、
> 整机产品固件（LVGL / BLE / Wi-Fi / OTA）。也做过哨兵机器人的上位机导航与决策模块。
>
> 求职方向：**嵌入式软件（运动控制 / 整机固件 / 车载）**

![C](https://img.shields.io/badge/-C-00599C?logo=c)
![STM32](https://img.shields.io/badge/-STM32-03234B?logo=stmicroelectronics)
![ESP32](https://img.shields.io/badge/-ESP32-E7352C?logo=espressif)
![FreeRTOS](https://img.shields.io/badge/-FreeRTOS-green)
![LVGL](https://img.shields.io/badge/-LVGL-purple)
![CMake](https://img.shields.io/badge/-CMake%2FNinja-064F8C?logo=cmake)
![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)

---

## 🛠️ 技能栈

| 方向 | 内容 |
| --- | --- |
| **嵌入式 MCU 固件** | STM32F1/F3/F4（HAL / FreeRTOS）、ESP32-S3（ESP-IDF）；电机 / 步进 / 泵 / 舵机控制；温度 / 电压 / 电流采样；CAN / USART / SPI / I2C / Modbus / 裁判系统协议 |
| **运动控制** | 串级 PID、前馈补偿、卡尔曼滤波、EKF / ESKF 位姿估计、运动学正逆解、动态功率分配 |
| **产品化固件** | LVGL 触屏 UI、Wi-Fi / BLE、MQTT / HTTP / NTP、双分区 OTA 升级与失败回滚、产品级故障 / 预约 / 自清洁状态机 |
| **构建与工程化** | CMake / Ninja 构建嵌入式工程、Git、GitHub Actions；有写设计与调试文档的习惯 |
| **上位机（集成经验）** | ROS 2 Humble、Navigation2、BehaviorTree.CPP、点云定位（Point-LIO / Livox）、Gazebo 仿真 |

---

## 📌 项目

### 1. [zhidou_stm32](https://github.com/zhoucan01/zhidou_stm32) — 豆腐机控制板固件（STM32F103C8T6）
**独立开发的产品固件**：双步进电机（微步进正弦波）、多路泵 / 舵机控制、WS2812（SPI + DMA）、
TMUX1308 扩展 IO、温度 / 电压 / 电流采样、编码器测速、CRC16 通信协议。
配套 1800+ 行从零技术文档（时钟 / GPIO / TIM / ADC / SPI / USART / DMA / 中断 / 任务调度逐项讲解）。

### 2. [zhidou_esp32](https://github.com/zhoucan01/zhidou_esp32) — 豆腐机智能主控（ESP32-S3）
与 STM32 控制板组成**双 MCU 系统**：LVGL 触屏 UI + 制豆腐 / 豆浆工艺自动化 + 预约 / 故障处理状态机，
Wi-Fi / BLE / MQTT / HTTP / NTP 联网能力，以及**双分区 OTA 升级 + 自检回滚**。

### 3. [wireless_power](https://github.com/zhoucan01/wireless_power) — STM32F334 超级电容 / 无线充电切换控制
**独立开发**：HRTIM 高精度 PWM + 双通道 MOS 无缝切换（死区处理、软启动、PID 重初始化），
ADC 采样 + 滑动窗滤波，带核心函数设计文档。

### 4. [ros_ws](https://github.com/zhoucan01/ros_ws) — 哨兵上位机：导航与决策

哨兵机器人上位机链路：点云定位 → Navigation2（隧道场景代价层配置）→ 行为树决策，仿真与真机同构运行。

**我负责的部分：**

- **`sentry_bt` — 行为树决策节点（独立实现）**，包含四个节点：
  - **订阅话题填充黑板**：把感知与裁判系统数据写入行为树黑板，供后续节点读取
  - **追击节点**：根据敌方位置决策追击目标
  - **哨兵姿态切换打分节点**：按多个条件为不同姿态打分并择优切换
  - **发布目标点节点**：把决策结果下发给导航模块
- **`algo_master` — 通信模块改造**：把原来的单包收发改为**多包收发**，
  高帧率消息走快通道、低帧率消息合并发送，在保证高频消息实时性的同时降低总线占用
- **导航与决策方案设计**：提出实现思路与参数方案，完成集成与实机调试

### 5. [sentry_cmake_version](https://github.com/zhoucan01/sentry_cmake_version) — 哨兵电控固件构建系统重构
把战队原有的 Keil MDK 工程迁移到 **CMake + Ninja（GCC 工具链）**，让代码可复现、可维护。
我熟悉 CMake / Ninja 构建嵌入式工程的工作流。

---

## 🏆 经历与成绩

- 武汉工程大学「鹦鹉螺 Nautilus」RoboMaster 战队
  - 2025 赛季：**哨兵负责人**
  - 2026 赛季：**副队长**
- RoboMaster 超级对抗赛 2025：**全国一等奖（哨兵组，单项全国第六）**
- RoboMaster 联盟赛：2025 亚军 · 2026 冠军

## 📮 联系我

- 邮箱：3068395661@qq.com
