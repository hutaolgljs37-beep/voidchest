# 生电实装轻松解法（虚空仓库 VoidChest）

把投影里的图直接变成实物。材料从自己的大仓库里取，**不用像投影打印机那样在背包里塞一堆装满材料的潜影盒**。

| 项目 | 内容 |
| --- | --- |
| 模组 ID | `voidchest` |
| 环境 | Fabric，主要功能在客户端 |
| 前置 | Fabric Loader ≥ 0.16.13、Fabric API、[malilib](https://github.com/sakura-ryoko/malilib) ≥ 0.25.0、[Litematica](https://github.com/sakura-ryoko/litematica)、Java 21 |
| 适用版本 | Minecraft 1.21.6 |
| 许可证 | MIT |

## 前置与致谢

- **Litematica（投影）**：粘贴用的就是投影自带的功能。本模组跟的是 [sakura-ryoko 维护的分支](https://github.com/sakura-ryoko/litematica)，原作者 [maruohon](https://github.com/maruohon/litematica)，LGPL-3.0。
- **litematica-printer**：打印的核心来自它，我们在此基础上做了优化，细节后面补。
- 中央仓库、分类页签、界面是本项目自己写的。

## 有哪几种模式

这几种模式是分开用的，一次用其中一种。

- **打印模式**：按投影逐块放，放之前做支撑和合法性检查，材料从仓库里扣；目标位置里多余的方块可以顺手拆掉；服务端跟不上时自动暂停下发。
- **粘贴模式**：把投影区域整片铺出来，方块实体（箱子里的东西、告示牌文字这些）和矿车一类实体都算在内；目标位置原来是什么都会覆盖。
- **轻松放置**：配合 Litematica 的 Easy Place 一起用，不用来回切物品。
- **中央仓库**：把世界里的容器汇总成一个仓库，界面按创造模式那套分类分页（建筑方块、染色方块、自然、功能方块、红石、工具与实用、战斗、食物与饮品、材料），左上角的潜影盒图标可以在主仓库和潜影盒仓库之间切换。

## 和投影打印机（litematica-printer）的区别

| | 投影打印机 | 这个模组 |
| --- | --- | --- |
| 材料从哪来 | 背包里的潜影盒，装满材料随身带 | 自己的中央仓库，直接扣 |
| 模式 | 只做打印 | 打印（在它基础上优化）和投影自带的粘贴 |
| 材料不够 | 缺料就停 | 严格模式缺料就停；作弊模式里出现过就可以继续放 |

## 安装

1. 装 Fabric Loader 和 Fabric API。
2. 装 malilib 和 Litematica（打印和粘贴都基于投影）。
3. 把 `voidchest-1.0.0.jar` 放进 `mods` 文件夹。

联机时建议客户端和服务端装同一版本。

## 从源码构建

需要 JDK 21。

```bash
./gradlew build
```

产物在 `build/libs/voidchest-1.0.0.jar`。

## 反馈

发现 bug 或有建议请开 issue：<https://github.com/hutaolgljs37-beep/voidchest/issues>

## 许可证

[MIT](LICENSE)
