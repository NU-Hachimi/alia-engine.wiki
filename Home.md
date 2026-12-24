# alia-engine

A small 3D engine with a Python API for the Alia Pad handheld · Alia Pad 掌机的 3D 游戏引擎（Python 接口）

| Version · 版本 | 中文 | English |
|---|---|---|
| **v0.4** (v0.4.0, latest · 最新；needs Alia Pad OS ≥ v0.2.0-dev · 需要 Alia Pad OS v0.2.0-dev 或更新) | [开始](v0.4-zh-Getting-Started) | [Start here](v0.4-en-Getting-Started) |
| v0.3 (v0.3.2) | [开始](v0.3-zh-Getting-Started) | [Start here](v0.3-en-Getting-Started) |
| v0.2 (v0.2.1) | [开始](v0.2-zh-Getting-Started) | [Start here](v0.2-en-Getting-Started) |

Each minor version (0.2, 0.3...) has its own pages, so the docs match the engine you installed (`alia --version`); a patch release (0.3.1, 0.3.2...) updates its minor version's pages, and what it changed is listed under that version below. The engine's source and its unreleased changes: [github.com/NU-Hachimi/alia-engine](https://github.com/NU-Hachimi/alia-engine).

每个次版本（0.2、0.3……）有自己的一套页面，和你装的引擎版本（`alia --version`）对得上；补丁版本（0.3.1、0.3.2……）更新所属次版本的页面，改了什么列在下面那个版本里。源码和还没发布的改动在 [github.com/NU-Hachimi/alia-engine](https://github.com/NU-Hachimi/alia-engine)。

## v0.4 的更新 · Changes in v0.4

- **v0.4.0**：需要 Alia Pad OS v0.2.0-dev 或更新、alia-sdk 0.3.0。新加：掌机的[相机](v0.4-zh-Camera)；[纹理](v0.4-zh-Textures)（图集、ETC2、公告板精灵、发光的 `AlphaMode.ADD`、材质的 `depth_offset`）；[导入外部美术](v0.4-zh-Importing-Art)（glTF、PNG、`alia assets`）；[体感和振动](v0.4-zh-API-Systems)；[动画](v0.4-zh-API-Animation)的交叉淡入和动画层；每个实例的 CPU 时间约减半。**不兼容**：调色板的"不换色"从 0 改成 `None`，0 现在是黑色（[快速开始](v0.4-zh-API-Quick-Start)"颜色"一行）；用 0.3 做的游戏可以留在 0.3（[游戏项目和 alia 工具](v0.4-zh-Projects-and-alia)"引擎版本"）。
  Needs Alia Pad OS v0.2.0-dev or newer and alia-sdk 0.3.0. New: the handheld's [camera](v0.4-en-Camera); [textures](v0.4-en-Textures) (atlases, ETC2, billboard sprites, `AlphaMode.ADD` for glows, material `depth_offset`); [importing art](v0.4-en-Importing-Art) (glTF, PNG, `alia assets`); [motion and rumble](v0.4-en-API-Systems); [animation](v0.4-en-API-Animation) crossfades and layers; per-instance CPU time about halved. **Breaking**: the palette's "no colour override" is `None` instead of 0, and 0 is now black ([quick start](v0.4-en-API-Quick-Start), the "colours" row); games made with 0.3 can stay on it ([game projects and the alia tool](v0.4-en-Projects-and-alia), "engine version").

## v0.4 · 中文

- [开始做一个游戏](v0.4-zh-Getting-Started)
- [游戏项目和 alia 工具](v0.4-zh-Projects-and-alia)
- [API：快速开始、约定、坑](v0.4-zh-API-Quick-Start)
- [API：主循环和 Engine](v0.4-zh-API-Loop-and-Engine)
- [API：材质](v0.4-zh-API-Materials)
- [API：世界](v0.4-zh-API-World)
- [API：动画和 IK](v0.4-zh-API-Animation)
- [API：碰撞](v0.4-zh-API-Collision)
- [API：粒子](v0.4-zh-API-Particles)
- [API：输入、体感、声音、存档、语言、振动](v0.4-zh-API-Systems)
- [API：alia_kit](v0.4-zh-API-alia_kit)
- [API：还没有的、定下来的决定](v0.4-zh-API-Roadmap-and-Decisions)
- [相机](v0.4-zh-Camera)
- [纹理](v0.4-zh-Textures)
- [导入外部美术（glTF、PNG）](v0.4-zh-Importing-Art)
- [插件](v0.4-zh-Plugins)
- [资源包格式](v0.4-zh-File-Formats)
- [统计输出](v0.4-zh-Stats-Output)
- [示例游戏 Wisp Keeper](v0.4-zh-Sample-Game)

## v0.4 · English

- [Getting started](v0.4-en-Getting-Started)
- [Game projects and the alia tool](v0.4-en-Projects-and-alia)
- [API: quick start, conventions, pitfalls](v0.4-en-API-Quick-Start)
- [API: the loop and the Engine](v0.4-en-API-Loop-and-Engine)
- [API: materials](v0.4-en-API-Materials)
- [API: the world](v0.4-en-API-World)
- [API: animation and IK](v0.4-en-API-Animation)
- [API: collision](v0.4-en-API-Collision)
- [API: particles](v0.4-en-API-Particles)
- [API: input, motion, sound, saves, language, rumble](v0.4-en-API-Systems)
- [API: alia_kit](v0.4-en-API-alia_kit)
- [API: not yet, and decisions](v0.4-en-API-Roadmap-and-Decisions)
- [Camera](v0.4-en-Camera)
- [Textures](v0.4-en-Textures)
- [Importing art (glTF, PNG)](v0.4-en-Importing-Art)
- [Plugins](v0.4-en-Plugins)
- [File formats](v0.4-en-File-Formats)
- [Stats output](v0.4-en-Stats-Output)
- [The sample game, Wisp Keeper](v0.4-en-Sample-Game)

## v0.3 的更新 · Changes in v0.3

- **v0.3.2**：修了 Windows 上的问题：`alia new` 生成的文件总是 UTF-8（以前按系统编码写，中文或英文 Windows 上运行时报语法错误）；有卡带美术的项目（`[art]`）`alia run` 时第一次生成美术，之后复用；Windows 上建环境用 `py -3.13 -m venv`。改了的页面：[开始做一个游戏](v0.3-zh-Getting-Started)。
  Fixes for Windows: the files `alia new` writes are always UTF-8 (they were in the system encoding, so runs failed with a SyntaxError on Windows); `alia run` on a project with cart art (`[art]`) renders it the first time and reuses it after; on Windows, make the environment with `py -3.13 -m venv`. Changed page: [Getting started](v0.3-en-Getting-Started).
- **v0.3.1**：游戏、测试和工具都在 Alia Pad 的运行时镜像里运行，电脑上只要 Docker：`alia run` 就是模拟器（`--sim` 去掉了），`alia test`、`alia exec` 也在镜像里，打包在镜像里，不再需要电脑上的 Python 3.13、SDL3、`.venv`。改了的页面：[开始做一个游戏](v0.3-zh-Getting-Started)、[游戏项目和 alia 工具](v0.3-zh-Projects-and-alia)、[主循环和 Engine](v0.3-zh-API-Loop-and-Engine)（键盘）、[快速开始](v0.3-zh-API-Quick-Start)、[示例游戏](v0.3-zh-Sample-Game)。
  Games, tests and tools all run in the Alia Pad runtime image, and the PC only needs Docker: `alia run` is the simulator (`--sim` is gone), `alia test` and `alia exec` run in the image too, packing happens in the image, and the PC no longer needs Python 3.13, SDL3 or a `.venv`. Changed pages: [Getting started](v0.3-en-Getting-Started), [Game projects and the alia tool](v0.3-en-Projects-and-alia), [The loop and the Engine](v0.3-en-API-Loop-and-Engine) (keyboard), [Quick start](v0.3-en-API-Quick-Start), [The sample game](v0.3-en-Sample-Game).
- **v0.3.0**：PC 上的键位和声音规则来自 Alia Pad 的 SDK，`alia run --sim`，编辑器补全（`alia_engine.pyi`）。
  The key layout and sound rules on PC come from the Alia Pad SDK; `alia run --sim`; editor completion (`alia_engine.pyi`).

## v0.3 · 中文

- [开始做一个游戏](v0.3-zh-Getting-Started)
- [游戏项目和 alia 工具](v0.3-zh-Projects-and-alia)
- [API：快速开始、约定、坑](v0.3-zh-API-Quick-Start)
- [API：主循环和 Engine](v0.3-zh-API-Loop-and-Engine)
- [API：材质](v0.3-zh-API-Materials)
- [API：世界](v0.3-zh-API-World)
- [API：动画和 IK](v0.3-zh-API-Animation)
- [API：碰撞](v0.3-zh-API-Collision)
- [API：粒子](v0.3-zh-API-Particles)
- [API：输入、声音、存档、语言、振动](v0.3-zh-API-Systems)
- [API：alia_kit](v0.3-zh-API-alia_kit)
- [API：还没有的、定下来的决定](v0.3-zh-API-Roadmap-and-Decisions)
- [插件](v0.3-zh-Plugins)
- [资源包格式](v0.3-zh-File-Formats)
- [统计输出](v0.3-zh-Stats-Output)
- [示例游戏 Wisp Keeper](v0.3-zh-Sample-Game)

## v0.3 · English

- [Getting started](v0.3-en-Getting-Started)
- [Game projects and the alia tool](v0.3-en-Projects-and-alia)
- [API: quick start, conventions, pitfalls](v0.3-en-API-Quick-Start)
- [API: the loop and the Engine](v0.3-en-API-Loop-and-Engine)
- [API: materials](v0.3-en-API-Materials)
- [API: the world](v0.3-en-API-World)
- [API: animation and IK](v0.3-en-API-Animation)
- [API: collision](v0.3-en-API-Collision)
- [API: particles](v0.3-en-API-Particles)
- [API: input, sound, saves, language, rumble](v0.3-en-API-Systems)
- [API: alia_kit](v0.3-en-API-alia_kit)
- [API: not yet, and decisions](v0.3-en-API-Roadmap-and-Decisions)
- [Plugins](v0.3-en-Plugins)
- [File formats](v0.3-en-File-Formats)
- [Stats output](v0.3-en-Stats-Output)
- [The sample game, Wisp Keeper](v0.3-en-Sample-Game)

## v0.2 · 中文

- [开始做一个游戏](v0.2-zh-Getting-Started)
- [游戏项目和 alia 工具](v0.2-zh-Projects-and-alia)
- [API：快速开始、约定、坑](v0.2-zh-API-Quick-Start)
- [API：主循环和 Engine](v0.2-zh-API-Loop-and-Engine)
- [API：材质](v0.2-zh-API-Materials)
- [API：世界](v0.2-zh-API-World)
- [API：动画和 IK](v0.2-zh-API-Animation)
- [API：碰撞](v0.2-zh-API-Collision)
- [API：粒子](v0.2-zh-API-Particles)
- [API：输入、声音、存档、语言、振动](v0.2-zh-API-Systems)
- [API：alia_kit](v0.2-zh-API-alia_kit)
- [API：还没有的、定下来的决定](v0.2-zh-API-Roadmap-and-Decisions)
- [插件](v0.2-zh-Plugins)
- [资源包格式](v0.2-zh-File-Formats)
- [统计输出](v0.2-zh-Stats-Output)
- [示例游戏 Wisp Keeper](v0.2-zh-Sample-Game)

## v0.2 · English

- [Getting started](v0.2-en-Getting-Started)
- [Game projects and the alia tool](v0.2-en-Projects-and-alia)
- [API: quick start, conventions, pitfalls](v0.2-en-API-Quick-Start)
- [API: the loop and the Engine](v0.2-en-API-Loop-and-Engine)
- [API: materials](v0.2-en-API-Materials)
- [API: the world](v0.2-en-API-World)
- [API: animation and IK](v0.2-en-API-Animation)
- [API: collision](v0.2-en-API-Collision)
- [API: particles](v0.2-en-API-Particles)
- [API: input, sound, saves, language, rumble](v0.2-en-API-Systems)
- [API: alia_kit](v0.2-en-API-alia_kit)
- [API: not yet, and decisions](v0.2-en-API-Roadmap-and-Decisions)
- [Plugins](v0.2-en-Plugins)
- [File formats](v0.2-en-File-Formats)
- [Stats output](v0.2-en-Stats-Output)
- [The sample game, Wisp Keeper](v0.2-en-Sample-Game)
