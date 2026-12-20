# 02 · 《悬剑》`atelier/` 程序化资产工厂与 Blockbench 管线手册

对应目录：`TCeramic/xuanjian` → `源码/atelier/`（39 个脚本）、`源码/blockbench/`（252 份 `.bbmodel`）。

> 《悬剑》全部 **309 份 `.xjm` 网格**、**252 份 `.bbmodel`**、**1,379 张 `tex/m/` 贴图**、**176 份 `.ogg` 音频**、**`4096×2552` SDF 中文字库** 与 **46 个关卡 `stages.json`** 均由代码确定性生成，没有任何手工 `.blend` 或 `.psd` 源文件。

---

## 一、双轨流水线架构与工具链

| 组成部分 | 运行环境 | 关键依赖 | 产出 |
| :--- | :--- | :--- | :--- |
| **Pipeline A（高模雕塑 + Cycles 烘焙）** | Blender 5.3.0 Headless (`-b --factory-startup -P atelier/run.py`) | `bpy`, `bmesh`, `mathutils` (`BVHTree`), **`openvdb.FloatGrid`**, `numpy`, **Cycles OptiX GPU** | `a_base`, `skysword`, 29 建筑/石像 `m_*`, 24 道具/牌匾 `p_*`（共 55 份现役 `.xjm` + `.jpg`） |
| **Pipeline A 后处理 / 地面 / 字库 / 舞台** | Python 3 (`PYTHONPATH=atelier;pylib`) | `numpy`, `Pillow`, `scipy` (`ndimage`, `cKDTree`, `signal`) | `post.py` 扩边 `.jpg`、10 套 2048² 地面 `g_*`、`font.png`/`font.bin`、`plate.png`/`icon.png`、`stages.json` |
| **Pipeline B（纯 Python 体素 / Blockbench）** | Python 3（**无需 Blender**） | 纯 `numpy` + `Pillow` + 标准库 | **252 份 `.xjm`** + **252 组（1,008 张）无损 `.png`** + **252 份 `.bbmodel` v4.10** |
| **纯代码音频合成** | Python 3 + `ffmpeg` | `numpy`, `scipy.signal`, `multiprocessing.Pool(5)`, `libvorbis` | 全部 **176 份 `.ogg`**（22 轨自适应 BGM + 3 轨环境 + 151 SFX） |
| **批处理与看门狗** | Git Bash / MSYS2 | `go.sh`, `par.sh` (`xargs -P 4`), `faulthandler(400s)` | 单件/并发构建与自动串联 `post.py` |

### 为何同时存在 `v_*.py` 与非 `v_` 脚本？
两套脚本共享完全相同的 `XJM1` 网格格式和 `tex/m/{name}_{a,n,o,m}` 命名契约，体现了**从写实雕塑向统一体素风格的演进与混合渲染分工**：
- **Pipeline B（`vox.py` + 12 个 `v_*.py`）**：接管全部玩家护甲、兵器、敌人、首领、NPC、交互机关与 5 个扩展世界（霜原/锈都/霓虹/余烬/沉城），让战斗主体与 Minecraft 方块玩家形象严丝合缝。
- **Pipeline A（`arms.py` / `hero*.py` / `foes.py` / `boss.py` / `scene.py`）**：继续供应 `skysword` 巨剑、第 0 世界古朴石雕/殿宇/碑铭/树木（`m_*`、`p_*`）以及 10 套 2048² 写实无缝地面（`g_*`）。
- **资产分布核验（309 `.xjm`）**：
  - `252` 份 Pipeline B `.xjm`（与 `blockbench/` 下 252 份 `.bbmodel` 和 252 组 `.png` **1:1 严格对应**）。
  - `55` 份现役 Pipeline A `.xjm`（`a_base`, `skysword`, 29 `m_*`, 24 `p_*`）。
  - `2` 份无贴图皮肤体 `h_wide.xjm`、`h_slim.xjm`（`layer=255` 直采 MC 64×64 皮肤）。
  - **`tex/m/` 中 41 组历史遗留 `.jpg`**：早期 Pipeline A 生成的 41 组第 0 世界角色/兵器/首领 `.jpg` 仍与新版 `.png` 并存；运行时 `Mat.java` 优先读取 `.png` 而自动屏蔽它们。

---

## 二、39 个 `atelier/` 脚本完整索引

