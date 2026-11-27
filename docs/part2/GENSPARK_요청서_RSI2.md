# Genspark 요청서 — 「주판봇의 야망과 도장 하나」(RSI 2편) 표지·만화 (16비트 픽셀아트)

> 페이지: `part2/index.html` · 그림 13장(표지 1 + 만화 12) · 작성 2026-11-27
> 그림 안에는 글자를 넣지 않습니다. 말풍선과 제목은 페이지가 얹습니다.

## 0. 진행 순서
1. **요청 1(표지)을 먼저** 받아 그림체를 확인합니다.
2. 마음에 들면 그 표지를 **참고 그림으로 함께 올려** 요청 2~4(만화)를 받습니다. 요청 하나 = 만화 한 편 = 4장입니다.
3. 받은 그림은 아래 저장 이름 그대로 한 폴더에 모아 주세요. 페이지에 끼우는 일은 제가 합니다(표지 1600×900 WebP, 만화 1024 WebP로 줄여 넣음).

## 1. 매번 함께 올릴 참고 그림
| 파일 | 위치 | 쓰임 |
|---|---|---|
| `ref_lab4_lineup.png` | `docs/genspark_refs/` (1편과 같음) | 네 식구 단체 사진, 키 비율 기준 |
| `ref_k02_doctor.png` | `docs/genspark_refs/` | 박사 3면도 |
| `ref_k03_haru.png` | `docs/genspark_refs/` | 조수(하루) 3면도 |
| `ref_k04_fly.png` | `docs/genspark_refs/` | 초파리 연구원 3면도 |
| `ref_jupanbot_E13.png` | `docs/genspark_refs/` | 주판봇 v2 기본 표정 |
| `ref_jupanbot_sly.png` | `docs/part2/genspark_refs/` | **2편 새 그림** 주판봇의 음흉한 미소(반쯤 감은 눈 + 반짝이는 주판알) |
| `ref_sia.png` · `ref_moa.png` | `docs/part2/genspark_refs/` | **2편 새 그림** 인턴 시아·모아 |
| `ref_x1.png` · `ref_x2.png` · `ref_x3.png` | `docs/part2/genspark_refs/` | **2편 새 그림** 이름 없는 누군가 셋(실루엣) |

요청마다 그 요청에 나오는 캐릭터의 그림만 올리면 됩니다(아래 각 요청의 "참고 그림" 줄).

## 2. 모든 요청에 붙이는 공통 문단 (영어 그대로 붙여 넣기)

```
STYLE: detailed 16-bit RPG pixel art, drawn natively at high resolution (at least 1600 px wide) with small, dense pixels so faces, hands and props stay finely detailed; bold dark outlines (#1d1a22), 2–3 tone shading with small highlights. Do NOT draw at a tiny grid and upscale; no big chunky square blocks. Bright daytime laboratory: white walls, large sunlit windows, soft natural light, small props in lavender, mint and pink. Absolutely NO text, letters, numbers, speech bubbles, logos or UI in the image. No night scene, no neon, no weapons. Playful and warm mood, never scary.
CHARACTERS (keep exactly as in the attached references):
- Professor: chibi scientist, thin teal rectangular glasses, spiky black hair with one white streak, small ponytail at the back, white lab coat over black vest and tie.
- Haru (assistant): girl researcher, long pink hair with two round buns and a navy streak, blue eyes, lavender hoodie under white lab coat, jeans.
- Fruit fly researcher: small anthropomorphic fruit fly, black body, big red compound eyes, blue helmet with a gold stripe and pink and blue cables, white lab coat over a black vest, black gloves, transparent wings.
- AbaBot: boxy beige retro CRT-monitor robot, dark green screen face with mint pixel eyes and mouth, short antenna topped with a red-brown abacus bead, gray segmented arms, two small tank treads, holds a wooden abacus. (NOT a white round-headed robot, no yellow eyes, no coins, does not float.)
- Sia (intern): calm girl maid intern, long straight jet-black hair with side-swept bangs, no headdress, gray eyes, small silver drop earrings, charcoal-black long-sleeved maid dress, large gray bow, long white frilled apron.
- Moa (intern): gentle girl maid intern, long ash-beige wavy hair, white frilled maid headband with a ribbon over the left ear, amber-brown eyes, red and navy plaid bow tie, camel knit cardigan, white frilled apron, black skirt.
- The three unnamed ones (X1, X2, X3): each a cute solid dark navy-black silhouette with a thin purple rim light, two round white dot eyes, pink blush pixels, one colored accessory only (X1 a pink ribbon, X2 a teal glasses glint, X3 a small yellow bell), not scary. No other details, no faces beyond the dot eyes.
Height ratio: Professor 1.00, Haru 0.90, X2 0.95, Sia 0.88, X1 0.85, Moa 0.84, AbaBot 0.72, X3 0.60, fruit fly 0.41.
Do not mirror the Professor or Haru (their hair streaks stay on the same side as the references).
```

