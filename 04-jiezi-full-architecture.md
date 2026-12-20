# 04 · 《芥子》（Jiezi）全栈架构、渲染管线与自动化验收剖析

对应源码：`TCeramic/jiezi` → `芥子-源码/`（Minecraft `1.21.1`、Fabric Loader `0.16.14`、Fabric API `0.116.19+1.21.1` Jar-in-Jar、Java `21`、OpenGL `3.2` / GLSL `#version 150`）。

---

## 一、单一自相似数学法则（`Law.java`）

整个模组**没有额外维度、没有复制区块**，全部奇观只围绕莲台不动点 `pivot(seat) = (seat.x + 0.5, seat.y + 0.72, seat.z + 0.5)` 展开：

- **`SCALE = 64.0`**、**`PIVOT = 0.72`**、**`RADIUS = 92`** 格浮岛半径。
- 缩入微缩：`shrink(s, w) = p + (w - p) / 64`
- 放大至现实/天穹：`expand(s, m) = p + (m - p) × 64`
- 时间延迟（「外面的世界比这里慢半拍」）：戳击 `POKE_DELAY = 46` ticks（2.3s）、供品巨物落地 `58` ticks（2.9s）、外部巨人动作回放 `Beyond.lag` 初见 `74` ticks（3.7s），回头后缓降至 `30` ticks（1.5s）。
- 穿梭时序：`TRAVEL_IN = 112` ticks（第 `62` tick 切换坐标）、`TRAVEL_OUT = 104` ticks（第 `44` tick 切换）、生长 `GROW_TICKS = 200`（10s）。

---

## 二、原生世界无缝注入渲染栈（16 份 GLSL + Blaze3D 共存）

### 2.1 状态隔离与帧缓冲（`Gl.java`、`Frame.java`、`Sky.java`）
- `JieziClient` 仅挂接 `BEFORE_DEBUG_RENDER`（主绘制）、`LAST`（云雾穿梭）和 `BLOCK_OUTLINE`（隐藏原版方块线框）。
- **`Gl.end()` 核心技巧**：通过 AccessWidener 将 **`ShaderInstance.lastProgramId = -1` 与 `EffectInstance.lastProgramId = -1` 强制复位**，解绑 8..0 纹理单元与 VBO，恢复混合/剔除/深度并切回主 FBO，彻底根治 Blaze3D 误以为原版着色器仍在绑定的黑屏/花屏问题。
- 异常熔断：任何渲染异常捕获后置 `broken = true` 停止自绘，保护存档。
- FBO：`ms`（4× MSAA `RGBA16F` + `DEPTH32F`）、`hdr`（解析目标）、`b1/b2`（1/4 分辨率乒乓 Bloom）、`shLotus`（1536²）、`shMini`（2048²）、`Beyond.far`（全分辨率原版 `TextureTarget` 供天穹巨人再光照）。

### 2.2 实时微缩浮岛与递归嵌套（`Mini.java` + `mini.vsh/fsh`）
- **后台线程池（`1~4` 线程 `"芥子-网格"`）**：按距离中心从近到远排序瓦片；拷贝 3×3 区块 `PalettedContainer` 与高度图构建快照；实现虚拟 `BlockAndTintGetter`，**把半径 `radius` 外与贴合莲碗内曲面的起伏底面以下一律返回 `Blocks.AIR`**——直接复用原版 `BlockRenderDispatcher` 自动生成裸露土石剖面！同时剔除完全埋在地下的不可见方块。
- **实时同步**：`ClientLevelMixin`（方块更新）+ `ClientChunkCacheMixin`（光照更新）+ `CHUNK_LOAD` 事件即时触发受影响瓦片重烘（单瓦片节流 `220ms`）。
- **逐方块螺旋飞升动画（`mini.vsh`）**：盛开期按距中心距离与高度错峰让每个方块自 `y = -34 + 10h` 旋转上升就位，并绽放金色边缘辉光。
- **双阴影与水面反射（`mini.fsh`）**：同时采样 `uLoMap`（莲瓣与铜环投射到小世界的阴影）和 `uShMap`（微缩地形自阴影），各用 8 采样旋转 Vogel-disk PCF；水面层用 3D 值噪声法线 + Schlick Fresnel 反射天空；瞄准处画出脉动金环（`uHit`）。
- **三级递归自相似（`Frame.java:65-66`）**：当镜头贴近导致投影像素阈值满足条件时（`>6px`、`>9px`），在微缩世界内继续绘制 `1/64` 内莲和 **`1/4096` 二级嵌套微缩世界**！

