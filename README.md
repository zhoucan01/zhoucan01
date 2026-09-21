# Hi, I'm zhoucan01 👋

**周灿** · 武汉工程大学在读 · RoboMaster「鹦鹉螺 Nautilus」战队 · 哨兵 / 电控方向

> 嵌入式软件方向：MCU 固件（STM32 / ESP32 + FreeRTOS）、电机与运动控制、
> 整机产品固件（LVGL / BLE / Wi-Fi / OTA）。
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

## 📌 主力项目

### [sentry](https://github.com/zhoucan01/sentry) — 哨兵机器人下位机电控固件

三块 **STM32F407** 通过 **CAN 总线**协同：大 Yaw 决策云台 · 舵轮底盘 · 小云台射击（Keil MDK 工程）。

**舵轮底盘 —— 2ms 周期的六步控制流水线：**

```
坐标系旋转    → 逆运动学分解 → 舵角解算       → 速度合成     → PID 级联      → 功率限制
云台系→底盘系   vx/vy/ω→四轮   atan2+劣弧优化   方向+cos衰减   位置→速度→电流  超电自适应
```

**里程计观测器 `Odometer.c`（独立设计实现）** —— 线性卡尔曼滤波，参考 Batch-LIWO 论文：

- 状态 x = [v_x, v_y, ω]ᵀ，观测量为四轮编码器轮速
- **通过 RMS 残差在线识别打滑轮，按 R_ii = r_base + k · loss_i 自适应调整观测噪声权重**
- 输出稳定里程计，供激光 SLAM 做定位融合

**整车电控：** FreeRTOS 多任务（1ms 控制周期）、整车状态机、裁判系统串口协议（CRC16 校验）、
超级电容管理、通信离线心跳检测。

> 另有 [`sentry_cmake_version`](https://github.com/zhoucan01/sentry_cmake_version)：
> 把该工程从 Keil MDK 迁移到 CMake + Ninja（GCC 工具链），使代码可复现、可维护。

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

## 📌 其他项目

### 1. 豆腐机双 MCU 控制固件 — [zhidou_stm32](https://github.com/zhoucan01/zhidou_stm32) · [zhidou_esp32](https://github.com/zhoucan01/zhidou_esp32)

商用产品的双 MCU 架构固件（我在实习期间负责）。

- **STM32F103C8T6 控制板**：双步进电机（微步进正弦波）、多路泵 / 舵机控制、
  WS2812（SPI + DMA）、TMUX1308 扩展 IO、温度 / 电压 / 电流采样、编码器测速、CRC16 通信协议
- **ESP32-S3 智能主控**：LVGL 触屏 UI、制豆腐 / 豆浆工艺自动化状态机、预约与故障处理、
  Wi-Fi / BLE / MQTT / HTTP / NTP 联网、**双分区 OTA 升级 + 自检回滚**
- 配套 1800+ 行从零技术文档（时钟 / GPIO / TIM / ADC / SPI / USART / DMA / 中断 / 任务调度逐项讲解）

### 2. [wireless_power](https://github.com/zhoucan01/wireless_power) — STM32F334 超级电容 / 无线充电切换控制

**独立开发**：HRTIM 高精度 PWM + 双通道 MOS 无缝切换（死区处理、软启动、PID 重初始化），
ADC 采样 + 滑动窗滤波，带核心函数设计文档。

### 3. [ros_ws](https://github.com/zhoucan01/ros_ws) — 哨兵上位机：导航与决策

哨兵机器人上位机链路：点云定位 → Navigation2（隧道场景代价层配置）→ 行为树决策。

- **`sentry_bt`（独立实现）**：行为树决策节点 —— 订阅话题填充黑板 / 追击决策 /
  哨兵姿态切换打分 / 发布目标点
- **`algo_master` 通信模块改造**：单包收发改为**多包收发**，高帧率消息走快通道、
  低帧率消息合并发送，在保证实时性的同时降低总线占用

### 4. [mqtt_demo](https://github.com/zhoucan01/mqtt_demo) — MQTT C++ 客户端构建示例

把 Eclipse Paho MQTT C / C++ 从源码用 **CMake + MinGW** 构建成共享库，
配 Python broker 验证发布 / 订阅链路。

---

## 🏆 经历与成绩

- 武汉工程大学「鹦鹉螺 Nautilus」RoboMaster 战队
  - 2025 赛季：**哨兵负责人**
  - 2026 赛季：**副队长**
- RoboMaster 超级对抗赛 2025：**全国一等奖（哨兵组，单项全国第六）**
- RoboMaster 联盟赛：2025 亚军 · 2026 冠军

## 📮 联系我

- 邮箱：3068395661@qq.com
