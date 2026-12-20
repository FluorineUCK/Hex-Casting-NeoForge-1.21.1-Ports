# HexBundle 0.20.10-dev | NeoForge 1.21.1 · Hex Casting pre68

### 相比 0.20.4 的修复

- **Manifestation · 显现裂片**：兼容 Brewin’ and Chewin’ 写入的存档版本字段，避免重启后合法裂片记录被误判为损坏。保留未知数据和版本冲突保护。模拟施法不再登记裂片或翻新；移动翻新前校验媒质。更新后完整重启服务器，无需删除裂片存档。
- **Mediaworks · 魂灵投射**：修复视角周期性回摆。Hexic 增加半位面绑定、击碎和返程信息校验。
- **Hexal**：修复连接快照重复入队和重试次数重置，分批退避并在切换世界时清理；更正链接索引检查。
- **施法事故**：修复属性读写、磁带入队、列表切除、笔记索引、失效维度及群系引用等异常路径，补充中英文提示。修正 HexGuide 物品栏图标缩放。
- 已通过生产构建与裂片存档只读回归检查，未实机验收。建议客户端和服务端一同更新。

Minecraft 1.21.1 · NeoForge · Java 21 · Hex Casting **0.12.0-devel-pre-68**。实验性移植版。

包含 20 个附属模块，勿重复安装对应独立版。**NeoForge 必须高于 21.1.234，不含 234**。另需 Hex Casting 的常规前置、Kotlin for Forge、Architectury、Patchouli、GeckoLib、Player Animator 和 Curios。开关：config/hexbundle-modules.json，修改后重启；关闭玩法不移除注册。请先备份世界。生产构建已完成，0.20.10 未进行游戏内验收。各模块及支持库保留各自许可证，源码见随附 ZIP。

独立下载：[HexDebug](https://github.com/FluorineUCK/HexDebug-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[Hexcessible](https://github.com/FluorineUCK/Hexcessible-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[HexxySable](https://github.com/FluorineUCK/HexxySable-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

请使用附件 **-source.zip** 获取源码。GitHub 自动生成的 Source code 仅含发布说明与校验清单。

### SHA-256

    6ccdbfd55dca789d5b4cedc2d90b87f26ec27926947bdd849cfba125e9072669  hexbundle-0.20.10-dev+1.21.1-pre68.jar
    717cce6c81a2e9bb9edf1465f7db9fd6878ab23bcd38dbfeb963494d50e18875  hexbundle-0.20.10-dev+1.21.1-pre68-source.zip
