# TurnLight - 基于 AUTOSAR CP 的转向灯控制项目

基于 NXP S32K144 平台，AUTOSAR CP 架构，使用 EB tresos 进行 BSW/MCAL 配置，Simulink 生成应用层 SW-C 代码。

## 平台信息

| 项目 | 内容 |
|------|------|
| **MCU** | NXP S32K144 (ARM Cortex-M4F) |
| **IDE** | IAR Embedded Workbench for ARM |
| **配置工具** | EB tresos Studio + DaVinci Developer |
| **AUTOSAR 版本** | 4.x |
| **SW-C 生成** | Simulink R2020b -> AUTOSAR TLC |

## 功能概述

### 转向灯控制 (TurnLight.c)

- **转向灯选择器** - 根据开关信号选择 ALL OFF / ALL ON / LEFT ON / RIGHT ON 模式
- **转向灯控制逻辑** - 左右转向灯的 Long Flash / Short Flash 时序控制
- **危险警报控制** - 硬件开关触发 / 碰撞触发 / 紧急制动触发
- **转向灯诊断** - 开路检测 / 短路检测

### 转向灯仲裁 (TurnLightArb.c)

- 多源输出仲裁（正常控制、短闪、双闪），按优先级裁决最终输出模式

### 转向灯执行器 (TurnLightAct.c)

- 四路独立灯控制：FL（左前）/ FR（右前）/ RL（左后）/ RR（右后）
- 每个执行器状态机：OFF / ON / Double（双闪）

### IO 硬件抽象 (Cdd_IoHwAb.c)

- Complex Device Driver，通过 `Dio_WriteChannel` 驱动四个转向灯引脚：

| 灯位 | Dio 通道 | 功能 |
|------|----------|------|
| FL | PTD0 | 左前转向灯 |
| FR | PTD1 | 右前转向灯 |
| RL | PTD15 | 左后转向灯 |
| RR | PTD16 | 右后转向灯 |

### SBC 驱动 (CddSbc.c)

- SPI 通信读写 SBC（System Basis Chip）寄存器

### LED 指示任务 (CtLedTask.c)

- 300ms 周期翻转状态指示 LED

## 项目结构

```
TurnLight/
 +-- Appl/                # 应用层（SW-C 源码 + 生成代码）
 |   +-- Source/          # 应用代码
 |   |   +-- TurnLight.c / .h           # 转向灯控制逻辑
 |   |   +-- TurnLightAct.c / .h        # 转向灯执行器
 |   |   +-- TurnLightArb.c / .h        # 转向灯仲裁
 |   |   +-- Cdd_IoHwAb.c               # IO 硬件抽象
 |   |   +-- CddSbc.c                   # SBC 驱动
 |   |   +-- CtLedTask.c                # LED 指示任务
 |   +-- GenData/         # RTE 生成代码
 |   +-- Include/         # 头文件
 +-- BSW/                 # AUTOSAR BSW 模块源码
 |   +-- BswM/            # BSW 模式管理
 |   +-- Can/ CanIf/ CanSM/ CanTp/      # CAN 协议栈
 |   +-- Com/ ComM/       # COM 通信
 |   +-- Dcm/ Dem/        # UDS 诊断 + 事件管理
 |   +-- EcuM/            # ECU 状态管理
 |   +-- IoHwAb/          # IO 硬件抽象
 |   +-- WdgM/ WdgIf/     # 看门狗管理
 +-- MCAL/                # MCAL 模块包
 |   +-- Adc/ Dio/ Gpt/ Mcu/ Port/ Pwm/ Spi/ Wdg/ ...
 |   +-- Can/ Lin/ Fls/ Fee/ Eep/ ...
 +-- Config/              # EB tresos 工程配置
 |   +-- ECUC/            # ECU 配置 ARXML
 +-- Debug/               # 编译输出
```

## 编译

1. 用 IAR Embedded Workbench for ARM 打开 `ASR_S32K144_Start.eww`
2. 选择 `ASR_S32K144_Start` 工程
3. 编译（Project -> Make）

## 诊断

通过 CAN UDS 协议支持以下诊断服务（Dcm/Dem 模块已配置）：
- 0x19 - 读取故障码信息
- 0x22 - 按标识符读取数据
- 0x2E - 按标识符写入数据
