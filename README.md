# HexBundle 0.20.2-dev | NeoForge 1.21.1 · Hex Casting pre68

### 修复 Oneironaut 探索进度误触发

不再在进入世界时同时授予三个进度。玩家需在 `oneironaut:noosphere` 内发现对应结构：

- 结晶：媒质实验室（media_laboratory）
- 搁浅：花园岛（garden_island）
- 永存经典：施法者高塔（caster_tower）

已获得的进度不会自动撤销。更新后可移除这三个进度的同名 KubeJS 覆盖。与 0.20.1 相比，仅修改了三个进度 JSON 和版本元数据。

Minecraft 1.21.1 · NeoForge · Java 21 · Hex Casting **0.12.0-devel-pre-68**。实验性移植版。

包含 20 个附属模块，勿重复安装对应独立版。**NeoForge 必须高于 21.1.234，不含 234**。另需 Hex Casting 的常规前置、Kotlin for Forge、Architectury、Patchouli、GeckoLib、Player Animator 和 Curios。开关：config/hexbundle-modules.json，修改后重启；关闭玩法不移除注册。请先备份世界。生产构建已完成，0.20.2 未进行游戏内验收。各模块及支持库保留各自许可证，源码见随附 ZIP。

独立下载：[HexDebug](https://github.com/FluorineUCK/HexDebug-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[Hexcessible](https://github.com/FluorineUCK/Hexcessible-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[HexxySable](https://github.com/FluorineUCK/HexxySable-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

源码请下载附件中的 **-source.zip**。GitHub 自动生成的 Source code 仅包含发布说明与校验清单。

### SHA-256

    c745b48870ace4d5f9d4d0556ee124337b3a99787e1cc2ba2662c9d3401d11f0  hexbundle-0.20.2-dev+1.21.1-pre68.jar
    2f9acd054d8f22bf1e7680ae478daffca33488e67661838a38dfca16f8e8cb83  hexbundle-0.20.2-dev+1.21.1-pre68-source.zip
