# RM2026 浙大关节缓冲电容与超级电容资料

> **来源：浙江大学 HelloWorld 战队。** 随附文档《2026 赛季缓冲电容控制方案》首页署名“浙江大学 HelloWorld 战队”，日期为 2026 年 7 月。本仓库由 FIyChan 整理上传用于学习，原始方案、代码、硬件与文档的著作权归相应原作者所有。

详细来源依据、源码署名和第三方许可见 [SOURCES.md](SOURCES.md)。当前资料未附可核验的原始发布页面链接，因此不将本仓库标为官方仓库。

本仓库整理关节电机缓冲电容相关的 STM32 控制固件、硬件设计工程和技术文档，便于学习与复现。保留原始工程命名 `2026BuffCapBalance` 和 `SuperCap`。

## 文件说明

| 路径 | 内容 |
| --- | --- |
| `2026BuffCapBalance/User/` | C++ 应用代码：采样、控制状态机、PID、Buck-Boost PWM、CAN 通信与调试 |
| `2026BuffCapBalance/Core/` | STM32 外设初始化、中断与主程序 |
| `2026BuffCapBalance/Drivers/` | CMSIS 和 STM32G4 HAL 驱动及其原有许可证 |
| `2026BuffCapBalance/MDK-ARM/SuperCap.uvprojx` | Keil MDK 工程 |
| `2026BuffCapBalance/SuperCap.ioc` | STM32CubeMX 配置 |
| `2026BuffCapBalance_doc.pdf` | 随工程提供的说明文档 |
| `ProPrj_HW26缓冲电容&超级电容_2026-11-28.epro2` | 嘉立创 EDA 专业版硬件工程 |
| `26超电/2026BuffCapBalance/` | 随附的缓冲电容固件工程，保留原目录 |
| `26超电/2026BuffCapOmni/2026BuffCap/` | 随附的 Omni 缓冲电容固件工程，保留原目录 |
| `26超电/2026SuperCap/` | 随附的超级电容固件工程，保留原目录 |
| `SOURCES.md` | 资料来源、源码署名与许可说明 |

## 固件概览

- 主控：STM32G474RETx。
- ADC + DMA 采集电源、电容侧电压和电流，并完成校准与滤波。
- 定时器中断调度控制逻辑；HRTIM 生成 Buck-Boost 功率级 PWM。
- `ControlTask` 包含空闲、功率控制、电压调节和放电状态，并实现软启动、限流、电压保护与 CAN 超时检测。
- CAN 接收 ID 为 `0x113`，发送 ID 为 `0x114`；具体缩放、位域和报文编码以 `super_cap_comm.hpp/.cpp` 为准。
- 调试接口由 `debug_interface.*` 和 `debug_vars.*` 实现。

主要调用关系：`main.c` → `super_cap_app_init()` → `ControlTask::init()`；定时器回调进入 `ControlTask::dispatch()`，完成采样、控制计算和 PWM 更新。

## 打开与编译

1. 使用 Keil MDK 打开 `2026BuffCapBalance/MDK-ARM/SuperCap.uvprojx`。
2. 原工程配置为 Arm Compiler 6.24、`Keil.STM32G4xx_DFP.1.2.0`；准备相应工具链和器件支持包。
3. 检查目标芯片、下载器和工程路径，编译后按实际硬件配置烧录。
4. 如需修改外设配置，使用 STM32CubeMX 打开 `SuperCap.ioc`，生成前备份用户修改。
5. 硬件文件使用嘉立创 EDA 专业版导入，说明文档直接打开 PDF 查看。

仓库整理过程中未修改原有控制代码，也未重新编译或完成实板验证。控制参数、采样标定和保护阈值应根据实际硬件核对；源码中的参数不代表硬件额定指标。

## 来源与许可

缓冲电容控制方案的来源为浙江大学 HelloWorld 战队，依据为随附 [说明文档](2026BuffCapBalance_doc.pdf) 的首页署名。其余随附材料按本地“浙大关节缓冲”资料目录一并归档；各文件的具体作者与权利归属以其原有署名和许可为准。

源码中保留了 `世界最低峰 / GrennBee`、`Particlela` 等署名与修改者记录；这些记录只对应具体文件，不作为全部工程的作者名单。本仓库维护者 FIyChan 负责资料整理与版本管理，不声明原始材料为本人原创。

保留源文件中的作者、版权和许可证信息；CMSIS、HAL 等组件按各自许可证使用。当前资料未提供可确认覆盖全部应用代码、硬件设计和 PDF 的统一许可证，因此未额外添加统一开源许可证。详细依据见 [SOURCES.md](SOURCES.md)。

## 版本管理

提交源代码、工程配置、硬件工程及 PDF；忽略编译产物、Keil 个人界面配置、下载器日志和第三方驱动生成文档，不删除本地原文件。
