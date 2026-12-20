# 01 · 《悬剑》引擎架构、OpenGL 3.2 PBR 管线与底层系统剖析

对应源码：`TCeramic/xuanjian` → `源码/mod/`（Minecraft `1.21.1`、Fabric Loader `0.16.14`、Java `21`、OpenGL `3.2 Core` / GLSL `#version 150 core`）。

---

## 一、零依赖 Fabric 接入与宿主解耦

### 1.1 构建与无 `entrypoints` 机制
- `build.gradle`：`fabric-loom 1.8.13` + `loom.officialMojangMappings()`，Java 21 UTF-8。
- **`dependencies` 仅包含 `com.mojang:minecraft:1.21.1` 与 `net.fabricmc:fabric-loader:0.16.14`**，**零 `fabric-api`**，零 AccessWidener（全部字段访问仅靠 `@Shadow`）。
- 直接复用 MC 自带传递依赖：LWJGL（GL32C / GL33C / EXT、GLFW + `GLFWNativeWin32`、OpenAL `AL10`/`ALC10`/`EXTEfx`/`EXTThreadLocalContext`、STB `STBImage`/`STBDXT`/`STBVorbis`、`MemoryStack`/`MemoryUtil`/`JNI`/`APIUtil`/`LibCStdlib`）、JOML（`Matrix4f`/`Vector3f`/`Vector4f`）、Gson、SLF4J。
- `fabric.mod.json` **没有 `entrypoints` 字段**，仅声明 `"environment": "client"` 与 `"mixins": ["xuanjian.mixins.json"]`，完全靠标题界面和暂停界面 Mixin 唤醒。
- 资产直读：`Res.java` 通过 `getResourceAsStream("/assets/xuanjian/" + path)` 读取 classpath 资源（支持 `-Dxj.res=<path>` 开发期热目录覆写）。连 MC 界面里的「悬剑」竖牌按钮（`Plate.java`）也绕过资源包管线，用 `NativeImage.read` + `DynamicTexture` 手动注册为 `xuanjian:plate`。
- 开发钩子：`if (file('../devmc/dev.gradle').exists()) apply from: '../devmc/dev.gradle'`。

### 1.2 5 个 Client Mixin 完整清单

| Mixin | 目标类 | 注入点 | 精确职责 |
| :--- | :--- | :--- | :--- |
| `TitleScreenMixin` | `TitleScreen` | `init` (`TAIL`) | 在按钮右侧添加 `42×84` 竖牌 `Plate`（`x = min(width/2 + 112, width - 46)`，`y = max(4, min(height/4 + 46, height - 98))`） |
| `PauseScreenMixin` | `PauseScreen` | `init` (`TAIL`) | `showPauseMenu == true` 时添加同款竖牌入口 |
| `GameRendererMixin` | `GameRenderer` | `render` (`HEAD`, cancellable) | 若 `screen instanceof GameScreen && overlay == null`，执行 `s.frame(minecraft)` 后 `ci.cancel()`，完全接管主 FBO |
| `MinecraftMixin` | `Minecraft` | `getFramerateLimit` (`HEAD`, cancellable) | 解除原版在无世界菜单界面下的 60 FPS 硬上限，改用玩家设置的 `window.getFramerateLimit()` |
| `MusicManagerMixin` | `MusicManager` | `tick` (`HEAD`, cancellable) | 在 `GameScreen` 活跃期间静默原版 BGM tick |

### 1.3 `Host`、`Input`、`GameScreen` 与 `Ime`
- **`Host.java`**：将引擎 `xuanjian.game.Game` 与 MC 彻底隔离（10 个方法：`skin`, `playerName`, `frameLimit`, `volume`, `musicVolume`, `dataDir`, `grab`, `leave`, `clip` 读写），支持 `Game(host, sound)` 与无头测试 `Game.dry`。
- **`Input.java`**：25 个动作槽位（`N=25`：`FWD/BACK/LEFT/RIGHT`, `ATTACK/GUARD/DODGE/FLASK/USE/SKILL/RETURN/LOCK/INFO/PAUSE/UP/DOWN/OK/TECH/POWER`, `SLOT 19..24` 对应数字键 `1..6`），同时记录 `down[]`/`hit[]`/`up[]`、鼠标增量 `mx/my`、滚轮 `wheel` 与帧缓冲像素坐标 `cx/cy`（HiDPI 精确拾取）。
- **`GameScreen.java`**：
  - `added()`：停止原版音乐，标题页停止/局内暂停原版音效，调用 `Ime.off(window)`。
  - **2 帧暗屏预热（`warm < 2`）**：前两帧仅清屏为 `(.012, .014, .022, 1)`，避免同步初始化 `new Game()` 时窗口停留在白/亮画面。
  - 失焦保护：自动 `in.releaseAll()` 并 `game.pause()`。
  - 皮肤 GPU 读回（`skin()` / `read(int id)`）：异步加载 `PlayerSkin`（失败回退默认皮肤），保存并清零 `GL_PIXEL_PACK_BUFFER_BINDING` / `PACK_ROW_LENGTH` / `PACK_SKIP_*` 后调用 `glGetTexImage` 读取 RGBA，最近邻缩放到 `64×64` 小端 `0xAABBGGRR` 整型数组。
  - 异常兜底：`catch (Throwable e)` 记录日志、恢复父界面并弹出 MC `SystemToast`（`"悬剑已退出"`）。
  - `removed()`：幂等清理、强制恢复 `GLFW_CURSOR_NORMAL`、`Ime.on(window)`、在 `GlGuard` 内销毁渲染资源。
