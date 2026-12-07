# TAG

[简体中文](README.md) | [English](README.en.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

An AI image-generation prompt authoring skill designed primarily for **NovelAI V5** (with built-in support for Stable Diffusion, Anima, and Krea 2). By combining single-canvas attention budgeting, cross-disciplinary composition principles, and concept-serving materiality, it turns brief cues into ready-to-render prompts.

If you find it useful, please give the repository a star ⭐

> Looking for the pre-refactor v1 skill? It is archived in full on the [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1) branch and in Release [`v1.1.0-legacy`](https://github.com/1756141021/tag-skill/releases/tag/v1.1.0-legacy).

## Installation

No external dependencies are required. Clone this repository into your agent's `skills` directory.

### Claude Code

Windows CMD:

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.claude\skills\tag"
```

macOS / Linux:

```bash
git clone https://github.com/1756141021/tag-skill ~/.claude/skills/tag
```

Once installed, Claude can invoke the skill automatically on drawing requests, or you can run `/tag` manually. Restart Claude Code if `.claude/skills` was created for the first time during an active session.

### Pi

Windows CMD:

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.pi\agent\skills\tag"
```

macOS / Linux:

```bash
git clone https://github.com/1756141021/tag-skill ~/.pi/agent/skills/tag
```

Once installed, Pi can load the skill automatically or via `/skill:tag`.

## v2 Architecture & Creative Workflow

Routine single-character SFW creation requires zero external pre-reads beyond `SKILL.md`. Every new prompt conceives a fresh scene from scratch, while local edits modify only the requested span and preserve all remaining wording, order, and weights.

1. **Single-Canvas Attention Budgeting**
   - **Concentrated Close/Mid-Shot Impact**: For emotion, intimate interaction, tactile collision, or single-focus twists, pushes the camera into close-up or medium range and simplifies `60%–80%` of secondary surroundings into clean color planes, soft bokeh, or directional shadow bands.
   - **Full-Bleed Graphic Poster & Grand Scale**: Uses full-bleed color cuts and 2D-meets-3D contrast for posters, or matches tag granularity strictly to pixel scale in sweeping architectural/natural scenes (keeping distant tiny figures to silhouette, color contrast, and broad gesture).
2. **Four Aesthetic Pillars & Elastic Materiality**
   Breaks dead-center camera-staring wallpaper habits through breathable framing, cross-domain conceptual contrast, clear warm/cool colored shadows, and palpable surface materiality — scaling prompt length freely from stark minimalism to rich multi-layer craft clusters.
3. **Sentence-Tag Synergy & On-Demand Modules**
   Opens with 1–2 concise English sentences locking spatial perspective and the core visual hook, followed by layered Danbooru tags, physical prop-support phrases, and `1.3::... ::`–`2::... ::` emphasis weights. Specialized modules under `references/` load strictly when triggered.

## Optional Personalization Files

Users can maintain the following local files under `references/` as needed (`oc-library.md` is gitignored by default to protect private character data):

- **OC Appearance Library** (`oc-library.md`): Stores visible traits (hair/eye color, hairstyle, build, species features) under `### Character Name`. The skill reads only the matched section, converts legacy `(tag:1.2)` and underscores to NAI V5 syntax, and scatters traits naturally along the image's sightline.
- **Creative Context & Persona** (`context-anchor.md`): Stores adult-tag technical declarations and out-of-code-block conversational persona settings (strictly kept out of image prompts).

## Supported Formats

### NovelAI V5 (Default)

Outputs a single copy-pasteable English prompt block combining space-separated Danbooru tags, concise natural-language spatial/interaction phrases, `{tag}` / `[tag]`, `1.4::tag ::` (with a space before closing `::`), and on-demand inline negative weights `-1::tag ::`. Covers V5 complexity dials, 32-channel alpha transparency vs. sheer fabric tags, `|` multi-character partitioning (up to 22 characters), and double-quoted in-image text positioning.

### Stable Diffusion (SD) & Anima

Switches to English phrases + Danbooru TAGs + A1111 weight syntax (`(tag:1.3)`, `[tag]`, `BREAK`, `AND`, alternating `[a|b]`, and step-scheduled `[from:to:step]`) when explicitly requested.

### Krea 2

- **Standard Illustration**: Outputs a single cohesive paragraph in Chinese natural language without Danbooru tags or bracket weights.
- **Graphic Poster Mode**: When Krea 2 poster design is specified, outputs detailed multi-paragraph pure English prose covering palette hierarchy, typography in double quotes, spatial grid division, and foreground/background occlusion.

## Sources & Evolution

The foundational method of this skill was distilled from the TAG codex by **戒红所** (`red_relief_reformatory`), enriched with the author's prompt engineering insights.

![Source author: 戒红所](assets/source-author.png)

- **v1 (Initial Distillation)**: Created during the Opus 4.6 era to organize codex techniques into platform workflows (archived on [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1)).
- **v2 (Architecture & Aesthetic Refactor)**: Redesigned around human visual attention, NovelAI V5 latent & Danbooru corpus mechanics, classic poster design, fine-art lighting, cinema staging, and East Asian spatial poetics — blind-tested on zero-context **Claude Opus 5.5** for zero overfitting across both everyday character scenes and heavy-materiality art modes.

## Historical Creative Examples (v1 Archive)

The four examples below were generated by inferring character appearance from reference images and freely designing pose, framing, and palette:

### 1. Amethyst and Ink Wings

<img src="examples/01-violet-crystal.png" alt="Black-haired crowned girl holding a violet crystal, with ink-black wings spread behind her" width="480">

<details>
<summary>View prompt</summary>

```text
A crowned black-haired girl crushes a violet crystal between her palms, and its light erupts into two enormous ink-black wings as her hair lashes outward,
1.5::shattering violet crystal, black liquid wings bursting from her back, overwhelming magical pressure, figure filling the frame::, {{ink black, paper white, electric violet and smoke gray theme}}, 1girl, solo, pale skin, very long black hair, straight bangs, glowing purple eyes, silver crystal crown, cold focused expression, ornate white ceremonial dress, high ruffled collar, puff sleeves, fitted black waist, silver jewelry, hands together, violet flame, crystal fragments, sweeping hair, black ink splashes, floating dark petals, stark white background, strong symmetrical composition, monochrome with selective purple, rough ink texture, high-contrast anime illustration, -2::text, logo, watermark::
```

</details>

### 2. Ice Skating Turn

<img src="examples/02-ice-skater.png" alt="Blonde animal-eared girl making a high-speed turn on an indoor ice rink" width="480">

<details>
<summary>View prompt</summary>

```text
A blonde animal-eared girl carves a sharp turn across an indoor ice rink, extending one arm as her long braid, teal ribbons, and a fan of ice spray sweep behind her,
1.45::one-foot skating turn, body leaning into the curve, clean extended pose, explosive ice spray::, {{cream white, deep teal, ice blue and pale gold theme}}, 1girl, solo, blonde hair, very long hair, thick side braid, long sidelocks, animal ears, cream inner ear fur, aqua eyes, white pupils, blue stitch marks across nose bridge, small pout, teal maid headband, teal neck bow, gemstone brooch, teal and white skating dress, fitted bodice, frilled collar, layered skirt, white tights, teal ice skates, indoor ice rink, curved skate marks, glossy ice reflections, floating ice particles, overhead spotlights, blurred railing, dynamic anime illustration
```

</details>

### 3. Crimson Curtain Entrance

<img src="examples/03-crimson-curtain-maid.png" alt="Cat-eared demon maid pulling open a red stage curtain" width="480">

<details>
<summary>View prompt</summary>

```text
A cat-eared demon maid throws open two heavy crimson curtains and steps onto the stage, her long twintails, ribbons, and layered skirt flaring outward in the sudden light,
1.45::both hands pulling the curtains apart, dramatic entrance, strong forward step, clean flowing silhouette::, {{charcoal black, porcelain white, crimson red and icy blue theme}}, 1girl, solo, petite, dark purple hair, very long twintails, curled hair ends, red inner hair, blunt bangs, gray eyes, blush, black cat ears, pink inner ears, blue flower hair ornament, black and red hair ribbons, white maid headband, black choker, black and white maid dress, corset bodice, puff sleeves, long black gloves, layered frilled skirt, white thighhighs, garter straps, black shoes, small white bat wings, black spade-tipped tail, red tail bow, crimson theater curtains, wooden stage, warm footlights, dark simple background, dynamic anime illustration
```

</details>

### 4. Dunhuang Flying Sleeves

<img src="examples/04-dunhuang-hanfu.png" alt="Burgundy-haired woman in Dunhuang-inspired hanfu, with translucent sleeves and red ribbons sweeping past the lens" width="480">

<details>
<summary>View prompt</summary>

```text
A burgundy-haired woman twists toward the viewer, lifting a translucent sleeve across her mouth as her braid and red ribbons sweep past the lens,
1.5::close-up, figure filling the frame, strong body twist, flowing sleeve in foreground::, {{cinnabar red, azurite blue, ivory and antique gold theme}}, 1girl, solo, burgundy hair, very long loose braid, asymmetric bangs, hair behind ear, yellow eyes, white pupils, tsurime, 1.3::red eyeshadow::, skin fang, black stud earrings, flat chest, intense gaze, Dunhuang-inspired hanfu, translucent wide sleeves, red cross-collar bodice, deep blue embroidered skirt, gold jewelry, red flying ribbons, tilted composition, slight low angle, luminous silk, dark simple background
```

</details>

## File Structure

```text
tag/
├─ assets/                      # Source attribution graphic
├─ examples/                    # Archived sample renders
├─ LICENSE                      # MIT License
├─ SKILL.md                     # Core entry: scene attention modes, aesthetic pillars & routing
├─ README.md                    # Chinese documentation
├─ README.en.md                 # English README
├─ README.ko.md                 # 한국어 README
├─ README.ru.md                 # Русский README
└─ references/                  # On-demand specialist modules
   ├─ characters.md             # Private OC sightline scatter & fanart IP verification rules
   ├─ nai-v5.md                 # NAI V5 exclusive tags, alpha vs. sheer, corpus pitfalls, | & text
   ├─ visual-craft.md           # Pure visual composition & single-medium heavy materiality mode
   ├─ nsfw.md                   # Adult composition, physics, source#/target# & container mechanics
   ├─ platforms.md              # SD / Anima & Krea 2 illustration / poster formats
   ├─ context-anchor.md         # NSFW technical declaration & outside-block chat persona
   └─ oc-library.md             # [Optional, gitignored] Personal OC appearance library
```

## License

This repository is licensed under the [MIT License](LICENSE). Rights to the source codex and the source author's original content remain with the original author.
