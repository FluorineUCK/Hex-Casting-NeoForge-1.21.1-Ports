# HexBundle 0.20.4-dev | NeoForge 1.21.1 · Hex Casting pre68

### 相比 0.20.2 的修复

- Hexal 永恒之书：修复打开空记录页时图案布局除零导致的客户端崩溃。无记录或数据尚未同步时显示“暂无记录”，不会残留上一页的宏与 Iota。同步后可重新打开条目。无需删除玩家数据。
- Hexic 媒质布匹：为 Curios 空槽图标补充图集注册，复用原 16×16 贴图。不再需要为该图标单独提供 KubeJS 补丁。
- 保留 0.20.2 的 Oneironaut 结构进度修复。已完成生产构建与静态检查，未进行游戏内复测。

Minecraft 1.21.1 · NeoForge · Java 21 · Hex Casting **0.12.0-devel-pre-68**。实验性移植版。

包含 20 个附属模块，勿重复安装对应独立版。**NeoForge 必须高于 21.1.234，不含 234**。另需 Hex Casting 的常规前置、Kotlin for Forge、Architectury、Patchouli、GeckoLib、Player Animator 和 Curios。开关：config/hexbundle-modules.json，修改后重启；关闭玩法不移除注册。请先备份世界。生产构建已完成，0.20.4 未进行游戏内验收。各模块及支持库保留各自许可证，源码见随附 ZIP。

独立下载：[HexDebug](https://github.com/FluorineUCK/HexDebug-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[Hexcessible](https://github.com/FluorineUCK/Hexcessible-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[HexxySable](https://github.com/FluorineUCK/HexxySable-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

请下载附件中的 **-source.zip** 获取源码。GitHub 自动生成的 Source code 仅含发布说明与校验清单。

### SHA-256

    99f1d33e03ce9807f22b9210a95dc8b4484018eb4bca330155d1e3418a8c9a17  hexbundle-0.20.4-dev+1.21.1-pre68.jar
    6dc2a2496de7501f34a3d7dd57bbb23c02125063c0b1aa4c3027f2d80846ba59  hexbundle-0.20.4-dev+1.21.1-pre68-source.zip