만화 컷(요청 2~4)에는 공통 문단 뒤에 이것도 붙입니다.
```
COMIC PANEL FORMAT: square 1:1 (1024×1024 or larger). Keep the TOP 30% of the image as calm, empty background (wall or sky) — a speech bubble will be placed there later. Characters stand in the lower 70%, full body or from the knees up, large and readable. One panel per image, no panel borders.
```

---

## 요청 1 · 표지 (16:9, 1장)
저장 이름: `cover_rsi2.png` · 참고 그림: 1편 표지 `img/cover_rsi.webp` + 네 식구 그림 + `ref_jupanbot_sly.png`

```
[공통 문단]
16:9 wide cover (1600×900 or larger). Bright daytime lab. In the center, a large cork bulletin board covered with blank pastel sticky notes (no writing). On the far right, small and in the background, the same four-color circular loop machine as in the attached cover of part 1 (purple, green, orange, blue arc segments flowing in one direction). In the foreground: AbaBot on the left with a sly, mischievous but cute grin — half-closed eyes and its abacus beads glinting, gray hands rubbing together as if plotting — clearly comic, not menacing. Behind AbaBot, the fruit fly researcher pins one more blank sticky note onto the board. Haru stands at a small desk, carefully editing a single sheet of paper with a pen (blank lines only, no letters). The Professor stands on the right holding up a big red approval stamp with a calm, knowing smile, as if to say the final say is his. Leave the upper-left quarter as empty white wall for a title.
```

---

## 요청 2 · 만화 ① 「주판봇의 야망」 (1:1, 4장)
참고 그림: 네 식구 + `ref_jupanbot_sly.png` + `ref_sia.png` · `ref_moa.png` + `ref_x1~3.png` + 받은 표지

| 저장 이름 | 컷 내용 (말풍선은 페이지가 얹음) |
|---|---|
| `c2m1_1.png` | 주판봇 혼자, 반쯤 감은 눈과 반짝이는 주판알로 음흉하게 웃으며 두 손을 비빔. 귀여운 꼬마 악당 느낌 |
| `c2m1_2.png` | 초파리가 왼쪽에서 오른쪽을 가리키며 "꿈 깨", 가운데 하루가 웃음 반짝이, 오른쪽 시아(턱에 손가락)·모아(반짝 눈)가 함께 키득거림 |
| `c2m1_3.png` | 가운데 주판봇이 점 눈과 땀방울로 풀이 죽음, 둘레에 실루엣 셋(X1 등 토닥, X2 반짝, X3 끄덕) |
| `c2m1_4.png` | 박사가 왼쪽에서 다정하게 검지를 세워 설명, 뒤 화이트보드에 상자 다섯 개가 고리로 이어진 그림(글자 없음) |

```
[공통 문단] [만화 형식 문단]
Make 4 separate square images, one per panel:
1) AbaBot alone, right of center, with a sly mischievous grin: half-closed eyes, abacus beads glinting, gray hands rubbing together, a few tiny purple sparkles — a cute comic villain pose, not scary. Lab bench with colorful test tubes behind.
2) A playful teasing scene: the fruit fly researcher on the left (facing right) pointing toward the right edge with a smug look; Haru in the center laughing with sparkles; on the right Sia with a calm amused look and a finger on her chin, and Moa giggling with sparkling eyes. Everyone is light-hearted, nobody is mean. Only the tip of AbaBot's antenna peeks in from the right edge.
3) Desk scene: AbaBot in the center, slumped, dotted eyes and a sweat drop; around it the three small silhouettes — X1 (pink ribbon) gently patting AbaBot's side, X2 (teal glasses glint) with a small sparkle, X3 (small yellow bell) nodding. Warm, comforting mood.
4) The Professor on the left with a gentle smile, index finger raised, in front of a whiteboard showing five colored boxes connected by arrows in a loop (blue, green, purple, green, orange) — no writing on the board.
```

---

## 요청 3 · 만화 ② 「수정 10개를 한꺼번에」 (1:1, 4장)
참고 그림: 네 식구 + 받은 표지

