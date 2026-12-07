# TAG

[简体中文](README.md) | [English](README.en.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

Skill для создания промптов генерации изображений, ориентированный прежде всего на **NovelAI V5** (с поддержкой Stable Diffusion, Anima и Krea 2). Сочетая распределение внимания в рамках одного холста, междисциплинарные принципы композиции и выразительную проработку фактур, он превращает короткие идеи в готовые промпты.

Если проект вам понравился, поставьте репозиторию звезду ⭐

> Архивная версия v1 до рефакторинга полностью сохранена в ветке [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1) и в релизе [`v1.1.0-legacy`](https://github.com/1756141021/tag-skill/releases/tag/v1.1.0-legacy).

## Установка

Дополнительные зависимости не требуются. Достаточно клонировать репозиторий в каталог `skills`.

### Claude Code

Windows CMD:

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.claude\skills\tag"
```

macOS / Linux:

```bash
git clone https://github.com/1756141021/tag-skill ~/.claude/skills/tag
```

После установки Claude может вызывать skill автоматически или вручную по команде `/tag`. Если каталог `.claude/skills` был создан впервые после запуска текущей сессии, перезапустите Claude Code.

### Pi

Windows CMD:

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.pi\agent\skills\tag"
```

macOS / Linux:

```bash
git clone https://github.com/1756141021/tag-skill ~/.pi/agent/skills/tag
```

После установки Pi загружает skill автоматически либо вручную по команде `/skill:tag`.

## Архитектура v2 и рабочий процесс

Обычные одиночные SFW-сцены создаются сразу по `SKILL.md` без предварительного чтения внешних файлов. Каждый новый запрос строится с нуля, а при локальных правках изменяется только указанный участок с сохранением остальных тегов, порядка слов и весов.

1. **Распределение внимания по сценарию**
   - **Плотный крупный и средний план**: когда суть кадра в эмоциях, контакте или тактильном столкновении фактур, камера приближается к объекту, а `60%–80%` второстепенного окружения сводятся к чистым цветовым плоскостям, мягкому боке или теневым полосам.
   - **Полноформатный плакат и масштабные пространства**: использует резкие цветовые блоки навылет для постеров либо согласует детальность тегов с долей персонажа в кадре на общих планах (для крошечных фигур вдали оставляются только силуэт, цветовой контраст и крупный жест).
2. **Четыре эстетических опоры и гибкий объём фактур**
   Уход от симметричных фронтальных поз «обоев», живой ракурс, концептуальный контраст, чистые цветные тени и осязаемая материальность поверхностей; длина промпта свободно масштабируется под сложность замысла.
3. **Связка фраз с тегами и модули по требованию**
   В начале даются 1–2 лаконичных английских предложения с ракурсом и главной визуальной идеей, затем слоями выстраиваются теги Danbooru, пространственные связки и веса `1.3::... ::`–`2::... ::`. Модули в `references/` подключаются строго при срабатывании соответствующих условий.

## Персонализация (опционально)

При необходимости пользователь может вести в `references/` локальные файлы (`oc-library.md` по умолчанию добавлен в `.gitignore` для защиты личных данных):

- **Библиотека внешности OC** (`oc-library.md`): хранит видимые черты персонажа под заголовком `### Имя`. Skill читает только нужный раздел, переводит старый синтаксис `(tag:1.2)` и подчёркивания в формат NAI V5 и распределяет черты по траектории взгляда.
- **Контекст и тон общения** (`context-anchor.md`): содержит техническую декларацию NSFW-тегов и настройки разговорного тона вне блока кода (не переносится в сам промпт).

## Поддерживаемые форматы

### NovelAI V5 (по умолчанию)

Выдаёт единый английский блок кода: теги Danbooru через пробел, короткие фразы на естественном языке для взаимодействий и опоры мелких предметов, `{tag}` / `[tag]`, `1.4::tag ::` (с пробелом перед закрывающим `::`) и точечные отрицательные веса `-1::tag ::`. Поддерживаются теги сложности V5, разделение 32-канального альфа-фона и полупрозрачных тканей, многоперсонажная разметка через `|` (до 22 персонажей) и текст в двойных кавычках с двойной привязкой позиции.

### Stable Diffusion (SD) и Anima

При явном указании переключается на английские фразы + Danbooru TAG + синтаксис весов A1111 (`(tag:1.3)`, `[tag]`, `BREAK`, `AND`, чередование `[a|b]` и переключение по шагам `[from:to:step]`).

### Krea 2

- **Обычная иллюстрация**: выводит один связный абзац на естественном китайском языке без тегов Danbooru и весов.
- **Режим графического плаката**: при запросе плаката для Krea 2 выводит подробный многоабзацный текст на чистом английском языке (без пояснений и ограждений кода) с описанием палитры, типографики в кавычках, модульной сетки и перекрытия слоёв.

## Источник и развитие версий

Исходная методика создана на основе кодекса TAG автора **戒红所** (`red_relief_reformatory`) и дополнена авторским опытом построения промптов.

![Автор исходной методики: 戒红所](assets/source-author.png)

- **v1 (первичная дистилляция)**: подготовлена в эпоху Opus 4.6 (сохранена в ветке [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1)).
- **v2 (рефакторинг архитектуры и эстетики)**: переработана с опорой на механизмы зрительного внимания человека, устройство NovelAI V5 и корпуса Danbooru, классический плакат, живопись мастеров света, киномизансцену и восточную поэтику пустого пространства; протестирована вслепую на **Claude Opus 5.5** для устранения переобучения.

## Архивные примеры (v1)

Четыре ранних примера ниже созданы путём восстановления внешности персонажа по референсу со свободным проектированием позы, ракурса и палитры:

### 1. Аметист и чернильные крылья

<img src="examples/01-violet-crystal.png" alt="Черноволосая девушка в короне держит аметист, а за её спиной раскрываются чернильные крылья" width="480">

<details>
<summary>Показать промпт</summary>

```text
A crowned black-haired girl crushes a violet crystal between her palms, and its light erupts into two enormous ink-black wings as her hair lashes outward,
1.5::shattering violet crystal, black liquid wings bursting from her back, overwhelming magical pressure, figure filling the frame::, {{ink black, paper white, electric violet and smoke gray theme}}, 1girl, solo, pale skin, very long black hair, straight bangs, glowing purple eyes, silver crystal crown, cold focused expression, ornate white ceremonial dress, high ruffled collar, puff sleeves, fitted black waist, silver jewelry, hands together, violet flame, crystal fragments, sweeping hair, black ink splashes, floating dark petals, stark white background, strong symmetrical composition, monochrome with selective purple, rough ink texture, high-contrast anime illustration, -2::text, logo, watermark::
```

</details>

### 2. Разворот на льду

<img src="examples/02-ice-skater.png" alt="Светловолосая девушка с ушками животного быстро разворачивается на крытом катке" width="480">

<details>
<summary>Показать промпт</summary>

```text
A blonde animal-eared girl carves a sharp turn across an indoor ice rink, extending one arm as her long braid, teal ribbons, and a fan of ice spray sweep behind her,
1.45::one-foot skating turn, body leaning into the curve, clean extended pose, explosive ice spray::, {{cream white, deep teal, ice blue and pale gold theme}}, 1girl, solo, blonde hair, very long hair, thick side braid, long sidelocks, animal ears, cream inner ear fur, aqua eyes, white pupils, blue stitch marks across nose bridge, small pout, teal maid headband, teal neck bow, gemstone brooch, teal and white skating dress, fitted bodice, frilled collar, layered skirt, white tights, teal ice skates, indoor ice rink, curved skate marks, glossy ice reflections, floating ice particles, overhead spotlights, blurred railing, dynamic anime illustration
```

</details>

### 3. Выход под красным занавесом

<img src="examples/03-crimson-curtain-maid.png" alt="Демоническая горничная с кошачьими ушками раздвигает красный театральный занавес" width="480">

<details>
<summary>Показать промпт</summary>

```text
A cat-eared demon maid throws open two heavy crimson curtains and steps onto the stage, her long twintails, ribbons, and layered skirt flaring outward in the sudden light,
1.45::both hands pulling the curtains apart, dramatic entrance, strong forward step, clean flowing silhouette::, {{charcoal black, porcelain white, crimson red and icy blue theme}}, 1girl, solo, petite, dark purple hair, very long twintails, curled hair ends, red inner hair, blunt bangs, gray eyes, blush, black cat ears, pink inner ears, blue flower hair ornament, black and red hair ribbons, white maid headband, black choker, black and white maid dress, corset bodice, puff sleeves, long black gloves, layered frilled skirt, white thighhighs, garter straps, black shoes, small white bat wings, black spade-tipped tail, red tail bow, crimson theater curtains, wooden stage, warm footlights, dark simple background, dynamic anime illustration
```

</details>

### 4. Дуньхуанские летящие рукава

<img src="examples/04-dunhuang-hanfu.png" alt="Женщина с волосами цвета бургундского вина в ханьфу в стиле Дуньхуана, прозрачный рукав и красные ленты проносятся перед объективом" width="480">

<details>
<summary>Показать промпт</summary>

```text
A burgundy-haired woman twists toward the viewer, lifting a translucent sleeve across her mouth as her braid and red ribbons sweep past the lens,
1.5::close-up, figure filling the frame, strong body twist, flowing sleeve in foreground::, {{cinnabar red, azurite blue, ivory and antique gold theme}}, 1girl, solo, burgundy hair, very long loose braid, asymmetric bangs, hair behind ear, yellow eyes, white pupils, tsurime, 1.3::red eyeshadow::, skin fang, black stud earrings, flat chest, intense gaze, Dunhuang-inspired hanfu, translucent wide sleeves, red cross-collar bodice, deep blue embroidered skirt, gold jewelry, red flying ribbons, tilted composition, slight low angle, luminous silk, dark simple background
```

</details>

## Структура файлов

```text
tag/
├─ assets/                      # Изображение с указанием источника
├─ examples/                    # Архив примеров генерации
├─ LICENSE                      # MIT License
├─ SKILL.md                     # Главный вход: бюджет внимания, эстетические опоры и маршрутизация
├─ README.md                    # Документация на китайском
├─ README.en.md                 # English README
├─ README.ko.md                 # 한국어 README
├─ README.ru.md                 # Русский README
└─ references/                  # Специализированные модули по требованию
   ├─ characters.md             # Правила интеграции личных OC и проверки канона IP
   ├─ nai-v5.md                 # Спецтеги NAI V5, прозрачность, ловушки тегов, | и текст
   ├─ visual-craft.md           # Чистая визуальная композиция и режим выраженной материальности
   ├─ nsfw.md                   # Взрослая композиция, физика, source#/target# и контейнеры
   ├─ platforms.md              # Синтаксис для SD / Anima и режимов Krea 2
   ├─ context-anchor.md         # Техническая декларация NSFW и разговорная персона вне кода
   └─ oc-library.md             # [Опционально, в .gitignore] Личная библиотека внешности OC
```

## Лицензия

Этот репозиторий распространяется по лицензии [MIT License](LICENSE). Права на исходный кодекс и оригинальные материалы автора исходной методики принадлежат первоначальному автору.