- **`Ime.java`（仅 Windows）**：通过 `APIUtil.apiCreateLibrary("imm32")` 获取 `ImmAssociateContext`，利用 `JNI.callPPP(hwnd, 0L, associate)` 断开窗口输入法上下文并保存旧 `HIMC`，退出时恢复；macOS/Linux 上为空操作。

---

## 二、`GlGuard.java` — 零泄漏 OpenGL 状态隔离

在 **构造（`new Renderer()`/`new Ui()`）、每帧 `Game.frame()`、关闭（`Mat.clear()`）** 三个边界上完整快照并恢复真实 GL 状态，保证 Blaze3D 的 Java 侧状态缓存不被破坏：

- **9 项 Enable Caps**：`GL_BLEND`, `GL_DEPTH_TEST`, `GL_CULL_FACE`, `GL_SCISSOR_TEST`, `GL_STENCIL_TEST`, `GL_POLYGON_OFFSET_FILL`, `GL_COLOR_LOGIC_OP`, `GL_FRAMEBUFFER_SRGB`, `GL_CLIP_DISTANCE0`。
- **8 个纹理单元（`GL_TEXTURE0..7`）**：`GL_TEXTURE_BINDING_2D`, `GL_TEXTURE_BINDING_2D_ARRAY`，以及通过 `GL.getCapabilities().glBindSampler != 0L` 动态检测的 `GL33C.GL_SAMPLER_BINDING`（保存后置 `0`，防止 MC 采样器对象劫持纹理参数）。
- **16 项标量绑定/模式**：`GL_ACTIVE_TEXTURE`, `GL_CURRENT_PROGRAM`, `GL_VERTEX_ARRAY_BINDING`, `GL_ARRAY_BUFFER_BINDING`, `GL_DRAW_FRAMEBUFFER_BINDING`, `GL_READ_FRAMEBUFFER_BINDING`, `GL_BLEND_SRC_RGB/DST_RGB/SRC_ALPHA/DST_ALPHA`, `GL_DEPTH_FUNC`, `GL_BLEND_EQUATION_RGB/ALPHA`, `GL_CULL_FACE_MODE`, `GL_FRONT_FACE`, `GL_PIXEL_UNPACK_BUFFER_BINDING`。
- **区域、像素存储与掩码**：`GL_VIEWPORT[4]`, `GL_SCISSOR_BOX[4]`, `GL_UNPACK_ALIGNMENT/ROW_LENGTH/SKIP_PIXELS/SKIP_ROWS`, `GL_COLOR_CLEAR_VALUE[4]`, `GL_DEPTH_WRITEMASK`, `GL_COLOR_WRITEMASK[4]`。
- 进入基线：解绑 PBO（`0`）、重置 unpack 参数为默认、关闭 scissor/stencil/polygon-offset/logic-op/sRGB、开启完整读写掩码、设为 `GL_LEQUAL` / `GL_CCW` / `GL_BACK` / `GL_FUNC_ADD`。

---

## 三、7-Pass OpenGL 3.2 Core 渲染管线（`Renderer.java` + 17 份 GLSL）

### 3.1 自适应分辨率与 FBO 规格表
`scale = base * auto`，其中 4 档画质 `base = {0.62, 0.82, 1.0, 1.3}`（MSAA 样本 `{0, 2, 4, 4}`）；`Game.pace()` 每 `2.5s` 检查 EMA 帧时间 `slowAvg`：若慢于 `max(1/42s, frameLimit*1.25)` 则 `auto` 下调 `0.12`（最低 `0.6`；若未手动微调且 `auto<=0.6` 则自动降画质档）；快于 `1/90s` 则回升 `+0.06`。

