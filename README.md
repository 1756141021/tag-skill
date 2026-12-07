# TAG

[简体中文](README.md) | [English](README.en.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

用于创作 AI 绘画提示词的 skill。根据角色、动作、构图、环境和风格要求，生成适合不同图像模型的提示词。

喜欢可以点点星星

## 安装

本 skill 不需要安装额外依赖，只需将仓库克隆到对应的 skills 目录。

### Claude Code

Windows CMD：

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.claude\skills\tag"
```

macOS / Linux：

```bash
git clone https://github.com/1756141021/tag-skill ~/.claude/skills/tag
```

安装后可以让 Claude 根据请求自动调用，也可以输入 `/tag` 手动调用。如果 `.claude/skills` 是在当前 Claude Code 会话启动后首次创建的，请重启 Claude Code。

### Pi

Windows CMD：

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.pi\agent\skills\tag"
```

macOS / Linux：

```bash
git clone https://github.com/1756141021/tag-skill ~/.pi/agent/skills/tag
```

安装后可以让 Pi 根据请求自动加载，也可以输入 `/skill:tag` 手动调用。

## 创作流程与模块架构

默认面向 **NovelAI V5** 构思画面并交付单代码块提示词（Danbooru 标签骨架 + 简练英文自然语言短句/短语 + 数值权重），常规单人 SFW 原创无需预读外部文档即可直接落笔；每次新要求从零构思新画面，局部修改仅处理指定范围并保留其余词序与权重。

- **场景注意力分配与美学支点**（`SKILL.md`）：根据单张画布有限分辨率划分“浓缩画幅·高密度近中景冲击”与“满版构成·平面海报与秩序奇观”两类重心模式；围绕有呼吸感的非对称构图、概念破界与戏剧反差、清透有色暗部与服务立意的表面物性展开创作，提示词长度随画面与材质复杂度自由伸缩。
- **按需参考模块**（`references/`）：
  - `characters.md`：私人 OC 视线路径拆散融入与同人 IP 联网查证规范；
  - `nai-v5.md`：V5 专属复杂度与年代词、32 通道透明底与薄纱透光区分、Danbooru 伪标签排坑、多人 `|` 分区与画面双引号文字定位；
  - `visual-craft.md`：纯视觉构成与单一主导媒介重材质创作模式（15–30 词级原生工艺词群展开）；
  - `nsfw.md`：成人题材构图、物理形变、施受定向与痕迹道具叙事；
  - `platforms.md`：Stable Diffusion / Anima 与 Krea 2 普通插画、图文海报专用规则。

> 重构前的旧版 v1 skill 已完整归档至独立分支 [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1) 与 Release [`v1.1.0-legacy`](https://github.com/1756141021/tag-skill/releases/tag/v1.1.0-legacy)。

## 可选个性化资料

使用者可以在 `references/` 中按需建立以下文件。它们用于保存个人创作偏好，不是 skill 运行的必需项。

- **OC 外貌库**（`oc-library.md`）：按角色名保存发色、瞳色、发型、体型、种族特征等可见外貌。指定角色后，skill 会提取这些特征并按画面视线路径融入提示词，不会整段照搬模板。
- **创作上下文**（`context-anchor.md`）：保存希望长期沿用的创作口径、语言习惯和词汇约定。

没有 OC 库或库中不存在指定角色时，直接在请求中提供角色外貌即可。

## 来源与致谢

本 skill 的创作方法蒸馏自所长 **戒红所**（`red_relief_reformatory`）的 TAG 法典并加入了作者的些许promot理解与小巧思，在此标注原始方法来源。

![来源作者：戒红所](assets/source-author.png)

本仓库将法典中的创作经验整理为可执行的 skill 工作流程和平台输出规则。

本 skill 的初版蒸馏完成于 Opus 4.6 时期，并使用 Opus 4.6 执行。受当时模型能力和整理方式限制，其蒸馏效果可能不如当前使用 Fable 或其他模型重新蒸馏的结果。

## 支持格式

### Stable Diffusion（SD）

使用英文自然语言和自由英文短语描述动作、空间、构图与概念融合，配合 Danbooru TAG，并采用 A1111 权重语法，例如 `(tag:1.3)`、`[tag]` 和 `BREAK`。

### NovelAI（NAI）

使用英文自然语言和自由英文短语描述动作、空间、构图与概念融合，配合 Danbooru TAG，并采用 NovelAI V5 权重语法，例如 `{tag}`、`1.4::tag ::`（闭合 `::` 前留空格防数字连读）和按需正向负权重 `-1::tag ::`。用户要求纯 TAG 时按要求处理。

### Anima

使用 **SD TAG + 自然语言描述**。自然语言与自由英文短语负责动作、姿势、互动、空间关系、构图与概念融合，SD TAG 负责稳定的视觉属性。

### Krea 2

普通插画使用 **全中文自然语言**，完整描述主体、动作、姿势、构图、环境、光线和画面风格，不使用 Danbooru TAG 或权重语法。

只有明确指定 Krea 2 图文海报时，才切换到分段的纯英文提示词正文，不加代码围栏或解释；其他平台的海报不启用这个模式。

> 目前尚未对 Anima 和 Krea 2 进行专门研究。以上内容只记录现阶段约定的输出格式，不代表针对模型特性完成了系统验证或优化。

## 创作结果

以下四组结果均先从参考图片反推角色外貌，再由 skill 在保留角色辨识特征的基础上自由设计动作、构图、场景和色彩方案。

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
├─ assets/                  # 来源图片
├─ examples/                # 创作结果
├─ LICENSE                  # MIT License
├─ SKILL.md                 # 创作主入口、场景注意力分配与按需路由
├─ README.md                # 中文项目与格式说明
├─ README.en.md             # English README
├─ README.ko.md             # 한국어 README
├─ README.ru.md             # Русский README
└─ references/              # 角色、NAI V5、重材质、NSFW 与跨平台按需模块
```

## License

本仓库采用 [MIT License](LICENSE)。来源法典及来源作者原有内容的权利归原作者所有。
