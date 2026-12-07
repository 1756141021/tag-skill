# NovelAI V5 专属标签、词库排坑、多人与出图实战

## 一、V5 专属标签与透明通道

- **细节密度与景深旋钮**：按构思需要选用 `low complexity` / `medium complexity` / `high complexity` / `ultra complexity` 调节笔触与细节密度（平面色块与留白构成适合 `low` 或 `medium`，繁复装饰适合 `high` 或 `ultra`，不绑固定默认值）；`depthness` 强化前后空间纵深。
- **年代、审美与视觉小说词族**：`meta:novel era`、`meta:golden era` 切换画风年代感；`attractive male` 改善男性五官体型；视觉小说词族含 `visual novel art`、`visual novel bg`、`visual novel cg`、`visual novel chibi`、`visual novel sprite`。
- **数据集置顶与改名符号词**：使用 `fur dataset,` 或 `background dataset,` 时置于提示词最开头；画风与媒介词放前半段响应最强。旧符号词须改为 V5 标准名以避开 `|` 解析冲突：
  `v` → `peace sign`、`double v` → `double peace`、`|_|` → `bar eyes`、`:|` → `neutral face`、`<|> <|>` → `neco-arc eyes`、`eyepatch bikini` → `square bikini`、`tachi-e` → `character image`。
- **原生透明通道与普通薄纱区分**：`transparent background`、`alpha transparency`、`has alpha` 会将 PNG 像素直接抠成半透明通道孔洞（配合 `nai-launcher` 出透明底资产时需同步开启 `transparent_background: true`）。绘制常规不透明插画中的薄纱与透光质感时，只用 `see-through`、`see-through clothes`、`translucent`、`backlighting`，禁用上述三个透明通道词。
- **负面预设拉锯说明**：官方 Heavy / Human Focus 负面预设含 `negative space, chromatic aberration, halftone, multiple views`（Human Focus 另含 `@_@, mismatched pupils, glowing eyes`），正向给足权重即可自然生效；加权后仍受压制时再提示切换 Light 预设（V5 Full 开启 `effort: "medium"` 会强制锁定 14 步与 Heavy 预设并忽略自定义负面词）。

## 二、画风色调调配与 Danbooru 词库排坑

- **画风与色彩主题调配**：按需组合 `1–3` 名互补 `artist:`（配 `0.5–1.0` 权重防单一画师过拟合）、年代锚点（如 `year 1990`、`year 2025`）与 `*_theme` 色彩主题词族（如 `blue theme`、`purple theme`、`warm colors`）。
  - 全彩少色构成用 `limited palette`；`spot color` 专指黑白灰底上的单点留彩，按画面目标区分选用。
- **高频伪标签替换为真实高权词**：
  - 光效与粒子：用 `light particles` 替零匹配的 `floating particles`；用 `light rays`、`sunbeam` 替零匹配的 `tyndall effect`；用 `sunlight`、`backlighting`、`sidelighting`、`dappled sunlight`、`sunset` 或简短自然语言冷暖受光替极弱词 `rim lighting` 及零匹配的 `cinematic lighting`、`natural lighting`。
  - 色彩与取景：用 `colorful`、`colorful theme` 替零匹配的 `vibrant colors`；用 `blurry foreground`、`over shoulder`、`out of frame`、`perspective`、`fisheye`、`wide shot` 替零匹配的裸词 `foreground`、`wide-angle`、`dynamic angle`。
- **共现陷阱与离线词表说明**：
  - 裸写 `foreshortening` 在 Danbooru 头号共现为足部特写（`foot focus`），须搭配明确肢体动作词（如 `reaching towards viewer`）锁定部位；`caustics` 近六成共现泳池与水下场景，仅用于涉水画面。
  - `nai-launcher` 的 `search_tags` 检索离线 Danbooru 快照，V5 专有词（`high complexity`、`depthness`、`visual novel cg`、`meta:novel era` 等）在其中返回 `0` 属正常现象，照常使用即可。

## 三、多人分区与分格版式（最多支持 22 角色）

- **纯文本交付（`|` 分隔法）**：按 `2girls, 共享场景与光影画风 | girl, 角色A外貌服饰, source#动作与互动短句 | girl, 角色B外貌服饰, target#动作与互动短句` 组织在同一代码块内。
  - 总人数（`2girls`、`1girl, 1boy`）与共享环境只放基础段；每个角色段以单数 `girl` / `boy` / `other` 起头，放入专属外貌及 `source#`（施加方）、`target#`（承受方）、`mutual#`（双方互相）动作词。
  - V5 角色默认易直视镜头，双人互动须在角色段显式写明 `looking at another`、`looking away` 或 `profile`。
- **客户端粘贴与多格漫画**：含 `|` 的单串贴入 V5 网页端会自动拆入独立角色面板；日常保持默认自动排布，仅在精确站位、九宫格或单图整页多格漫画（各分格可用 `other` 或角色段承载专属物件与台词）时附注画面方位。
- **`nai-launcher` MCP 实机调用**：存在任何角色面板时 `|` 语法自动失效。调 `prepare_generation` 时主 `prompt` 仅写总人数与共享场景，角色词拆入 `characters: [{ prompt, negative_prompt }]` 数组（近距离互动易串色时，可在各自 `negative_prompt` 互排对方标志发色或服色）。
  - 位置模式默认保持 `character_layout_mode: "ai_choice"`，靠数组从左到右顺序与自然语言引导站位；仅在用户明确要求手动摆位时切 `custom` 并成对提供全部角色的 `position_x` / `position_y`。

## 四、画面文字与实机出图修图

- **英文双引号 + 双维定位（禁手写 `Text:`）**：未要求文字时不主动添加。直传字符串手写 `Text:` 会把字面 `"Text:"` 直接印进画面；一律在自然语言中用英文双引号包裹确切文字（支持英 / 日 / 中与 `♡`、`…`、`!`），搭配 `text, english text`、`speech bubble` 或 `body writing`，并同时写明**载体部位 + 画幅方位**（如 `the words "DOCTOR'S PET" written on her left thigh, at the lower right of the frame`）。
- **质量词开关避坑**：默认开启的 `Add Quality Tags`（`quality_toggle: true`）会在末尾隐式追加 `, very aesthetic, masterpiece, no text`；短文字被吞掉时关闭该开关或提高文字短语权重。
- **退火抑染**：颜色过曝炸色可在正向串加 `-0.8::saturated ::` 退火，防跨区串色加 `-1::color bleed ::`。
- **单张严检与固定词排查**：实机每次单张出图严检五官、手部、发丝与器物物理结构；出现结构或光影偏差时优先大刀阔斧重写提示词或更换互补画师组合；若跑出预期外的固定背景或色调，第一步先调 `list_fixed_tags` 排查启动器当前勾选的固定前后缀冲突。
- **下游局部精修协同**：已确定交由下游局部修图或分层合成精修的微小物件，在 NAI 首稿提示词中仅保留基础标签与半句方位短语，把词量集中留给人物主体与大构图。
