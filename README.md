# GeneticChickengineering-CN-RC30-Extended · 天工开物维护版

本仓库 fork 自 [CrispyXYZ/GeneticChickengineering-CN-RC30-Extended](https://github.com/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended)（原作者项目：[zimzaza4/GeneticChickengineering-CN-RC27](https://github.com/zimzaza4/GeneticChickengineering-CN-RC27)），基于上游 `4cf2bc1`。`tiangong` 分支是 MiaoMC「天工开物」服务器使用的版本，下方保留上游原有说明。

## 相对上游的改动

### 修复
- **放养的鸡在区块卸载并重启后丢失基因**：放养鸡的基因只保存在实体 metadata（仅内存）和按 UUID 记录的 SQLite 中；每次世界保存和关服时会删除找不到实体的记录，未加载区块中的鸡都会被删除，重启后用鸡网捕捉得到随机野鸡基因。现在同时把基因写入实体的 PersistentDataContainer 并优先读取；metadata 与 SQLite 保留作旧数据回退。
- **鸡网、资源蛋、口袋鸡不检查保护**：访客可在他人岛上捕走资源鸡、用岩浆蛋放置岩浆（直接改方块，不触发 `BlockPlaceEvent`）、随意放出鸡。现在分别检查 `INTERACT_ENTITY` 与 `PLACE_BLOCK`，并忽略同一 tick 内已被移除的鸡。
- **加强版鼓舞室耗电说明不符**：说明为 15 J/s，实际每 tick 耗电 10 J（20 J/s），说明改为 20 J/s。

## 验证
本版未附自动化测试。

## 构建
使用 JDK 17 及以上与 Maven 执行 `mvn clean package`（编译目标 Java 17）。依赖 `com.github.SlimefunGuguProject:Slimefun4:2025.1.2`（provided）。

## 许可证
沿用上游 GPL-3.0，见 LICENSE。

---

> 以下为上游原 README。

## 鸡因工程
***

需求：
- Paper 服务端
- Java≥17
- Minecraft≥1.21.3

Extended版新增内容：
- 终极鼓舞室（速度x10）

<p align="center">
  <a href="https://github.com/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended/actions/workflows/maven.yml">
    <img src="https://github.com/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended/actions/workflows/maven.yml/badge.svg" alt="Java CI" />
  </a>
  <a href="https://builds.guizhanss.net/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended/master">
    <img src="https://builds.guizhanss.net/api/badge/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended/master/latest" alt="Build status" />
  </a>
</p>


![License](https://img.shields.io/github/license/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended)

鸡因工程是资源鸡的实现基础，其灵感来自于 SetyCz 流行的 Forge mod Chicken。

两者之间的主要区别在于，虽然鸡具有预先确定的鸡育种树，但鸡因工程使用非常基本的遗传学模拟来确定鸡的进展。

这意味着你需要复习一下鸡的基因工程学: [Punnett squares](https://en.wikipedia.org/wiki/Punnett_square)。

这是中期向的[粘液科技](https://github.com/StarWishsama/Slimefun4)附属。

此外, 它使用Paper-specific(Paper-专用) API 调用, 因此在Spigot服务器上无法使用。

### 插件基础与介绍

有关更多详细信息，请参阅[wiki（简体中文）](https://github.com/CrispyXYZ/GeneticChickengineering-CN-RC30-Extended/wiki)

主世界的鸡大多数都是占主导地位的正常鸡，但是有些鸡具有潜在的力量。这些鸡有了正确的工具、时间和充足的照顾，它们的真正潜力也许能够被发掘出来。

对鸡进行基因改良的第一步是制作鸡网并将一些鸡携带起来。接下来，制作一个基因测序仪来分析装有鸡的袋子并了解它的基因型。当您收集到两只或更多良好的鸡时，制作一个私人鸡舍并将您的鸡放进去。一段时间后，他们将掷出基因骰子并生下一个带有这个随机基因的小鸡！让它们长大成为一只真正的鸡，真正的可循环。

最终，你的努力将获得一只可以生产资源的特殊鸡！但是，他们无法单独生产……这就是鼓舞室有用的地方。放入具有至少一对纯合隐性等位基因（一组两个小写字母）的鸡，它将开始产生资源。不过，并非所有基因类型的鸡都会以相同的速度生产资源。由于杂合等位基因对（一个显性和一个隐性）的干扰，只有纯合对的鸡比具有杂合基因的鸡更快地生产资源。将一些货运节点添加到鼓舞室，以保持稳定、永无止境的不同资源供应！

查看[序列表](https://github.com/kii-chan-reloaded/GeneticChickengineering/wiki/Sequencing-Guide)或游戏内的 Slimefun 指南以了解如何制作特定资源。或者开始疯狂饲养鸡，直到拥有所有 64 个品种！

此为**非官方**版本, 请勿在原作者的Issues内汇报bug!

且翻译有很多处读起来很怪的，欢迎修正!

[原仓库链接](https://github.com/kii-chan-reloaded/GeneticChickengineering)