| 저장 이름 | 컷 내용 |
|---|---|
| `c2m2_1.png` | 주판봇이 모니터 앞에서 빈 종이 열 장을 부채처럼 펼쳐 들고 신남 |
| `c2m2_2.png` | 주판봇이 동그란 눈으로 놀람, 모니터에 빨간 경고 칩과 뒤섞인 색 꼬리표 (글자 없음) |
| `c2m2_3.png` | 왼쪽 초파리 팔짱, 오른쪽 주판봇 땀방울, 책상에 종이가 흩어짐 |
| `c2m2_4.png` | 하루가 주먹을 쥐고 결의, 종이 한 장을 들어 보임, 책상 위 종이 더미가 반으로 나뉨 |

```
[공통 문단] [만화 형식 문단]
Make 4 separate square images, one per panel:
1) AbaBot at a desk monitor, right of center, triumphantly holding up ten blank sheets of paper fanned out like playing cards, excited sparkles.
2) AbaBot with round surprised eyes and an O mouth; the monitor behind shows red warning blocks and jumbled colored tag shapes (no text).
3) The fruit fly researcher on the left (facing right), arms crossed, unimpressed; AbaBot on the right with a sweat drop; blank sheets scattered across the desk.
4) Haru on the left with a determined clenched fist, holding up a single blank sheet; on the desk the paper pile is neatly split into two equal halves.
```

---

## 요청 4 · 마무리 「주판봇의 새 목표」 (1:1, 4장)
참고 그림: 네 식구 + `ref_moa.png` + 받은 표지

| 저장 이름 | 컷 내용 |
|---|---|
| `c2mo_1.png` | 박사가 종이 한 장에 큰 빨간 도장을 찍으며 윙크 + 엄지 |
| `c2mo_2.png` | 하루가 검지를 세워 발표, 모니터에 초록 체크 네모가 가득 (글자·숫자 없음) |
| `c2mo_3.png` | 주판봇이 분홍 픽셀 볼로 머쓱하게 웃으며, 도장 찍힌 종이 몇 장을 가지런히 안고 있음 |
| `c2mo_4.png` | 왼쪽 하루 뿌듯한 미소, 오른쪽 모아가 주먹 쥐고 응원, 뒤 선반 너머로 실루엣 셋이 살짝 엿봄 |

```
[공통 문단] [만화 형식 문단]
Make 4 separate square images, one per panel:
1) The Professor on the left, winking with a thumbs up, pressing a big red stamp onto a single sheet of paper on a desk (the stamp mark is a plain red circle, no letters).
2) Haru on the left with an index finger raised, presenting; a desk monitor shows a grid of many green check-mark squares and a few gray squares (no text, no numbers).
3) AbaBot on the right with pink pixel blush cheeks and a sheepish smile, hugging a small neat stack of papers each with a red circle stamp; a monitor behind it.
4) Haru on the left with a proud, satisfied smile; Moa on the right cheering with a clenched fist; behind a low shelf in the background, the three small silhouettes (pink ribbon, teal glasses glint, yellow bell) peek out happily.
```

---

## 3. 저장 이름 체크리스트 (13장)
- [ ] cover_rsi2.png (16:9)
- [ ] c2m1_1 · c2m1_2 · c2m1_3 · c2m1_4 (1:1)
- [ ] c2m2_1 · c2m2_2 · c2m2_3 · c2m2_4 (1:1)
- [ ] c2mo_1 · c2mo_2 · c2mo_3 · c2mo_4 (1:1)

## 4. 받은 그림 점검 (반영 전에 제가 확인)
- 고해상도 픽셀아트인가(매끈한 일러스트·3D 아님, 큰 네모 블록처럼 거칠지 않음 — 2배로 확대해도 얼굴·손·소품이 세밀)
- 그림 안에 글자·숫자·말풍선이 없나(종이·화이트보드·모니터·도장 포함)
- 위쪽 30%가 비어 있나(말풍선 자리)
- 주판봇이 옛 Money-Robo(흰 둥근 머리·노란 눈·금화)로 나오지 않았나, 음흉한 미소가 무섭지 않고 귀여운가
- 실루엣 셋이 얼굴 없이 흰 점 눈·분홍 볼·소품 하나만 있나(정체를 짐작할 만한 생김새가 생기지 않았나)
- 박사·조수 브릿지 방향이 참고 그림과 같은가, 낮 분위기인가(밤·네온 아님)

어긋난 컷은 "기존 그림 + 참고 그림 첨부, 그 부분만 편집"으로 다시 요청하면 됩니다.
