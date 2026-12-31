# HexBundle 0.20.14-dev | NeoForge 1.21.1 · Hex Casting pre68

### 0.20.14 · Hexal 物元合成修复

- 修复物元合成和预览合成在九宫格留空时、查询配方前发生的空指针异常。包括淬灵晶碎片与紫水晶碎片合成 7 个紫水晶碎片的无序配方。
- 仅在构建配方输入时将空位转换为 ItemStack.EMPTY，不让空位影响批量计数。保留原有扣料、容器返还和重复物元检查。
- 超过三行或三列、列表内物元记录失效时改报 Hex 施法事故，避免数组越界或错误匹配。

**升级**：请备份存档，客户端与服务端同步用完整 JAR 替换旧版并重启。无需修改配方或额外安装补丁。已安装针对 OpCraftMote / OpCraftMotePreview 的外部补丁时，请先移除对应补丁。

**验证范围**：基于官方 0.20.13 发布包增量构建，使用 Kotlin 2.2.21 从源码重新编译两个操作及其内部类。公开接口与其他模块未变。旧版两条路径的空指针已在隔离测试中复现；新版两条路径分别通过 511 种非空布局的网格转换和计数测试。未进行游戏内验收；实际产出、扣料和容器返还待测，见源码附件 MANUAL_TEST_PLAN.md 第 42 节。

Minecraft 1.21.1 · NeoForge · Java 21 · Hex Casting **0.12.0-devel-pre-68**。实验性移植版。

包含 20 个附属模块，勿重复安装对应独立版。**NeoForge 必须高于 21.1.234，不含 234**。另需 Hex Casting 的常规前置、Kotlin for Forge、Architectury、Patchouli、GeckoLib、Player Animator 和 Curios。开关：config/hexbundle-modules.json，修改后重启；关闭玩法不移除注册。请先备份世界。本版为源码增量构建的完整 JAR，0.20.14 未进行游戏内验收。各模块及支持库保留各自许可证，源码见随附 ZIP。

独立下载：[HexDebug](https://github.com/FluorineUCK/HexDebug-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[Hexcessible](https://github.com/FluorineUCK/Hexcessible-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[HexxySable](https://github.com/FluorineUCK/HexxySable-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

请使用附件 **-source.zip** 获取完整生产源码。GitHub 自动生成的 Source code 仅含发布说明与校验清单。

### SHA-256

    3a766d1c220b21975308a737d4a9ee750b1827d44c3db89f936b60ac1d2cd2a3  hexbundle-0.20.14-dev+1.21.1-pre68.jar
    e327529472bd9b37665c5c0e02be1c0d70695aafa0a6c2481f83c2f923ea49e2  hexbundle-0.20.14-dev+1.21.1-pre68-source.zip
