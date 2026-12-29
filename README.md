# How to play? #
1.download fullversion.zip<img width="1796" height="1272" alt="image" src="https://github.com/user-attachments/assets/c92dc2ad-bbbe-4c5a-9ffc-7bf1abe52f28" />
2.unzip
3.open PCL   <img width="1458" height="212" alt="image" src="https://github.com/user-attachments/assets/2986d119-bb85-4b6e-a7ca-1599b480b37f" />
4.wait for download game, if PCL cannot download, try open PCL again. IF also cannot download, try to download firstftc-1.1.5.jar for 1.19.2 forge.
<img width="1700" height="1014" alt="image" src="https://github.com/user-attachments/assets/08c42513-e965-4655-97c1-b3c43981b02d" />
<img width="1730" height="1048" alt="image" src="https://github.com/user-attachments/assets/9cf0a622-45f8-4268-a4c4-a1cfb975997b" />
5.click start game(启动游戏)<img width="1680" height="1000" alt="image" src="https://github.com/user-attachments/assets/5b0f6546-7564-47bc-a487-da29a380e166" />
6.If you want play Multiplayer, make sure you have Official Minecraft account. And click <img width="168" height="88" alt="image" src="https://github.com/user-attachments/assets/802bb8cd-c157-45b6-9be3-7dd4b6998495" />.
7.when open the game, click <img width="1288" height="182" alt="image" src="https://github.com/user-attachments/assets/37261af2-839b-4613-a04d-b4b9a097b799" />, and click <img width="926" height="126" alt="image" src="https://github.com/user-attachments/assets/5fb3de10-541a-4346-8c05-b9013f81d520" />, find FTC in world type.
8.when you see<img width="2560" height="1434" alt="image" src="https://github.com/user-attachments/assets/682124e5-5436-4ecd-82c9-b039ae0cf3e4" />that means you can start play game.
have fun :)
# FirstFTC Mod — Minecraft 1.19.2 Forge 开发工程

这是一个已经在当前电脑上配置并验证过的 Forge 模组工程，可以直接用 IntelliJ IDEA 打开、改代码、启动游戏和打包。

当前已经有（都放在独立的 **FTC 创造模式标签页**里）：

- **FTC Heart**（`firstftc:ftc_heart`，红色爱心）——由原来的 FTC Token 改名而来；旧存档里的 `firstftc:ftc_token` 会自动迁移到它；
- **FTC海绵 / FTC Sponge**（`firstftc:ftc_sponge`）：上方有掉落物**或 FTC 机器人压着**时高度会被压下 10%（1.0→0.9格），重量移走后恢复；玩家和原版生物不会压下去；
- **FTC护栏 / FTC Guardrail**（`firstftc:ftc_guardrail`）：外观按 BIOBUZZ 场地护栏的 12.3 in（0.5125格）做的低栏杆，会像铁栏杆一样自动连接。**现在对玩家、机器人、NPC和其他LivingEntity有直达世界建筑高度上限之上的隐形碰撞墙，普通跳跃/飞行/开车都翻不过去**；手投球、炮弹投射物和掉落物仍按0.5125格低形状通过；
- **FTC Flower / FTC花**（`firstftc:ftc_flower`）：四根绿色立柱、金色顶环、紫色挡板的小型立式结构；拿着球右键可以把球放进花里，空手右键可以从底部取出花粉，并自动计算 FLOWER 分数；
- **FTC花巢 / FTC Hive**（`firstftc:ftc_hive`）：BIOBUZZ 中央 HIVE 结构，放一个方块会自动补齐上半部分，整体约 2 格宽、2.7 格高；可以向红色或蓝色一侧射球，**累计 8 点充能（8 个黄色小球或 4 个花蜜大球）使该颜色 HIVE 翻倒并得 20 分**；翻倒时会把本次进入 CELL 的所有实际球（含触发翻倒的那一颗）从四周掉回场地地上，球不会凭空消失；
- **3 种可投掷的球**：黄色 **Pollen Ball / FTC花粉球**（小球，充能 +1）、红色 **Red Nectar Ball / FTC红色花蜜球**、蓝色 **Blue Nectar Ball / FTC蓝色花蜜球**（大球，充能 +2）。投掷比原版雪球更快、更平直，**从约 19 格外直接瞄准开花巢也能命中**；射进 FLOWER 或 HIVE 朝上的 CELL 会被接住计分，HIVE 翻倒时其中的球会重新掉到地上，其它命中也是可捡回的掉落物；比赛进行中飞出/落到场外的球会自动回到场内；
- **FTC Starter Bot 驾驶机器人**（`firstftc:ftc_starter_bot`）：参照官方 BIOBUZZ 的 goBILDA StarterBot 外观做的可放置、可驾驶实体。银色多孔铝机架、四个黑金 mecanum 轮、Gecko 风格采集滚轮、倾斜料槽、飞轮发射器、电池和控制模块；带 **4 球料仓**，**机器人自己（不要求有人骑乘）的前端采集器会自动吸起地上的掉落球，也会从附近的 FLOWER 底部吸球**。小车不能开过围栏，能开去花巢前把球真正射进去。
- **FTC Driver Controller 驾驶控制器**（`firstftc:ftc_robot_controller`）：右键机器人上车，W/S 前进后退、A/D 横移、鼠标转向、右键发射料仓里的球、Shift 下车。
- **机器人自主吸球**：Starter Bot（包括没有人乘坐的机器人和 NPC）每 tick 都会用自带的 GripForce 前端采集器吸取附近地上的球和 FLOWER 底部的球，装进**机器人自己的 4 球料仓**。玩家骑着机器人时，原版玩家拾取会拿到球的路径会被拦截，自动吸到的球不会进入玩家背包；机器人满了就留在地上。玩家手持球右键机器人/花仍可手动装填，球进的是料仓而不是背包。
- **FTC 发射器 / FTC Launcher**（`firstftc:ftc_launcher`）：独立的黄黑色手持发射器。**拿在主手或副手时按 B 就会发射**：开着 Starter Bot 时先用机器人料仓的球，否则直接从玩家背包/副手消耗一颗花粉或花蜜球。
- **场边 NPC**：**FTC 裁判**（`firstftc:referee`）、**红方观众**（`firstftc:red_alliance_fan`）、**蓝方观众**（`firstftc:blue_alliance_fan`）。它们会实时读取 RED/BLUE 记分，得分时欢呼舞手、对方得分时低头失落；各有一个刷怪蛋在 FTC 标签页里。
- **蓝方/红方联盟比赛 NPC**（`firstftc:red_alliance_npc`、`firstftc:blue_alliance_npc`）：两台自主的 Starter Bot 比赛机器人，各自挂红色/蓝色联盟名牌，有两个刷怪蛋。它们会自己开车到地面球堆、把球吸进自己的料仓、回到发射位瞄准己方颜色的 HIVE 朝上 CELL，再自动发射；还会去附近 FLOWER 吸取底部的球。玩家不能骑乘或用驾驶控制器接管它们。比赛中选边后会按 2v2 补齐：你 + 一名己方联盟 NPC，对阵两名敌方联盟 NPC。
- **FTC 比分大屏**（`firstftc:ftc_score_screen`）：放下一个方块，就会在控制台上方显示一块 **5×2.5 格的自发光电子屏**，上面实时显示 `BLUE` / `RED` 当前分数。屏幕正对放置它的玩家；右键控制台方块还会在聊天栏报出当前比分。
- **FTC 开始游戏方块**（`firstftc:ftc_start_block`）：金边深蓝底座上嵌着红色或蓝色的大按钮。直接右键开始 **2v2：30 秒 AUTO 自动阶段 + 2 分钟 TELEOP 手动阶段**；潜行+右键先把按钮切成红方/蓝方（你加入的联盟）。开赛时自动把附近供给箱里的球全部撒到场地地上，并让每个 FLOWER 里放 4 个花粉球；四台机器人从空料仓开始自己开车捡球。AUTO 阶段你的机器人自动收集并装满弹仓留给你、你暂时离车；进入 TELEOP 时自动把你放回驾驶位并给驾驶控制器，NPC 继续自主比赛。最后10秒提示回停车区，终场时每台在自己颜色停车区内的机器人给联盟 **+20分**。屏幕动作栏显示阶段、倒计时和实时比分，结束时聊天栏公布结果。
- **红方停车区 / 蓝方停车区**（`firstftc:red_parking_zone`、`firstftc:blue_parking_zone`）：两个新方块，深色底上有白色 P 和红/蓝边框的停车垫。终场 TELEOP 计时归零时，每台至少部分落在**己方同色停车区**上的正式比赛机器人（Player Bot 或 NPC）给所属联盟 +20 分，对方颜色不计。已按截图更正为：蓝方连续三块在 `(1..3,-61,-7)`，红方连续三块在 `(7..9,-61,-17)`（实际是一条三格宽的停车区）；NPC 最后10秒会停止进攻并自动驶入停车区，玩家需要手动把自己的机器人开上同色垫。
- **FTC 比赛计时器**（`firstftc:ftc_match_timer`）：新方块是深蓝金色控制台+上方4.2×2.1格自发光大屏，实时显示整场总倒计时 **02:30 → 00:00**（30秒 AUTO + 2分钟 TELEOP 合并计时）。待机显示 `READY` 和02:30，AUTO阶段金色 `AUTO PHASE`，TELEOP阶段青色 `TELEOP PHASE`，最后10秒数字变红，终场显示 `TIME UP` 短暂4秒再回到READY。已放在北侧走道 `(3,-60,-22)` 朝南，位于开始方块与重置方块旁边。
- **FTC 模式调节方块**（`firstftc:ftc_mode_block`）：红蓝拨钮+金色旋钮+四色模式灯的新方块，已放在北侧走道 **`(10,-60,-22)`**。右键打开配置界面：可选**默认2v2**、**自由练习**或**多人模式**。自由练习只生成你的机器人（可选红/蓝），没有NPC；多人模式可设置 **1–4名参赛者**、逐行切换每人 RED/BLUE（每方最多2台），在线真人优先按顺序入座，位置不足由NPC补位。点保存后按现有开始游戏方块开赛，所选模式与阵营列表会持久化。配置界面已改为自适应紧凑布局，4人时保存/取消按钮也完整显示在最底行下方。**每个玩家第一次进世界会弹出“要不要开启新手引导？”**，可选开启六节自动聊天短课或不用；也可以随时用 `/biobuzz tutorial on|off` 重播/关闭。
- **FTC 重置方块**（`firstftc:ftc_reset_block`）：带红色 “R” 按钮的金属方块。**右键一次**就把 BLUE/RED 分数归零、停止正在进行的比赛计时并移除比赛投放的机器人和地上球，清空 FLOWER、让 HIVE 翻回初始状态，并清空所有已加载机器人的球仓、地上的球掉落物和飞行中的球；裁判与观众立刻回到待机。它还把供给箱恢复成首次截图保存的原始球库存，下一场可以再开始。
- **FTC 世界类型**：在创建新世界 → **More World Options... → World Type** 的选项里多了一个 **FTC**。选中后创建的新世界会变成永久平坦的 BIOBUZZ 专用世界：自动生成完整的碗形看台、外立面腰线、四角灯柱、红蓝地毯、球场中央的 HIVE/FLOWER/护栏/海绵、红蓝停车垫、东部大屏、854 名满场观众、2 名裁判和 6 个物品展示框，并在北侧走道放好开始游戏方块和重置方块，把出生点放在它们旁边。
- **BIOBUZZ 记分牌**：屏幕右侧的 `BIOBUZZ` 侧边栏实时显示 RED 和 BLUE 的总分，并新增 `/biobuzz` 命令用于结算、加分和重置。

![游戏内的 BIOBUZZ 记分牌与更新后的 HIVE](docs/screenshots/biobuzz-scoreboard.png)

![玩家驾驶 FTC Starter Bot 接近 HIVE](docs/screenshots/starterbot-driving.png)

![游戏内拿着 FTC Launcher 按 B 发射花粉球](docs/screenshots/launcher-b-fire.png)

![裁判、蓝方观众、红方观众在场边](docs/screenshots/spectators-idle.png)

![RED 得分：裁判举臂、红方观众欢呼、蓝方观众失落](docs/screenshots/spectators-red-score.png)

![BLUE 得分：蓝方观众欢呼、红方观众失落](docs/screenshots/spectators-blue-score.png)

![FTC 比分大屏与坐满红蓝观众的 BIOBUZZ 体育场](docs/screenshots/stadium-full-crowd-close.png)

![BLUE 得分时：大屏实时变为 4:3，蓝方观众欢呼、红方观众失落](docs/screenshots/stadium-score-reaction.png)

![红蓝看台全部坐满的体育场鸟瞰](docs/screenshots/stadium-full-crowd-aerial.png)

![在创建新世界的 More World Options 中选择 World Type: FTC](docs/screenshots/ftc-worldtype-select.png)

![右键 FTC 重置方块后，BLUE 和 RED 从 20:20 归零并清空场地](docs/screenshots/reset-block-result.png)

![北侧走道上并排的 FTC 开始游戏方块（红底播放键）与重置方块](docs/screenshots/ftc-start-reset-blocks.png)

![最终版 2v2：AUTO 阶段四台机器人离开起始位，到各自的收集车道球堆旁自主吸球](docs/screenshots/ftc-match-collect.png)

![TELEOP 手动阶段的倒计时与实时比分；NPC 继续比赛](docs/screenshots/ftc-match-teleop.png)

![比赛进行中右键重置方块：积分归零、停止计时、清理比赛机器人并回填供给箱](docs/screenshots/ftc-match-reset.png)

## 一、环境一览

| 项目 | 配置 |
| --- | --- |
| Minecraft | 1.19.2 |
| Forge | 43.5.2（1.19.2 的 latest 版本；recommended 为 43.5.0） |
| ForgeGradle | MDK 使用的 `net.minecraftforge.gradle` `[6.0,6.2)` |
| Gradle | 8.8，使用工程自带的 Gradle Wrapper（`gradlew.bat`） |
| JDK | Oracle JDK 17.0.0.1，位置 `C:\jdk-17` |
| 映射 | `official` 1.19.2 |
| IntelliJ IDEA | 2026.1.1，Project SDK = `17`，Gradle JVM = `17` |
| 模组 ID / 版本 | `firstftc` / `1.0.0` |
| 主类 | `com.firstftc.firstftcmod.FirstFtcMod` |

JDK 17 位于 `C:\jdk-17`。用户环境变量 `JAVA_HOME=C:\jdk-17`；`gradle.properties` 里也写了：

```properties
org.gradle.java.home=C:/jdk-17
```

**Minecraft 1.19.2 必须使用 Java 17**，不要用 Java 21 或 25 跑这个工程。

## 二、在 IntelliJ IDEA 里编写和运行

工程已经打开并完成 Gradle 同步；IDEA 右上角的运行配置下拉框里有：

- **runClient** — 启动带模组的 Minecraft 客户端（最常用）
- **runServer** — 启动专用服务端
- **runData** — 运行数据生成器，生成到 `src/generated/resources`
- **runGameTestServer** — 自动运行 GameTest 后退出，用来验证功能

重新打开工程：**File → Open**，选择本文件所在的 `mod` 文件夹，等待 Gradle 同步。运行配置不见了就在终端运行 `.\gradlew.bat genIntellijRuns`，再在 Gradle 工具窗口点刷新。

### 在游戏里找到 FTC 标签页

1. 点 **runClient** 启动客户端。
2. 新建一个创造模式世界（或进入已有测试世界）。
3. 按 **E** 打开创造模式物品栏。顶部有页码 `1 / 2`，点右上角的 **>** 切到第 2 页。
4. 顶部标签栏最左边的红蓝菱形图标就是 **FTC** 标签页（鼠标悬停会显示 `FTC`）。点开它，从左到右是：FTC Heart、FTC海绵、FTC护栏、FTC花、FTC花巢、**FTC Starter Bot 机器人**、**FTC 驾驶控制器**、花粉球、红色花蜜球、蓝色花蜜球、**FTC 发射器**、**FTC 裁判刷怪蛋**、**红方观众刷怪蛋**、**蓝方观众刷怪蛋**、**FTC 比分大屏**、**FTC 重置方块**、**红方联盟 NPC 刷怪蛋**、**蓝方联盟 NPC 刷怪蛋**、**FTC 开始游戏方块**、**红方停车区**、**蓝方停车区**、**FTC 比赛计时器**、**FTC 模式调节方块**、**FTC 最佳成绩积分榜**、**FTC 比赛回放方块**，共 25 个物品。

> 1.19.2 原版已经有 12 个标签页，占满了第 1 页的 12 个位置，所以 Forge 会把模组新增的标签页放在顶部的下一页；切页按钮是游戏自动加的，不是 bug。

### FTC海绵的效果

- 从 FTC 标签页拿一个 FTC海绵放到地面，平时它是和普通方块一样高的完整方块（16/16 格，1.0 格高）。
- 让**掉落物**（按 Q 丢出的物品、发射器掉出的 ItemEntity）落在海绵上面。它会立刻被压下去：高度变成 **0.9 格（14.4/16，减少 10%）**。
- 这时碰撞箱、选中框、光照形状和方块模型都会一起变成 0.9 格高，掉落物也会落到这个更低的上表面。
- 捡走或移走掉落物后，海绵会在下一个游戏刻恢复到 1.0 格高。
- 目前只有 `ItemEntity`（掉落物）会触发；**玩家、动物等站在上面不会压缩**。物品提示写着 `软海绵：上方有掉落物时，高度会被压下 10%。`