| FBO | 分辨率 | 颜色格式 | 深度附件 | 滤波/环绕与说明 |
| :--- | :--- | :--- | :--- | :--- |
| `shadow` | `2048×2048` | 无 | `DEPTH_COMPONENT24` | `LINEAR` + `CLAMP_TO_BORDER(1,1,1,1)` + 硬件 PCF（`COMPARE_REF_TO_TEXTURE`, `LEQUAL`） |
| `refl` | `w/2 × h/2` | `RGBA16F` | `DEPTH_COMPONENT24` | 半分辨率平面镜面反射 |
| `msId`（可选） | `w × h` | RBO `RGBA16F` | RBO `DEPTH_COMPONENT24` | `min(samples, GL_MAX_SAMPLES)` 多重采样 |
| `scene` | `w × h` | `RGBA16F` | `DEPTH_COMPONENT24` | 主 HDR 渲染目标 / MSAA Resolve 目标 |
| `depthCopy` | `w × h` | 无 | `DEPTH_COMPONENT24` | 从 `scene` 拷贝，供软粒子与辉光读取 |
| `bloom[0..5]` | `w/2 .. w/64` | `RGBA16F` | 无 | 6 级降采样金字塔，**`.a` 顺带承载天空遮罩** |
| `raysF` | `w/4 × h/4` | `RGBA16F` | 无 | 40 步丁达尔体积光 |
| `ldr` | `w × h` | `RGBA8` | 无 | Tonemap 后 RGB + `.a` 打包 Rec.601 亮度供 FXAA |

全部着色器统一 `#version 150 core`，由 `Shader.java` 预处理递归 `#include "..."` 并支持 `#define REFL` / `#define CLIP` 变体；全屏 Pass 统一用 `quad.vs` + 空 VAO 绘制单大三角形（`glDrawArrays(GL_TRIANGLES, 0, 3)`）。

### 3.2 逐 Pass 执行流程

1. **预处理**：`packLights()` 按 `(r+g+b) * radius / (4 + min(distFocus, distCam))` 筛选 Top `16` 点光源；`Mat.pump(6f)` 在 **6 ms/帧预算**内上传后台压缩好的纹理。投影矩阵 `fovDeg`, `near=0.08`, `far=1400`。
2. **Pass 1 — 方向光阴影（`lit.vs` + `shadow.fs`）**
   - 围绕焦点 `48×48m`（`ext=24m`）正交视锥，光空间 XY 中心按 `texel = 48/2048` **对齐取整（texel-snapping）**彻底消除阴影爬行闪烁。
   - 关闭背面剔除（双面投影），`polygonOffset(1.6, 2.5)`；仅投射 `34m` 内（或蒙皮）物体。
   - `shadow.fs` 同步支持处决平面裁切、皮肤 Alpha 镂空与体素溶解。
3. **Pass 2 — 平面镜面反射（`sky.fs` + `lit.vs/fs #define CLIP`）**
   - 仅当 `reflectOn && wet > 0`（画质 > 0）时运行。
   - 视图矩阵 `.scale(1, -1, 1)`，切换 `glFrontFace(GL_CW)`，开启 `GL_CLIP_DISTANCE0`（`gl_ClipDistance[0] = w.y - 0.03`）裁去地面以下部分；反射 Pass 中点光源上限降为 `8`。
   - 同时直接支撑「无面」Boss 本体隐身（`visible=false, reflect=true`）、**仅在镜湖倒影中现身**的核心机制。
