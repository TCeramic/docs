# 工程解析与制作规范全集

> 对 **《悬剑》v2.9.0**、**《芥子》v1.0.0** 与 **《听雨仪》** 三个作品的 100% 全栈源码剖析、程序化 3D/PBR/音频管线方法论，以及可直接用于接手开发或复刻同等级作品的工程规范手册。

## 关联仓库

- **《悬剑》源码与构建（Git LFS）**：[`TCeramic/xuanjian`](https://github.com/TCeramic/xuanjian)
- **《芥子》源码、测试框架、构建与《听雨仪》**：[`TCeramic/jiezi`](https://github.com/TCeramic/jiezi)
- **本手册（全量技术解析与规范）**：[`TCeramic/docs`](https://github.com/TCeramic/docs)

## 文档目录

| 编号 | 文档 | 覆盖范围 |
| :--- | :--- | :--- |
| 00 | [`00-engineering-philosophy.md`](./00-engineering-philosophy.md) | 跨双项目的 6 条核心工程心法、两种 MC 寄生范式对比、《悬剑》1.0.0 → 2.9.0 演进复盘、排查出的遗留细节与版本差 |
| 01 | [`01-xuanjian-engine-rendering.md`](./01-xuanjian-engine-rendering.md) | 《悬剑》零依赖 Fabric 接入、5 个 Mixin、`GlGuard` 状态隔离、`Ime` 输入法抑制、7-Pass OpenGL 3.2 PBR 管线、17 份 GLSL 着色器、`XJM1` / `font.bin` 二进制规范、`Mat`+`Bc` 后台 DXT5/BC5/DXT1 软压缩、`SkinBody` 像素挤出与 OpenAL 线程局部隔离 |
| 02 | [`02-xuanjian-atelier-pipeline.md`](./02-xuanjian-atelier-pipeline.md) | 《悬剑》`atelier/` 全 39 脚本双轨资产工厂（Blender 5.3 Headless Cycles OptiX + OpenVDB SDF vs 纯 Python `vox.py` + 252 份 Blockbench `.bbmodel`）、贴图合成、`audio.py` 176 份纯代码 DSP 音频、`font.py` SDF 中文字库、`stages.py` 46 舞台规范与离线 QA 闭环 |
| 03 | [`03-xuanjian-gameplay-combat-coop.md`](./03-xuanjian-gameplay-combat-coop.md) | 《悬剑》22 骨动画与二阶弹簧动力学、14 状态战斗机、11 类 33 把兵器、16 招可编排连招树、白/金/红三色预警与夺招还招、33 套同步处决、29 种敌人与 8 大首领、5 类场景交互机关、23 关肉鸽循环与 120 Hz 双人确定性锁步联机 |
| 04 | [`04-jiezi-full-architecture.md`](./04-jiezi-full-architecture.md) | 《芥子》单一自相似坐标法则（`SCALE=64`）、实时微缩浮岛、64× 延迟天穹巨人与屈腕 IK 巨手、16 份 GLSL、全部 10 个 Mixin 与 8 条 AccessWidener 表、天际线选址、`.jzm` 32B 格式、程序化 PBR 莲台与 Shepard-Risset 音效、`Auto.java` 27 条热重载实机自动化测试 DSL |
| 05 | [`05-tingyuyi-webgl2-clock.md`](./05-tingyuyi-webgl2-clock.md) | 《听雨仪》163 KB 单文件零依赖 WebGL 2 + Web Audio 黄铜天文雨钟技术拆解（渐开线齿轮、开普勒星历、Canvas 2D 程序化纸墨、雨滴与雾玻璃呵气书写、纯代码音频合成） |
| 06 | [`06-production-standards-handbook.md`](./06-production-standards-handbook.md) | 接手开发的 7 条工程铁律、架构选型决策树、渲染/资产/音频/战斗手感量化参数表、双闭环视觉验收 SOP、发布打包与协议合规清单、《悬剑》3.0 地形陷阱落地路线图 |

## 三作品量化总览

| 维度 | 《悬剑》v2.9.0 | 《芥子》v1.0.0 | 《听雨仪》 |
| :--- | :--- | :--- | :--- |
| 平台 / 运行时 | Minecraft 1.21.1 · Fabric Loader 0.16.14 · Java 21 | Minecraft 1.21.1 · Fabric Loader 0.16.14 · Java 21 | 浏览器单文件 HTML5 · WebGL 2 · Web Audio |
| 外部运行依赖 | **零依赖**（不含 Fabric API） | 仅 Fabric API（已 Jar-in-Jar 内嵌） | **零依赖**（无框架、无图片、无音频文件） |
| 源码规模 | 70 Java（~879 KB）+ 39 Python/Shell（~867 KB） | 34 Java（~175 KB，含 `Auto.java`）+ 6 脚本（~49 KB） | 1 个 HTML（1,204 行 / ~160 KB） |
| 着色器数量 | 17 份 GLSL（`#version 150 core`） | 16 份 GLSL（`#version 150`） | 内联多套 WebGL 2 GLSL（PBR / 玻璃 / 雨滴 / 辉光） |
| 3D 模型 | 309 份 `.xjm` + 252 份 `.bbmodel` | 6 份 `.jzm` + 实时体素区块网格 | 纯代码 `earcut` / `extrude` / `lathe` / 渐开线齿轮 |
| 贴图策略 | 1,008 `.png`（像素 PBR）+ 371 `.jpg`（雕塑/2048² 地面） | 15 张高精 PBR PNG（含 8192×256 地支铜环） | 运行时 Canvas 2D 现画纸墨刻线与月相 |
| 音频资产 | 176 份纯代码合成 `.ogg`（含 22 轨自适应 BGM） | 21 份纯代码合成 `.ogg`（附 21 份 `.wav` 源） | 运行时 Web Audio 全程实时合成 |
| 自动化/离线验收 | Blender Cycles 离线三点光 / 拼图 / BVH 射线验证 | Blender Cycles 预览 + **`Auto.java` 实机热重载自动化** | 浏览器交互 + 无障碍/键盘/响应式 |
| 预编译产物 | JAR 149.07 MB / mrpack 149.07 MB（Git LFS） | JAR 18.09 MB（直推 Git） | 即开即用 |

## 阅读建议

- **如果你想接手《悬剑》开发（含 3.0「会吃人的地形」）**：依次阅读 `00` → `03` → `02` → `01` → `06`。
- **如果你想复刻《芥子》式的原生世界视觉奇观 Mod**：重点阅读 `00` → `04` → `06`。
- **如果你想学习「如何只用代码做出 AAA 级程序化美术与音效」**：重点阅读 `02`、`04` 第 5 节与 `05`。

## 开源协议

本仓库全部文档采用 **MIT + NO CLAUDE License (`MITNC-1.0`)**（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`），全文见 [`LICENSE`](./LICENSE)。
