# TAG

[简体中文](README.md) | [English](README.en.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

**NovelAI V5**를 기본 대상으로 하며 Stable Diffusion, Anima, Krea 2도 지원하는 AI 일러스트 프롬프트 창작 skill입니다. 단일 캔버스 주의력 배분, 분야를 넘나드는 시각 구도 원리, 주제를 살리는 표면 질감 묘사를 결합해 짧은 키워드를 바로 렌더링 가능한 프롬프트로 바꿉니다.

마음에 드셨다면 이 저장소에 Star를 눌러 주세요 ⭐

> 리팩터링 이전 구버전(v1) skill은 [`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1) 브랜치와 [`v1.1.0-legacy`](https://github.com/1756141021/tag-skill/releases/tag/v1.1.0-legacy) 릴리스에 보관되어 있습니다.

## 설치

별도의 의존성 없이 해당 에이전트의 `skills` 디렉터리에 저장소를 클론하면 됩니다.

### Claude Code

Windows CMD:

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.claude\skills\tag"
```

macOS / Linux:

```bash
git clone https://github.com/1756141021/tag-skill ~/.claude/skills/tag
```

설치 후 그림 요청 시 자동으로 호출하게 하거나 `/tag`로 수동 실행할 수 있습니다. 현재 세션 시작 후 `.claude/skills`를 처음 만들었다면 Claude Code를 재시작하세요.

### Pi

Windows CMD:

```cmd
git clone https://github.com/1756141021/tag-skill "%USERPROFILE%\.pi\agent\skills\tag"
```

macOS / Linux:

```bash
git clone https://github.com/1756141021/tag-skill ~/.pi/agent/skills/tag
```

설치 후 자동 로드하거나 `/skill:tag`로 수동 실행할 수 있습니다.

## v2 핵심 구조 및 작업 흐름

일반적인 1인 SFW 창작은 외부 문서를 미리 읽지 않고 `SKILL.md`만으로 바로 작성합니다. 새로운 요청은 매번 처음부터 구상하며, 부분 수정 요청 시 지정된 구간만 수정하고 나머지 어순과 가중치는 그대로 유지합니다.

1. **장면별 단일 캔버스 주의력 배분**
   - **고밀도 근·중경 집중 모드**: 표정, 친밀한 상호작용, 질감 충돌이나 단일 포인트 아이디어에 집중할 때 클로즈업·미디엄 샷으로 다가서고 주변 `60%–80%`를 깔끔한 색면, 얕은 심도, 그림자 띠로 단순화합니다.
   - **전면 그래픽 포스터 및 대스케일 경관**: 포스터에서는 풀 블리드 색면 분할과 2D·3D 대비를 활용하고, 거대 건축·자연 풍경에서는 캐릭터 픽셀 비중에 맞춰 미세 이목구비 태그를 덜어내고 실루엣과 큰 동세로 표현합니다.
2. **4대 미학 축과 탄력적 질감 묘사**
   정면 중앙 직시형 배경화면 구도를 벗어나 자연스러운 카메라 앵글, 개념 충돌과 극적 대비, 맑은 유채색 암부, 촉각적 표면 물성을 전개하며, 프롬프트 길이는 화면 복잡도에 따라 자유롭게 신축됩니다.
3. **문장·태그 결합 및 조건부 모듈 로드**
   첫 1–2문장의 간결한 영어로 공간 구도와 핵심 포인트를 잡고, 그 아래 Danbooru 태그와 `1.3::... ::`–`2::... ::` 가중치 앵커를 계층적으로 배치합니다. 캐릭터 검증, V5 전용 기능, 순수 시각 중질감 모드, 성인물, 타 플랫폼 문법은 조건 충족 시에만 `references/`에서 읽어 옵니다.

## 선택적 개인화 자료

사용자는 필요에 따라 `references/` 아래에 다음 로컬 파일을 둘 수 있습니다(`oc-library.md`는 개인 캐릭터 보호를 위해 `.gitignore`에 기본 등록되어 있습니다):

- **OC 외형 라이브러리** (`oc-library.md`): `### 캐릭터명` 단위로 머리색, 눈색, 헤어스타일, 체형, 종족 특징을 저장합니다. 지정된 섹션만 읽어 구형 `(tag:1.2)` 및 밑줄을 NAI V5 문법으로 변환하고 시선 흐름에 따라 분산 배치합니다.
- **창작 컨텍스트 및 대화 페르소나** (`context-anchor.md`): NSFW 기술 선언 및 코드 블록 외부 대화 말투 설정을 담습니다(대화 설정은 프롬프트 화면에 절대 반영하지 않습니다).

## 지원 형식

### NovelAI V5（기본값）

단일 영어 코드 블록으로 출력하며 공백 구분 Danbooru 태그, 간결한 영어 공간·동작 구문, `{tag}` / `[tag]`, `1.4::tag ::`(닫는 `::` 앞 공백 필수), 필요 시 양수 프롬프트 내 음수 가중치 `-1::tag ::`를 사용합니다. V5 복잡도 태그, 32채널 알파 투명 배경과 일반 시스루 구분, `|` 다인 분할(최대 22인), 큰따옴표 화면 내 텍스트 위치 고정을 지원합니다.

### Stable Diffusion（SD）및 Anima

명시적으로 요청할 때 영어 구문 + Danbooru TAG + A1111 가중치 문법(`(tag:1.3)`, `[tag]`, `BREAK`, `AND`, `[a|b]`, `[from:to:step]`)으로 전환합니다.

### Krea 2

- **일반 일러스트**: 태그나 가중치 없이 자연스럽게 이어지는 중국어 자연어 단일 문단으로 출력합니다.
- **타이포그래피 포스터 모드**: Krea 2 포스터가 지정되면 코드 펜스나 설명 없이 색상 비율, 큰따옴표 텍스트 조판, 그리드 분할 및 전후 차폐 관계를 담은 상세 영어 문단만 출력합니다.

## 출처 및 버전 연혁

이 skill의 기초 방법론은 **戒红所** (`red_relief_reformatory`)의 TAG 법전을 증류하고 작성자의 프롬프트 해석과 창작 아이디어를 더해 완성했습니다.

![출처 저자: 戒红所](assets/source-author.png)

- **v1（초기 증류）**: Opus 4.6 시기에 법전 기법을 실행 가능한 워크플로로 정리한 버전([`legacy-v1`](https://github.com/1756141021/tag-skill/tree/legacy-v1) 보관).
- **v2（아키텍처 및 미학 리팩터링）**: 인간의 시각 주의력 메커니즘, NovelAI V5 잠재 공간 및 Danbooru 코퍼스 실증, 고전 그래픽 포스터, 빛과 색채 거장 회화, 영화 스테이징, 동양 여백 미학을 바탕으로 재설계하고 **Claude Opus 5.5** 제로 컨텍스트 블라인드 테스트로 과적합을 제거했습니다.

## 초기 창작 예시（v1 아카이브）

아래 네 가지 예시는 참고 이미지에서 캐릭터 외형을 추출한 뒤 동작, 구도, 배색을 자유롭게 설계한 초기 기록입니다.

### 1. 자수정과 먹빛의 두 날개

<img src="examples/01-violet-crystal.png" alt="검은 머리와 왕관을 쓴 소녀가 자수정을 들고 있고, 먹빛 날개가 뒤에서 펼쳐지는 모습" width="480">

<details>
<summary>프롬프트 보기</summary>

```text
A crowned black-haired girl crushes a violet crystal between her palms, and its light erupts into two enormous ink-black wings as her hair lashes outward,
1.5::shattering violet crystal, black liquid wings bursting from her back, overwhelming magical pressure, figure filling the frame::, {{ink black, paper white, electric violet and smoke gray theme}}, 1girl, solo, pale skin, very long black hair, straight bangs, glowing purple eyes, silver crystal crown, cold focused expression, ornate white ceremonial dress, high ruffled collar, puff sleeves, fitted black waist, silver jewelry, hands together, violet flame, crystal fragments, sweeping hair, black ink splashes, floating dark petals, stark white background, strong symmetrical composition, monochrome with selective purple, rough ink texture, high-contrast anime illustration, -2::text, logo, watermark::
```

</details>

### 2. 빙판 위의 턴

<img src="examples/02-ice-skater.png" alt="동물 귀를 가진 금발 소녀가 실내 빙판에서 빠르게 방향을 전환하는 모습" width="480">

<details>
<summary>프롬프트 보기</summary>

```text
A blonde animal-eared girl carves a sharp turn across an indoor ice rink, extending one arm as her long braid, teal ribbons, and a fan of ice spray sweep behind her,
1.45::one-foot skating turn, body leaning into the curve, clean extended pose, explosive ice spray::, {{cream white, deep teal, ice blue and pale gold theme}}, 1girl, solo, blonde hair, very long hair, thick side braid, long sidelocks, animal ears, cream inner ear fur, aqua eyes, white pupils, blue stitch marks across nose bridge, small pout, teal maid headband, teal neck bow, gemstone brooch, teal and white skating dress, fitted bodice, frilled collar, layered skirt, white tights, teal ice skates, indoor ice rink, curved skate marks, glossy ice reflections, floating ice particles, overhead spotlights, blurred railing, dynamic anime illustration
```

</details>

### 3. 붉은 막을 열고 등장

<img src="examples/03-crimson-curtain-maid.png" alt="고양이 귀를 가진 악마 메이드가 붉은 무대 커튼을 여는 모습" width="480">

<details>
<summary>프롬프트 보기</summary>

```text
A cat-eared demon maid throws open two heavy crimson curtains and steps onto the stage, her long twintails, ribbons, and layered skirt flaring outward in the sudden light,
1.45::both hands pulling the curtains apart, dramatic entrance, strong forward step, clean flowing silhouette::, {{charcoal black, porcelain white, crimson red and icy blue theme}}, 1girl, solo, petite, dark purple hair, very long twintails, curled hair ends, red inner hair, blunt bangs, gray eyes, blush, black cat ears, pink inner ears, blue flower hair ornament, black and red hair ribbons, white maid headband, black choker, black and white maid dress, corset bodice, puff sleeves, long black gloves, layered frilled skirt, white thighhighs, garter straps, black shoes, small white bat wings, black spade-tipped tail, red tail bow, crimson theater curtains, wooden stage, warm footlights, dark simple background, dynamic anime illustration
```

</details>

### 4. 둔황풍으로 흩날리는 소매

<img src="examples/04-dunhuang-hanfu.png" alt="버건디색 머리의 여성이 둔황풍 한푸를 입고 투명한 소매와 붉은 리본이 렌즈를 스쳐 지나가는 모습" width="480">

<details>
<summary>프롬프트 보기</summary>

```text
A burgundy-haired woman twists toward the viewer, lifting a translucent sleeve across her mouth as her braid and red ribbons sweep past the lens,
1.5::close-up, figure filling the frame, strong body twist, flowing sleeve in foreground::, {{cinnabar red, azurite blue, ivory and antique gold theme}}, 1girl, solo, burgundy hair, very long loose braid, asymmetric bangs, hair behind ear, yellow eyes, white pupils, tsurime, 1.3::red eyeshadow::, skin fang, black stud earrings, flat chest, intense gaze, Dunhuang-inspired hanfu, translucent wide sleeves, red cross-collar bodice, deep blue embroidered skirt, gold jewelry, red flying ribbons, tilted composition, slight low angle, luminous silk, dark simple background
```

</details>

## 파일 구조

```text
tag/
├─ assets/                      # 출처 표기 이미지
├─ examples/                    # 예시 결과 보관
├─ LICENSE                      # MIT License
├─ SKILL.md                     # 메인 진입점: 주의력 배분, 4대 미학 축 및 조건부 라우팅
├─ README.md                    # 중국어 README
├─ README.en.md                 # 영어 README
├─ README.ko.md                 # 한국어 README
├─ README.ru.md                 # 러시아어 README
└─ references/                  # 조건부 로드 전문 모듈
   ├─ characters.md             # 개인 OC 분산 통합 및 2차 창작 IP 외형 검증 규칙
   ├─ nai-v5.md                 # NAI V5 전용 태그, 투명 채널, 가짜 태그 방지, | 분할 및 텍스트
   ├─ visual-craft.md           # 순수 시각 구성 및 단일 매체 중질감 창작 모드
   ├─ nsfw.md                   # 성인물 구도, 물리 변형, source#/target# 및 공간 구속 기법
   ├─ platforms.md              # SD / Anima 및 Krea 2 일러스트·포스터 전용 문법
   ├─ context-anchor.md         # NSFW 기술 선언 및 코드 블록 외부 대화 페르소나
   └─ oc-library.md             # [선택·gitignore] 개인 OC 외형 라이브러리
```

## 라이선스

이 저장소는 [MIT License](LICENSE)를 적용합니다. 출처가 된 법전과 원저자가 작성한 기존 콘텐츠의 권리는 원저자에게 있습니다.
