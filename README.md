# 生电实装轻松解法（虚空仓库 VoidChest）

把投影里的图直接变成实物，材料从自己的大仓库里取，不用像投影打印机那样在背包里塞一堆装满材料的潜影盒。

模组 ID 是 `voidchest`，Fabric 1.21.6，主要功能在客户端。需要 Fabric Loader 0.16.13 以上、Fabric API、malilib 0.25.0 以上、Litematica 和 Java 21。

## 前置与致谢

- **Litematica（投影）**：粘贴用的就是投影自带的功能。本模组跟的是 [sakura-ryoko 维护的分支](https://github.com/sakura-ryoko/litematica)，原作者 [maruohon](https://github.com/maruohon/litematica)， LGPL-3.0。
- **litematica-printer**：打印的核心来自它，我们在此基础上做了优化，细节后面补。
- 中央仓库、分类页签、界面是本项目自己写的。

## 有哪几种模式

这几种模式是分开用的，一次用其中一种。

- **打印模式**：用起来跟投影打印机一模一样，按投影自动逐块建造；唯一区别是材料直接从仓库取，背包里再也不用备一堆装材料的潜影盒。
- **粘贴模式**：调用投影那边的东西，专门针对小而精密的机器，对新手十分友好。
- **轻松放置**：配合 Litematica 的 Easy Place 一起用，不用来回切物品。
- **中央仓库**：所有材料集中存在这一个界面里，不用随身背一堆潜影盒。按数量从多到少排列，左边一列分类页签，点哪类只看哪类，最上面的箱子图标回到全部；左上角的潜影盒图标切到潜影盒仓库。

## 和投影打印机（litematica-printer）的使用区别

投影打印机得准备一整个背包的潜影盒，把材料分门别类装进去。这个模组不用，你只要把东西都放进背包里的一个格子，机器或者建筑的实装就能完成。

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

发现 bug 或有建议请开 issue ：<https://github.com/hutaolgljs37-beep/voidchest/issues>

## 许可证

[MIT](LICENSE)