![FTC海绵放在地面上（未压缩，完整一格高）](docs/screenshots/ftc-sponge-unpressed.png)

> 10% 的定义：`FtcSpongeBlock.PRESSED_HEIGHT = 0.9D` 控制碰撞箱，`ftc_sponge_pressed.json` 里的 `"to": [16, 14.4, 16]` 控制模型高度。以后要改压缩比例时，这两处要一起改。

### BIOBUZZ：护栏、花、花巢、三种球和计分玩法

工程使用 **1 格 = 24 in（60.95 cm）** 的比例：官方的场地软垫（TILE）正好是 24 in × 24 in，也就是我们之前做的 FTC海绵大小。以下尺寸来自官方 *BIOBUZZ presented by RTX Field Walkthrough*、*BIOBUZZ presented by RTX Game Animation* 和 *BIOBUZZ Competition Manual* 的 Section 9 ARENA；计分规则来自手册 Section 10.5（Table 10-2）。模型是按这些数据做的近似造型。

| 物品 | 官方参考尺寸 | 游戏里 |
| --- | --- | --- |
| FTC护栏 | 场地 Perimeter Kit 高 12.3 in（31.2 cm） | 0.5125 格高（8.2 像素）；薄透明板 + 深色上下横梁，自动连接四面 |
| FTC Flower | 顶环开口中心高 21.5 in（54.6 cm），挡板再高 1.25 in；顶开口直径约 4 in；底部取球口约 3.55 × 3.57 in；底环厚约 0.4 in | 约 0.97 格高的小型立式模型：4 根绿色管、金色顶环、紫色挡板、深色底环；**球仓最多 8 个球**，放进去的球会画在花内部 |
| FTC花巢（中央 HIVE） | 框架宽 49.46 in（125.65 cm）、深 38.95 in（98.95 cm）；枢轴高 43.95 in（111.65 cm）；最高处约 65.6 in（166.6 cm），底部约 30.6 in；每个 CELL 开口约 20 × 14 × 12 in | 约 2.06 格宽 × 1.62 格深 × 2.73 格高；需要占 2 格高，放下时自动放好上半部分；可朝四个方向摆放；**红/蓝两侧独立计数，8 球翻倒一次 +20 分** |
| Pollen Ball（花粉球） | 黄色小球，直径约 2.8 in（7.1 cm）；一场比赛有 40 个 | 小号黄色 Wiffle 球图标；飞行模型/碰撞体都较小；给 HIVE 充能 **+1** |
| Red / Blue Nectar Ball（红色/蓝色花蜜球） | 红色或蓝色大球，直径约 3.6 in（9.1 cm）；每场红、蓝各 8 个 | 大号红/蓝球图标；飞行模型/碰撞体明显更大；给 HIVE 充能 **+2**，因此 **4 个就翻倒** |

说明：

- **护栏**复用原版铁栏杆的连接逻辑，但高度改为 8.2/16 格。相邻护栏会连成一线；用 `/setblock` 放置时可以明确写 `north/south/east/west` 连接属性。它适合放在 FTC海绵铺成的 12×12 场地边缘。
- **花巢**放着时自动补齐上半部分，破坏其中任意一半，另一半也会消失。它的模型包含：四只半透明红/蓝叶仓（每色两只）、灰色 A 字形支架、横梁、黄色 BIOBUZZ 横幅、仿 AprilTag 标记贴纸。`facing` 决定正面朝向。为配合交互，碰撞/选中形状扩大到整座模型的范围，所以球能真正射到两侧的叶仓；但只有命中**上半部分朝上开口的 CELL**才会计数（手册 10.5.1 的 “LAUNCHING into the upward-facing CELL”）。
- **三种球**右键可以从手中投出。普通命中方块或实体后会回到掉落物形式，可以捡起来继续用；射进 FLOWER 会被花仓接住并计分，射进 HIVE 朝上 CELL 会被 CELL 接住并充能。HIVE 翻倒时 CELL 中保存的实际球（包括触发球）会从框体四周掉回场地地上，可再次被吸/投；比赛进行中出界的球自动回场。在生存模式投掷会消耗一个球，创造模式不消耗。投掷物实体 ID 是 `firstftc:ftc_ball`，颜色/贴图由它携带的物品决定。
- **远距离射击修复（本次更新）**：原版雪球的 1.5 速度、0.03 重力从 10 格外瞄准就会明显下坠，15 格已经低约 1.5 格，容易打到 HIVE 的下半部分。现在速度提高到 **3.2**、重力降到 **0.006**（`FtcBallItem.THROW_SPEED` / `FtcBallProjectile.GRAVITY`），并给 HIVE 的朝上 CELL 增加独立的线段扫掠检测，修复模型伸出 1×1 方块列时原版射线检测漏掉侧向远球的问题。自动测试中从 **19 格** 外直接瞄准亮色 CELL 的花粉球可以命中并充能。
- **大小球确实不同**：黄球是 12×12 像素主体，红/蓝大球铺满 16×16 并带更大的高光/孔洞；`FtcBallRenderer` 让飞行中的大球 scale=1.25、小球 scale=0.78；投掷物的碰撞直径也分别是 **0.38 格（大）** 和 **0.24 格（小）**。

#### 在游戏里怎么玩：放球、射球、翻转、得分

**FLOWER（花）**

1. 从 FTC 标签页拿一朵 FTC花放在地上，再拿任意一种球（花粉球、红色花蜜球或蓝色花蜜球）。
2. **拿着球对着花右键**：球会从顶部落进花里，花内部会显示叠起来的球；每朵花最多装 **8** 个球。生存模式消耗一个球，创造模式不消耗。花满时会提示 `This FLOWER is full.`
3. **空手对着花右键**：从花最底部取出一个球；只有最底部的球是 **POLLEN（花粉球）** 时才能取出，NECTAR 不能从底部取。被取出的球会放回物品栏（放不下就掉在脚边）。
4. 也可以把球**投**进花里：飞行的球直接命中花时会自动进入球仓，不会掉回地上。
5. 花的分数是**实时**计算的，每次放球/取球都会重新按官方 FLOWER 规则调整：
   - **FLOWER Owner**：花里位置最高的那颗 **NECTAR**（红或蓝）的联盟拥有这朵花；拥有者得到花里**每一个球 2 分**（花粉和两种花蜜都算，不管是谁放进去的）。
   - **Bottom NECTAR Bonus**：花里位置最低的那颗 **NECTAR** 的联盟额外得 **5 分**。
   - 如果花里只有花粉、没有任何 NECTAR，则暂时 **0 分**。之后放入 NECTAR 就会开始计分；新放入更高位置的 NECTAR 可能改变拥有者，取走底部花粉也可能改变最低 NECTAR 的归属，分数会随之立刻重新计算。

> 高低按放入顺序：先放的在底部，后放的在顶部。“最高的 NECTAR”只看 NECTAR 之间的顺序，中间夹着花粉不影响。

**HIVE（花巢）**

1. 把 FTC花巢放在地上（它会自动占上方一格并补齐上半部分）。模型有红色和蓝色两侧，每侧各有一个朝上的 CELL（亮色）和一个朝下的 CELL（暗色）。
2. 可以站在远处，用**右键投掷球**（黄色花粉球、红色花蜜球、蓝色花蜜球都计数），让球撞到花巢某一侧的**上半部分 CELL（亮色、开口朝上的那个）**。只有命中朝上 CELL 的球才会被接住、存进该侧的球仓并计数。注意：你瞄准的是红色那一半，就由红色 HIVE 计数；蓝色同理。打在暗色的朝下 CELL 上不计数，球会像普通命中一样掉在地上。
3. 每进一球，对应颜色按球的大小加充能：**黄色小球 +1，红色/蓝色花蜜大球 +2**。屏幕底部 action bar 会显示累计值，例如 `RED HIVE: 2/8`（一个大球之后）或 `RED HIVE: 6/8`（三个大球之后）。所以 **8 个黄球** 或 **4 个花蜜大球**（也可以混合，例如 2 大 + 4 小）都会达到 8。
4. **充能累计到 8**时：该颜色的 HIVE **翻倒**——它的上下两个 CELL 交换位置，原来朝上的变成朝下（暗色），原来朝下的变成朝上（亮色，仍在花巢上方，方便继续射击）；同时该联盟的记分牌 **+20 分**，这个颜色的充能从 0 重新开始。进入该侧 CELL 的实际球（含触发球）全部从 HIVE 四周重新掉到地面：例如8个花粉球就掉8个花粉球，4个蓝花蜜球就掉4个蓝花蜜球，混合球则保留各自种类并逐个掉出。这个存储列表会随方块实体 NBT 保存，重开世界不会丢。
5. 红色和蓝色的充能、翻转状态彼此独立：可以先翻红再翻蓝，也可以反复翻同一个颜色的 HIVE。每翻一次 +20；没有 90 秒自动/暂停计时，30 秒 AUTO 与 2 分钟 TELEOP 的 20 分按同一个自动动作处理。

**记分牌和命令**

- 进入世界后屏幕右侧会出现原版侧边栏，标题 **BIOBUZZ**，下面两行是 `RED` 和 `BLUE` 的总分。分数保存在世界存档里，退出重进不会丢；多名玩家/局域网客户端都能看到同一个记分牌。
- 分数的显示和计算由服务端进行；不装本模组的客户端看不到自定义方块，但装同一个 JAR 的客户端都显示一致。

| 命令 | 作用 |
| --- | --- |
| `/biobuzz rules` | 在聊天栏显示计分规则摘要 |
| `/biobuzz status` | 显示当前 RED / BLUE 分数 |
| `/biobuzz add <red\|blue> <points>` | 手动给某队加分或减分（用于还没自动化的人工判分，例如 GARDEN / PARK；需要 OP 权限，单人世界要开作弊） |
| `/biobuzz end` | 比赛结束结算：把当前每个 HIVE 朝上 CELL 里还没触发翻倒的球按每个 **+2 分** 给对应颜色，然后把充能清零。这里按**实际球数**算：1 个花蜜大球虽然值 2 点充能，结束结算时仍是 1 颗球 +2 分。（不会移除花里的球；花分已经实时算过了） |
| `/biobuzz reset` | 把 RED/BLUE 总分清零，清空**当前已加载**的花里的球，并把已加载 HIVE 的充能、翻转状态复位；用来开始下一局 |

**分数表（手册 Section 10.5 / Table 10-2 中已实现的部分）**

| 事件 | 分数 | 本模组里如何得到 |
| --- | ---: | --- |
| HIVE TIP（AUTO / TELEOP 都是 20） | **+20 / 次** | 某颜色 HIVE 的充能累计到 8 点时自动加给该颜色（黄球 +1，大球 +2） |
| 朝上 CELL 里剩余的 POLLEN / NECTAR（比赛结束） | +2 / 个 | 用 `/biobuzz end` 按实际剩余球数结算，不按充能点数 |
| Bottom NECTAR Bonus | +5 / 朵花 | 花里最低 NECTAR 所属联盟，实时计入 |
| 属于拥有者的 FLOWER 里的每个 POLLEN / NECTAR | +2 / 个 | 拥有者实时计入所有在花里的球 |

> **手动判分/未自动化的部分**：官方手册还有 GARDEN（花园区每个球 +1）、LEAVE（自动阶段离开 +3）、PARK（自动/手动停靠各 +5）、SWARM / POLLINATOR 排名点、以及比赛胜负。现在有可驾驶的 Starter Bot 了，但它没有自动识别停车区/花园的 AI，也没有官方 GARDEN/LOADING ZONE 方块，所以这些仍可用 `/biobuzz add` 手动记录分数。本模组也没有做 30 秒 AUTO → 8 秒转换 → 2 分钟 TELEOP 的计时器或裁判暂停。

### FTC Starter Bot 驾驶机器人 \& Driver Controller（本次新增）

**参考的官方 StarterBot**