### 2.3 64× 延迟巨人、双段屈腕 IK 巨手与再光照（`Beyond.java` + `far.fsh`）
- **120 帧姿势录放**：每 tick 扫描莲台 9 格内生物并存入环形快照；渲染巨人时临时覆写 `WalkAnimationState` 与朝向、`EntityMixin` 接管 `getPose()`、`PlayerRendererMixin` 隐去巨人原版右臂、`EntityRendererMixin` 隐去名牌，直调原版 `EntityRenderDispatcher` 以 `64×` 缩放置入离屏 `far`。
- **双段屈腕 IK 巨手（`Beyond.arm()`）**：直接读取玩家真实 `PlayerSkin`（自动兼容 Slim 3px / Wide 4px 与袖套层），前臂斜探、手腕下弯直戳地面，精确切换戳击食指 / 捏取双指钳 / 倒水桶姿态。
- **屏幕空间大气再光照（`far.fsh`）**：从 `far` 深度缓冲执行**四邻域选短边防破边法线重建**，施加太阳方向光、4 点轮廓光、指数大气透视、环腰 FBM 云带、以及夜举火把映射至巨空间的暖光照脸 `uLamp`。
- **双 Pass HDR 合成与深度注入（`Frame.composite()` + `composite.fsh`）**：4 遍双半径分离式高斯 Bloom + ACES；Pass 1 `depthMask(false)` 混色与辉光外溢，Pass 2 `colorMask(false)` 精确向原版深度缓冲回写自定义几何深度！
- **穿梭云雾隧道（`mist.fsh`）**：`log(r + 0.03) * 1.5 - uTime * 3.4 * uDirn` 对数极坐标多层 FBM 云纹，完美掩盖 `SWAP_IN`/`SWAP_OUT` 瞬间传送。

---

## 三、全部 10 个 Mixin 与 8 条 AccessWidener 完整参考表

### 3.1 `jiezi.mixins.json`（10 个 Client Mixin）
| Mixin | 目标类 | 注入方法与时机 | 作用 |
| :--- | :--- | :--- | :--- |
| `CameraMixin` | `Camera` | `setup` (`TAIL`) | 穿梭时接管相机坐标/旋转/`detached`；平时叠加巨人脚步创伤震动 |
| `ClientChunkCacheMixin` | `ClientChunkCache` | `onLightUpdate` (`HEAD`) | 通知 `Seats.lightChanged` 触发微缩光照重烘 |
| `ClientLevelMixin` | `ClientLevel` | `sendBlockUpdated` / `getSkyDarken` / `getSkyColor` / `getStarBrightness` | 同步方块修改；夜举火把时提亮天空至暖橙黎明并淡化星辰 |
| `EntityMixin` | `Entity` | `getPose` / `turn` (`HEAD`) | 为延迟巨人注入历史 `Pose`；穿梭期间锁定鼠标视角 |
| `EntityRendererMixin` | `EntityRenderer` | `renderNameTag` (`HEAD`) | 隐藏微缩与巨人实体名牌 |
| `GameRendererMixin` | `GameRenderer` | `renderItemInHand` (`HEAD`) | 伸手交互或穿梭时隐藏原版第一人称手臂 |
| `GuiMixin` | `Gui` | `render` (`HEAD`) | 穿梭动画期间隐藏 HUD |
| `KeyboardInputMixin` | `KeyboardInput` | `tick` (`TAIL`) | 穿梭期间清零移动/跳跃/潜行输入 |
| `MinecraftMixin` | `Minecraft` | `startUseItem` / `startAttack` / `continueAttack` (`HEAD`) | 瞄准小世界时拦截右键/左键/长按挖矿，转交 `Hand` 处理 |
| `PlayerRendererMixin` | `PlayerRenderer` | `setModelProperties` (`TAIL`) | 渲染巨人右臂伸手时隐藏原版 `rightArm` 与 `rightSleeve` |

### 3.2 `jiezi.accesswidener`（8 条）
| 权限 | 目标成员 | 用途 |
| :--- | :--- | :--- |
| `accessible field` | `ShaderInstance.lastProgramId` (`I`) | `Gl.end()` 重置 `-1` 防 Blaze3D 缓存错乱 |
| `accessible field` | `EffectInstance.lastProgramId` (`I`) | 同上（后处理效果缓存） |
| `accessible field` | `WalkAnimationState.speed` / `speedOld` / `position` (`F`) | `Beyond.giants()` 覆写并还原历史步态 |
| `accessible method` | `Camera.setPosition(DDD)V` / `setRotation(FF)V` | `Travel.camera()` 驱动穿梭镜头与震屏 |
| `accessible field` | `Camera.detached` (`Z`) | 穿梭拉远 >1.6 格时显现玩家第三人称本体 |

---

## 四、世界机制、7 大双向交互与叙事导演

