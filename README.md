# PackStudio · MC 资源包工坊

一个纯网页的 Minecraft 资源包 / 附加包生成器，不需要写代码。

## 三个功能

| 功能 | 做什么 | 支持版本 |
|---|---|---|
| 换贴图 | 导入一张图，替换原版某个方块/物品的皮肤 | Java ✅ 基岩 ✅ |
| 造全新方块 | 凭空造一个游戏里原本不存在的方块 | **仅基岩版** |
| 自定义成就 | 生成数据包，进游戏弹出你自己的成就 | Java ✅ |

## 为什么"造新方块"只有基岩版

资源包只改**外观**。Java 版要加真方块必须写模组代码（Fabric/NeoForge）并编译；基岩版支持数据驱动，纯 JSON 就能定义新方块，所以网页端能直接生成 .mcaddon。

## 生成的东西

- 换贴图 → `zip` 资源包（`pack.mcmeta` + 纹理）
- 造新方块 → `.mcaddon`（行为包 `MyBlock_BP` + 资源包 `MyBlock_RP`，UUID 自动生成且互不相同）
- 成就 → `zip` 数据包（`data/my_pack/advancement/*.json`，图标字段按游戏版本自动切换 `id` / `item`）

## 在线使用

https://shan-ui721.github.io/PackStudio/

> 全部在浏览器本地跑，图片不会上传到任何服务器。