4. **Pass 3 — 主场景 HDR 前向渲染**
   - **3A `sky.fs` 程序化天空**：指数大气渐变（`skyGrad`）、`170` 网格稀疏闪烁星点、`30×30` 像素化环形山月亮与日蚀日冕、围绕天际巨剑坐标 `uSwordXZ` 旋转扭曲的 2-Pass 域扭曲 5 倍频 FBM 漩涡云眼。
   - **3B `lit.vs` 5 项顶点绝技**：
     1. 22 骨双骨线性蒙皮（`uBones[24]`）。
     2. 风摆位移（`aBone.y/255` 平方加权）。
     3. **GPU 解析解方块碎裂物理（`uBurst`）**：体素块中心压缩存于 `aMat.xyz`（`c0 = aMat.xyz * 4 - vec3(2, 0.6, 2)`），着色器用哈希初速 + **两段抛物线弹跳（`g=13`, 弹性 `0.34`）** + 罗德里格斯 3D 自转 + 缩隐一次算完，**零 CPU 粒子开销**。
     4. **任意世界平面斩断（`uCut` / `uHalf`）**：正半侧沿法线滑开并下坠，背面渲染熔融炽热截面。
     5. **亚像素发丝保宽（`vLayer == 252 && aMat.z > 0.5`）**：沿法线外推 `gl_Position.w * uPx`（约 `1.15px`）防闪烁。
   - **3C `lit.fs` 6 条材质分支与 PBR 照明**：
     - 纹理绑定槽位：`0 uTiles`（2DArray 12 层）、`1 uSkin`、`2 uShadow`、`3 uRefl`、`4..7` 为 `Mat`（`_a` RGB+normalZ、`_n` normalXY、`_o` ORM/高度、`_m` 自发光+染色）。
     - `253` 地面：世界空间 UV + **2-step 视差遮挡贴图（POM）** + `uBO.g` 凹槽积水遮罩 + 最多 12 道动态水波纹 `uRip` + 平面反射采样 + 宏观噪声。
     - `251` 水面（镜湖）：3 倍频滚动噪声数值差分法线 + 动态水波纹。
     - `254` 烘焙 PBR 模型：若 `uPix.x > 0`（`.png` 像素资产）启用 **1 屏幕像素软过渡亚像素锐边抗锯齿**（`textureLod` 限 `[0, 2]`）；对象空间法线直接乘 `vR = mat3(m)`；`_m.gb` 支持 3 路动态染色（`uDyeT/L/S`）；所有 PBR 表面应用 **Toksvig 法线导数粗糙度拓宽**：`rough = sqrt(clamp(rough² + min(0.30, 0.35*(|dN/dx|² + |dN/dy|²)), 0, 1))`。
     - `252` 顶点色/皮肤本体（`SkinBody`）与发丝；`255` 直接采 MC 皮肤 UV；`0..250` 旧式 `uTiles` 图块。
     - BRDF：Trowbridge-Reitz GGX + Schlick-GGX（高光钳制 `24.0`）+ Fresnel Schlick；6 采样屏幕空间旋转 Poisson PCF 阴影；16 盏 UE4 窗函数衰减点光源；半球环境光 + 角色正面补光 `uFill`（默认 `1.5` 保暗场剪影）；解析 `skyGrad(R)` IBL；指数高度雾（支持单件 `uAir` 覆写供远景层使用）；HDR 上限 `60.0`。
5. **Pass 4 — 残影鬼影（`ghost.fs`）**
   - 对每个残影执行**双 Pass 深度预写**（先 `colorMask(false)` 写深度，再 `GL_LEQUAL` 着色），杜绝半透明肢体自重叠发亮；叠加扫描线、Fresnel 边缘光与 9 FPS 体素块闪烁。
   - MSAA Resolve 同时解析颜色与深度至 `scene`，随后拷贝深度到 `depthCopy`。
6. **Pass 5 — 23 种零贴图程序化 VFX（`Fx.java` + `fx.vs/fs`）**
   - 预分配 `MAXP = 5,200` 粒子池 + `MAXV = 72,000` 顶点流式单批次（stride `44B` ≈ `3.17 MB`），零 GC；VBO orphaning 刷新。
   - 双时钟：`quick = true` 的打击刀痕在顿帧期间仍按真实时间播完。
   - `fx.fs` 用纯数学实现 **23 种特效（`k = 0..22`）**：`GLOW`, `SPARK`, `SMOKE`（20×20 像素 5 阶海报化）, `CHIP`, `RING`, `TRAIL`, `BEAM`, `CRACK`（9 射线裂纹）, `FLARE`, `WARN`, `CRESCENT`, `FLAME`, `DISC`（填充进度圆预警）, `SECT`（扇形预警）, `BOLT`, `STAR`（9 芒击中星）, `SLASH`, `BLAST`, `FROST`, `HOLO`, `GASH`（水墨刀伤开合动画）, `THUMP`（11 瓣钝击爆环）, `JET`。
   - 用 `depthCopy` 实现软粒子淡出与近相机淡出。
