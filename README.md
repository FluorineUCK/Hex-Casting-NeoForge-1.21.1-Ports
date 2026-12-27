# HexBundle 0.20.13-dev | NeoForge 1.21.1 · Hex Casting pre68

### 相比 0.20.10

- **恢复 43 个旧图案**：Hexpose 8 个，含「侦探之纯化」（东北起笔 qqqqqe）、抵量、流体及穿透射线等。辨识结果使用 MoreIotas 字符串，不会生成旧标识 iota。
- **Hexical 35 个**：包括活线卷轴、术师方块及其改进、手持式神灯、神灯晋升和充能、快捷栏与漏斗、视斑、声音和烟花。补齐相应手册页和中英文名称。
- **显示与翻译**：修复 Hexic 未密封媒质口袋显示为密封的问题；补充 Hexical 等模块的翻译和手册文本。

### 升级及核对范围

请先备份世界，客户端与服务端一同升级。生产构建及静态核对通过，未进行游戏内验收。对照 20 个模块的本地独立移植源码，603 条固定图案声明均保留原 ID 和笔画。另已核对新增 43 个图案的起笔方向、笔画和手册页。

**从 pre39 迁移**：17 个旧 ID 的笔画有其他 ID 匹配，另有 8 个保留 ID 的法术已改变笔画。特别是 hexical:absorb_arm 的旧笔画现对应 hexpose:enchantment_compatibility，请先核对旧法术。详表见源码包 PATTERN_AUDIT_02013.md、PATTERN_RESTORE_02013.md，手测清单见 MANUAL_TEST_PLAN.md。

Minecraft 1.21.1 · NeoForge · Java 21 · Hex Casting **0.12.0-devel-pre-68**。实验性移植版。

包含 20 个附属模块，勿重复安装对应独立版。**NeoForge 必须高于 21.1.234，不含 234**。另需 Hex Casting 的常规前置、Kotlin for Forge、Architectury、Patchouli、GeckoLib、Player Animator 和 Curios。开关：config/hexbundle-modules.json，修改后重启；关闭玩法不移除注册。请先备份世界。生产构建已完成，0.20.13 未进行游戏内验收。各模块及支持库保留各自许可证，源码见随附 ZIP。

独立下载：[HexDebug](https://github.com/FluorineUCK/HexDebug-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[Hexcessible](https://github.com/FluorineUCK/Hexcessible-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

独立下载：[HexxySable](https://github.com/FluorineUCK/HexxySable-NeoForge-1.21.1/releases/tag/neoforge-1.21.1-hexcasting-pre68)

请使用附件 **-source.zip** 获取源码。GitHub 自动生成的 Source code 仅含发布说明与校验清单。

### SHA-256

    5f408dd46fce3621871ac4adfebf2571cfe9c1048afbe59267dce4595d2bad18  hexbundle-0.20.13-dev+1.21.1-pre68.jar
    78ba7d52bacb9eb2145bf82456f46a2e0dd51947706c440ada95062bfc28c4ea  hexbundle-0.20.13-dev+1.21.1-pre68-source.zip