- **Pipeline A 核心库（9）**：`sdf.py`、`geo.py`、`forms.py`、`body.py`、`mats.py`、`patterns.py`、`model.py`、`post.py`、`ground.py`
- **Pipeline A 生成器（6）**：`arms.py`、`hero.py`、`hero2.py`、`foes.py`、`boss.py`、`scene.py`
- **Pipeline B 核心与 12 个生成器（13）**：`vox.py`、`v_armor.py`（25 护甲）、`v_arms.py`（31 兵器）、`v_arms2.py`（12 远程/灯杖/盾锤）、`v_foes.py`（9 第 0 世界敌与 NPC）、`v_boss.py`（4 首领）、`v_worlds.py`（39 冰/锈/霓/烬资产）、`v_tide.py`（13 沉城生物/首领/兵器）、`v_props.py`（37 冰/锈/霓/烬建筑）、`v_tidep.py`（11 沉城建筑）、`v_rest.py`（24 扩展世界集市/铁匠/祭坛/5 铁匠 NPC）、`v_dev.py`（36 交互机关，6 世界换皮）、`v_traps.py`（2 铁链/飞索环）
- **音频 / 字库 / 关卡（3）**：`audio.py`、`font.py`、`stages.py`
- **编排、预览与质检（8）**：`go.sh`、`par.sh`、`run.py`、`look.py`、`grid.py`、`plate.py`、`test.py`、`t_ray.py`

---

## 三、Pipeline A 核心技法（Blender 5.3 + OpenVDB + Cycles）

1. **向量化解析 SDF + 稀疏两级 OpenVDB 网格化（`sdf.py`）**
   - 类 `S` 支持重载运算符 `|` / `&` / `-`、多项式平滑布尔（`su/ss/si`）、V 型阴刻（`engrave`）、极坐标重复、域扭曲、Catmull-Rom 扫掠、`lathe`（绕数法多边形）、3D `vnoise`/`fbm`/`ridged`/Voronoi `F1/F2`。
   - `sdf.mesh()` 采用 `B=8` 粗细两级稀疏块剔除，40 万点分块评估后写入 `openvdb.FloatGrid(3*h)`，调用 `convertToQuads(0.)` 提模。
   - `forms.py` 中的 `beast()` 兽面与 `face()` 表情以源码 MD5 缓存至 `work/cache/*.npz`。
2. **参数化硬表面与甲片织物（`geo.py`、`body.py`、`arms.py`）**
   - `geo.sheet()` 自动双面加厚封边 + 双线性浮雕置换 + 破洞遮罩（战旗、残破披风、符箓）。
   - `geo.lamellar()` 铺设逐片卷边穿绳的中国扎甲鳞片（烘焙到低模壳体）；`geo.links()` 交替 90° 锁链；`arms.py` 用单调三次 Hermite 放样出单/双刃截面与刃口崩缺 `bites`。
3. **截取 Boss 模型并石化为巨像（`scene.py`）**
   - `Cast` 临时 monkey-patch `Model.add` 抓取 `boss.b_king` / `b_dance` 完整高模；
   - `reach()` 运行 **2,600 次随机爬山 IK** 令石像双手握剑或合十；
   - `solidify()` 通过 `createLevelSetFromPolygons` 体素化 + 3D 洪水填充封死内腔 + 6 轮拉普拉斯平滑 + 风化噪声 + BFS 去孤立碎块，铸成浑然一体的巨型石雕。
4. **爆炸偏移对象空间烘焙（`model.py`）**
   - 自动按有向体积翻转反向壳体（`outward()`）；`smart_project(74°)` + `average_islands_scale` + `pack_islands(CONCAVE)`。
   - 按 `EXPL = 6.0 * scale` 沿 `+X` 炸开分组，防止相邻部件互投射线，烘焙 **对象空间法线**、反照率、ORM、Mask（2× 超采样）；再 **还原位置** 烘焙 48 采样真实接触 AO（`distance = 0.30*scale`）。
5. **Push-Pull 金字塔扩边（`post.py`）**
   - 以 `normal.a > 0.35` 提取有效 UV 遮罩，用权重金字塔逐级向下平均再向上回填（`fill`），彻底消除 UV 岛缝隙在 mipmap 远距采样时的黑边。
6. **程序化材质与 4× 浮雕印章（`mats.py`、`patterns.py`）**
   - `patterns.py` 产出回纹、祥云、鱼鳞、莲瓣、海水江崖、饕餮、古钱、锦纹、锁子甲，以及 **Noto Serif SC 书法浮雕**（96 字兵器铭文、24 字钟铭、`悬剑之下众生同寂`、印章 `悬`/`剑`、7 枚门牌字 `战险市锻祭王征`）。
   - `mats.py` 构建约 50 套 Cycles 节点材质（`ShaderNodeBevel` + 反转 `AO` 做凸边磨白，凹槽渗铜绿/铁锈，Voronoi 锤印与裂纹，布料斜纹与下摆泥渍）。