7. **Pass 6 — 后处理栈（`bright` / `down` / `rays` / `up` / `final` / `fxaa`）**
   - `bright.fs` 4-tap Karis 式压缩降采样至 `bloom[0]`，**把天空深度遮罩 `step(0.99999, depth) * 0.25` 顺手存进 `.a`**。
   - `down.fs` 5 次中心加权 tent 降采样传递 RGBA（使 `bloom[1]` 具备抗锯齿天空遮罩）。
   - `rays.fs` 以太阳/月亮屏幕 UV 为中心执行 **40 步随机抖动径向采样**，乘以 `bloom[1].a` 形成准确受建筑遮挡的丁达尔光。
   - `up.fs` 9-tap 3×3 二项式帐篷滤波逐级累加回 `bloom[0]`。
   - `final.fs`：4 路屏幕空间高斯折射冲击波、12 采样径向模糊 / 三次径向色散、ACES Filmic（`c*0.82`）+ `1/2.2` gamma、饱和度/对比度/Lift-Gain 调色、暗角胶片颗粒、24 FPS 漫画速度线、**黑白+主题色 3 阶 Impact Frame 冲击帧**、黑边幕布，并把 **Rec.601 亮度写入 `.a`**。
   - `fxaa.fs`：若开启 FXAA 或 `scale != 1.0`，一步完成边缘抗锯齿与重采样输出至目标 FBO。
8. **Pass 7 — 原生分辨率 SDF 矢量 UI（`Ui.java` + `ui.vs/fs`）**
   - 在 FXAA 之后直接以窗口原生分辨率绘制，虚拟高度固定 `1080`；`MAXV = 48,000` 顶点（stride `48B`）。
   - 9 种 SDF 图元：`0` 渐变矩形、`1` 单通道 SDF 字体（基于 `fwidth` 的屏幕空间 AA + 小字号光学增粗补偿 `clamp((w - 0.028)*0.9, 0, 0.07)` + 柔光描边模式）、`3` 圆角框、`4` 扇环进度、`5` 二次投影、`6` **干笔枯墨血条（`brush`）**、`7` **斑驳朱砂印章（`seal`）**、`8` 菱形、`9` L3 超椭圆柔边文字底影。
   - 支持中文避头尾换行（`Ui.wrap`）、竖排文本（`Ui.column`）与玩家名字符覆盖检测（`Ui.knows`）。

---

## 四、二进制格式规范

### 4.1 `.xjm` 网格格式（`XJM1`，309 份，17.38 MB，小端序）
```text
Header (16B):
  0x00  uint32   magic = 0x314D4A58 ("XJM1")
  0x04  uint32   nv    = vertex count
  0x08  uint32   ni    = index count (3 * triangles)
  0x0C  uint32   ns    = socket count

Sockets (ns 条变长记录，可无 GL 离线解析):
  uint8          nameLen
  byte[nameLen]  UTF-8 name (如 "tip", "base", "muzzle", "top", "bot", "cape", "weak")
  float32[3]     (x, y, z) 模型局部坐标

Vertex Buffer (nv * 28B, STRIDE = 28):
  0..11   float32×3  aPos     模型坐标（米，+Y 上，+Z 前，+X 左侧）
  12..15  int8×4     aNormal  量化法线 ([-1,1], w=0)
  16..19  uint8×4    aColor   layer=254: 两个 uint16 小端烘焙 UV (r+256g, b+256a)/65535
                              layer=255: MC 皮肤像素坐标 rg (0..63)
                              layer=252: sRGB 颜色 rgb + 顶点 AO a
  20..23  uint8×4    aMat     layer=254 体素: 立方体中心量化 (c + [2,0.6,2])/4*255, w=254
                              layer=252: (metal, rough, hairFlag 0|255, 252)
  24..27  uint8×4    aBone    (bone0, sway 0..255, bone1, weight1 0..255)  [非归一化]

Index Buffer (ni * 4B):
  uint32[ni] GL_UNSIGNED_INT
```
`Mesh.java` 通过检查第 0 个顶点的 `layer` 字节（偏移 `23`）决定是否自动绑定 `Mat.get(meshName)`（`layer == 254` 自动绑定）。

### 4.2 `font.bin` 字库指标（`94,340` 字节，小端序）
```text
0x00  int32  glyphCount = 2144  (4 + 2144 * 44 = 94,340B)
per glyph (44B):
  int32    face (0=NotoSansSC, 1=NotoSerifSC)
  int32    unicode codepoint
  float32  adv, bx, by, gw, gh, u0, v0, u1, v1
```
对应图集 `tex/font.png` 为 `4096×2552` RGBA8 单通道 SDF 图（`2.81 MB`）。

---

## 五、纹理流式加载与后台软压缩（`Mat.java` + `Bc.java`）

