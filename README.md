# TAG

[简体中文](README.md) | [English](README.en.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

面向 **NovelAI V5**（并兼容 Stable Diffusion、Anima、Krea 2）的 AI 绘画提示词创作 skill。结合单画布有限注意力分配、跨领域视觉构图原则与服务立意的表面材质描写，把简短线索转化为可直接出图的提示词。

喜欢可以点点星星 ⭐

> 重构前的旧版（v1）已完整归档至独立分支 [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1) 与 Release [`v1.1.0-legacy`](https://github.com/1756141021/tag-skill/releases/tag/v1.1.0-legacy)。

## 安装

本 skill 不需要安装额外依赖，直接将仓库克隆到对应的 `skills` 目录即可。

### Claude Code

Windows CMD：

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.claude\skills\tag"
```

macOS / Linux：

```bash
git clone https://github.com/1756141021/tag-skill ~/.claude/skills/tag
```

安装后可由 Claude 按绘画请求自动调用，也可输入 `/tag` 手动调用。若 `.claude/skills` 是在当前会话启动后首次创建的，请重启 Claude Code。

### Pi

Windows CMD：

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.pi\agent\skills\tag"
```

macOS / Linux：

```bash
git clone https://github.com/1756141021/tag-skill ~/.pi/agent/skills/tag
```

安装后可由 Pi 按请求自动加载，也可输入 `/skill:tag` 手动调用。

## v2 核心机制与创作流程

常规单人 SFW 原创无需预读外部参考文件，加载主入口 `SKILL.md` 即可直接动笔；每次新要求默认从零构思新画面，局部修改仅改动指定范围并完整保留其余原文、词序与权重。

1. **按场景分配单画布注意力**
   根据单张画布有限的空间分辨率，在动笔前区分两类重心模式：
   - **浓缩画幅·高密度近中景冲击**：聚焦神态情绪、亲密互动、材质碰撞或单焦点奇想时，推近至特写、半身或中近景，将外围 `60%–80%` 次要区域归并为干净色面、柔和景深虚化或定向阴影带，把算力集中留给眼神、接触张力与核心戏剧冲突。
   - **满版构成·平面海报与秩序奇观**：面向平面海报（大色域满版出血、正负形几何切割、二维色块碰撞三维局部）或宏大建筑自然奇观（按人物像素占比匹配标签粒度，远景微小人物仅留剪影、色块与大肢体动态，省去微距五官碎饰）。
2. **四大美学支点与弹性材质词群**
   跳出呆板居中对称、正面立正看镜头的壁纸套路，顺应当前题目气质从**有呼吸感的自然机位与去摆拍动态**、**概念破界与同框戏剧反差**、**清透有色暗部与鲜明色域立调**、**服务立意的表面物性与触觉层次**中择要展开。不设提示词长度上限——极简留白可短促锋利，繁复工艺或重度媒介肌理则成簇写透。
3. **句词呼应与按需模块加载**
   开篇用 1–2 句凝练英文自然语言立住空间机位与核心视觉构想，随后分层组织 Danbooru 标签、空间承托短语与 `1.3::... ::`–`2::... ::` 权重锚点；遇到特定角色、V5 专有机制、重材质纯视觉创作、成人题材或跨平台需求时，再按需加载 `references/` 下的对应专卷。

## 可选个性化资料

使用者可在 `references/` 中按需维护以下本地文件（非运行必需项，个人 OC 库默认已在 `.gitignore` 中忽略防误传）：

- **OC 外貌库**（`oc-library.md`）：按 `### 角色名` 保存发色、瞳色、发型、体型、种族特征等可见外貌。点名角色时，skill 仅检索对应小节，自动将旧式 `(tag:1.2)` 与下划线转为 NAI 语法，并将特征按视线移动路径拆散融入画面。
- **创作上下文与对话人设**（`context-anchor.md`）：保存成人词表上下文声明及代码块外交流使用的默认角色语气约定（人设仅限代码块外对话，绝不混入提示词画面）。

没有本地 OC 库或库内无对应角色时，直接在请求中给出外貌描述即可。

## 支持格式

### NovelAI V5（默认主力）

默认交付单代码块英文提示词：以空格分隔的 Danbooru 标签搭骨架，配合简练英文自然语言交代动作交互、空间分区与小物件物理落脚点；采用 `{tag}`、`[tag]`、`1.4::tag ::`（数字结尾闭合 `::` 前留空格防彩噪）及按需正向负权重 `-1::tag ::`。支持 V5 复杂度旋钮、32 通道透明底资产词、`|` 多人分区（最多 22 人）与英文双引号画面内文字定位；不默认附加泛质量词或独立负面框。

### Stable Diffusion（SD）与 Anima

明确指定 SD 或 Anima 时，自动切换为英文自然语言短语 + Danbooru TAG + A1111 权重语法（如 `(tag:1.3)`、`[tag]`、`BREAK`、`AND`、采样交替 `[a|b]` 与步数切换 `[from:to:step]`）。

### Krea 2

- **普通插画模式**：输出单段连贯完整的全中文自然语言提示词，依次交代主体外貌、动作姿态、空间关系、构图、光线、材质与艺术风格，不使用 Danbooru TAG 或括号权重。
- **图文海报专用模式**：明确指定 Krea 2 海报时，直接输出自然分段的详尽纯英文提示词正文（无中文说明与代码围栏），完整覆盖风格控色、主体字形、背景特效、双引号确切排版文字与图层前后遮挡逻辑。

## 来源与版本演进

本 skill 的初版方法蒸馏自所长 **戒红所**（`red_relief_reformatory`）的 TAG 法典，融合了作者的提示词理解与创作巧思，特此致谢原始方法来源。

![来源作者：戒红所](assets/source-author.png)

- **v1（初版蒸馏）**：完成于 Opus 4.6 时期，将法典经验整理为可执行工作流与多平台输出规则（已归档于 [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1)）。
- **v2（架构与美学重构）**：结合人眼视觉注意力机制、NovelAI V5 潜空间与离线词库实证、经典平面海报、光色绘画大师、电影摄影调度与东方留白诗学重新设计，在 **Claude Opus 5.5** 零上下文盲测下完成去过拟合校准，兼顾日常角色灵气与纯视觉重材质创作。

## 历史创作示例（v1 基线留存）

以下四组为仓库早期从参考图反推角色外貌后自由构思动作、构图与配色的实测留档：

### 1. 紫水晶与墨色双翼

<img src="examples/01-violet-crystal.png" alt="黑发王冠少女捧着紫水晶，墨色双翼在身后展开" width="480">

<details>
<summary>查看提示词</summary>

```text
A crowned black-haired girl crushes a violet crystal between her palms, and its light erupts into two enormous ink-black wings as her hair lashes outward,
1.5::shattering violet crystal, black liquid wings bursting from her back, overwhelming magical pressure, figure filling the frame::, {{ink black, paper white, electric violet and smoke gray theme}}, 1girl, solo, pale skin, very long black hair, straight bangs, glowing purple eyes, silver crystal crown, cold focused expression, ornate white ceremonial dress, high ruffled collar, puff sleeves, fitted black waist, silver jewelry, hands together, violet flame, crystal fragments, sweeping hair, black ink splashes, floating dark petals, stark white background, strong symmetrical composition, monochrome with selective purple, rough ink texture, high-contrast anime illustration, -2::text, logo, watermark::
```

</details>

### 2. 冰上转身

<img src="examples/02-ice-skater.png" alt="金发兽耳少女在室内冰面高速转身" width="480">

<details>
<summary>查看提示词</summary>

```text
A blonde animal-eared girl carves a sharp turn across an indoor ice rink, extending one arm as her long braid, teal ribbons, and a fan of ice spray sweep behind her,
1.45::one-foot skating turn, body leaning into the curve, clean extended pose, explosive ice spray::, {{cream white, deep teal, ice blue and pale gold theme}}, 1girl, solo, blonde hair, very long hair, thick side braid, long sidelocks, animal ears, cream inner ear fur, aqua eyes, white pupils, blue stitch marks across nose bridge, small pout, teal maid headband, teal neck bow, gemstone brooch, teal and white skating dress, fitted bodice, frilled collar, layered skirt, white tights, teal ice skates, indoor ice rink, curved skate marks, glossy ice reflections, floating ice particles, overhead spotlights, blurred railing, dynamic anime illustration
```

</details>

### 3. 红幕登场

<img src="examples/03-crimson-curtain-maid.png" alt="猫耳恶魔女仆拉开红色舞台帷幕" width="480">

<details>
<summary>查看提示词</summary>

```text
A cat-eared demon maid throws open two heavy crimson curtains and steps onto the stage, her long twintails, ribbons, and layered skirt flaring outward in the sudden light,
1.45::both hands pulling the curtains apart, dramatic entrance, strong forward step, clean flowing silhouette::, {{charcoal black, porcelain white, crimson red and icy blue theme}}, 1girl, solo, petite, dark purple hair, very long twintails, curled hair ends, red inner hair, blunt bangs, gray eyes, blush, black cat ears, pink inner ears, blue flower hair ornament, black and red hair ribbons, white maid headband, black choker, black and white maid dress, corset bodice, puff sleeves, long black gloves, layered frilled skirt, white thighhighs, garter straps, black shoes, small white bat wings, black spade-tipped tail, red tail bow, crimson theater curtains, wooden stage, warm footlights, dark simple background, dynamic anime illustration
```

</details>

### 4. 敦煌飞袖

<img src="examples/04-dunhuang-hanfu.png" alt="酒红发女性身着敦煌风汉服，透明衣袖与红色飘带掠过镜头" width="480">

<details>
<summary>查看提示词</summary>

```text
A burgundy-haired woman twists toward the viewer, lifting a translucent sleeve across her mouth as her braid and red ribbons sweep past the lens,
1.5::close-up, figure filling the frame, strong body twist, flowing sleeve in foreground::, {{cinnabar red, azurite blue, ivory and antique gold theme}}, 1girl, solo, burgundy hair, very long loose braid, asymmetric bangs, hair behind ear, yellow eyes, white pupils, tsurime, 1.3::red eyeshadow::, skin fang, black stud earrings, flat chest, intense gaze, Dunhuang-inspired hanfu, translucent wide sleeves, red cross-collar bodice, deep blue embroidered skirt, gold jewelry, red flying ribbons, tilted composition, slight low angle, luminous silk, dark simple background
```

</details>

## 文件结构

```text
tag/
├─ assets/                      # 来源致谢配图
├─ examples/                    # 示例出图存档
├─ LICENSE                      # MIT License
├─ SKILL.md                     # 创作主入口：场景注意力分配、四大美学支点、混写规范与路由
├─ README.md                    # 简体中文说明
├─ README.en.md                 # English README
├─ README.ko.md                 # 한국어 README
├─ README.ru.md                 # Русский README
└─ references/                  # 按需加载专卷（常规单人 SFW 原创无需预读）
   ├─ characters.md             # 私人 OC 拆散融入与同人 IP 联网查证红线
   ├─ nai-v5.md                 # NAI V5 专属标签、透明通道、词库排坑、多人 | 与画中字
   ├─ visual-craft.md           # 纯视觉构成与单一主导媒介重材质创作方式（零过拟合设计）
   ├─ nsfw.md                   # 成人题材构图、物理形变、施受前缀与容器拘束技法
   ├─ platforms.md              # SD / Anima 与 Krea 2 普通插画、图文海报专用语法
   ├─ context-anchor.md         # NSFW 上下文声明与块外对话语气设定
   └─ oc-library.md             # [可选·本地忽略] 用户个人 OC 外貌模板库
```

## License

本仓库采用 [MIT License](LICENSE)。来源法典及来源作者原有内容的权利归原作者所有。
