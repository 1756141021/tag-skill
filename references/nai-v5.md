# NovelAI Diffusion V5 模型专属特性与用法

本文件仅收录 NovelAI Diffusion V5 模型本体的专属标签、语法与提示词用法。

## 1. 自然语言与多语种混写

- 英文、日文（及中文等多语种）自然语言可直接与 Danbooru 标签在提示词任意位置混写，用来指定机位、空间布局、动作互动与光影细节。
- 可直接输入大量专业艺术、构图、光学、印刷与媒介术语；也可采用“简略画面骨架 TAG + 密集专业艺术词簇”的写法，由 V5 自行展开画面。

## 2. V5 专属控制标签

- **细节密度**：按画面繁简选用 `low complexity`、`medium complexity`、`high complexity`、`ultra complexity`（极简平面/色块常用 `low` 或 `medium`，高密度装饰常用 `high` 或 `ultra`）。
- **空间与光影纵深**：`depthness`。
- **年代感与人物审美**：`meta:novel era`、`meta:golden era`、`attractive male`。
- **视觉小说风格词族**：`visual novel art`、`visual novel bg`、`visual novel cg`、`visual novel chibi`、`visual novel sprite`。
- **数据集前缀**：生成兽人/福瑞风格时在提示词最开头加 `fur dataset,`；生成无人物写实风景、动物或静物时在最开头加 `background dataset,`。

## 3. 原生透明通道

- 生成带真实 Alpha 透明底的独立素材或半透明通道效果时，直接写 `transparent background`、`alpha transparency` 或 `has alpha`；需要更稳定的透明底时可提高权重（如 `2.1::transparent background ::`）。
- 在常规不透明画面中仅表现薄纱、玻璃等透光材质时，使用 `see-through`、`see-through clothes`、`translucent`。

## 4. V5 改名符号词

以下旧符号词在 V5 中统一写为对应规范词：

- `v` → `peace sign`
- `double v` → `double peace`
- `|_|` → `bar eyes`
- `:|` → `neutral face`
- `<|> <|>` → `neco-arc eyes`
- `eyepatch bikini` → `square bikini`
- `tachi-e` → `character image`

## 5. 数值权重与行内负权重

- **加强与弱化**：`1.4::词组 ::` 精确加强、`0.6::词组 ::` 精确弱化；也可用 `{词组}` 加强、`[词组]` 弱化。
- **行内定向压制**：`-1.5::词组 ::` 直接在正向提示词中压制指定元素或效果（如 `-0.8::saturated ::` 降饱和、`-1::color bleed ::` 抑串色）。
- **闭合规范**：词组末尾以数字结尾时，闭合 `::` 前加逗号空格 `, ::`（如 `0.8::artist:name123, ::`）；标签自带的圆括号直接裸写（如 `oil painting (medium)`、`momoi (blue archive)`），不加 `\` 转义。

## 6. 多人分区与 `other` 空间分治（最多 22 段）

用 `|` 分隔基础段与各独立角色/物件段：

```text
2girls, 共享场景、光影与画风 | girl, 角色A外貌服饰, source#动作, looking at another | girl, 角色B外貌服饰, target#动作, looking at another
```

- **基础段**只放总人数（`2girls`、`1girl, 1boy` 等）与共享场景、构图、画风；**每个分段**以单数 `girl`、`boy` 或 `other` 起头，只写该主体专属特征。
- **方向性互动**：施动方加 `source#动作`，受动方加 `target#动作`，双向互动加 `mutual#动作`；角色间互动时显式写明视线（如 `looking at another`、`looking away`、`profile`）。
- **自由空间站位**：角色站位与相对位置可直接用自然语言指定（如 `standing on the left`、`in the background right`），复杂多段版式再按段标注大致画面方位。
- **`other` 物件与局部区域段**：非人物核心物件、双世界分界载体、多重曝光内部景或九宫格/多格中的单格内容，同样可用 `| other, ...` 独立分段防串扰。

## 7. 单次生成整页多格漫画

无需拼接即可单次生成整页多格漫画：先写明格式与媒介（如 `comic page`、`manga page`、`multi-panel`、`screentones` 等），再按阅读顺序用英文或日文自然语言分段描述各格分镜、人物动作与对话气泡：

```text
manga page, 4-panel layout, monochrome, screentones, crisp ink lineart. Panel 1: ... Panel 2: ... Panel 3: ... Panel 4: ...
```

## 8. 画面内文字渲染

支持英文、日文、中文及常用符号（如 `♡`、`…`、`!`），两种写法择一使用，不混用：

- **引号法（推荐）**：直接在自然语言里用英文双引号包裹文案，同时写清载体部位与画幅位置，并配对应语言/载体标签（如 `english text`、`japanese text`、`chinese text`、`speech bubble`、`body writing`）：
  ```text
  english text, neon sign reading "MIDNIGHT" hanging in the upper left above the doorway
  ```
- **末尾 `Text:` 法**：将 `Text: 文案内容` 放在基础提示词绝对最末尾；多行文字之间空一行分隔：
  ```text
  1girl, holding a wooden sign, english text, Text: WELCOME HOME
  ```