- **3×3 多方块莲台**：`SeatBlock` + 8 个带偏移属性的 `SeatPartBlock`（挖任意一格整体掉落 1 粒 `jiezi:mustard_seed` 并吐出供品）。
- **天际线感知选址（`Deeds.findSite`）**：初次露天站立 130 ticks 后 `DriftingSeed` 现身引导；选址脚本执行 **16 方位 × 6 半径天际线仰角扫描**，重罚**背后方向**地形遮挡 >8° 的位置，确保玩家「回头」时巨人立于开阔苍穹下！
- **微缩射线投射（`Hand.look`）**：把视线按 `expand` 投影进 64× 真实空间做 `level.clip`，同时检测真实世界遮挡（近距方块挡住微缩）和生物膨胀包围盒。
- **5 种网络包（`Net.java`）**：`Act`（C2S）、`Reach`（S2C 200 格广播，多人同样可见巨手）、`Travel`、`Thud`、`Innocent`。
- **初见惊艳演出（`Director.java`）**：低头凝视莲心且背后视线通畅时，触发 `behind_you` 背后空间音效、将延迟锁至 `74` ticks，26 ticks 后底部低语 **「回头。」**；玩家真正转身（`dot < -0.55`）授予隐藏成就 `jiezi:turned` 并缓缓放宽延迟至 30 ticks。同时管理 4 路随距离/状态淡入淡出的环境循环音。

---

## 五、程序化莲台、贴图与音频管线（`art/`）

### 5.1 `.jzm` 32B 紧凑二进制网格（`build.py` / `Gl.Mesh`）
- Header（12B）：`"JZM1"` + `int32 nv` + `int32 ni`。
- Vertex（32B）：`Pos(3f)` + `UV0(2f)` + `Normal(4×i8 norm)` + `Tangent+Sign(4×i8 norm)` + `Bone(2×u8 int)` + `Weight(2×u8 unorm)`；Indices：`uint32`。
- 6 个模型：`seat`, `petal`（10 瓣 × 6 骨阻尼弹簧，玩家靠近时正面花瓣礼貌低垂）, `hoop`（随游戏时间日晷旋转）, `stamen`（50 根摇曳花蕊）, `bead`（日珠）, `seed`。

### 5.2 高精 PBR 纹理合成（`tex.py`，NumPy + PIL）
- **`seat`（2048²）**：雕塑仰覆莲瓣 + 五壶门嵌金隶书 **「芥子納須彌」** + 嵌金回纹 + 碗内 **120 星图**；按 `seat_profile()` 精确折线执行 **2D 半球 31 射线剖面 AO**。
- **`petal`（1024²）**：13 脉扇状叶脉 + 青瓷底→暖白→粉红→胭脂瓣尖，配合 `lotus.fsh` 薄瓣次表面散射。
- **`hoop`（8192×256）**：古铜锈蚀 + 嵌金 **十二地支（卯辰巳午未申酉戌亥子丑寅）** 与 288 刻度（夜间自发光）。
- **`seed`（1024×512）**：190 点抖动斐波那契球面 **Voronoi 网格脊线**（球面度规法线修正）。

### 5.3 21 份纯代码音频（`art/audio.py`）
- 48 kHz D 五声音阶；频域噪声 + **循环卷积混响无缝循环**（`vloop`）；双失谐分音磬碗；STFT 时变滑窗；**9 八度 Shepard-Risset 无限滑音**用于 `travel_in`/`travel_out`；**小扬声器心理声学低音谐波激励器**（`tanh(4.5x)*|x|^0.25` 带通 `115–620 Hz`）让笔记本喇叭也能听出巨物落地的厚重低音。

---

## 六、热重载实机自动化验收框架（`src/auto/java/dev/jiezi/auto/Auto.java`）

仅 68 行代码、位于独立 `auto` sourceSet（**正式打包 JAR 自动排除**）。运行中每 tick 检测 `-Djiezi.auto=auto.txt` 的修改时间，**无需重启 JVM 即可实时热重载执行脚本**，自动释放鼠标并关闭失焦暂停，输出日志至 `auto.log`。

完整 27 条指令 DSL：
- **生命周期**：`world <name> <seed> <gametype>`、`ingame`、`leave`、`quit`、`wait <ticks>`、`reload`（热重载资源包并等 60t）
- **定位与造景**：`goto <biome>`（6400 格内搜索群系）、`site <rMin> <rMax>`（反射直调 `Deeds.findSite`+`prepare` 建台）、`raise <dx> <dy> <dz> [old]`、`findseat`、`seatok`、`around <ang> <r> [pitch] [dy]`
- **视线与操作**：`look <yaw> <pitch>`、`turn <dx> <dy>`、`aim <x> <y> <z>`（自动 `Law.shrink` 瞄准微缩坐标）、`key <use|attack|sneak|forward|jump> <down|up>`、`slot <0..8>`、`follow`（自动追随飘种）
- **命令与输出**：`cmd <vanillaCmd>`、`give <item>`、`hud <on|off>`、`fov <n>`、`rd <n>`、`view <0..2>`、`state`（打印 `open/birth/grow`）、`shot <name>`（抓图 `<name>.png`）、`log <msg>`（附带坐标、FPS、俯仰角）
