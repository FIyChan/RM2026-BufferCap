# 资料来源与署名

## 主要来源

- 来源团队：**浙江大学 HelloWorld 战队**。
- 直接依据：[2026BuffCapBalance_doc.pdf](2026BuffCapBalance_doc.pdf) 首页标题为《2026 赛季缓冲电容控制方案》，署名“浙江大学 HelloWorld 战队”，日期为 2026 年 7 月。
- 本次归档来自本地“浙大关节缓冲”资料目录，包含根目录的缓冲电容工程、硬件工程、上述文档，以及 `26超电/` 中的三套固件工程。
- 本地资料未提供可核验的原始发布页面或上游仓库地址。本文件不推定各子工程均由同一作者独立完成；具体作者、贡献者和权利归属以对应文件的署名与许可为准。本仓库为学习整理仓库，不代表浙江大学或 HelloWorld 战队的官方发布。

## 源码中的署名记录

| 文件 | 原有记录 |
| --- | --- |
| [2026BuffCapBalance/User/debug_vars.cpp](2026BuffCapBalance/User/debug_vars.cpp) | `@Author: 世界最低峰.`，署名邮箱中的账号为 `GrennBee`；`@LastEditors: Particlela` |
| [2026BuffCapBalance/User/debug_vars.h](2026BuffCapBalance/User/debug_vars.h) | `@Author: Particlela`；`@LastEditors: Particlela` |

以上仅列举可以直接从源码核对的记录，不构成完整贡献者名单，也不将文件修改者推定为整个项目的作者。原文件中的其他署名、版权声明和修改记录均予以保留。部分文件头中的 `error: git config user.name ...` 是工具生成的占位信息，不作为作者名称。

## 第三方组件与许可

- STM32G4 HAL / LL 驱动保留 STMicroelectronics 的版权声明及各 `Drivers/STM32G4xx_HAL_Driver/LICENSE.txt`。
- CMSIS 及 STM32 器件支持文件保留 Arm、STMicroelectronics 等原有版权声明，以及各 `Drivers/CMSIS/LICENSE.txt`、`Drivers/CMSIS/Device/ST/STM32G4xx/LICENSE.txt` 和文件内许可信息。
- `26超电/` 中对应的驱动目录同样保留各自原有许可证。
- 当前资料没有提供可确认统一覆盖应用代码、硬件设计和 PDF 的许可证，因此本仓库未添加统一许可证，也不以第三方组件的许可证替代其他材料的授权条件。

## 本仓库整理范围

FIyChan 负责资料归档、来源说明和 GitHub 版本管理；原始方案、软硬件设计与文档的著作权归相应原作者所有。本次更新纳入本地现有工程内容及 `26超电/` 子目录，保留原始工程命名与已有修改，排除编译产物、个人 IDE 设置、日志和本地临时文件。整理过程未进行固件编译或实板验证。