7. **2048² 周期无缝地面（`ground.py`）**
   - 10 套地面（`g_slab`, `g_dark`, `g_marble`, `g_ash`, `g_cobble`, `g_snow`, `g_metal`, `g_street`, `g_nether`, `g_sunk`），使用 **周期 FFT 频谱噪声**（`k^-beta * exp(-(k/hi)^4)`）、**3×3 平铺周期 Voronoi（`cKDTree`）**、域扭曲与多尺度 AO（`σ=3, 9, 30`）。
   - 注意地面 `_o` 通道约定为 **`[rough, normalized_height, ao]`**，`.g` 驱动运行时的 2-step POM 与凹槽积水！

---

## 四、Pipeline B 核心技法（纯 Python `vox.py` + Blockbench `.bbmodel`）

### 4.1 坐标尺度与骨骼对齐
- 人形共享 22 骨枢轴（米，1.88m）：像素单位 `U = 0.05875 m/px`，非线性 `ymap(y, bone)` 将 MC Steve 32px 比例精准对齐到引擎关节（腿 `0..12px → 0..0.80m`、躯干 `12..24px → 0.80..1.46m`、头 `24+px`）。
- 建筑道具使用 `U16 = 1/16 = 0.0625 m/px`（与 MC 原版方块网格 1:1）；兵器使用 `D = 4`（4 倍亚像素密度）保持刃口精致。

### 4.2 5 项塑造「高定体素 + PBR」质感的关键技术
1. **2D 解析轮廓贪心合并立方体（`v_arms.py` `sil()`）**：在 `0.5px` 网格求值轮廓，自动标记四邻域边界像素为斜切边 `'e'`，贪心合并最大矩形为最少立方体（每把剑仅 ~25–60 块）。
2. **关节循环边平滑切分（`bend`）**：长袍、裙摆、披风自动在关节高度 `j + {-1, -0.5, 0, +0.5, +1} * w` 插入水平分段并赋 Hermite 双骨权重，消除生硬折角。
3. **1px 合成法线倒角（`vox.py:456-481`）**：无需增加几何倒角，每个立方体面最外圈 1 像素法线强制向邻面外倾 `b = 0.42 * c.edge` 并旋入对象空间，在 PBR 光照下每条棱都闪现锐利高光。
4. **3D 占位体素网格 AO**：把全部旋转立方体栅格化到 3D 网格，做 **2 遍 5-tap 可分离均值模糊**，在面片外法向 `cell * 2.6` 采样出凹角 AO，同时写入 `_o.b` 并以 `0.55 + 0.45*occ` 轻混入非自发光反照率。
5. **16 种程序化微表面 + ASCII 像素画贴花**：色阶自动**暗部偏冷蓝紫、亮部偏暖象牙金**；内置 `plate/rusty/wood/brick/window/screen/lava/crystal/mail` 等 16 种材质画刷与 `art=` ASCII 字符画贴图（绘制面罩、瞳孔、符文、霓虹招牌）。
- UV 打包：按高度降序 Shelf 装箱至 2 的幂次图集（多为 `128²`/`256×128`/`256²`），四周保留 **1px 边缘延展保护带**防 mipmap 渗色。
- **GPU 碎裂中心编码**：每个立方体自身中心 `cq = clip(round((c + [2, 0.6, 2]) / 4 * 255), 0, 255)` 直接塞进 `aMat.rgb`。

### 4.3 Blockbench `.bbmodel`（v4.10）同步导出契约
- 坐标系翻转：`F = [-1, 1, -1]`；面映射 `{'+x':'west', '-x':'east', '+y':'up', '-y':'down', '+z':'north', '-z':'south'}`，`up`/`down` 附加 `"rotation": 180`。
- `model_format: "free"`, `box_uv: false`，确定性 UUIDv4，包含完整骨骼 `outliner` 枢轴与 Base64 内嵌 PNG 贴图，可直接双击在 Blockbench 中检视或二改。
- 注意数据流方向：**`.bbmodel` 是 `vox.py` 的导出产物，而非输入源文件**。

---

## 五、纯代码音频合成引擎（`audio.py` → 176 份 `.ogg`）

`44,100 Hz`、`zlib.crc32(name)` 确定性随机、`multiprocessing.Pool(5)` 并发，直接以 `f32le` 管道喂给 `ffmpeg -c:a libvorbis`（SFX `-q:a 5`，BGM/环境 `-q:a 4`）。