FIRST 官方把 2026–2027 BIOBUZZ 的低门槛入门竞速机器人叫作 **StarterBot**，和 AndyMark、goBILDA、REV Robotics、Studica 合作提供了四套设计资源。这里采用的是 [官方 Robot and Team Resources 页面](https://ftc-resources.firstinspires.org/ftc/archive/2027/team) 列出的 [goBILDA 2026–2027 FTC StarterBot Resource Guide](https://www.gobilda.com/ftc-starter-bot-resource-guide-2026-2027-season/) 的外观与结构参考，并看了官方 [StarterBot Overview (BIOBUZZ)](https://youtu.be/UXOh-F85t0o) 和 BIOBUZZ [Game Animation](https://www.youtube.com/watch?v=sUH3z5a5S9I&t=101s)、[Novi Qualifier 2026 – Q34 实拍比赛](https://www.youtube.com/watch?v=YaZp9gh5xCE)。

goBILDA 的官方尺寸图给的是约 **452 mm 宽** 的车体。Minecraft 模型保留了这些一眼能认出的特征：

- 四个黑色 **mecanum（全向）轮**，带金色/黄色轮毂；
- 银色多孔 goBILDA U-channel 机架，前后横梁与底盘护板；
- 前方横跨整个车宽的 **GripForce Gecko 风格采集滚轮** 和两侧小滚轮；
- 从后方高立板向前下方倾斜的四层 **球料槽/挡板**；
- 右侧的大号 **飞轮发射器**（黑色辐条轮）与黄色 goBILDA 电机；
- 左侧灰黑色 **电池盒**、右侧 **Control Hub 控制模块与状态灯**、黄色电机/齿轮点缀和 `BIOBUZZ` 尾部标签。

它在游戏里的可见模型约 **0.98 格宽 × 0.80 格深 × 0.84 格高**（`FtcStarterBotRenderer.MODEL_SCALE = 0.78`；实车 17.8 in 宽换成 24 in/格约 0.74 格，为游戏可读性略放大）。实体碰撞箱是 1.0 × 0.95 格。

**上手步骤**

1. 打开 **FTC** 创造标签页，取出 **FTC Starter Bot 机器人**（机器人物品，不是方块物品）和 **FTC 驾驶控制器**。
2. 拿着机器人物品右键：会在你面前约 1.7 格处部署一台实体机器人，朝向和你一致；它在创造模式不消耗，生存模式消耗一个物品。
3. **装球**：拿着花粉球、红色花蜜球或蓝色花蜜球，对着机器人右键。会把手里整组球装进料仓（最多 **4** 球），创造模式不扣物品，生存模式扣。三种球可混合装填，按装入/堆叠顺序依次发射。**已经上车时也可以装填**：把快捷栏切到球，拿着球右键会把球装进机器人（不会当手投球丢出去）；切回控制器再右键即可发射。
4. **上车驾驶**：拿着 **FTC 驾驶控制器** 对机器人右键。你坐到机器人上，屏幕底部显示操作提示。
5. **移动**：
   - **W / S**：沿车头方向前进 / 后退；
   - **A / D**：左 / 右横移（mecanum 全向轮就是能做这个）；
   - **鼠标**：转动视角/车头方向；
   - 机器人像玩家一样受重力与方块碰撞影响，但**不能跨越 0.5125 格高的 FTC 护栏**（`maxUpStep = 0.0` 已关闭自动上台阶）；它不会被普通攻击伤害、不会自行乱跑也不会消失。
6. **机器人发射（抛物线 shooter）**：**坐在机器人上时拿着控制器右键**，或者更简单地 **拿着 FTC 发射器按 B**。它会从料仓取出一颗球，沿你的准星方向以 **0.5 初速、0.04 重力**的慢速高弧线射出；这就是会明显上升、越过最高点再下落的抛物线，专门用于 HIVE/FLOWER 计分。需要适当抬高准星（直瞄近处也会有小弧线下坠）；AI NPC 会自动求解约55°的弧线。屏幕底部会告诉你射出了什么、剩多少球。料仓空了会提示装填；此时按 Shift 下车，拿球右键机器人重新装填后再用控制器上车即可。
7. **下车**：按 **Shift**。机器人留在原地，控制器不消耗。
8. **收起来**：不骑的时候 **Shift + 右键** 机器人，会把它收回成 FTC Starter Bot 物品，同时把料仓里剩余的球掉在地上。机器人内置 4 球料仓会随实体 NBT 保存。

**自动采集（本次更新）**

- 只要**有人驾驶**（不是停着的机器人），机器人会自动工作：
  - **地上掉落球**：吸起机器人周围约 1.75 格内的 `ItemEntity` 球堆，整组放进料仓（受 **4 球总容量**限制）。捡起时会播放 pickup 音效，并显示 `Intake picked up N balls - hopper X/4`。
  - **FLOWER 里的球**：开到花旁边，机器人底部采集口会自动从花的最底部**每刻吸走 1 颗球**，最多吸满 4 球或把花吸空。可以吸走 POLLEN、红色/蓝色 NECTAR；被吸走的球从花记分中移除，花分立即重算。
- 机器人未骑乘、停着或料仓满时不会继续吸；因此不会把无人场的球自动收光。
- 手动方式仍然可用：下车站着拿任意球右键机器人，或者坐着时切到球物品右键装填；也可以直接开过去用自动采集。之后拿控制器右键机器人发射即可。

**FTC 发射器与 B 键（本次新增）**

- 物品：**FTC 发射器**（`firstftc:ftc_launcher`）。**不用右键**：把它拿在主手或副手，按 **B** 就发射。
- **驾驶机器人时**：如果机器人料仓有球，B 键优先让机器人料仓发一颗（球从玩家视线方向射出，沿用同一个 `FtcBallProjectile` 和计分）。
- **步行时 / 机器人料仓为空时**：从你的背包或副手取一颗花粉/红色 NECTAR/蓝色 NECTAR 直接发射。生存模式每发消耗 1 个，创造模式不扣；没有任何球时 action bar 提示 `Launcher empty ...`。
- 显示 `Launcher fired ... - N balls left in inventory.` 就说明发射成功；`Fired ... - N balls left.` 表示用的是机器人料仓。
- 原来的控制器右键发射仍然保留。B 键默认绑定写在 `FtcKeyBindings.LAUNCHER_FIRE`，可在 Minecraft 的 **Options → Controls → Key Binds** 里搜索 **FirstFTC** 修改。
- 按键只负责在客户端发一个空 payload 的 `FireLauncherMessage`，服务端 `FtcNetwork` 收到后会重新检查“玩家手里真的拿着发射器”，再执行 `FtcLauncherItem.fire`，不会凭空让没有发射器的玩家开火。

**围栏阻挡、4 球料仓与实时观众（本次更新）**

- **小车过不了围栏**：`FtcRobotEntity.maxUpStep` 从 1.0 改为 **0.0**，因此高度只有 0.5125 格的 FTC护栏不再是“可以跨过去的小坎”，而是对小车生效的边界。GameTest 把护栏摆在机器人正前方、模拟按住 W 30 tick，验证机器人被挡在护栏前且不会爬上去。
- **车里只能有 4 个球**：`FtcRobotEntity.AMMO_CAPACITY = 4`。手动装填、骑乘中拿球装填、自动采集都受这个上限约束；满仓时多出来的球留在手里/地上/花里，不会凭空消失。发射一颗后空出位置，才能继续装下一颗。相关提示里的数量也自动变成 `X/4`。
- **三名场边 NPC**：

  | 生物 | 实体 ID | 刷怪蛋物品 ID | 反应 |
  |---|---|---|---|
  | FTC 裁判 | `firstftc:referee` | `firstftc:referee_spawn_egg` | 任意一队涨分都举臂示意、吹哨欢呼 |
  | 红方观众 | `firstftc:red_alliance_fan` | `firstftc:red_alliance_fan_spawn_egg` | RED 涨分时双臂高举欢呼；BLUE 涨分时低头、垂手失落 |
  | 蓝方观众 | `firstftc:blue_alliance_fan` | `firstftc:blue_alliance_fan_spawn_egg` | BLUE 涨分时双臂高举欢呼；RED 涨分时低头、垂手失落 |

- 三个刷怪蛋都在 FTC 创造标签页中、紧跟在 FTC 发射器之后。也可以直接 `/summon firstftc:referee`、`/summon firstftc:red_alliance_fan`、`/summon firstftc:blue_alliance_fan`。它们不会自然生成，不会被普通距离清除，也不会自行计分。
- **实时反应**：每只 NPC 每 5 tick 读取一次真实的 BIOBUZZ 记分牌 RED/BLUE 分数（HIVE 翻倒 +20、FLOWER 计分、`/biobuzz add` 等所有得分路径都会触发）。发现得分变化的同一/下一 tick，服务端把反应状态写入 `SynchedEntityData` 同步到客户端：观众双手举起挥动、左右晃身并蹦动双腿，裁判举右手指向得分方向；落后方转成低头、身体前倾、双臂垂下的失落动作。欢呼约 100 tick（5 秒），失落约 70 tick（3.5 秒），之后回到待机。为了坐满看台时不把声音和粒子放大几百倍，每只观众都会切换姿态，但只有部分观众随机播放村民欢呼/叹气音效并放出绿色 HAPPY_VILLAGER 或灰色 SMOKE 粒子。观众实体 `isPushable=false`，不会被路过的玩家推下座位。
- 反应只跟随**分数增加**；`/biobuzz reset` 等负变化不会触发假庆祝，NPC 之后仍会继续跟进新的得分。它们会转头看附近的玩家，但不会主动移动或参与计分。

**FTC 比分大屏（本次新增）**

- 物品/方块 ID：**`firstftc:ftc_score_screen`**，排在 FTC 标签页重置方块前（第 15 个物品）。放一个方块就会在它上方出现一整块自发光电子屏，无需再拼 5×2.5 格的墙。放置时会自动面向玩家（方块状态 `facing`，可用 `/setblock ... firstftc:ftc_score_screen[facing=west]` 指定）。
- 屏幕本体是 `FtcScoreScreenRenderer` 绘制的世界内面板：深色金属边框、蓝色/红色队伍分区、中央金色分隔线，上方标题 `BIOBUZZ LIVE SCORE`，两栏分别显示大号 `BLUE` 和 `RED` 分数。面板纹理在 `textures/block/ftc_score_screen_panel.png`，控制台方块纹理在 `textures/block/ftc_score_screen.png`。
- **实时更新**：渲染器每一帧从客户端记分牌的 `biobuzz` 目标读取 RED/BLUE 分数并直接画出来；HIVE 翻倒 +20、FLOWER 计分、`/biobuzz add`、`/biobuzz reset` 之后下一帧数字就会更新，不需要额外网络包。比分是 0 时显示 `0`，两位数/三位数会自动缩放保持居中。
- 也可以右键大屏的控制台方块，在聊天栏得到 `BIOBUZZ live scores — BLUE X | RED Y` 的文字读数。
- 大屏本身是 1×1 格的控制台方块（有完整方块碰撞），电子屏是它朝向前的 5×2.5 格自发光渲染面板（从底部中点向上伸，离控制台最前面的面约 0.06 格），没有额外碰撞箱。屏幕内容不受光照影响，夜间也亮；从背面看也可见（无背面剔除）。

**在 `run/saves/building` 体育场里的实装**

- 大屏控制台放在东侧看台顶部中央：方块坐标 **`(24, -51, -12)`**，`facing=west`，朝向西边球场。它取代了该位置的黄色地毯座席；电子屏从 `Y=-50` 延伸到 `Y=-47.5`，宽度覆盖 `Z=-14 .. -9`，悬浮于东侧看台上方。
- 7 层新增看台的红/蓝座位已全部坐满：**427 名红方观众 + 427 名蓝方观众 = 854 名**，另有原存档里的 2 名裁判保留在场边。看台最底层仍由原来的两层纯白石英台阶作为通道，中央 13 个金色座席保留为中线通道。
- 观众按座位颜色分队，全部站在 `Y=-56.9375 .. -50.9375` 的彩色地毯座面上，面朝球场中心并略微俯视球场；每个观众使用 `NoAI:1b,Invulnerable:1b,PersistenceRequired:1b`，位置固定、不会掉下去或被挤走。蓝/红观众的反应动画仍由 `FtcSpectatorEntity.tick` 驱动，分数变化时 854 人一起举手或低头。
- 该存档里的数据包 `datapacks/biobuzz_finish` 保存了这次施工用的函数：`/function biobuzz_build:finish_stadium`（看台）、`finish_facade`（外立面腰线）、`fill_crowd`（坐满观众）。它们不是模组运行所必需，可以留着或删掉。

**FTC 2v2 比赛、开始游戏方块和联盟 NPC（本次新增）**

- 新增方块/物品 **`firstftc:ftc_start_block`（FTC 开始游戏方块）**，FTC 标签页第 19 个物品（其后是红/蓝停车区）。金边深蓝金属底、红/蓝大圆按钮和白色播放三角；`side=red|blue`、`running=true|false` 两个方块状态。非运行亮度 7，运行时亮度 15。已有模型、掉落和镐可挖掘标签。
- **选边**：潜行并右键开始方块，按钮在红方/蓝方间切换；聊天栏会提示当前选择的联盟。按普通右键（不潜行）则以当前边的按钮颜色开赛，默认红色。方块放置时也会在聊天里说明这两个操作。`firstftc:ftc_start_block` 已在 `building` 的 **`(6, -60, -22)`**（重置方块旁边）以及 FTC 世界模板中。实际 `building` 存档的比分仍是你当时打的 **20:20**，没有被这次安装或测试重置。
- **参赛阵容**：开始方块总是以发起选边的玩家为中心组成严格 2v2。若你选红方：你驾驶的自动发放机器人 + 一名红色 `red_alliance_npc` 队友，对阵两名蓝色 `blue_alliance_npc`；选蓝方则镜像。三名 NPC 与你的 Player Bot 都带 `ftc_match_robot` 标签和红/蓝/车道标签；旧一场的机器人在新一场/重置时自动清理。手动用刷怪蛋生成的独立联盟 NPC 也保留为可随时召唤的自主机器人（红色模型带红色名字、蓝色模型带蓝色名字）。
- **阶段时钟**：普通右键开始后进入 **AUTO 自动阶段 30 秒 = 600 ticks**。期间玩家会从座位上下来、不能驾驶自己的机器人；三台 NPC 和你的机器人自动工作。到 0:30 时管理员自动把你**放回你的机器人驾驶位**，并自动选中/发放 `FTC Driver Controller`，进入 **TELEOP 手动阶段 2 分钟 = 2,400 ticks**：你可用 W/A/S/D 驾驶和右键控制器发射，三台 NPC 继续自主捡球/发射。每 tick 的任务用世界 `gameTime` 推进，阶段可持续；屏幕底部动作栏每秒显示 `FTC 2v2 · AUTO 自动 / TELEOP 手动 · 倒计时 | BLUE 分数 — RED 分数`，阶段切换和比赛结束在聊天栏提示。到 0:00 自动结束、停止发射、公布最终比分并把 `running` 设回 false。这里实现的是用户要求的 30 秒 + 2 分钟两段，不含官方手册的额外 8 秒转换阶段。
- **箱子里的球真的被倒到地上**：开赛时 `FtcMatchManager.captureChestStock` 先记住 24 格范围内箱子的原始球库存（第一次开赛快照存入 `data/firstftc_match.dat` 的 `ChestStock`），`drainSupplyChests` 真正把这些箱子里的 `FtcBallItem` 移出（原槽变空，保留箱子）。当前场馆的两个浮空箱原始库存是：红色箱 `( -2,-61,-17 )` 8 个花粉球 + 4 个红色花蜜球，蓝色箱 `(12,-61,-7)` 8 个花粉球 + 4 个蓝色花蜜球，共 **24 个球**（红/蓝各 12）。每个球被拆成单个 `ItemEntity` 撒在场地内的两条收集车道上：红色 `(1.3,-11.5)` 和 `(3.7,-11.5)` 附近，蓝色 `(9.7,-11.5)` 和 `(7.3,-11.5)` 附近，每队12球平均分到两车道（每道6球=4花粉+2花蜜）。球实体带 `ftc_match_supply` 和车道标签，普通玩家在地面或车上都不能顺走，只能由对应车道的机器人采集；重置或下一场时会把地面剩余供给清掉并恢复箱中原始库存。实测日志 `supply[red=12, blue=12]`；第二次开赛仍得到12+12，证明重置/结束回填生效。若自定义世界附近没有含球的箱子，则回退为官方式每台机器人预装4球的备用规则并提示玩家。
- **每个 FLOWER 开局 4 个花粉球**：`resetAll` 清空后，`FtcFlowerBlockEntity.fillLoadedWithPollen(server, 4)` 给所有已加载 FLOWER 逐朵放入恰好 **4 个 POLLEN**（单球、不直接加分；仅有花粉时 `getProjectedPoints()` 为 {0,0}）。实测一场开赛日志 `flowers filled=4 (4 pollen each)`。机器人去花边时用底部采集口每次吸走一颗，吸完后花里归零；不会在开赛时把花分错误加给任何一队。
- **机器人自己开车捡球**：所有四台比赛机器人出生时料仓为空，位于红方西侧 `(2.5,-60,-9)`/`(2.5,-60,-14)`、蓝方东侧 `(8.5,-60,-9)`/`(8.5,-60,-14)` 的起始位。`FtcMatchManager.tickRobots` 给每台一个 `RobotBrain`：料仓未满就去自己车道的最近地面球；到达吸取范围后由 `FtcRobotEntity.collectNearbyBalls` 自动把球进自己的4球料仓；装到4个后回起始位，按每30 tick一发用真实 `FtcBallProjectile` 朝己方颜色的 HIVE 朝上 CELL 发射（有弹道扫描求解）；弹仓打空后再开车出去捡剩余地面球，地面自己的球捡完后会去最近的、还有球的 FLOWER 旁边继续吸。`FtcRobotEntity.travel` 新增 `autonomousForward` 分支，通过正常 `LivingEntity.travel` 移动和碰撞解析实现；这不是瞬移，也不是只站着打靶。NPC 机器人全程自主；玩家机器人在 AUTO 只自动捡球/回位并保留满弹仓（不自动开火，留给你在 TELEOP 手动使用），所以不会出现“自动阶段把球全打光、手动没球可射”。实测从高空看四台机器人离开起始位到达球堆，自动阶段出现 RED/BLUE HIVE TIP +20，随后进入 TELEOP 2:00，玩家可 W 驾驶与右键控制器发射；重置后四台比赛机器人和地面球被清理。当前寻路是固定 BIOBUZZ 场地的车道/直线转向式，不含通用 A* 绕障或完整官方 OpMode。
- **机器人吸球不进玩家背包**：`FtcRobotEntity.collectNearbyBalls` 现在每 tick 在服务端运行，不再要求有玩家骑乘；没人坐的 NPC 也会自己吸。地面吸力从原来的 1.75 格膨胀收窄到 0.95 格膨胀（约 1.45 格半径），所以要先开近才能吸；花底部每次取一颗仍保留。`FtcRobotPickupGuard.onEntityItemPickup` 监听 Forge `EntityItemPickupEvent`：玩家正骑着 `FtcRobotEntity` 时，所有 `FtcBallItem` 的原版进背包拾取被取消，交给机器人自己的料仓逻辑；带 `ftc_match_supply` 标签的比赛供给球即使玩家步行也不可拾取。机器人料仓满时球会留在地上，不会改道到玩家背包。原有 `FtcBallItem.use` 的手持球右键装填、`FtcRobotEntity.loadAmmo` 的料仓操作不变。

**本次追加：HIVE 翻倒吐球与出界回场**

- **HIVE 记住每一颗实际球**：`FtcHiveBlockEntity` 新增 `redStored` / `blueStored` 两个实际 `ItemStack` 列表。`handleBallHit` 在加权充能之外，把每个进 CELL 的球（花粉、红/蓝花蜜都保留原物品类型）先存入对应颜色列表；触发翻倒的那一颗也加入后再结算。存球的 NBT 键为 `RedStoredBalls` / `BlueStoredBalls`，随世界保存。`/biobuzz reset` 清空不喷出；旧存档没有列表键时用原 `RedBalls/BlueBalls` 数量补成花粉球以兼容。
- **翻倒时真的倒在地上**：达到8点翻倒时，`spillStoredBalls` 把该侧列表里的每一颗球作为单独的 `ItemEntity` 从 HIVE 框四周（半径约1.75格的圆环，避开矩形框角，仍在内场护栏内）向上/向外抛出并受重力落到地面。掉出的物品种类和个数完全保持：8花粉→8个小黄球，4大蓝花蜜→4个大蓝球，混合→各类型逐个滚出。落地的球不带车队保留标签，8 tick 后可被任意玩家/机器人捡，机器人缺弹时会把它们当作自由球追过去吸。GameTest 检查了8小、4大和混合球类型保留。
- **比赛期间出界回场**：`FtcMatchManager.onServerTick` 在比赛 active 的每个 tick 末尾调用 `recoverOutOfBoundsBalls(level, data.hivePos)`。安全内场是相对 HIVE 中心的 ±4.55 格方块区（护栏内缩），约地面高度；对每个 `FtcBallItem` 的 ItemEntity 和每个飞行中的 FtcBallProjectile 检测：
  - 掉落的球实体在界外（或卡在界外/落在地面以上超过1.5格，比如 HIVE 顶部）：把同一个 ItemEntity 重置到八处安全回场点之一（绕 HIVE 的固定内场格，按顺序轮转），清速度、取消重力、恢复可拾取，不改变球的种类/数量；
  - 飞行中的球飞出边界：收回该投掷物并以其携带的实际物品在安全回场点生成一个普通可拾取球；不会丢球也不会复制；
  - 已经在内场中的球不移动；出界回场得到的球不带保留标签，因此普通玩家和缺弹机器人都能捡；被机器人吸走后继续由 AI 用于装填/瞄准发射，形成可回收的比赛循环。
  - 只在比赛 active 时生效；`/biobuzz reset`/重置方块会清场，非比赛时投出界外仍保持原版掉落方式。GameTest 分别验证：界外掉落球被移动回场内且类型不变、场内球不动、界外飞行球被替换为场内的实际蓝花蜜球。

**本次追加：红/蓝停车区（终场 +20）与机器人压海绵**

- **两个新方块**：`firstftc:red_parking_zone`（红方停车区）和 `firstftc:blue_parking_zone`（蓝方停车区）。深色防滑底、红/蓝主板、白色大 P 和黄色警示边；完整方块碰撞、亮度3、轻敲羊毛音效、生存可正常挖掘掉落自身。二者追加在 FTC 标签页末尾（第20、21个物品），有中文/英文名和提示。它们不是装饰：只在**比赛终场**参与停车结算。
- **场馆安装位置（已更正）**：上一版误放到 `(1,-61,-9)`、`(1,-61,-14)`、`(9,-61,-9)`、`(9,-61,-14)` 的四块已全部还原为 `firstftc:ftc_sponge`。以你最后确认正确的截图为准，现在是两条各3格的停车带（方块类型仍只有红/蓝两种）：**蓝方** `(1,-61,-7)`、`(2,-61,-7)`、`(3,-61,-7)`（世界坐标，地板层）；**红方** `(7,-61,-17)`、`(8,-61,-17)`、`(9,-61,-17)`。红带在东北侧边界、蓝带在西南偏南侧边界。四台机器人起始位仍是海绵格 `x=2`（红）/`x=8`（蓝）、`z=-9/-14`，机器人必须自己开到三格宽的同色 P 垫上。原始 `building`、演示 `New World (1)`、`New World (2)` 和 FTC 世界模板都已安装这六块垫；`New World (3)` 中你亲手摆的六块位置本来就正确，没有被改写或重置。模板调色板54种、方块数/实体数不变；原 `building` 的20:20和先前内容未动。
- **终场判定与分数**：`FtcMatchManager.finishMatch` 在 TELEOP 时钟归零时、最终聊天公告前调用 `awardParkingBonus`。`isRobotOnOwnParkingZone` 只看带 `ftc_match_robot` 标签的存活正式比赛机器人（你的 Player Bot 和三台 NPC）：用机器人包围盒的水平足迹与脚下层 `floor(robotY-0.1)` 的停车区方块做**正面积相交**（至少部分进入，压线一点点也算），且必须是同联盟颜色。红车在蓝垫、蓝车在红垫、普通观众/非比赛机器人都不得分。每停好一台给所属联盟 **+20分**（按你的要求采用20，而非官方手册的5）；若两台的己方机器人都停好则该联盟得 +40。测试中2台红车（1台完全在垫上、1台只部分压线）给了 RED +40，蓝NPC停蓝垫给 BLUE +20。
- **终局停车流程（目标已随布局更正）**：`PARKING_RETURN_SECONDS=10`、`PARKING_RETURN_TICKS=200`。TELEOP 剩余10秒时动作栏/聊天发出一次“回停车区”提示（`message.firstftc.parking_return_window`），三台 NPC 停止寻球/发射并开向新布局中的三格同色停车带：`parkingSlot` 在 HIVE `(5,-60,-12)` 时，RED lane0 → 右格 `(9.5,-16.5)`、lane1 → 左格 `(7.5,-16.5)`；BLUE lane0 → 右格 `(3.5,-6.5)`、lane1 → 左格 `(1.5,-6.5)`，中格留给宽车身/备用。你的机器人仍是手动驾驶，需要你把它开上己方颜色的 P 垫。到 0:00 时 `finishMatch` 先独立完成停车判定并加分，再发最终比分公告 `PARK BONUS ...` 和 `FTC match complete`。提前点重置方块不算终场、不授予停车分；`/biobuzz rules` 也加入了 PARK +20 说明。
- **海绵感应机器人**：`FtcSpongeBlockEntity.hasWeightAbove` 原先只找 `ItemEntity`；现在在同一搜索体积（海绵顶以上到上方2格）里同时检查存活的 `FtcRobotEntity`。普通 Starter Bot、玩家驾驶的机器人和红/蓝联盟 NPC 都继承它，所以机器人停/开在海绵上时会立刻把下面海绵压到 `pressed=true`、碰撞高度1.0→0.9（下降10%），离开后回弹。普通玩家、观众和原版生物不触发；原有掉落物压海绵逻辑保留。自主 `FtcRobotEntity.travel` 分支设 `maxUpStep=0.20`，足够从自己压低的0.1格坎驶出，但仍远低于0.5125格护栏，不会越栏。模板的121个内场地板格中，6格停车垫是硬垫不压缩，其余仍为 FTC 海绵，因此四台机器人起点和行驶路径都会被压下去。

**本次追加：shooter 抛物线弹道与停车区位置更正**

- **停车区按最后截图更正**：上一轮我把红/蓝各两块放到了靠起始位内侧的错误位置，理解错了。你确认的截图才是正确布局：蓝三连 `(1..3,-61,-7)`、红三连 `(7..9,-61,-17)`。已把 `building`、`New World (1)`、`New World (2)` 和 `ftc_arena.nbt` 里的旧四块全部还原为 FTC 海绵，并改为上述六块（仅两个方块类型，每队三格宽）。`New World (3)` 是你当前正在玩的存档，六块本来就是对的；我没有写入、改分或关闭这个窗口。AI `parkingSlot` 也同步改为红 lane0→9.5/lane1→7.5（z=-16.5）、蓝 lane0→3.5/lane1→1.5（z=-6.5），不再开往旧位置。
- **shooter 不再是直线快球**：`FtcBallProjectile` 新增同步的 `DATA_GRAVITY`，默认手投仍是0.006；调用 `setShooterArc()` 后变 `SHOOTER_GRAVITY=0.040`。shooter 初速从3.2改成 `SHOOTER_SPEED=0.50` blocks/tick，每 tick先按0.99衰减，再扣0.04重力，所以出膛后先明显上升到顶点、再弯曲下落。玩家**控制器右键发射**（`FtcRobotEntity.launchBall`）和 **FTC发射器按B**（`FtcLauncherItem.fire`，包括骑在机器人上用弹仓）都调用 `setShooterArc()` 并用新速度。动画在客户端也用同步后的重力做同样抛物线预测，不会一边直一边弯。
- **AI 抛物线瞄准**：`FtcMatchManager.solveAim` 用同一套 `0.5`速度、`0.04`重力、`0.99`阻力逐步积分，枚举仰角并优先选最接近55°的合法命中弧线，不再选最低掠射角。场馆四个起始位到对应颜色HIVE朝上CELL约3.1格水平距离：55°发射约16 tick命中，轨迹最高点比出膛高约2.16格，随后下落穿过CELL；机器人抬头角度也同步设为-55°仰角。玩家手动 shooter 需适当抬高准星，慢速高抛比过去更明显。
- **保留手投精准度**：直接用球物品右键手投仍走旧的 `THROW_SPEED=3.2`、`GRAVITY=0.006`，所以此前19格远投回归测试仍通过；只有 NPC 自动 shooter、机器人控制器发射、FTC发射器采用新抛物线。若你希望手投也统一成抛物线，可以把默认重力/速度也切换，但会让原有手动远投需要更大提前量。

**本次追加：FTC 比赛计时器与不可翻越的护栏**

- **计时器新方块**：`firstftc:ftc_match_timer`（FTC 比赛计时器）在 FTC 创造标签页第22个物品，是深蓝金属壳、金色警示边、青色LED和小时钟图案的完整方块，放置后朝向放置者。模型/物品图标/中文英文名/提示/镐可挖掘/掉落自身都已加入。它的方块实体 `FtcMatchTimerBlockEntity` 已注册，客户端 `FtcMatchTimerRenderer` 在底座上方绘制 4.2×2.1 格自发光数字牌（256×128面板纹理）。
- **场馆中的位置**：`(3,-60,-22)`，即北侧走道、开始方块 `(6,-60,-22)` 西侧约3格，朝向 `facing=south` 看着球场。原始`building`、`New World (1)`、`New World (2)`、`New World (3)` 和 `ftc_arena.nbt` 都已安装。模板 palette 现为56（计时器加入时55，随后又加入模式调节方块），blocks仍8605、entities仍862，带NBT的方块124个（已同时清掉之前替换停车垫时遗留的旧海绵BE标签；四个世界也已移除6个停车位置的陈旧海绵方块实体，仅保留真正的计时器BE）。
- **2:30 总计时怎么走**：`FtcMatchTimerBlockEntity.TOTAL_MATCH_SECONDS=150`。服务端每刻读取 `FtcMatchSavedData`：AUTO阶段显示 `ceil((phaseEnd-now + TELEOP_TICKS)/20)`，即从150开始；到AUTO剩0时总剩余正好120，进入TELEOP后显示 `ceil((phaseEnd-now)/20)`，从2:00继续到0:00。不在比赛时默认显示 **READY / 02:30**；active时 `running=true`，最后10秒数字变红（AUTO阶段金色状态字，TELEOP青色状态字）；时钟归零后短暂保持 **TIME UP / 00:00** 80 tick，再恢复READY。新开比赛、重置或退出重进后都会由同步状态自动纠正。
- **同步与显示方式**：方块实体只在显示秒数/阶段/运行标记变化时更新字段并发 `ClientboundBlockEntityDataPacket`；字段 `RemainingSeconds`、`Phase`、`Running` 也写入NBT。渲染器只读BE同步值，不用每帧轮询服务器；文字包括 `BIOBUZZ MATCH TIMER`、大号 `MM:SS` 和状态行。与原有动作栏30秒/2分钟分段提示并行：大屏专门给你要求的整场2:30总倒计时。
- **护栏不可翻越**：`FtcGuardrailBlock` 的可见形状仍为0.5125格（12.3 in），放置/连接/纹理/挖掘规则都不变。新增一组仅用于 `EntityCollisionContext.getEntity() instanceof LivingEntity` 的碰撞形状，最高点 `ENTITY_BARRIER_HEIGHT=384.0D` 格；所以玩家（无论步行、跳跃、创造飞行）、Starter Bot（有人驾驶或自主NPC）、其他生物都会撞上一堵从护栏到世界最高建筑高度以上的隐形墙，不能靠跳跃或飞越翻出去。普通玩家最大跳跃约1.25格、机器人迈步上限1.0/0.2格，远小于384。
- **投射物/掉落物不被挡**：空 `CollisionContext`（箭、雪球、FTC球投射物、掉落物等非Living）仍拿到原来的0.5125格低碰撞/可见形状，所以玩家站在场外仍可把球抛过护栏进HIVE/FLOWER，球出界回场逻辑也不受影响。护栏方块本身仍是可挖的正常方块（不是基岩/不可破坏）；“不能翻过去”指实体运动碰撞，不包括故意拆栏杆或传送/指令。

![场馆内2:30比赛计时器大屏：待机READY显示02:30，位于北侧走道开始方块旁](docs/screenshots/ftc-timer-ready.jpg)

**本次追加：FTC 模式调节方块（自由练习 / 多人模式）**

- **新方块**：`firstftc:ftc_mode_block`（FTC 模式调节方块，FTC创造标签页第23个物品）。红/蓝拨钮、金色中心旋钮、四色模式指示灯；有中英文名、右键提示、物品模型、镐可挖掘和掉落自身。已放到四份存档和模板的北侧走道 **`(10,-60,-22)`**（重置方块东侧），与计时器 `(3,-60,-22)`、开始 `(6,-60,-22)`、重置 `(8,-60,-22)` 一排。模板 palette 56、blocks8605、NBT blocks124、size41×19×41；未新增方块实体。
- **操作流程**：右键模式方块 → 客户端收到 `OpenModeConfigMessage` 打开 `FtcModeConfigScreen` 配置界面 → 选模式/人数/阵营 → 点**保存设置**发送 `ApplyModeConfigMessage` → 服务端校验并保存到 `FtcMatchSavedData.plannedMode / plannedTeams` → 聊天提示“现在右键开始游戏方块”。按现有开始方块才真正开赛/清场。比赛进行中右键模式方块只提示busy，不能改当前比赛。
- **配置界面内容**：顶部三颗模式按钮 `默认 2v2 / 自由练习 / 多人模式`（当前模式左侧显示金色 `▶` 并用金色文字）。自由练习可选择“你的阵营：红方/蓝方”。多人模式有 `− / +` 人数调1–4（点击行内显示所有参赛者槽位，每行点击切换 RED/BLUE）；前几位槽位显示发起者及当前同场在线玩家名字，不足的显示 `NPC机器人补位`。每行显示所选颜色；每方超过2台显示红字错误并禁用保存；服务端再次严格校验人数1–4、合法阵营、每方≤2，防止改包绕过。取消/ESC不保存。
- **自由练习模式 `SOLO_PRACTICE`**：选择红或蓝后，只生成 **你的一台机器人**，没有NPC队友/对手。仍然是完整的30秒 AUTO自动收集 + 2分钟TELEOP手动 + 2:30计时器；你可以自由练驾驶/吸球/抛物线射击/停车。两个供给箱仍会被倒空：你的12球全部标为你的lane0供给（分布在两条车道，机器人一次取完）；另一颜色的12球变成无标签自由球，地面/花里的球都可被你在之后吸收。对手阵营分数不会自动增加，你可以自己打蓝侧HIVE；终场只有你停在己方颜色停车区才给那+20。房间里只有你和计时器/机器人。
- **多人模式 `MULTIPLAYER`**：设置总参赛人数 `N=1..4` 与每槽颜色；因为每方最多2台机器人，合法组合有1–4人。开赛时在线同场、非旁观玩家的列表以发起者为第1位，接下来 `N` 个槽中前几位由真人玩家入座：每个真人得到一台自己颜色的普通可驾驶 Player Bot（带自己名字的名牌、独立UID、控制器），其余槽自动用对应颜色的红/蓝联盟NPC补位。比如单人世界选3人 [红,蓝,蓝] → 1台真人红车 + 1台蓝NPC + 1台蓝NPC；联机2真人选4人 [红,蓝,红,蓝] → 2真人 +2NPC。AUTO阶段所有玩家都离车由各自机器人的AI（玩家Bot只收集留弹，NPC可自动发射）；TELEOP开始会把**每名真人**传回/安装到自己的机器人并选中控制器。若某阵营只有1台机器人，该色全部球归其lane0收集；若0台，该色球变自由球由其他机器人之后回收。停车/终场分数按每个实际机器人颜色计算。
- **持久化与兼容**：`FtcMatchSavedData` 新增 `PlannedMode`(整数ordinal)、`PlannedTeams`(字符串列表)、`Participants`(每名真人的 Player UUID + 自己Robot UUID)；原有 `PlayerId/PlayerRobotId` 保留为第一位真人兼容旧逻辑。计划在重置/终场后仍保留，下一次再按开始沿用直到重新配置；可随时选择“默认2v2”恢复旧规则。旧存档缺这些键时默认 `STANDARD_2V2`，活动中的旧单人存档会把旧PlayerId/RobotId升格为Participants，不会读坏。网络通道协议版本升到2并增加两个消息ID；客户端只负责输入，服务端为唯一校验/执行方。

**本次追加：修复模式界面遮挡 + 新手引导询问**

- **保存按钮被挡住的原因**：旧界面按固定坐标排版，在GUI高度约240、人数4时第四行到y≈234，而“保存设置/取消”被画在y≈208，直接压住最后一行。现在抽出纯布局 `FtcModeLayout`，界面按窗口大小和人数居中排版：标题→模式按钮→说明→人数调节→各行→提示/错误→保存/取消，一行不叠一行。
- **新布局尺寸**：模式按钮宽度 `min(148,max(72,(guiWidth-24)/3))` 并在窗口居中，不再左右超出；玩家行宽 `min(330,guiWidth-20)`。多人4行时行高18、步距20；在GUI高240时 `contentTop=21`、行从y=104到182、提示y=185、保存/取消y=200..218，底部还留21像素。1–4行、模式按钮、保存按钮都有自动断言；行字体/按钮缩小和间距收紧，使截图中的最后一行再也不会盖住按钮。
- **首次进入询问**：新增 `FtcTutorialManager`，每个玩家用自己的持久化 NBT 记住 `FirstFtcTutorialAsked`，首次登录约2.5秒后收到 `OpenTutorialPromptMessage`，客户端弹出 `FtcTutorialPromptScreen`：标题“新手引导”、问题“**要不要开启新手引导？**”、说明“六节短课介绍方块/驾驶/计分；可关闭以后重播”，按钮 **开启新手引导 / 不用了**。点选后通过 `TutorialChoiceMessage` 回服务端。网络协议升到3，新消息ID 3/4；客户端只发选择，服务器按玩家记录状态。
- **开启后的六节课**：选择“开启”会写入该玩家 `FirstFtcTutorialOn=true, Step=0` 并立即确认，约每140 tick（7秒）发一条彩色聊天教学，共6条：①欢迎与北侧四块位置（计时器/开始/重置/模式）；②右键模式方块选择模式、人数阵营并保存；③右键开始，AUTO自动撒球/每花4球/机器人自取；④TELEOP回座，WASD/鼠标/右键抛物线、球只进机器人料仓；⑤HIVE颜色、充能+1/+2、8翻倒+20、吐回实际球、出界回场；⑥最后10秒回P停车区+20、2:30总计时、重置/再开。每条带提示音，结束后标记完成不再发。
- **不强制、可重播**：选“不用了”只保存关闭状态。以后输入 `/biobuzz tutorial on` 可重新开始，`/biobuzz tutorial off` 可中途停止；这是无权限要求的玩家个人命令。玩家死亡/重登持久数据仍保留；重登时若还在教程中会从保存的Step继续。若直接按ESC关掉询问窗视为没有选择，不再在本次存档反复弹；可手动命令开启。

**本次追加：最佳成绩积分榜、比赛回放与模组简介**

- **新增积分榜方块 `firstftc:ftc_leaderboard`**：FTC标签页第24个物品，深蓝金色奖杯控制台，**北侧走道最西侧 `(-4,-60,-22)` 朝南（与 `(3,-60,-22)` 的计时器大屏相距约5格，不再重叠）**，屏幕上方的 4.6×2.6 格自发光 `BEST SCORES` 大屏由 `FtcLeaderboardRenderer` 绘制，显示前5名：排名、玩家名、所属联盟颜色与成绩；所有文字按面板宽度动态缩放，空榜的 `NO SCORES YET / Finish a match / to set your best!` 分行显示不再溢出。右键控制台会在聊天栏播报前10。旧存档若积分榜还在旧位置 `(1,-60,-22)`，服务器启动时 `FtcLeaderboardBlock.migrateLegacyPlacement` 会自动把方块和方块实体移到 `(-4,-60,-22)` 并还原旧位置的白地毯。
- **个人最好成绩如何记录**：`FtcLeaderboardSavedData` 存于世界数据 `data/firstftc_leaderboard.dat`。每次正常终场（含停车+20后）对每名真人参赛者记录其所属联盟的最终总分；同一玩家名只保留一条整体最高记录，只有更高分才覆盖（可刷新归属联盟/模式），较低分不覆盖。因此自由练习/多人团队赛都能留下自己的最好成绩。积分榜前10通过 `LeaderboardSyncMessage`（网络协议4，消息ID5）同步给客户端，控制台方块实体每秒广播一次；离线或中途重置不计入。GameTest验证个人最佳不降级、刷新与降序。
- **新增回放方块 `firstftc:ftc_replay_block`**：FTC标签页第25个物品，深蓝金边红色播放三角控制台，北侧走道 `(11,-60,-22)`、模式方块旁边。右键开始/停止上一场**完整打完**的比赛回放。
- **记录内容**：`FtcReplayManager` 在开赛时开始记录，每2 tick捕捉一次：4台（或配置数量）比赛机器人的位置、左右/俯仰朝向；所有实际飞行中的 `FtcBallProjectile` 的位置与球的种类；当前阶段、该阶段剩余秒数、RED/BLUE实时分数。完成时（含停车加分）保存终帧到世界数据 `data/firstftc_replay.dat`。中途重置/放弃不覆盖上一段可用回放。只保留最近一场完整比赛。
- **回放表现**：开始回放会在原场馆生成带 `[REPLAY] 名字` 的幽灵机器人（红/蓝NPC保持原颜色模型；普通Player Bot用普通StarterBot模型）以及按记录出现的真实球物品外观。幽灵带 `ftc_replay_actor` 标签、NoAI/无重力/无敌/静默；`FtcRobotEntity.tick` 与 `FtcBallProjectile.tick` 对回放标签直接跳过，所以它们**不会吸球、不会得分、不会触发HIVE/FLOWER、也不能驾驶或拾取**。每 tick 把快照位置同步到幽灵，20tick/秒原速；动作栏显示 `REPLAY m:ss | BLUE x : RED y`。播完自动清除幽灵，右键可中途停止；开始新比赛/重置也会自动停止回放并清理幽灵。重启动后上一场比赛的回放仍可播放。
- **模组简介美化**：`gradle.properties` 的 `mod_description` 改为完整介绍：FirstFTC Mod turns Minecraft into a full BIOBUZZ robotics arena，列出可配置2v2多人/自由练习、AUTO+TELEOP、自主机器人与抛物线射击、HIVE/FLOWER/停车/球回收计分、动态2:30计时器、新手引导、回放和最佳成绩积分榜。作者保持 **daniel**。
- **安装与验证**：模板及 `building`、`New World (1)`～`New World (6)`、`新的世界` 共8份已有竞技存档都加入两块新方块；模板 palette58、blocks8605、NBT blocks125（新增leaderboard方块实体）。改前备份 `backups/*-before-scoreboard-replay-20261228.zip`。34项GameTest全部通过；本轮新增测试只覆盖积分榜数据规则，回放记录/播放与客户端新大屏已通过编译与资源/注册校验，未在本轮实际等待完整150秒比赛做回放或截图验证，建议首次使用先用自由练习打一场短测（完整计时仍为2:30）。

**FTC 重置方块（本次新增）**

- 物品/方块 ID：**`firstftc:ftc_reset_block`**，FTC 创造标签页第 16 个物品（之后还有两个联盟 NPC 刷怪蛋和开始游戏方块）。外观是金边深蓝金属壳体上嵌一个亮红色 “R” 按钮，纹理在 `textures/block/ftc_reset_block.png`，有方块碰撞、会发光（亮度 7）、可用镐挖下并掉落自身。
- **右键立即重置，没有二次确认**。`FtcResetBlock.use` 在服务端调用 `FtcResetBlock.resetServer`，先执行 `FtcMatchManager.abortForReset`：停掉比赛时钟、把你从比赛中放下来、移除本次比赛投放的所有机器人和地上的供给球。然后 `BiobuzzScores.resetAll` 清空已加载 FLOWER 的球并把它们恢复为中性、复位已加载 HIVE 的红蓝充能/球数/翻倒状态并把 BLUE、RED 分数归零；再遍历所有维度的已加载实体，移除飞行中的 `FtcBallProjectile` 和掉在地上的 `FtcBallItem` 掉落物，清空所有已加载 `FtcRobotEntity` 的四球料仓，并让所有已加载裁判/观众立即停止欢呼或失落动画回到待机。最后从 `firstftc_match.dat` 的 `ChestStock` 快照把供给箱里的球恢复成开赛前的原始库存。还会播放信标失效音效，并在聊天栏显示 `BIOBUZZ reset complete — ...` 以及移除了多少颗散落球。
- 它**不会**破坏场地方块、不会动玩家背包/装备里的球、不会删除观众/裁判/物品展示框；供给箱只恢复球类物品的原始槽位，场上其它物品不受影响。未加载区块中的 FLOWER/HIVE/实体不会被扫描，和 `/biobuzz reset` 的加载范围一致。重置后供给箱是满的、花是空的、比分 0:0，可以立即点开始方块再打一场。
- 在 `building` 存档里，它被装在**北侧白色走道 `(8, -60, -22)`**（替换一格白色地毯），从出生点附近一眼可见。它也被写进 FTC 世界类型的模板。

**FTC 世界类型（本次新增）**

- 创建新世界：**Singleplayer → Create New World → More World Options... → 点击 World Type 按钮循环**，会看到 `Default → Superflat → Large Biomes → Amplified → Single Biome → FTC → Default`。选中 **FTC**，点 Done，再点 Create New World 即可。游戏里按钮显示的就是 `World Type: FTC`。
- 它不是新的维度或生物群系，而是 1.19.2 的 **WorldPreset / 世界预设**。预设文件是 `data/firstftc/worldgen/world_preset/ftc.json`，并通过 `data/minecraft/tags/worldgen/world_preset/normal.json` 加入创建界面的 Normal 列表。语言键 `generator.firstftc.ftc` = `FTC`。
- FTC 预设的主世界使用原版 `minecraft:flat` 生成器：自下而上 4 层为 `bedrock ×1 / dirt ×1 / firstftc:ftc_reset_block ×1 / grass_block ×1`，关闭湖泊、自然结构和装饰，所以是永久平坦、无村庄的场地。第三层的 `firstftc:ftc_reset_block`（世界 Y=-62）是标记层：`FtcArenaWorldInit` 检测到主世界 `FlatLevelSource` 的层列表里包含它，就知道这是 FTC 世界类型。下界和末地仍使用标准的下界/末地噪声生成器，不影响正常传送。
- 首次进入这种新世界时，`FtcArenaWorldInit.initializeIfNeeded` 从模组 JAR 内的结构模板 `data/firstftc/structures/ftc_arena.nbt`（资源 ID `firstftc:ftc_arena`）载入并放置完整场馆。放置原点 `(-15, -61, -32)`，模板尺寸 **41×19×41**（31,939 体积），有 **8,605 个方块**、**56 种方块状态**、**124 个带方块实体NBT的方块**、**862 个实体**（427 红方观众 + 427 蓝方观众 + 2 名裁判 + 6 个物品展示框）。场馆包含碗形看台、铁块支撑、冰蓝/红/金地毯、四角灯柱、东侧 `facing=west` 的比分大屏、北侧走道 `(6,-60,-22)` 的红色开始游戏方块、`(8,-60,-22)` 的重置方块和 **`(3,-60,-22)` 朝南的2:30比赛计时器**，以及 **`(10,-60,-22)` 的模式调节方块**、地板层停车带：**蓝方 `(1..3,-61,-7)` 三连、红方 `(7..9,-61,-17)` 三连**（其余内场地板仍是 FTC 海绵）。模板里的花为空、HIVE 上下半 `red_tipped=false, blue_tipped=false` 且充能/球数为 0，新世界记分从 0:0 开始。放置后把时间设为约 1000 tick 的白天，把 `doMobSpawning` 游戏规则设为 `false` 并移除场馆周围已自然生成的怪物/动物（保留 854 名观众和 2 名裁判），所以无边际的超平坦草地上不会继续刷出史莱姆或动物。
- 保存的世界出生点设为 **`(5, -60, -22)`**（北侧白色走道，面朝 +Z 球场）。由于集成服务器在模板落地前就会先选一次初始落点，`FtcArenaWorldInit.onPlayerLoggedIn` 会在 FTC 世界的第一名玩家登录时把他放到 `(5.5, -60, -21.5)`，并把 `FirstJoinDone` 写入 `data/firstftc_arena.dat`；以后登录/重生直接用已保存的世界出生点。`FtcArenaSavedData` 用同一个数据文件的 `ArenaInitialized` 标记保证场馆只自动放置一次；以后玩家怎么改造场馆、拆掉哪些方块都不会被重新覆盖。`ServerStartingEvent` 与 `ServerStartedEvent` 都会幂等检查一次，兼顾单人/专用服务端。
- 普通旧存档的生成不会变成 FTC 世界；它们只是多了新的世界类型选项。由于新增了数据包世界预设，游戏可能对旧存档显示一次原版的 “experimental settings” 确认页，点 Proceed 打开后该世界会记住确认，不影响存档内容。

> 它不是只会摆动的模型：`FtcRobotEntity.travel` 读取骑乘玩家真实的 W/S/A/D 输入并驱动物理移动；`FtcRobotControllerItem.use` 只在骑上 `FtcRobotEntity` 后才会从真实料仓发射真实的 `FtcBallProjectile`。空手/其他右键、未上车时右键控制器都会给出相应提示，不会凭空产生球或分。

**和现有 BIOBUZZ 计分的连接**

- 机器人发射的球和手投的球是同一个 `FtcBallProjectile`：打中 HIVE 的朝上 CELL 按大小增加 1/2 充能，8 点翻倒 +20；打进 FLOWER 会进入球仓并按 Owner/Bottom NECTAR 规则实时计分。
- 普通 Starter Bot 仍是手动驾驶的 goBILDA 风格机器人（只有比赛 Player Bot 的 AUTO 阶段由 `FtcMatchManager` 驾驶）；联盟 NPC 的自主比赛只覆盖吸球、车道往返、FLOWER 底部采集、HIVE 朝上 CELL 的自动瞄准发射。没有实现官方 LEAVE/PARK/HIVE 二次翻倒等全部细则，也没有计算机视觉或通用游戏规则 AI。

## 三、自动测试

在终端运行：

```powershell
.\gradlew.bat runGameTestServer
```

它会启动 GameTest 服务器、运行 36 个自动测试，然后自动退出：

1. **海绵**：放上石头掉落物后 `pressed=false → true → false`，碰撞高度 `1.0 → 0.9 → 1.0`。
2. **护栏**：碰撞高度为 `0.5125` 格。
3. **花**：碰撞高度为 `0.971875` 格。
4. **花巢**：放下下半部分会自动生成上半部分；破坏上半部分后下半部分也消失。
5. **FLOWER 放球/计分**：依次放入花粉、红 NECTAR、蓝 NECTAR；验证 Owner 从红变蓝、每个球 2 分、底部红 NECTAR +5，空手底部只能取走底部花粉，且取出后分数重新计算。同时断言 `BIOBUZZ` 是当前激活的 sidebar 计分牌、`/biobuzz` 命令树已经注册。
6. **HIVE 翻倒、大小球权重与吐球**：红色 7 个花粉小球不翻、第 8 个小球翻且 RED +20，上下两半的 `red_tipped` 都变 true；翻倒后立刻检查场上真掉出8个单件花粉球、存储列表清空。蓝色独立计数：3 个花蜜大球只到 6/8 不翻，第 4 个才翻且 BLUE +20，并检查新增掉出4个蓝色花蜜大球（总掉落8小+4大）。最后再放入1花粉+1红花蜜，验证充能3、实际球数2且存储列表保留了两种原始球类型。
7. **真实投掷物命中 HIVE**：在测试场地生成一颗实际飞行的花粉球，让它从上方落下命中红色朝上 CELL，验证扩大后的碰撞形状能接住球、红色充能变为 1。
8. **19 格远距离射击**：新建 25×6×6 的 `ftc_long_shot_test` 测试场地，模拟玩家从 19 块外直接瞄准红色朝上 CELL 投出花粉球；验证新的投掷速度/低重力 + HIVE 专用线段扫掠检测能从远处命中并充能。这是专门复现并防止“远处射不到”的回归测试。
9. **朝下 CELL 不计数**：让一颗实际飞行的花粉球水平撞到红色 HIVE 下半部分朝下开口的 CELL，验证红色和蓝色充能都保持 0。
10. **真实投掷物命中 FLOWER**：让一颗实际飞行的花粉球落进花里，验证球的实体命中逻辑会把球放进花的球仓。
11. **Starter Bot 部署与 4 球料仓**：生成 `firstftc:ftc_starter_bot` 实体验证已注册的属性（100 最大生命）。先装 3 花粉，再拿 2 个红 NECTAR 只接受 1 个（剩 1 个在手里），拿蓝 NECTAR 时已满被拒绝；验证总共只有 4 个球、按 FIFO 顺序弹出，空出位置后剩下的球可以继续装入。创造模式拿 64 球装填只装入 4 个且不扣手中整组，再装入会被拒绝。
12. **Starter Bot 真实 WASD 驾驶、装弹、发射与 Shift 下车**：给机器人挂上带 `isLocalPlayer=true` 的测试骑手，设 `zza=1` 验证 12 tick 内沿朝向 (+Z) 前进超过 1 格；再设 `xxa=1` 验证可以横向平移超过 1 格。接着给骑手手里放 2 个蓝色花蜜球并调用球的 `use`：验证它们被装进机器人料仓而不是当作手投球抛出。再调用 `launchBall` 验证只消耗 1 个并生成真实的 `FtcBallProjectile`；最后设 `shiftKeyDown=true` 验证骑手被放下。这是对 `FtcRobotEntity.travel`、装弹、发射和下车逻辑的自动测试。
13. **Starter Bot 自动采集**：在机器人旁边放一堆 2 个红色大球掉落物和一朵装有花粉 + 蓝色 NECTAR 的花，让测试骑手坐上去。16 tick 后验证料仓里正好多了 4 个球、地上的掉落物消失、花被吸空。这验证了驾驶时“自己收集地上和花朵里的球”。
14. **FTC 发射器**：步行时主手拿 FTC 发射器、背包里有 2 个花粉球，连续调用 `FtcLauncherItem.fire`：前两次各消耗 1 球并生成真实 `FtcBallProjectile`，第三次没有球时返回 false。再让测试骑手坐在装有 3 个蓝球的机器人上、主手拿发射器且背包另有红球：开火后机器人料仓剩 2、背包红球仍是 2，验证“驾驶时优先用机器人料仓”。
15. **小车不能开过围栏**：在 `ftc_long_shot_test` 的机器人正前方铺一排带完整连接的 FTC 护栏，让测试骑手按住 W 30 tick。验证机器人向前移动被围栏挡住（前进不到 1.5 格）且没有爬到围栏上（上升不到 0.25 格）。这是对 `maxUpStep=0.0` 之后围栏对小车生效的回归测试。
16. **裁判/红方观众/蓝方观众实时反应**：生成三只 NPC，等第一次分数基线。给 RED +2 分后，验证裁判和红方观众进入 `REACTION_CHEER`、蓝方观众进入 `REACTION_SAD`；再给 BLUE +2 分后，验证蓝方观众变成 `REACTION_CHEER`、红方观众变成 `REACTION_SAD`、裁判继续举手示意。测试末尾恢复原分数。
17. **FTC 比分大屏方块**：用 `FACING=WEST` 放置 `firstftc:ftc_score_screen`，验证该坐标生成了 `FtcScoreScreenBlockEntity`，并且方块状态保留了 `WEST` 朝向（实时数字由客户端渲染器读取 `biobuzz` 记分牌显示）。
18. **FTC 重置方块注册**：放置 `firstftc:ftc_reset_block` 并验证它确实作为新方块注册、能正常存在于世界中（右键重置的完整行为在游戏内实测，见下文）。
19. **开始游戏方块状态**：放置 `firstftc:ftc_start_block` 验证默认 `side=red, running=false`，改成 `side=blue, running=true` 后能从方块状态读回，覆盖选边/运行标记。
20. **无人骑乘也自动吸地面球与花里的球**：生成没有骑手的普通 Starter Bot，在它旁边放 2 个红色大球掉落物、在邻近 FLOWER 放 2 个球；16 tick 后验证机器人料仓正好4个、地面掉落物消失、花清空。证明采集不是只有玩家上车才发生。
21. **蓝/红联盟 NPC 注册与自主吸球**：生成 `firstftc:red_alliance_npc` 和 `firstftc:blue_alliance_npc`，验证各自 `getAlliance()` 返回 RED/BLUE；无骑手时靠近掉落花粉自动进自己的料仓。
22. **玩家自动拾取拦截**：给模拟玩家坐上机器人后触发 `EntityItemPickupEvent`（蓝色花蜜球），验证事件被取消且玩家背包仍空；步行玩家对带 `ftc_match_supply` 标签的供给球拾取也被取消。保证自动采集只进机器人料仓。
23. **开赛每朵花4个中性花粉**：放置 FLOWER 后调用 `fillWithPollenForMatch(4)`，验证存了4个单件 `POLLEN_BALL` 且 `getProjectedPoints()` 仍为 {0,0}，不会在发球阶段偷偷给比分。
24. **无人 NPC 自主驾驶**：把空转机器人放在场地上，调用 `FtcMatchManager.moveToward` 定向并让其 tick 12 次，验证在没有任何骑手输入时向目标前进超过0.8格。
25. **FTC 世界模板（含开始方块）可加载**：用服务器的 `StructureTemplateManager` 载入 JAR 里的 `firstftc:ftc_arena`，验证非空且尺寸 41×19×41；这保证新世界模板的更新（开始方块调色板/属性）合法。
26. **出界球自动回场**：测试把一颗红方花蜜掉落物放在界外，调用 `recoverBallIfOutOfBounds` 后验证仍是同一颗存活物品且已在安全矩形内、物品类型不变；场内花粉球不被移动；界外飞行的蓝花蜜 `FtcBallProjectile` 被收回并在场内变成真实可拾取的蓝花蜜掉落物。`FtcMatchManager.onServerTick` 的比赛 active 路径每个 tick 调用该回收器。
27. **机器人压海绵下降10%并回弹**：在 FTC海绵上方生成无骑手的 Starter Bot，等待 `pressed=true`、碰撞高度0.9；然后给自主机器人朝东的油门让它自己驶离压低的0.1格坎，等待海绵恢复 `pressed=false`、高度1.0。验证机器人重量也会压海绵且 NPC 不被压低的边缘卡住。
28. **红/蓝停车区只认己方颜色且每台+20**：先检查修正后的 AI `parkingSlot`：红 lane0(9.5,-16.5)、lane1(7.5,-16.5)，蓝 lane0(3.5,-6.5)、lane1(1.5,-6.5)。随后在测试场地上放置停车区，生成完全在红垫上的红车、只部分压线的红车、在蓝垫上的蓝NPC、以及压在蓝垫上的红车；验证 `countParkedRobots` 红2蓝1，`awardParkingBonus` 返回 {2,1}，RED +40、BLUE +20，错色不计分。
29. **AI shooter 抛物线上升后仍命中 HIVE**：测试用实际 HIVE 目标体积和红方起始位相对几何调用 `solveAim`，断言选的仰角为55°；创建真实投掷物，先断言手投默认重力仍是0.006、再 `setShooterArc()` 断言同步重力变0.04，以0.5初速射出；逐 tick采样高度，验证球真实命中红色朝上 CELL 加充能，并且命中前最高点比出膛点至少高1.5格。发射器/机器人控制器测试也增加了生成球重力必须是 shooter 重力的断言。
30. **护栏对玩家/机器人不可翻越、但投射物仍通过**：真实生成测试 Player 和 Starter Bot，用 `CollisionContext.of(...)` 取护栏碰撞形状，断言两者的最高点都达到 `ENTITY_BARRIER_HEIGHT=384` 格；再用空 CollisionContext 断言投射物/掉落物使用的碰撞仍只有0.5125格，而且可见 `getShape` 也仍为0.5125格（外观不变）。原有“Starter Bot 不能开过护栏”和“护栏外观/空上下文0.5125格高”的测试继续通过。
31. **2:30计时器方块、计算与待机显示**：放置 `firstftc:ftc_match_timer` 验证生成 `FtcMatchTimerBlockEntity`；断言 `TOTAL_MATCH_SECONDS=150`，AUTO刚开始为150、AUTO最后一tick为121、TELEOP开始为120、TELEOP过半为60、归零为0；再等待服务器tick验证空闲BE显示150秒、`running=false`、AUTO阶段0。实机额外确认渲染器输出 `BIOBUZZ MATCH TIMER / 02:30 / READY | AUTO 0:30 + TELEOP 2:00`，见截图。
32. **模式名单规划与阵营校验**：纯逻辑 `planRoster` 验证：标准2v2仍是1真人+3NPC；自由练习只有1台真人红车lane0、无NPC；多人 [红,蓝,蓝] 在2名在线真人时是红lane0真人 + 蓝lane0真人 + 蓝lane1 NPC；[红,蓝,红,蓝] 在1名在线真人时是首槽真人 + 其余3槽按色补位NPC，且每色lane依次0/1。`isValidMultiplayerTeams` 接受1–4人、每方≤2的合法组合，拒绝空、无效阵营或3台同色。无GUI自动化驱动，界面呈现/点击流程只做客户端编译与启动到标题的加载检查。
33. **响应式模式布局与新手课程数量**：`FtcModeLayout` 对GUI高度240/260/320/400与人数1–4断言保存按钮顶边比最后一行底边至少低4格、且保存按钮完整在屏内；对GUI宽度320/416/480/640断言三颗模式按钮都完整居中且单钮不小于72。特别回归截图场景（高240、4人）：最后一行底182、保存顶200、底218。另断言 `FtcTutorialManager.lessonCount()==6`。

34. **积分榜只保存个人最好成绩**：用随机测试玩家名依次提交40分、更低25分、更高80分（不同模式/联盟），验证只在首次和刷新纪录时接受，最终每人只保留一条最佳记录，更新为80分并归属最新达成的 BLUE/多人模式；`top(10)`按分数降序排列。

35. **冲撞死机与回放幽灵 tick 回归**：模拟玩家机器人死机12下空格门槛，按11下仍死机剩1下，第12下恢复；并验证带回放标签的幽灵实体仍推进tickCount（修复跳过整tick导致回放看不到幽灵）。

通过时日志会出现 `All 36 required tests passed :)`，Gradle 显示 `BUILD SUCCESSFUL`。测试代码在 `FtcSpongeGameTests.java` 和 `FtcBiobuzzGameTests.java`，测试场景在 `src/main/resources/data/firstftc/structures/ftc_sponge_test.nbt` 和 `ftc_long_shot_test.nbt`。

> GameTest 会在开发目录 `run/world` 中生成自己的小测试世界，可以随时删除，不影响 `run/saves` 里你的单人存档。

## 四、命令行操作

在 PowerShell 或 IDEA 底部的 Terminal 中：

```powershell
cd "C:\Users\Stephen\Documents\firstftc MC MOD\mod"
$env:JAVA_HOME = 'C:\jdk-17'

.\gradlew.bat build              # 构建可发布的模组 JAR
.\gradlew.bat runClient          # 启动客户端
.\gradlew.bat runServer          # 启动服务端
.\gradlew.bat runData            # 运行数据生成器
.\gradlew.bat runGameTestServer  # 运行自动测试并退出
```

构建产物在 `build/libs/firstftc-1.0.0.jar`，可以复制到实际 Forge 1.19.2 客户端的 `mods` 文件夹中（实际客户端需要安装 Forge 43.x）。`build/` 可以随时删除后重新生成。

## 五、工程结构

```text
mod/
├─ build.gradle                  ForgeGradle、依赖、运行配置
├─ gradle.properties             模组 ID、名称、作者、版本、Minecraft/Forge 版本
├─ gradlew.bat / gradlew         Gradle 8.8 Wrapper
├─ src/main/java/com/firstftc/firstftcmod/
│  ├─ FirstFtcMod.java           主类：挂注册器、初始化标签页、旧 ID 迁移
│  ├─ FtcCreativeTabs.java       FTC 创造标签页（自动列出 FtcItems.ITEMS 的全部内容）
│  ├─ FtcItems.java              所有显示在 FTC 标签页里的物品
│  ├─ FtcBlocks.java             所有方块和方块实体类型的注册
│  ├─ FtcSpongeBlock.java        FTC海绵：PRESSED 属性、形状/模型切换
│  ├─ FtcSpongeBlockEntity.java  每刻检查上方有没有掉落物或 FTC 机器人；受压缩至0.9格、离开恢复1.0格
│  ├─ FtcSpongeBlockItem.java    海绵方块物品 + 提示
│  ├─ FtcGuardrailBlock.java     外观12.3 in高的四向护栏；LivingEntity用384格隐形碰撞墙，投射物/物品保持低形状
│  ├─ FtcFlowerBlock.java        Flower：右键放球/空手取底部花粉、掉落球、小碰撞箱
│  ├─ FtcFlowerBlockEntity.java  FLOWER 球仓（最多 8 球）、Owner/Bottom Nectar 得分计算、机器人底部吸取任意球
│  ├─ FtcFlowerRenderer.java     把球仓里的球以 billboard sprite 叠画在花里
│  ├─ FtcFlowerBlockItem.java    花方块物品 + 玩法提示
│  ├─ FtcHiveBlock.java          花巢：UPPER + FACING + RED_TIPPED/BLUE_TIPPED、自动放置/移除上半部分、扩大碰撞形状
│  ├─ FtcHiveBlockEntity.java    红/蓝加权充能、保存实际球列表、翻倒+20并把全部球掉回地面、/biobuzz end 结算
│  ├─ FtcHiveBlockItem.java      花巢方块物品 + 玩法提示
│  ├─ FtcBallItem.java           三种球的右键投掷（THROW_SPEED=3.2）、大小球充能权重 +1/+2
│  ├─ FtcBallProjectile.java     投掷物实体：手投低重力 / shooter 同步重力0.04+速度0.5抛物线、按大小设置碰撞体、HIVE 专用线段扫掠；命中 FLOWER/HIVE 被接住
│  ├─ FtcBallRenderer.java       飞行球的 billboard 渲染，大球 1.25×、小球 0.78×
│  ├─ FtcRobotEntity.java        Starter Bot 实体：骑乘 WASD/mecanum 移动、4 球料仓、不能跨越围栏、自动采集地面/花里的球、装填/发射、拾取回收
│  ├─ FtcRobotItem.java          FTC Starter Bot 部署物品
│  ├─ FtcRobotControllerItem.java FTC Driver Controller：上车 / 发射
│  ├─ FtcLauncherItem.java       FTC 发射器：步行用背包球 / 骑乘优先用机器人料仓、按 B 触发，使用抛物线 shooter 球
│  ├─ FtcNetwork.java            简单通道 + FireLauncherMessage（客户端→服务端校验后开火）
│  ├─ FtcKeyBindings.java        默认 B 键的 KeyMapping（IN_GAME，可在控制设置改键）
│  ├─ FtcClientEvents.java       客户端 tick 中消费 B 键点击并发包
│  ├─ FtcSpectatorEntity.java    裁判/观众的共用实体：每 5 tick 读比分并同步欢呼/失落反应
│  ├─ FtcRefereeEntity.java      裁判（任何一队得分都举手示意）
│  ├─ FtcRedFanEntity.java       红方观众
│  ├─ FtcBlueFanEntity.java      蓝方观众
│  ├─ FtcSpectatorModel.java     人形模型 + 挥手欢呼/低头失落的实时动画
│  ├─ FtcSpectatorRenderer.java  给三种角色用各自 64×64 贴图的 MobRenderer
│  ├─ FtcScoreScreenBlock.java   FTC 比分大屏控制台方块（FACING、右键播报比分、EntityBlock）
│  ├─ FtcScoreScreenBlockEntity.java 大屏方块实体（渲染器直接读客户端 biobuzz 计分牌）
│  ├─ FtcScoreScreenRenderer.java 在控制台上方绘制 5×2.5 格自发光大屏 + 实时 BLUE/RED 数字
│  ├─ FtcScoreScreenBlockItem.java 大屏方块物品和提示
│  ├─ FtcResetBlock.java         FTC 重置方块：右键停赛清分、复位场地方块/弹仓/散落球并回填供给箱
│  ├─ FtcStartGameBlock.java     开始游戏方块：side/running 状态、右键开赛或潜行右键选边
│  ├─ FtcMatchManager.java       30s AUTO + 2min TELEOP 时钟、2v2 名单、箱球撒地/回填、四花各4球、移动采集/发射 AI、出界球回收、最后10秒回停车区与终场+20判定
│  ├─ FtcMatchSavedData.java     持久化比赛阶段/倒计时、玩家与 Player Bot UUID、箱子原始球库存快照
│  ├─ FtcAllianceNpcEntity.java  联盟比赛 NPC 基类：带红/蓝联盟、禁止被玩家驾驶或折回
│  ├─ FtcRedAllianceNpcEntity.java  红色联盟比赛机器人 NPC（红色联盟名牌）
│  ├─ FtcBlueAllianceNpcEntity.java 蓝色联盟比赛机器人 NPC（蓝色联盟名牌）
│  ├─ FtcRobotPickupGuard.java   取消骑手/供给球的原版进背包拾取，让球进机器人料仓
│  ├─ FtcParkingZoneBlock.java   红/蓝停车区方块（记录所属联盟，终场判定用）
│  ├─ FtcParkingZoneBlockItem.java 停车区方块物品与终场+20提示
│  ├─ FtcMatchTimerBlock.java    2:30场馆计时器控制台：FACING、EntityBlock、服务端ticker
│  ├─ FtcMatchTimerBlockEntity.java 读取比赛active/phase/endTime，算总秒数并同步RemainingSeconds/Phase/Running
│  ├─ FtcMatchTimerRenderer.java 控制台上方4.2×2.1自发光大屏：MM:SS、AUTO/TELEOP/READY/TIME UP
│  ├─ FtcMatchTimerBlockItem.java 计时器方块物品与提示
│  ├─ FtcGameMode.java            STANDARD_2V2 / SOLO_PRACTICE / MULTIPLAYER enum
│  ├─ FtcModeBlock.java           模式调节方块右键、server-authoritative人数/阵营校验、保存planned设置
│  ├─ FtcModeBlockItem.java       模式方块物品与右键提示
│  ├─ FtcModeConfigScreen.java   客户端响应式配置GUI：模式按钮、练习选边、人数±、逐槽RED/BLUE切换
│  ├─ FtcModeLayout.java         配置GUI纯布局计算（高度/人数自适应、底部按钮不重叠）
│  ├─ FtcTutorialManager.java    首次登录询问一次；开启后六节聊天短课每7秒自动推进；/biobuzz tutorial on/off
│  ├─ FtcTutorialPromptScreen.java 客户端YES/NO新手引导询问界面
│  ├─ FtcArenaWorldInit.java     识别 FTC 世界预设、首次启动时放置 ftc_arena 模板并设置出生点
│  ├─ FtcArenaSavedData.java     每个世界保存一次 ArenaInitialized，避免重复生成场馆
│  ├─ FtcStarterBotRenderer.java 用 ftc_robot_model 模型绘制实体机器人（MODEL_SCALE=0.78）
│  ├─ BiobuzzAlliance.java       RED / BLUE 两个联盟及颜色显示
│  ├─ BiobuzzScores.java         右侧记分牌、分数常量、加分和重置
│  ├─ BiobuzzCommands.java       /biobuzz reset/add/end/status/rules
│  ├─ FtcEntities.java           投掷物、Starter Bot、裁判/观众、红/蓝联盟比赛 NPC 实体类型及属性注册
│  ├─ FtcClientSetup.java        客户端渲染层、机器人/球/花/观众/比分大屏/比赛计时器渲染器和人形模型层、按键注册
│  ├─ FtcSpongeGameTests.java    掉落物压海绵、机器人压海绵并自主驶离后恢复测试
│  └─ FtcBiobuzzGameTests.java   33项：护栏（含LivingEntity高墙与投射物低碰撞）/花/花巢含翻倒吐球、计分、投球、Starter Bot 料仓/驾驶/自动采集、FTC 发射器、比分大屏、重置/开始方块、联盟NPC、无人吸球/驾驶、每花4球、拾取拦截、模板加载、出界回场、停车区计分、shooter抬高55°抛物线实际命中、2:30计时器、模式名单规划和多人阵营校验、GUI布局不重叠/六节引导
├─ src/main/resources/
│  ├─ assets/firstftc/
│  │  ├─ blockstates/          海绵、护栏、花、花巢、ftc_score_screen（四向）、ftc_reset_block、ftc_start_block（红/蓝 × running 四组合）、red_parking_zone、blue_parking_zone、ftc_match_timer（四向）、ftc_mode_block，以及机器人模型载体的 ftc_robot_model.json
│  │  ├─ models/block/          海绵、护栏分件模型、花、花巢（8 个翻转模型）、ftc_robot_model.json（39 个方块构成的 StarterBot）、ftc_score_screen、ftc_reset_block、ftc_start_block_red/blue、red_parking_zone、blue_parking_zone、ftc_match_timer、ftc_mode_block
│  │  ├─ models/item/           Heart、海绵、护栏、花、花巢、Starter Bot、控制器、三种球、FTC 发射器、原三种刷怪蛋、FTC 比分大屏、FTC 重置方块、红/蓝联盟 NPC 刷怪蛋、FTC 开始游戏方块、红/蓝停车区、FTC 比赛计时器、FTC 模式调节方块
│  │  ├─ textures/block/        BIOBUZZ 金属/透明板/颜色贴图，ftc_robot_*，ftc_score_screen（控制台）和 ftc_score_screen_panel（256×128 自发光大屏），ftc_reset_block（红 R 重置按钮），ftc_start_block_red/blue（红/蓝播放三角开始按钮），ftc_parking_red/blue（带白色 P 的红/蓝停车垫），ftc_timer_console（金边深蓝时钟控制台），ftc_timer_panel（256×128自发光计时大屏），ftc_mode_block（红蓝拨钮+金色旋钮+四色灯）
│  │  ├─ textures/item/         ftc_starter_bot、ftc_robot_controller、ftc_launcher、ftc_heart、三种球图标等
│  │  ├─ textures/entity/       ftc_referee.png、ftc_red_fan.png、ftc_blue_fan.png（64×64 皮肤）
│  │  └─ lang/en_us.json, zh_cn.json
│  ├─ data/minecraft/loot_tables/blocks/    各新方块掉落自身（含 ftc_score_screen、ftc_reset_block、ftc_start_block、red_parking_zone、blue_parking_zone、ftc_match_timer、ftc_mode_block）
│  ├─ data/minecraft/tags/blocks/mineable/  海绵用 hoe，护栏/花/花巢/比分大屏/重置方块/开始方块/计时器/模式方块用 pickaxe
│  ├─ data/minecraft/tags/worldgen/world_preset/normal.json  将 firstftc:ftc 加入创建新世界的世界类型列表
│  ├─ data/firstftc/worldgen/world_preset/ftc.json  FTC 世界预设：带标记层的超平坦主世界 + 标准下界/末地
│  ├─ data/firstftc/structures/ftc_arena.nbt              FTC 世界首次启动时放置的 41×19×41 完整场馆模板（含观众、大屏、供给箱、开始方块、重置方块、蓝三连/红三连停车带、北侧2:30计时器与模式调节方块）
│  ├─ data/firstftc/structures/ftc_sponge_test.nbt        GameTest 小场地
│  └─ data/firstftc/structures/ftc_long_shot_test.nbt     25×6×6 远距离射击测试场地
├─ docs/screenshots/             游戏内验证截图
├─ run/                          客户端/服务端运行目录（存档、日志、配置）
└─ build/libs/                   构建出的模组 JAR
```

## 六、以后怎么继续加东西

**只改 `FtcItems.java` 即可让新物品进入 FTC 标签页**：标签页的 `fillItemList` 会遍历 `FtcItems.ITEMS` 里的所有条目，所以注册进去就会自动出现。

```java
public static final RegistryObject<Item> MY_ITEM = ITEMS.register("my_item",
        () -> new Item(new Item.Properties().tab(FtcCreativeTabs.FTC_TAB)));
```

物品还需要资源（以 `my_item` 为例）：

- 模型：`assets/firstftc/models/item/my_item.json`
- 贴图：`assets/firstftc/textures/item/my_item.png`
- 名称：`assets/firstftc/lang/zh_cn.json`、`en_us.json` 里的 `item.firstftc.my_item`

新方块注册到 `FtcBlocks.BLOCKS`（有方块实体就再注册到 `FtcBlocks.BLOCK_ENTITIES`），再把它的 `BlockItem` 注册到 `FtcItems.ITEMS` 并加上 `.tab(FtcCreativeTabs.FTC_TAB)`，就会自动进入 FTC 标签页。新投掷物则注册到 `FtcEntities.ENTITY_TYPES`，并在 `FtcClientSetup` 里绑定渲染器。

### 常用调整位置

- **海绵压缩比例**：`FtcSpongeBlock.PRESSED_HEIGHT` 和 `ftc_sponge_pressed.json` 的 `to` 高度要一起改。想让玩家也能触发，把 `FtcSpongeBlockEntity` 里的 `ItemEntity.class` 改成 `Entity.class`。
- **护栏高度**：`FtcGuardrailBlock.HEIGHT_IN_PIXELS` 和护栏 `*_post/*_side*.json` 的高度要一起改。
- **球的分数**：`BiobuzzScores.HIVE_TIP_POINTS` 是翻转得分（默认 20），`FLOWER_BALL_POINTS`（默认 2）、`BOTTOM_NECTAR_BONUS`（默认 5）、`CELL_BALL_POINTS_AT_END`（默认 2）是其它官方分值。
- **翻转门槛与大小球权重**：`FtcHiveBlockEntity.TIP_THRESHOLD` 默认 8；`FtcBallItem.SMALL_HIVE_WEIGHT` 默认 1（黄色花粉球），`LARGE_HIVE_WEIGHT` 默认 2（红/蓝花蜜球）。因此 8 个小球或 4 个大球翻一次；想让大球更值，可把 `LARGE_HIVE_WEIGHT` 改成 4（2 个大球翻），但要同步调整测试里的期望值。
- **手投与 shooter 两种弹道**：手投仍用 `FtcBallItem.THROW_SPEED=3.2`、`FtcBallProjectile.GRAVITY=0.006`，便于19格远投准确命中。**shooter 发射**（NPC 自动射击、玩家控制器右键、FTC 发射器按B，包括在机器人上用发射器）改用 `FtcBallProjectile.SHOOTER_SPEED=0.50`、`SHOOTER_GRAVITY=0.040`；1 tick后开始扣重力，球速慢慢衰减，形成明显可见的空中弧线，而不是低重力近乎直线。重力值保存在 `SynchedEntityData(DATA_GRAVITY)` 中，服务端/客户端一致插值。`FtcBallProjectile.tick()` 的 HIVE 朝上 CELL 线段扫掠仍保证弧线末段可靠落入。`FtcHiveBlock.upwardCellTargetBox` 定义目标体积。
- **花的容量**：`FtcFlowerBlockEntity.CAPACITY`（默认 8）；`FtcFlowerRenderer` 里的 y 间距和 scale 用来调整花里球的外观。
- **花巢大小/外观**：`ftc_hive*.json` 有 8 个模型：未翻转、红翻、蓝翻、红蓝都翻各自的下半和上半。上下半的 y 相差 16 像素（上半模型已减 16）；翻转模型把对应颜色的两个 CELL 上下位置对调并交换亮色/暗色贴图。碰撞/选中形状在 `FtcHiveBlock.SHAPE_LOWER/SHAPE_UPPER`，扩大到了模型范围。
- **球的外观**：`textures/item/pollen_ball.png`、`red_nectar_ball.png`、`blue_nectar_ball.png`，都是 16×16 的像素贴图。飞行渲染在 `FtcBallRenderer`：大球 scale=1.25、小球 scale=0.78；`FtcBallProjectile.getDimensions` 里大球碰撞体 0.38 格、小球 0.24 格。
- **机器人速度/尺寸/料仓**：`FtcRobotEntity.SPEED_FACTOR`（默认 0.45，乘 `MOVEMENT_SPEED` 属性 0.30）、`FtcRobotEntity.AMMO_CAPACITY`（现为 **4**）、`FtcRobotEntity.maxUpStep = 0.0F`（不能跨过护栏）、`FtcStarterBotRenderer.MODEL_SCALE`（默认 0.78）。机器人外观在 `models/block/ftc_robot_model.json`，颜色在 `textures/block/ftc_robot_*.png`；它借用了 `FtcBlocks.FTC_ROBOT_MODEL` 这个不注册物品、无碰撞的隐藏方块模型载体。
- **机器人模型载体**：`ftc_robot_model` 只是给实体渲染器用的 BlockState 模型（不在 FTC 标签页，也不会有物品），不是世界里的机器人方块；真正可驾驶的是 `firstftc:ftc_starter_bot` 实体。
- **发射器按键与射速**：`FtcKeyBindings.LAUNCHER_FIRE` 默认 `GLFW.GLFW_KEY_B`；现在发射的是慢速抛物线 shooter 球（`SHOOTER_SPEED` / `SHOOTER_GRAVITY`），不再沿用手投的直线弹道。机器人控制器右键的 `FtcRobotEntity.launchBall` 也调用 `setShooterArc()`。**以后新增物品也应追加在 `FtcItems` 已有物品之后**；插入中间会让旧存档的数值物品 ID 顺移。

### 参考来源

- 视频：[BIOBUZZ presented by RTX Field Walkthrough](https://www.youtube.com/watch?v=47X9sYnPijw)（FIRST Tech Challenge 官方频道）
- 官方动画：[BIOBUZZ presented by RTX Game Animation](https://www.youtube.com/watch?v=sUH3z5a5S9I)（计分叠加层：HIVE TIP +20、FLOWER 归属与 Bottom NECTAR +5）
- 实拍比赛：[Novi Qualifier 2026 – Qualification Match Q34 (FTC 11129)](https://www.youtube.com/watch?v=YaZp9gh5xCE)（机器人实际行驶、装球、向 HIVE 发射的参考）
- 官方手册：[BIOBUZZ Competition Manual — Section 9 ARENA](https://ftc-resources.firstinspires.org/ftc/game/manual-09)
- 官方计分规则：[BIOBUZZ Competition Manual — Section 10 Game Details, 10.5 Scoring / Table 10-2](https://ftc-resources.firstinspires.org/ftc/game/manual-10)
- 护栏商品尺寸：[FIRST Tech Challenge Perimeter Kit (am-0481)](https://andymark.com/products/first-tech-challenge-perimeter-kit)（Height: 12.3 in）
- 官方 StarterBot 目录：[FTC Robot and Team Resources (2026–2027 BIOBUZZ)](https://ftc-resources.firstinspires.org/ftc/archive/2027/team)
- 采用的参考设计：[goBILDA FTC StarterBot Resource Guide (2026–2027 Season)](https://www.gobilda.com/ftc-starter-bot-resource-guide-2026-2027-season/)（官方实拍图、CAD/装配步骤）；其它官方合作设计：[REV DUO FTC Starter Bot](https://www.revrobotics.com/duo/ftc-starter-bot/)、[Studica FTC Starter Bot](https://www.studica.com/ftc-starter-bot-resource-guide-2026-2027)、[AndyMark StarterBot](https://andymark.com/StarterBot2026-27)

## 七、常见问题

- **IDEA 提示没有 JDK / Gradle JDK 不对**：`File → Project Structure → Project → SDK` 选 `17`；`Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JVM` 选 `17`。
- **依赖没下载完整**：执行 `.\gradlew.bat --refresh-dependencies build`，或在 Gradle 工具窗口点刷新。
- **改了代码或模型后游戏里没变化**：停止正在运行的 runClient，再重新运行；只是改了模型/贴图的话也可以在游戏里按 **F3 + T** 重载资源包。
- **看不到 FTC 标签页**：创造模式物品栏顶部页码点 `>` 切到 `2 / 2`，FTC 图标在最左边顶部；生存模式没有创造标签页。
- **放了物品但海绵没下去**：只有掉落的 `ItemEntity` 会触发，并且要落在海绵正上方。物品栏里的物品、玩家、动物都不算。可以跑 GameTest 或看 F3 的 Targeted Block。
- **花巢只显示一半 / 被挡住**：花巢需要上方一格空气，放的时候占两格高；上方没有空间时不会消耗物品。用 `/setblock` 时不要把上半部分漏掉。
- **投出去的球不见了**：普通命中或出界后会回到可捡的 `FtcBallItem` 掉落物（比赛期间出界会自动回场）；射进 FLOWER 会被花仓接住，射进 HIVE 朝上 CELL 会被 CELL 接住并在该侧 HIVE 翻倒时全部掉回地面。只有 `/biobuzz reset` / 重置方块清场、或 `/biobuzz end` 结算时才清除剩余计分球。掉在 HIVE 四周的球有短暂拾取延迟（8 tick），随后任意机器人或玩家都能捡。
- **花里放了球但没加分**：请确认花里至少有一颗红色或蓝色 NECTAR。只有花粉时没有 FLOWER Owner，0 分；放入 NECTAR 后会按最高的 NECTAR 归 Owner，并且最低的 NECTAR 额外 +5。
- **空手右键花拿不出球**：只有位于最底部的那颗球是花粉时才能取出；如果底部是红色或蓝色 NECTAR，它不能从底部取出（官方规则）。先把上面的球/花粉取走，或者拆掉花回收全部球。
- **射了 HIVE 没反应或 +20 太晚**：黄球每颗 +1 充能，红/蓝大球每颗 +2；累计到 8 才翻倒并 +20（8 小、4 大或混合）。看准**红色或蓝色那一半的上方亮色 CELL**；如果打在下方暗色 CELL 上不会计数，会掉回物品。同一个 HIVE 的红色和蓝色计数独立。
- **远处射不中 / shooter 轨迹**：手投球仍快速、低重力并修好了 HIVE 伸出方块列时的碰撞漏检，测试用19格远投可中。**shooter 发射**现在是慢速高抛：要看得更清楚那颗球先上升后下落的弧线，请用控制器右键或发射器；它会比手投慢且下坠大，手动瞄准 HIVE 要瞄高一些。NPC 不用手动瞄，每次由 `solveAim` 按同样初速、重力和阻力模拟，优先选约55°的合法弧线，约16 ticks命中朝上 CELL。
- **Starter Bot 怎么开**：先从 FTC 标签页同时拿 **FTC Starter Bot** 和 **FTC 驾驶控制器**，右键部署机器人，再拿控制器右键机器人上车；用 W/S/A/D 走，Shift 下车。只拿着球右键机器人是在装球，不会上车。
- **按 W 没反应 / 机器人不动**：确认你确实坐在机器人上（用控制器右键过它），并且游戏窗口有键盘焦点；机器人是实体载具，不是方块，不需要也无法用红石驱动。A/D 是横移不是原地转向，转车头用鼠标。
- **机器人右键发射没球 / 无法发射**：最常见原因是料仓为空。普通机器人不刷球；现在**机器人自己（有人驾驶或无人驾驶都行）开到地上的掉落球或 FLOWER 旁边会自动吸取进自己的料仓**，有人驾驶时 action bar 会显示 `Intake picked up ...` 和 `hopper X/4`。也可以下车站着，拿着花粉球/红色花蜜球/蓝色花蜜球右键机器人手动装填；或者坐着时按数字键切到球，拿着球右键直接装填机器人（不会丢出去）。看到 `Hopper is empty` 就说明装填还没发生。它按装填顺序 FIFO 发射，混合球时先装哪组先射哪组。料仓上限只有 4 个，满了就先把已有的球打出去；满仓时附近掉球会留在地上，不会跳进玩家背包。
- **FTC 发射器按 B 没反应 / 怎么改键**：先确认快捷栏当前选的是 **FTC 发射器**（黄色/银色的手持图标），不是控制器或球；在主手或副手都算。默认键是 **B**，如果被其它模组占用，去 **Options → Controls → Key Binds** 搜索 **FirstFTC**，把 `Fire FTC Launcher` 改成别的键。发射需要弹药：步行时要有花粉/花蜜球在背包或副手；骑机器人时优先消耗机器人料仓。出现 `Launcher empty ...` 就表示手里拿对了，但没球可发。
- **机器人怎么回收**：Shift 下车后，**Shift + 右键机器人** 会把它收回成 `FTC Starter Bot` 物品，并把剩余弹药掉在地上；控制器不会消耗。机器人不会被普通攻击打死，也不会自动消失。
- **分数不对 / 想重新开始**：用 `/biobuzz status` 看当前分数；`/biobuzz reset` 清零并清空**已加载**的花和 HIVE（单人测试时保证花和 HIVE 所在区块已加载）。未加载区块里的方块数据不会被这条命令扫描到。
- **装了模组却没有记分牌**：记分牌在服务器启动时自动建立，名称为 `biobuzz`。如果之前用原版命令删掉了这个计分板，重启世界或运行 `/biobuzz status` 会重新创建；不要在聊天栏用原版 `/scoreboard objectives remove biobuzz` 手动删它。
- **中文乱码**：Java 文件、JSON 请保持 UTF-8（无 BOM）；本工程已配置 UTF-8 编译。
- **不要删除 `gradle/wrapper`**：Gradle 8.8 由它自动下载和启动，不需要单独安装 Gradle。

## 八、已验证的结果

- `gradlew.bat --version`：Gradle 8.8，JVM 17.0.0.1。
- `gradlew.bat build`：`BUILD SUCCESSFUL`，作者 **daniel**，模组简介已替换为完整的 BIOBUZZ 场馆介绍（见 `mods.toml` description 与上文本轮说明），生成 `build/libs/firstftc-1.0.0.jar`（381,800 字节），类文件 major version 61（Java 17）。SHA-256 `D811E03F716B1CAD33431314C07389EEB91189DF4139AEBD1D349C60222A70D9`；桌面副本哈希完全一致。
- `gradlew.bat genIntellijRuns`：成功生成 4 个 IDEA 运行配置；IDEA 的 Project SDK / Gradle JVM 均为 JDK 17。
- `gradlew.bat runGameTestServer`：**33 个必需测试全部通过**（`All 33 required tests passed :)`，退出码 0）。覆盖之前所有系统，加上本轮新增：**响应式GUI在高度240、1–4人时保存/取消完全位于最后一行下方并留在屏内；模式按钮宽度适合窄GUI；新手课程恰为六节**。
- `gradlew.bat runClient`（计时器/护栏版本实机）：该版本客户端成功启动并加载临时 `FTC Timer Test` 存档，第一人称展示新计时器大屏 `BIOBUZZ MATCH TIMER / 02:30 / READY | AUTO 0:30 + TELEOP 2:00`。**加入模式方块及本次修复后的最终客户端都能编译并启动到标题**；修复版启动后窗口被外部最小化，按CUA规则停止操作，因此新版配置界面和询问弹窗没有截图级实机验证，改用纯布局几何断言及编译检查。模式方块/配置界面/新手屏幕模型语言网络代码都在最终JAR内。全部 32 个 HIVE blockstate 变体、8 个 HIVE 模型、39 个方块元素组成的 StarterBot 模型、物品图标、观众皮肤、联盟NPC、比分大屏、重置/开始方块、停车区、计时器、模式方块/配置界面/新手屏幕类、FTC世界预设/标签/场馆模板均在最终JAR中；共77个 JSON 用 Python 标准解析器逐个验证通过。新增物品均追加在已有物品之后；旧物品与原有存档内容不变。
  - 之前已通过游戏内截图确认右侧 `BIOBUZZ / BLUE / RED` 记分牌与 `/biobuzz reset` / `/biobuzz status`；截图见 [biobuzz-scoreboard.png](docs/screenshots/biobuzz-scoreboard.png)。
  - 本轮实机验证了：拿到 `FTC Starter Bot` 物品并右键部署，能看到带银色多孔机架/黄黑轮/控制模块的模型；用 `FTC Driver Controller` 右键后成功坐进驾驶位；按住 **W** 从出生点开到了地板区并接近 HIVE；空料仓右键控制器出现 `Hopper is empty` 提示。实机截图见 [starterbot-driving.png](docs/screenshots/starterbot-driving.png)。
  - **FTC 发射器实机验证**：在 `FTC Sponge Test` 中拿到 `firstftc:ftc_launcher`，选中它后直接按 **B**，屏幕显示 `Fired Pollen Ball - 23 balls left.`，手中发射器保持选中、背包花粉数量减少并生成飞行球。截图见 [launcher-b-fire.png](docs/screenshots/launcher-b-fire.png)。骑乘时优先消耗机器人料仓由 GameTest 验证。
  - **观众实时反应实机验证**：在 `FTC Sponge Test` 中生成 `firstftc:referee`、`firstftc:red_alliance_fan`、`firstftc:blue_alliance_fan`，三只并排站立外观见 [spectators-idle.png](docs/screenshots/spectators-idle.png)。在游戏内用 `/biobuzz add red 2` 后，裁判举右臂、红方观众双手高举挥动并冒出绿色 HAPPY_VILLAGER 粒子、蓝方观众低头垂臂，见 [spectators-red-score.png](docs/screenshots/spectators-red-score.png)；再 `/biobuzz add blue 2` 后蓝方观众欢呼、红方观众失落、裁判继续举手，见 [spectators-blue-score.png](docs/screenshots/spectators-blue-score.png)。随后用负分命令把记分恢复到修改前的 40/0，反应会自然结束回待机。
  - 装载、4 球 FIFO 料仓、真实发射生成投掷物、Shift 下车、自动采集、围栏阻挡和观众状态切换由上面的 GameTest 覆盖。`FTC Sponge Test` 存档状态以你上次退出时保存的为准。
  - **FTC 比分大屏实机验证**：在 `building` 的东侧看台顶部 `(24,-51,-12)` 放置 `firstftc:ftc_score_screen[facing=west]`，从球场向东看可见 5×2.5 格电子屏、蓝色/红色分区、队伍名和大号数字。用 `/biobuzz add blue 3`、`/biobuzz add red 2` 后，屏幕数字立即从 `0 / 0` 变成 `3 / 2`；再 `blue +1` 变成 `4 / 3`，蓝队观众举手、红队观众低头，截图见 [stadium-score-reaction.png](docs/screenshots/stadium-score-reaction.png)。最后用负分命令恢复到 `0 / 0`，屏幕和观众同步回到待机。截图 [stadium-full-crowd-close.png](docs/screenshots/stadium-full-crowd-close.png) 和 [stadium-full-crowd-aerial.png](docs/screenshots/stadium-full-crowd-aerial.png) 显示坐满后的近景和鸟瞰。
  - **满场观众落盘验证**：保存后重新读取存档，实体区域里有 **427 名红方观众 + 427 名蓝方观众**（全部 NoAI/Invulnerable、站在 7 层彩色地毯座面上、朝向球场中心），另有 2 名裁判；大屏方块实体也已写入 `(24,-51,-12)`。生成 854 名观众的瞬间服务端有一次 `Can't keep up` 警告，稳定后操作和显示正常；大量观众时音效/粒子已做抽样降载，姿态反应仍覆盖全体。
- **本次修复验证**：最终33项GameTest退出码0。`FtcModeLayout` 直接覆盖用户截图的GUI高240/四人状态：最后一行底182，保存按钮顶200、底218，完全不再遮挡；窄至320宽也容纳三颗模式按钮。新手引导六节课数量断言通过，玩家询问/选择/六步推进代码已编译进最终JAR；`/biobuzz tutorial on|off` 提供重播/关闭。修复版测试客户端启动到标题后被外部最小化，因此未再操作其窗口，测试副本 `FTC Tutorial Test` 已删除；用户自己的世界/游戏窗口未被关闭或发送按键。本轮没有修改任何世界方块数据或模板，仅代码/语言资源更新。
- **模式调节阶段测试与安装**：当时32项GameTest退出码0，名单规划与阵营校验测试通过。独立NBT读回 `building`、`New World (1)`、`New World (2)`、`New World (3)` 的 `(10,-60,-22)` 均为 `firstftc:ftc_mode_block`（原白地毯已替换）；模板 palette56、blocks8605、entities862、带NBT方块124个，`(10,-60,-22)` 的模式方块在rel`(25,1,10)`。修改前备份为 `backups/*-before-mode-block-20261228.zip`。计时器方块/停车带/原比分没有被此轮覆盖（只重新压缩对应chunk并追加新扇区）。测试用 `FTC Mode Test` 副本已清理，未向用户当前窗口发送输入。
- **本轮计时器实机画面**：计时器版本的JAR客户端用临时副本 `FTC Timer Test`（测试后已删除）载入，玩家传送到北侧场内 `(3.5,-60,-18.5)` 朝北看到新控制台底座和上方大屏。截图 [ftc-timer-ready.jpg](docs/screenshots/ftc-timer-ready.jpg) 中清楚显示金色 `BIOBUZZ MATCH TIMER`、青色大号 `02:30`、绿色 `READY | AUTO 0:30 + TELEOP 2:00`；屏幕自发光、模型和渲染器正常，日志无模组异常。该次实机确认的是待机2:30画面；active时每秒递减/阶段切换由服务端公式单元断言及方块实体ticker实现，未等待完整150秒作实机录时验证。
- **本轮计时器/护栏落盘与碰撞检查**：四份实际竞技存档 `building`、`New World (1)`、`New World (2)`、`New World (3)` 与 `ftc_arena.nbt` 读回都在 `(3,-60,-22)` 有 `firstftc:ftc_match_timer[FACING=south]` 及对应 `firstftc:ftc_match_timer` 方块实体；原位置白地毯/北侧走道其他方块不变。模板现 palette55、blocks8605、entities862、带NBT方块124个；同时清掉了停车垫位置遗留的6个旧海绵BE标签（模板及四个世界），读盘确认停车位置只剩纯停车方块、黄色起始海绵等真正BE正常。修改前备份 `backups/*-before-timer-20261228.zip`。GameTest 30实际用 `CollisionContext.of(player)` 与 `CollisionContext.of(robot)` 取到的高墙都是384格，空上下文与可见`getShape`仍0.5125格；旧测试保持通过。
- **自动测试物理验证（HIVE 吐球、界外回场、停车计分、海绵、抛物线）**：最终 31 项测试退出码0。HIVE 测试用真实的 `handleBallHit` 调用了8个小黄球后从测试场实体列表读到8个掉落花粉；蓝侧4个大球翻倒后总掉落变12个（额外4个蓝花蜜）。出界测试验证了掉落物原实体被移回内场、类型不变，场内球不动，飞行投掷物被转为场内蓝花蜜球。停车测试布置了红、蓝垫与四种身份/位置，`countParkedRobots` 得 RED2（含一台仅0.25格压线的车）BLUE1，`awardParkingBonus` 后 RED +40、BLUE +20，错色红车在蓝垫上不计；另断言修正后的 AI 停车目标坐标。海绵测试真实生成机器人等待其压到 `pressed=true/0.9格`，再给自主油门让它从压低的起点驶出，最终检查 `pressed=false/1.0格`。抛物线测试断言 AI 求解仰角55°、实际投掷物默认手投重力0.006、shooter重力0.04，从真实起始位射出后最高上升超过1.5格并命中红色朝上CELL加充能；机器人控制器与FTC发射器测试也断言生成球的重力是 shooter 的0.04。
- **停车区位置更正落盘检查**：用户用截图明确正确布局后，独立 NBT 解析器读回 `building`、`New World (1)`、`New World (2)`、`New World (3)` 四个世界都是恰好6块：蓝方 `(1,-61,-7)`、`(2,-61,-7)`、`(3,-61,-7)`，红方 `(7,-61,-17)`、`(8,-61,-17)`、`(9,-61,-17)`。前三者旧错误四格 `(1,-61,-9/-14)`、`(9,-61,-9/-14)` 已还原为 `firstftc:ftc_sponge`；之前离线写入时曾误改的场外 `z=-1` 三格也已还原为 `minecraft:smooth_stone`。`building`仍20:20、`New World (1)`仍0:0、`New World (2)`0:0未变；`New World (3)`是你的正在运行的窗口，六格本来就正确，全程未写入/未关闭。修改前备份为 `backups/*-before-relocating-pads-20261228.zip`。FTC 模板读回6块停车垫、palette=54、含 start_block、blocks=8605、entities=862、size=41×19×41。
- 停车奖励与倒计时的代码路径：每 tick `tickRobots` 在剩余≤200 ticks时改让 NPC 开往停车位，`finishMatch` 调用 `awardParkingBonus(level)`；本轮没有重新等待一整场150秒去实机打分，但评分 helper 在 GameTest 里实际写入了记分牌并验证了+20/台的增量。下一场实机即可看到最后10秒动作栏提示、NPC驶上P垫和 `PARK BONUS` 聊天结算。
- **2v2 时钟与手动阶段实机验证（比赛逻辑首轮）**：在演示存档右键开始方块，日志 `FTC match started by Dev on RED: player bot + 1 allied NPC vs 2 enemy NPCs`；游戏内看到 AUTO 倒计时、NPC 自动发射令 RED/BLUE 双方 HIVE TIP +20，日志中 `22:35:13` 开始、`22:35:43` 发出 `AUTO complete — TELEOP 2:00 begins! You are back in your robot's seat`，正好差 **30 秒**。手动阶段按 **W** 后机器人相机位置明显向 HIVE 靠近；右键控制器确实从料仓发射。游戏时钟累计到 2:00 后日志 `22:37:57` 出现 `FTC match finished: BLUE 220 : RED 340` 并停止继续加分（中途暂停菜单不计时）。此后最终版又补上了自动选中/发放控制器。
- **最终版：箱子倒球、每花4球、机器人开车采集**：最终 JAR 在 `New World (1)` 两次开赛，日志均为 `supply[red=12, blue=12], flowers filled=4 (4 pollen each)`。第一次比赛保存后读盘：两个供给箱 `Items` 都变为空、四朵花 `Balls` 都为0、地面 `ftc_match_supply` 为0，同时机器人的得分已达 **RED 60 : BLUE 20**，四台比赛机器人已回到各自起始位——说明地面24球和花中16球已经全部由机器人自己吸走（进了各自料仓或被发射消耗），不是留在原地。第二次从重置后的满箱重新开始，在高空截图 [ftc-match-collect.png](docs/screenshots/ftc-match-collect.png) 中可看到四台机器人已离开起始位、分别停在四个收集车道球堆旁（红方西侧两堆、蓝方东侧两堆），与 `ftc-match-setup.png` 的开赛消息对应。游戏日志里 `TELEOP 2:00` 重新计时、随后正常出现 `TELEOP 1:25` 的动作栏倒计时和双方分数；没有任何 `Exception` 或模组错误。截图 [ftc-start-reset-blocks.png](docs/screenshots/ftc-start-reset-blocks.png) 显示开始方块（红播放键）和相邻的重置方块。
- **重置/再开赛/落盘验证（最终版）**：第二场比赛进行到 TELEOP 1:25 时右键重置，HUD 立刻回到 BLUE 0 / RED 0；退出保存后读盘 `firstftc_match.dat`：`Active=0`、`Phase=0`、`ChestStock` 有两个来源箱快照；红箱 `(-2,-61,-17)` 恢复为8花粉+4红花蜜、蓝箱 `(12,-61,-7)` 恢复为8花粉+4蓝花蜜；四朵花 `Balls=0`；实体只剩余观众 854、裁判2、展示框6，无任何 `ftc_match_robot` 或比赛投放球；`scoreboard.dat` RED 0、BLUE 0。随后再次开赛日志仍是 `supply[red=12, blue=12]`、`flowers filled=4`，证明重置回填和复用都能工作。
- **原 `building` 世界保持进度**：最终版打开原存档、只执行 `/setblock 6 -60 -22 firstftc:ftc_start_block` 并保存。读盘原位置为 `firstftc:ftc_start_block{running=false,side=red}`、`(8,-60,-22)` 仍是 `firstftc:ftc_reset_block`、大屏仍在 `(24,-51,-12)[facing=west]`；`scoreboard.dat` 保持 **RED 20 / BLUE 20**，箱子和观众也没有被测试比赛改动。`New World (1)` 演示存档现在是重置后的干净状态（0:0、箱子满、花空、无比赛机器人），可直接再次右键开始方块。备份 `backups/building-before-match-feature-20261227.zip` 保留。
- **FTC 重置方块右键实测**：为了不破坏 `building` 里你当时的比分，把存档复制成临时的 `FTC Reset Test` 后测试。副本初始 BLUE 20 / RED 20；站在北侧白色走道对着 `(8,-60,-22)` 的红色 R 按钮按右键，屏幕右侧立刻显示 BLUE 0 / RED 0，聊天栏出现 `BIOBUZZ reset complete — scores, FLOWERs, HIVEs, robot hoppers and loose balls restored (removed 0 loose ball entities).`，截图见 [reset-block-result.png](docs/screenshots/reset-block-result.png)。保存后读取副本 `data/scoreboard.dat` 为 RED 0、BLUE 0；用副本重新生成模板时也确认四朵花 `Balls` 都是空列表、HIVE 上下半 `red_tipped=false, blue_tipped=false`、红蓝充能与球数都是 0。副本里没有散落球所以提示移除 0 个；移除飞行球/地面掉落球/清空机器人料仓/停止 NPC 动画的逻辑走同一轮实体遍历。`building` 原存档保留你当时的 **20:20** 和新增的 `(8,-60,-22)` 重置方块，没有被清零。
- **FTC 世界类型实测**：在 `Create New World → More World Options...` 中循环 World Type 确实出现 `World Type: FTC`，截图见 [ftc-worldtype-select.png](docs/screenshots/ftc-worldtype-select.png)。用 Creative + Cheats 创建新世界时会弹出一次“experimental features”确认，点 Yes 后成功进入。这是数据包提供的世界预设，所以原版会按 experimental 处理。保存后的 `level.dat` 里 generator=`minecraft:flat`，四层分别为 bedrock/dirt/`firstftc:ftc_reset_block`/grass，`SpawnX,Y,Z = 5,-60,-22`；`data/firstftc_arena.dat` 为 `{ArenaInitialized:1b, FirstJoinDone:1b}`；`DayTime` 在 1000 左右且 `doMobSpawning=false`。读盘确认场馆中有 **427 蓝方观众 + 427 红方观众 + 2 裁判 + 6 个物品展示框**，没有任何多余的自然生物；首次加入的玩家坐标被放到 `(5.5,-60,-21.5)` 朝南的北侧走道。该次验证创建的世界保留在 `run/saves/New World (1)` 可直接打开查看；临时 `FTC Reset Test` 副本已删除，备份 `backups/building-before-reset-test-20261227.zip` 保留。
- 改名兼容：`FirstFtcMod.onMissingMappings` 会把旧存档里的 `firstftc:ftc_token` 迁移到 `firstftc:ftc_heart`。载入旧测试世界时日志不再出现 `Unidentified mapping from registry minecraft:item` 错误。
- `gradlew.bat runServer`：已能启动 Forge 专用服务端开发目标；因为还没有同意 EULA，它按预期停在 `run/eula.txt` 的 `eula=false` 提示处。是否同意 EULA 由你决定。

祝开发顺利！