- 命名约定：`tex/m/<name>_{a,n,o,m}.{png|jpg}`，**`.png` 优先于 `.jpg`**。
- **扩展名即渲染模式开关**：
  - `.png`（`pix = true`，252 组体素资产）：**豁免 `Mat.lod` 降采样、无损 `GL_RGBA8` 上传、向 `lit.fs` 传入真实 `uPix = (w, h)` 开启亚像素锐边过滤**。
  - `.jpg`（`pix = false`，55 组高清雕塑 + 10 组 2048² 地面）：按 `Mat.lod`（画质 0→1/4、1→1/2、2/3→原尺寸，下限 >256px）缩小，在 `xuanjian-tex` 后台线程池（`clamp(cores-2, 2, 10)` 线程）中**通道重排并软压缩**：
    - `_a` 解码时同步读 `_n`，**把 `normal.z` 塞进 `albedo.a`** → **`DXT5` (BC3)**。
    - `_n` 仅保留 `normal.xy` → **`RGTC2` (BC5)** 双独立高精度 8-bit 通道。
    - `_o` 与 `_m` → **`DXT1` (BC1)**。
- **`Bc.java`**：用 SWAR 位并行算法（`(p & 0xFF00FF)` 两通道同时相加移位）快速生成整条 2×2 mipmap 链，再用 `STBDXT`（`STB_DXT_HIGHQUAL` / `bc5_block`）写入单块堆外内存。
- 主线程每帧 `Mat.pump(6f)` 限 6ms 上传（开启 8× 各向异性过滤），加载完成前使用 `1×1` 占位纹理；切换场景时调用 `Mat.turn(keep)` 按纪元淘汰陈旧纹理显存。

---

## 六、MC 皮肤逐像素 3D 挤出（`SkinBody.java`）

- 现役系统 `SkinBody.java` 自动检查 `(54, 20)` 与 `(46, 52)` 像素 Alpha 判别 Alex（3px 细臂）或 Steve（4px 粗臂）。
- 将标准 6 个部位的**每个非透明像素**直接挤出为 `layer=252` 的独立立体面片（无贴图采样），拆成 **5 个独立网格**：`body` 本体 + `hat` / `jacket` / `sleeves` / `trousers` 外层装饰。穿戴对应护甲时独立隐藏外层，杜绝穿模！
- 外层像素向外鼓起（帽 `0.030m`、衣/袖 `0.018m`、裤 `0.015m`），且对每个透明邻格补齐内凹侧壁（AO=`0.72`），呈现真实布料厚度。
- 在腰（`y=0.95`）、肘（`y=1.05`）、膝（`y=0.40`）、踝（`y=0.115`）关节带内用 Hermite 平滑曲线计算双骨权重，方块四肢弯曲自然柔顺。
- 旧版 `SkinHead.java`（仅头部 3D + 采样服装色值输出 `uDyeT/L/S` 染色系数）仍兼容于 `lit.fs`，但已被 `SkinBody` 替代。

---

## 七、独立 OpenAL 线程局部隔离音频引擎（`Audio.java`）

- 独立创建 OpenAL Device 与 Context，依赖 `ALC_EXT_thread_local_context`；每帧 `au.enter()` / `au.leave()` 切换上下文与 LWJGL 线程能力表，与 MC 声音完全互不干扰。
- 单后台线程 `xuanjian-audio` 用 `STBVorbis` 预解 86 组 SFX（154 份变体 `.ogg`）与 22 轨自适应 BGM。
- **按需单/双声道缓存**：2D 音效传 `STEREO16`；3D 空间音效（`at()`）自动 `(L+R)/2` 下混 `MONO16`（OpenAL 仅空间化单声道）。
- **44 声道池**：`REFERENCE_DISTANCE=5.0`, `ROLLOFF_FACTOR=0.55`，随机 `±3%~5%` 音高微抖；所有活跃声源实时乘以 `au.pitch` 实现顿帧/慢动作变速变调。
- **最多 3 层自适应 BGM 同步播放**：等待全部音轨解码且旧曲淡出至 `<=0.25` 后，释放 C 堆 PCM 并调用 `alSourcePlayv` **严格采样同步启动**；层间音量按二次曲线平滑淡入淡出。
- **EFX 实时低通闷音（`ALC_EXT_EFX`）**：暂停 / 查看装备 / 死亡 / 教学时停 / 濒死（<25% HP）时平滑拉起 `AL_FILTER_LOWPASS`（高频最低削至 `6%`），营造「隔墙听音」的窒息沉浸感。