- **资产构成**：**22 轨自适应 BGM**（含 `mus_king_a/b/c` 三段升级与 5 扩展界各双层）、**3 轨 14s 无缝环境音**（`amb_wind/fire/water`，1.5s 等功率交叉淡化）、**151 份战斗/机关/UI 音效**。
- **物理建模 DSP 工具箱**：
  - `modal()` + `BAR = [1, 2.76, 5.40, 8.93, 13.34, 18.64]`（欧拉-伯努利自由钢棒振动模态）与古钟非谐分音表：用于兵刃交锋、弹反、铁砧与巨钟。
  - `sweepnoise()`：1024 点 Hanning STFT 对数频带滑窗滤波噪声，产出极干净的挥刀破空、箭矢与瞬移风声。
  - `pluck()`：小数延迟 **Karplus-Strong 拨弦** + 拨弦位置梳状滤波 + 木腔带通（古琴/琵琶/古筝）。
  - `line()`：**3 共振峰二胡**（`620/1500/3000 Hz`）+ 弓毛粘滑调频 + 松香摩擦高频噪声 + 延迟 `5.6 Hz` 揉弦 + 滑音；以及 4 谐波气息竹萧。
  - `strings` / `choir`（3 路并行元音带通）/ `brass` / 5 声部立体声 `saw`（霓虹/余烬电音）。
  - **`Song` 循环频域卷积混响**：`irfft(rfft(buf) * rfft(ir, s.n))` 让混响尾音严格首尾卷绕，实现**零接缝无限循环 BGM**！
- **统一音乐动机**：全作共享 D 小调主题 `THEME`（`hub` → `rest` → `king_a/b/c` 层层加厚），通关后在 `mus_dawn_a` 中转化为 **D 大调**释怀收束；各世界各具调式（铸钟 D 弗里吉亚、镜湖 3/4 拍圆舞曲、霜原玻璃铃、锈都工业蒸汽铜管、霓虹 A 小调 synthwave、余烬饱和锯齿合唱、沉城海浪与灯塔钟）。

---

## 六、SDF 中文字库生成（`font.py`）

1. 自动遍历 `mod/src/main/java` 收集全部非 ASCII 字符 + 可见 ASCII + 中文标点 → **1,072 个唯一码位 × 2 套字体 = 2,144 字形**。
2. 分别加载 `NotoSansSC-VF.ttf`（weight `440`, `px=40`, `pad=7`）与 `NotoSerifSC-VF.ttf`（weight `700`, `px=64`, `pad=9`），以 `SS=4×` 超采样二值化后执行 `scipy.ndimage.distance_transform_edt(a) - distance_transform_edt(~a)` 精确欧氏距离变换。
3. 装箱成 `4096×2552` RGBA8（`tex/font.png`）与 94,340 B 小端 `data/font.bin`。

---

## 七、46 舞台关卡生成（`stages.py` → `data/stages.json`）

- 6 大世界共 **46 个条目**：第 0 世界 `10`（`hub`, 3 战斗, 3 整备, 3 Boss）+ 5 扩展世界战斗/Boss `15` + 5 扩展世界集市/铁匠/祭坛 `15`（`world_rest()` 表驱动生成）+ 远景天际环 `6`（`far*`，`r=45..320m`，自动计算静态雾效 `air = 1 - exp(-d*0.0026)`）。
- JSON 关键字段：`shape`（`circle`/`rect`）, `r`/`hx`/`hz`, `pad=0.65`, `floor`（10 地面贴图或 `'water'`）, `tile`, `wet`, `mood`, `items`（10 元组 `[name, x, y, z, yaw, scale, rx, rz, air, shadow]`）, `lights`（8 元组）, `fires`（4/5 元组）, `ropes`（悬链线 7 元组）, `obstacles`（圆碰撞 `[x, z, r]`）, `spawn`, `exits`, `stands`, `npc`/`anvil`/`dummy`/`relic`/`stele`。

---

## 八、离线视觉 QA 与并行迭代工作流

| 脚本 | 用途 |
| :--- | :--- |
| `go.sh <mod:fn1,fn2> [look\|back\|low\|bake]` | 调用 Headless Blender 单件迭代并自动过滤控制台噪音，bake 模式自动串联 `post.py` |
| `par.sh` | `xargs -P ${JOBS:-4}` 并发构建多件资产并独立写 `work/log_*.txt` |
| `run.py` | 挂载 **`faulthandler.dump_traceback_later(400)` 防死锁看门狗**，路由 `look`/`back`/`low`/`bake` |
| `look.py` | 自动按包围盒放缩相机与三点光（暖主光、冷蓝轮廓光、柔补光），输出 `1100×1100` Cycles AgX 降噪成图；`low` 模式切灰泥检查减面拓扑 |
| `grid.py` | `LANCZOS` 拼合多张质检图到 `#141414` 底色联系表 |
| `t_ray.py` | `BVHTree.FromPolygons` 检查有向体积、顶点数及内外壳射线命中顺序（确保 `b_king` 焦壳与内核烘焙准确） |
| `plate.py` | 合成 `368×368` 标题竖牌（左静止/右发光悬停）与 `256×256` 模组图标 |
