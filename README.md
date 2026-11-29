**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 스스로 고치는 AI는 어디까지 왔나 — 재귀적 자기개선(RSI) 기초 정리

연구실 식구(박사 · 조수 하루 · 초파리 연구원 · 주판봇)와 함께 **재귀적 자기개선(Recursive Self-Improvement, RSI)**을 처음 접하는 분을 위해 정리한 해설 페이지입니다. 문헌 10편을 자료로 삼아, 움직이는 대시보드 6개와 4컷 만화로 읽습니다.

**페이지 보기:** https://adminmrobo.github.io/Recursive-Self-Improvement/

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 이 페이지가 다루는 것

| 단계 | 질문 | 직접 만지는 것 |
|---|---|---|
| ① 고친 내가 또 나를 고친다 | 자기개선이라는 순환은 무엇인가 | 순환 시뮬레이터 — 잰 점수 vs 진짜 점수 |
| ② 확실할 때만 고칠까, 해 보고 고를까 | 증명 대신 실험으로 고르면 무엇이 달라지나 | 성능 지형 탐색 — 한 줄 오르기 vs 보관소 |
| ③ 머릿속, 업무 매뉴얼, 조직 | AI는 무엇을 고치나 | RSI 연구 지도 |
| ④ 누가 채점하나 | 확인 신호가 약하면 무슨 일이 생기나 | 모델 붕괴 실험실 |
| ⑤ 고치다 망가뜨리지 않으려면 | 얻은 것과 잃은 것을 따로 세면 | 수정 심사실 |
| 대결 · 버튼 게임 · AI 판단 코너 | 자기 데이터만으로 버틸까, 모두가 누르면, AI 요약은 맞을까 | 대결, 이익표, 요약 카드 5장 |

한 줄 요약: 지금까지의 자기개선 성과는 **확인 신호가 강한 곳에서만** 나왔고, 규모가 큰 사례일수록 사람이 승인 단계를 쥐고 있으며, RSI의 위험은 아직 이해되지 않았습니다.

## 자료로 쓴 문헌
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 외 (2022), STaR — NeurIPS 2022
4. Chen 외 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (프리프린트)
5. Zhang 외 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov 외 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 외 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (프리프린트)
9. Zhang 외 (2026), GUARD — arXiv:2611.23476 (프리프린트)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (프리프린트)

대시보드의 그래프와 숫자는 모두 설명용 모형 값입니다(시드 고정). "논문 수치"라고 표시한 값만 원문 그대로입니다.

## 저장소 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 해설 페이지 (단일 파일, 외부 요청은 글꼴 하나) |
| `kg/` | 지식 색인·온톨로지 원본 (`kg.json`, `refs.json`, `meta.json`, 점검 보고서) |
| `docs/` | 표지 지시문, 이미지 명세서, Genspark 요청서 (16비트 픽셀아트) |
| `cover_manifest.json` | 표지·장면 그림 목록 ([ahnboat lab 이미지 표지 현황](https://adminmrobo.github.io/ahnboat_lab_cover_status/)이 읽음) |

## 그림
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2편 — 주판봇의 야망과 도장 하나 (만들기)

**페이지 보기:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1편이 "RSI란 무엇이고 어디까지 왔나"(이해)였다면, 2편은 **"내 AI 에이전트에 개선 순환을 어떻게 붙이나"(만들기)**입니다. 모델은 그대로 두고, 규칙 파일 한 장을 피드백 → 작은 수정 → 사람 승인 → 정답 예시로 고쳐 다음 실행을 낫게 만듭니다. 연구소를 손에 넣으려는 주판봇의 야망을 연구실 식구들이 바로잡는 이야기로 읽습니다. LLM·AI를 처음 접하는 분을 위해 썼습니다.

| 단계 | 질문 | 직접 만지는 것 |
|---|---|---|
| ① 일하는 규칙을 한 장에 | 규칙은 많을수록 좋을까 | 규칙 파일 실험대 |
| ② 불만은 일하는 자리에서 | 피드백은 어디서 모아야 하나 | 피드백 깔때기 |
| ③ 한 번에 하나만 고친다 | 수정은 한 번에 몇 개가 좋을까 | 수정 크기 비교 |
| ④ 사람이 도장을 찍는다 | 누가 받아들일지 정하나 | 승인 창구 · AI 판단 코너(수정안 5건) |
| ⑤ 정답 예시로 재기 | 이번 주 수정이 도움이 됐나 | 정답 예시 묶음 크기 |
| 대결 · 실전 연습장 | 자동 적용 vs 사람 승인, 이슈 분류 에이전트 4주 운영 | 대결, 미션 3개 |

다섯 단계의 뼈대는 Rakesh Gohel의 실무 인포그래픽 「How to Build Self-Improving Agents」(2026)에서 가져왔고, 효과·위험에 대한 주장은 1편 문헌(GUARD, 801, Shumailov 외, Chen 외, Conitzer)으로만 뒷받침합니다. 숫자는 모두 설명용 모형의 예시값입니다.

| 경로 | 내용 |
|---|---|
| `part2/index.html` | 2편 해설 페이지 (단일 파일) |
| `kg/part2/` | 2편 지식 색인·온톨로지 원본, 점검 보고서 |
| `docs/part2/` | Genspark 요청서(표지·만화 13장), 2편 참고 그림, 페르소나 감사 보고서 |

---

글 · 안상선 ((주)M-Robo 대표) · https://adminmrobo.github.io/who_am_i/who_am_i.html

캐릭터 이름·설정·그림(박사, 조수 하루, 초파리 연구원, 주판봇, 인턴 시아·모아, 미공개 식구)의 저작권은 안상선에게 있으며 허락 없이 사용할 수 없습니다. 이 페이지는 교육용 해설이며 투자 판단이나 정책 권고가 아닙니다.

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.

---

<a id="en"></a>

# How far have AIs that improve themselves come — a primer on recursive self-improvement (RSI)

This commentary page is for anyone meeting **recursive self-improvement (RSI)** for the first time, written together with the lab members (the Doctor, the assistant Haru, the Fruit Fly Researcher, and AbaBot). It uses ten papers as sources and reads them through six moving dashboards and a four-panel comic.

**View the page:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switching: when you first open the Korean page, if your browser language is supported you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the end of the address to open directly in that language.
- Language edition files follow the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open directly](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## What this page covers

| Step | Question | What you handle directly |
|---|---|---|
| ① You revise yourself, and then you revise yourself again | What the self-improvement loop is | Loop simulator — measured score vs true score |
| ② Revise only when certain, or try and select? | What changes when you select by experiment instead of proof | Performance landscape exploration — single-step climb vs archive |
| ③ Mind, work manual, organization | What does the AI revise? | RSI research map |
| ④ Who does the grading? | What happens when verification signals are weak | Model collapse lab |
| ⑤ Revising without breaking things | If you count gains and losses separately | Revision review room |
| Showdown · button game · AI judgement corner | Can it survive on its own data, if everyone presses, is an AI summary right? | Showdown, payoff tables, five summary cards |

One-line summary: so far self-improvement results have come **only where verification signals are strong**, the larger the case the more humans hold the approval step, and the risk of RSI is not yet understood.

## Papers used as sources
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman et al. (2022), STaR — NeurIPS 2022
4. Chen et al. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang et al. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov et al. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan et al. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang et al. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

The graphs and numbers on the dashboards are all illustrative model values (fixed seed). Only values labelled "paper's numbers" are taken directly from the source.

## Repository layout

| Path | Content |
|---|---|
| `index.html` | Commentary page (single file, one external request for a font) |
| `kg/` | Knowledge index and ontology source (`kg.json`, `refs.json`, `meta.json`, check report) |
| `docs/` | Cover directions, image specification, Genspark request (16-bit pixel art) |
| `cover_manifest.json` | List of cover and scene images (read by [ahnboat lab image cover status](https://adminmrobo.github.io/ahnboat_lab_cover_status/)) |

## Figure
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Part 2 — AbaBot's ambition and one stamp (how to build)

**View page:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

If Part 1 was "what RSI is and how far it has come" (understanding), Part 2 is **"how to attach an improvement loop to my own AI agent" (building)**. Keep the model as it is, and use one rule file to improve the next run through feedback → small revision → human approval → golden examples. It is read as a story in which the lab's members correct AbaBot's ambition to take over the institute. Written for people who are new to LLMs and AI.

| Step | Question | What you handle directly |
|---|---|---|
| ① Put the way of working on one page | Are more rules always better? | Rule file testbed |
| ② Complaints come from where the work happens | Where should feedback be collected? | Feedback funnel |
| ③ Fix only one thing at a time | How many revisions at once is best? | Revision size comparison |
| ④ A human stamps it | Who decides what gets accepted? | Approval desk · AI judgment corner (5 revision proposals) |
| ⑤ Measure with golden examples | Did this week's revision help? | Golden example set size |
| Showdown · practice room | Auto-apply vs human approval, 4-week run of the issue-classification agent | Showdown, 3 missions |

The skeleton of the five steps comes from Rakesh Gohel's practical infographic "How to Build Self-Improving Agents" (2026); claims about effects and risks are supported only by the Part 1 literature (GUARD, 801, Shumailov et al., Chen et al., Conitzer). All numbers are example values from an explanatory model.

| Path | Content |
|---|---|
| `part2/index.html` | Part 2 explainer page (single file) |
| `kg/part2/` | Part 2 knowledge index and ontology source, review report |
| `docs/part2/` | Genspark request (cover and 13 comic panels), Part 2 reference figures, persona audit report |

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Copyright in the characters and settings (the Doctor, Assistant Haru, the Fruit Fly Researcher, AbaBot, Intern Sia and Moa, and the Secret family members) belongs to Ahn Sangsun and may not be used without permission. This page is educational commentary and is not investment advice or a policy recommendation.

---

<a id="zh"></a>

# 能自我改进的 AI 走到哪一步了——递归自我改进（RSI）基础梳理

为便于初次接触**递归自我改进（Recursive Self-Improvement，RSI）**的读者，我们与实验室成员（博士 · 助手 Haru · 果蝇研究员 · 算盘宝）一起整理了这份解读页面。以 10 篇文献为材料，通过 6 个可动仪表盘和 4 格漫画来阅读。

**查看页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html

## 语言

本系列可以用韩语原版和 6 种外语版本阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。若以翻译版地址访问，则直接打开。
- 在地址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## 本页涵盖的内容

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 改了自己的我，又改自己 | 自我改进这一循环究竟是什么 | 循环模拟器 — 测量分数 vs 真实分数 |
| ② 只在确定时修改，还是先试试再选择 | 用实验代替证明来选择，会有什么不同 | 性能地形探索 — 逐步上升 vs 档案库 |
| ③ 大脑、工作手册、组织 | AI 改的是什么 | RSI 研究地图 |
| ④ 谁来评分 | 验证信号较弱时会发生什么 | 模型崩溃实验室 |
| ⑤ 如何避免改着改着把自己改坏 | 把获得的与失去的分开计算 | 修改审查室 |
| 对决 · 按钮游戏 · AI 判断角落 | 只靠自数据能撑住吗？大家都按下按钮会怎样？AI 摘要对吗？ | 对决、收益表、摘要卡片 5 张 |

一句话总结：到目前为止的自我改进成果，只在**验证信号较强的领域**出现；规模越大的案例，人类越是掌握着审批环节；而 RSI 的风险至今仍未被理解。

## 引用文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman 等 (2022)，STaR — NeurIPS 2022
4. Chen 等 (2026)，Recursive Self-Improvement in AI — arXiv:2607.07663（预印本）
5. Zhang 等 (2025)，Darwin Gödel Machine — ICLR 2026
6. Shumailov 等 (2024)，AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan 等 (2024)，Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026)，No Second Run — arXiv:2611.10719（预印本）
9. Zhang 等 (2026)，GUARD — arXiv:2611.23476（预印本）
10. Conitzer (2026)，Is Recursive Self-Improvement Safe? — arXiv:2611.10261（预印本）

仪表盘中的图表和数字均为说明用模型的数值（固定种子）。只有标注为“论文数值”的数字是原文照录的。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `index.html` | 解读页面（单一文件，外部请求仅字体一个） |
| `kg/` | 知识索引与本体原始文件（`kg.json`、`refs.json`、`meta.json`、检查报告） |
| `docs/` | 封面说明、图像规格书、Genspark 请求书（16 位像素风） |
| `cover_manifest.json` | 封面与场景图列表（由 [ahnboat lab 图像封面现状](https://adminmrobo.github.io/ahnboat_lab_cover_status/) 读取） |

## 图
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2篇——主算盘宝的野心与一枚印章（制作说明）

**页面：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

如果说第1篇是“什么是RSI，走到了哪里”（理解），那么第2篇就是“如何把改进循环接到自己的AI代理上”（动手）。保持模型不变，依反馈 → 小修改 → 人工批准 → 标准答案示例的顺序修改一页规则文件，让下一次执行变得更好。以研究室成员纠正主算盘宝想要掌控研究所的野心的故事来阅读。为初次接触LLM·AI的读者而写。

| 步骤 | 问题 | 可直接操作的内容 |
|---|---|---|
| ① 把工作规则写在一页纸上 | 规则是越多越好吗？ | 规则文件实验台 |
| ② 不满在工作现场收集 | 反馈该在哪里收集？ | 反馈漏斗 |
| ③ 一次只改一个 | 一次修改几个比较好？ | 修改大小比较 |
| ④ 由人盖印批准 | 由谁决定接受？ | 批准窗口 · AI判断角落（5个修改方案） |
| ⑤ 用标准答案衡量 | 本周的修改是否有帮助？ | 标准答案示例集大小 |
| 对决 · 实战练习场 | 自动应用 vs 人工批准，议题分类代理4周运营 | 对决，任务3个 |

五步循环的骨架取自 Rakesh Gohel 的实务信息图「How to Build Self-Improving Agents」（2026），效果与风险的主张则仅以第1篇文献（GUARD、801、Shumailov等、Chen等、Conitzer）为依据。所有数字都是说明用模型的示例值。

| 路径 | 内容 |
|---|---|
| `part2/index.html` | 第2篇解说页面（单一文件） |
| `kg/part2/` | 第2篇知识索引·本体原始资料、检查报告 |
| `docs/part2/` | Genspark 需求书（封面·13格漫画）、第2篇参考图、角色感测报告 |

---

撰文：Ahn Sangsun（M-Robo 公司 CEO）· https://adminmrobo.github.io/who_am_i/who_am_i.html

角色名称、设定、图像（博士、助手哈鲁、果蝇研究员、主算盘宝、实习生西娅·茉雅、未公开成员）的著作权归安尚善所有，未经许可不得使用。本页为教育用解说，并非投资判断或政策建议。

---

<a id="ja"></a>

# AIは自分を直し続けられるまで来たか — 再帰的自己改善(RSI)の基礎整理

研究室の仲間（博士・助手ハル・ショウジョウバエ研究員・アバボット）とともに、**再帰的自己改善（Recursive Self-Improvement, RSI）**に初めて触れる方のために整理した解説ページです。文献10編を資料にし、動くダッシュボード6つと4コマ漫画で読みます。

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語で直接開きます。
- 言語版のファイル名は`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## このページが扱うこと

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 直した私が、また私を直す | 自己改善という循環とは何か | 循環シミュレーター — 測った点数 vs 真の点数 |
| ② 確実なときだけ直すか、試して選ぶか | 証明の代わりに実験で選ぶと何が変わるか | 性能地形の探索 — 一手ずつ上る vs 保管庫 |
| ③ 頭の中、業務マニュアル、組織 | AIは何を直すのか | RSI研究マップ |
| ④ 誰が採点するか | 確認シグナルが弱いと何が起きるか | モデル崩壊実験室 |
| ⑤ 直して壊さないためには | 得たものと失ったものを別々に数えると | 修正審査室 |
| 対決 · ボタンゲーム · AI判断コーナー | 自己データだけで耐えるか、みんなが押すと、AIの要約は正しいか | 対決、利得表、要約カード5枚 |

一行要約：これまでの自己改善の成果は**確認シグナルの強い場所でのみ**出ており、規模の大きい事例ほど人が承認の段階を握っており、RSIのリスクはまだ理解されていません。

## 資料にした文献
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman他 (2022), STaR — NeurIPS 2022
4. Chen他 (2026), Recursive Self-Improvement in AI — arXiv:2607.07663（プレプリント）
5. Zhang他 (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov他 (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan他 (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719（プレプリント）
9. Zhang他 (2026), GUARD — arXiv:2611.23476（プレプリント）
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261（プレプリント）

ダッシュボードのグラフと数値はすべて説明用モデルの値です（シード固定）。「論文の数値」と表示したものだけが原文どおりです。

## リポジトリの構成

| パス | 内容 |
|---|---|
| `index.html` | 解説ページ（単一ファイル、外部リクエストはフォント1つ） |
| `kg/` | 知識索引・オントロジーの原本（`kg.json`、`refs.json`、`meta.json`、点検レポート） |
| `docs/` | 表紙の指示文、画像仕様書、Genspark依頼書（16ビットのピクセルアート） |
| `cover_manifest.json` | 表紙・場面画の一覧（[ahnboat lab 画像表紙の現状](https://adminmrobo.github.io/ahnboat_lab_cover_status/)が読む） |

## 図
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 第2編 — アバボットの野望とハンコひとつ（作る）

**ページを見る：** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

第1編が「RSIとは何で、どこまで来たのか」（理解）だったとすれば、第2編は **「自分のAIエージェントに改善の循環をどうつけるか」（作る）** です。モデルはそのままに、ルールファイル1枚を、フィードバック → 小さな修正 → 人の承認 → 正解例で直して、次の実行をよくします。研究所を手に入れようとするアバボットの野望を、研究室の仲間たちが正していく物語として読みます。LLM・AIに初めて触れる方のために書きました。

| 段階 | 質問 | 直接触るもの |
|---|---|---|
| ① 働くルールを1枚に | ルールは多いほどいいのか | ルールファイル実験台 |
| ② 不満は働く場所で | フィードバックはどこで集めるべきか | フィードバックのじょうご |
| ③ 一度にひとつだけ直す | 修正は一度にいくつがいいのか | 修正サイズの比較 |
| ④ 人がハンコを押す | 誰が受け入れるかを決めるのか | 承認窓口・AI判断コーナー（修正案5件） |
| ⑤ 正解例で測る | 今週の修正は役に立ったか | 正解例のまとまりの大きさ |
| 対決・実戦練習場 | 自動適用 vs 人の承認、イシュー分類エージェントの4週間運用 | 対決、ミッション3つ |

5段階の骨組みは Rakesh Gohel の実務インフォグラフィック「How to Build Self-Improving Agents」（2026）から借りており、効果・リスクについての主張は第1編の文献（GUARD、801、Shumailov ほか、Chen ほか、Conitzer）だけで裏づけています。数字はすべて説明用モデルの例示値です。

| パス | 内容 |
|---|---|
| `part2/index.html` | 第2編 解説ページ（単一ファイル） |
| `kg/part2/` | 第2編の知識索引・オントロジー原本、点検報告書 |
| `docs/part2/` | Genspark依頼書（表紙・漫画13枚）、第2編の参考図、ペルソナ監査報告書 |

---

文 · Ahn Sangsun（株式会社M-Robo 代表） · https://adminmrobo.github.io/who_am_i/who_am_i.html

キャラクターの名前・設定・イラスト（博士、助手ハル、ショウジョウバエ研究員、アバボット、インターンのシア・モア、未公開の仲間たち）の著作権は Ahn Sangsun にあり、許可なく使用することはできません。このページは教育用の解説であり、投資判断や政策提言ではありません。

---

<a id="uz"></a>

# Oʻzini tuzatadigan AI qayergacha yetdi — rekursiv oʻz-oʻzini takomillashtirish (RSI) asoslari

Laboratoriya oila aʼzolari (Doktor · yordamchi Haru · Meva pashshasi tadqiqotchisi · AbaBot) bilan **rekursiv oʻz-oʻzini takomillashtirish (Recursive Self-Improvement, RSI)** bilan birinchi marta tanishadigan kishilar uchun tayyorlangan sharh sahifasi. 10 ta adabiyotni manba qilib, harakatlanuvchi 6 ta boshqaruv paneli va 4 kadrli komiks bilan oʻqiladi.

**Sahifani koʻrish:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Toʻgʻridan-toʻgʻri koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Bu sahifa nimalarni qamrab oladi

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Men tuzatgan "men" yana meni tuzatadi | Oʻz-oʻzini takomillashtirish aylanasi nima | Aylanish simulyatori — oʻlchangan ball va haqiqiy ball |
| ② Faqat aniq boʻlganda tuzatamizmi, sinab koʻrib tanlaymizmi | Isbot oʻrniga tajriba bilan tanlasak nima oʻzgaradi | Samaradorlik relyefini izlash — bir qadamli oʻsish va arxiv |
| ③ Miya, ish qoʻllanmasi, tashkilot | AI nimani tuzatadi | RSI tadqiqot xaritasi |
| ④ Kim baholaydi | Tasdiqlash signali kuchsiz boʻlsa nima boʻladi | Model yemirilishi laboratoriyasi |
| ⑤ Tuzatib, buzib qoʻymaslik uchun | Olingan va yoʻqotilganni alohida hisoblasak | Tuzatish ekspertizasi |
| Bellashuv · tugma oʻyini · AI hukm burchagi | Oʻz maʼlumoti bilan turadimi, hamma bossa, AI xulosasi toʻgʻrimi | Bellashuv, foydalar jadvali, xulosa kartochkalari — 5 ta |

Qisqa xulosa: hozirgacha oʻz-oʻzini takomillashtirish yutuqlari **tasdiqlash signali kuchli boʻlgan joylardagina** chiqdi, katta misollarda odam tasdiqlash bosqichini ushlab turibdi va RSI xavfi hali tushunilmagan.

## Manba qilingan adabiyot
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman va boshq. (2022), STaR — NeurIPS 2022
4. Chen va boshq. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (preprint)
5. Zhang va boshq. (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov va boshq. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan va boshq. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (preprint)
9. Zhang va boshq. (2026), GUARD — arXiv:2611.23476 (preprint)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (preprint)

Boshqaruv paneldagi grafik va raqamlar hammasi tushuntirish modeli qiymatlari (urugʻ qotirilgan). Faqat "Maqola raqamlari" deb belgilangan qiymatlar asl nusxadagicha.

## Repozitoriy tuzilishi

| Yoʻl | Mazmun |
|---|---|
| `index.html` | Sharh sahifasi (yagona fayl, tashqi soʻrov — bitta shrift) |
| `kg/` | Bilimlar indeksi va ontologiya manbasi (`kg.json`, `refs.json`, `meta.json`, tekshiruv hisoboti) |
| `docs/` | Muqova koʻrsatmasi, tasvir spetsifikatsiyasi, Genspark soʻrovi (16 bitli piksel art) |
| `cover_manifest.json` | Muqova va sahna rasmlari roʻyxati ([ahnboat lab tasvir muqova holati](https://adminmrobo.github.io/ahnboat_lab_cover_status/) oʻqiydi) |

## Rasm
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## 2-qism — AbaBotning orzusi va bitta muhr (yaratish)

**Sahifani ochish:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

1-qism "RSI nima va qayerga yetdi" (tushunish) boʻlsa, 2-qism — **"AI agentimga takomillashtirish halqasini qanday ulayman" (yaratish)**. Model oʻzgarmaydi; bitta qoida faylini fikr-mulohaza → kichik tuzatish → inson tasdigʻi → toʻgʻri namunalar orqali yangilaymiz, shunda keyingi ishga tushirish yaxshiroq boʻladi. Bu hikoya — laboratoriyani egallashga intilayotgan AbaBotni laboratoriya oila aʼzolari toʻgʻrilashi haqida. LLM va AI bilan birinchi marta tanishayotganlar uchun yozilgan.

| Bosqich | savol | Bevosita boshqariladigan narsa |
|---|---|---|
| ① Ishlash qoidalari bitta varaqda | Qoida koʻp boʻlsa yaxshimi | Qoida fayli sinov maydoni |
| ② Noroziliklar ish joyida yigʻiladi | Fikr-mulohazalar qayerdan yigʻilsin | Fikr-mulohaza voronkasi |
| ③ Bir vaqtda bittasini tuzatamiz | Bir martada nechta tuzatish maqbul | Tuzatish hajmini solishtirish |
| ④ Inson muhr bosadi | Qabul qilishni kim hal qiladi | Tasdiq oynasi · AI hukm burchagi (5 ta tuzatish taklifi) |
| ⑤ Javob namunasi bilan tekshirish | bu haftadagi tuzatish yordam berdimi | Toʻgʻri namunalar toʻplamining hajmi |
| Bellashuv · amaliy mashqlar maydoni | Avtomatik qoʻllash va inson tasdigʻi, muammo tasniflash agenti 4 hafta ishlatilgan holda | Bellashuv, 3 ta vazifa |

Besh bosqichli skelet Rakesh Gohelning amaliy infografikasi «How to Build Self-Improving Agents» (2026) dan olingan; samara va xavf haqidagi dalillar esa 1-qism adabiyoti (GUARD, 801, Shumailov va boshq., Chen va boshq., Conitzer) bilan tayanadi. Barcha raqamlar tushuntirish modelining misol qiymatlari.

| Yoʻl | Mazmun |
|---|---|
| `part2/index.html` | 2-qism izohli sahifa (yagona fayl) |
| `kg/part2/` | 2-qism bilimlar indeksi va ontologiya manbasi, tekshiruv hisoboti |
| `docs/part2/` | Genspark soʻrovnomasi (muqova va 13 ta komiks kadri), 2-qism malumot rasmlari, persona auditi hisoboti |

---

Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlari (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot, stajyor Sia va Moa, Sir ismli oila aʼzosi) mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Bu sahifa taʼlim uchun izoh boʻlib, investitsiya qarori yoki siyosiy tavsiya emas.

---

<a id="ru"></a>

# Стареющий ли ИИ сам себя улучшает? — Обзор основ рекурсивного самоулучшения (RSI)

Вместе с жителями лаборатории (Доктор · ассистент Хару · исследователь-дрозофила · АбаБот) — страница-разбор для тех, кто впервые знакомится с **рекурсивным самоулучшением (Recursive Self-Improvement, RSI)**. Опирается на 10 источников и читается через 6 интерактивных панелей и 4 комикса.

**Открыть страницу:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html

## Язык

Эта серия доступна на корейском оригинале и на 6 языках перевода.

- Как выбрать: в верхнем меню выберите язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется перевод. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Что освещает эта страница

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Исправленный я снова исправляет себя | Что такое цикл самоулучшения | Симулятор цикла — измеренный и истинный балл |
| ② Исправлять только когда уверен или пробовать и выбирать | Что меняется, если выбирать по эксперименту, а не по доказательству | Исследование ландшафта качества — подъём по линии и хранилище |
| ③ Внутренняя модель, рабочий регламент, организация | Что именно ИИ может менять | Карта исследований RSI |
| ④ Кто ставит оценку | Что происходит, если сигнал проверки слаб | Лаборатория коллапса модели |
| ⑤ Как исправлять, не сломав | Если отдельно считать приобретённое и потерянное | Зал проверки правок |
| Поединок · игра с кнопкой · угол ИИ-суждений | Справится ли модель с собственными данными, если все нажмут, верна ли сводка ИИ | Поединок, таблица выгод и 5 карточек-сводок |

Итог: успехи самоулучшения до сих пор возникали **там, где сигналы проверки сильны**; в крупных случаях решения за людьми; риски RSI пока не поняты.

## Источники, использованные для разбора
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Зелikман и соавт. (2022), STaR — NeurIPS 2022
4. Chen и соавт. (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (препринт)
5. Zhang и соавт. (2025), Darwin Gödel Machine — ICLR 2026
6. Шумайлов и соавт. (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan и соавт. (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (препринт)
9. Zhang и соавт. (2026), GUARD — arXiv:2611.23476 (препринт)
10. Конитцер (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (препринт)

Графики и числа в панелях — значения модели для пояснения (фиксированное зерно). Только значения, помеченные как «числа статьи», совпадают с оригиналом.

## Состав репозитория

| Путь | Содержание |
|---|---|
| `index.html` | Страница-разбор (один файл, внешний запрос только для шрифта) |
| `kg/` | Исходные данные указателя знаний и онтологии (`kg.json`, `refs.json`, `meta.json`, отчёт проверки) |
| `docs/` | Описание обложки, спецификация изображений, запрос для Genspark (пиксель-арт 16 бит) |
| `cover_manifest.json` | Список обложек и сцен ([статус обложек ahnboat lab](https://adminmrobo.github.io/ahnboat_lab_cover_status/) читается отсюда) |

## Рисунок
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Часть 2 — Амбиции АбаБота и одна печать (делаем)

**Страница:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Если в части 1 речь шла о том, «что такое RSI и how far it has come» (понимание), то в части 2 — «как встроить цикл самосовершенствования в своего AI-агента» (создание). Модель не меняем: один файл правил исправляется по схеме обратная связь → небольшая правка → одобрение человеком → эталонные примеры, и следующий запуск становится лучше. Читаем это как историю о том, как сотрудники лаборатории не дают АбаБоту, который хочет забрать лабораторию, взять верх. Написано для тех, кто впервые сталкивается с LLM и AI.

| Этап | вопрос | Что можно потрогать |
|---|---|---|
| ① Правила работы — в один файл | Чем больше правил, тем лучше? | Полигон для файла правил |
| ② Жалобы — прямо на рабочем месте | Где собирать обратную связь? | Воронка обратной связи |
| ③ Меняем только одно за раз | Сколько правок за раз — оптимально? | Сравнение размера правок |
| ④ Человек ставит печать | Кто решает, что принять? | Окно одобрения · Угол мнения ИИ (5 предложений правок) |
| ⑤ Измеряем эталонными примерами | Помогла ли правка в этой неделе? | Размер набора эталонных примеров |
| Бой · Тренировочная площадка | Автоприменение против одобрения человеком: 4 недели работы агента по классификации задач | Бой, 3 миссии |

Каркас из пяти шагов взят из практического инфографика Rakesh Gohel «How to Build Self-Improving Agents» (2026), а утверждения об эффекте и рисках подкреплены только литературой части 1 (GUARD, 801, Shumailov и др., Chen и др., Conitzer). Все числа — примерные значения учебной модели.

| Путь | Содержание |
|---|---|
| `part2/index.html` | Страница-пояснение к части 2 (один файл) |
| `kg/part2/` | Исходник индекса знаний и онтологии части 2, отчёт проверки |
| `docs/part2/` | Запрос для Genspark (обложка, комикс из 13 кадров), справочные рисунки части 2, отчёт аудита персонажей |

---

Written by Ahn Sangsun (CEO of M-Robo Co., Ltd.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёрки Сия и Моа, сотрудник «Секрет») принадлежат Ahn Sangsun и не могут использоваться без разрешения. Эта страница — учебное пояснение, а не инвестиционная рекомендация или политическая рекомендация.

---

<a id="vi"></a>

# Các hệ AI tự cải thiện đã đi đến đâu? — Tổng quan cơ bản về tự cải thiện đệ quy (RSI)

Trang giải thích này được viết cho người lần đầu tiếp cận **tự cải thiện đệ quy (Recursive Self-Improvement, RSI)** cùng các thành viên phòng thí nghiệm (Tiến sĩ · trợ lý Haru · Nhà nghiên cứu Ruồi giấm · AbaBot). Lấy 10 tài liệu làm nguồn, đọc qua 6 bảng điều khiển có thể thao tác và truyện tranh 4 khung.

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu tượng 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở nguyên như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem trực tiếp |
|---|---|---|
| 한국어 | `index.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.html) |
| English | `index.en.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.en.html) |
| 中文 | `index.zh.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.uz.html) |
| Русский | `index.ru.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem trực tiếp](https://adminmrobo.github.io/Recursive-Self-Improvement/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung trang này

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Chính mình đã sửa lại sửa tiếp mình | Vòng tự cải thiện là gì | Mô phỏng vòng lặp — điểm đo và điểm thật |
| ② Chỉ sửa khi chắc chắn, hay thử rồi chọn | Chọn bằng thí nghiệm thay vì chứng minh thì khác gì | Thăm dò địa hình hiệu năng — leo từng bước và kho lưu trữ |
| ③ Trong đầu, sổ tay công việc và tổ chức | AI sửa cái gì | Bản đồ nghiên cứu RSI |
| ④ Ai là người chấm điểm | Khi tín hiệu xác nhận yếu thì chuyện gì xảy ra | Phòng thí nghiệm sụp đổ mô hình |
| ⑤ Để không sửa xong lại làm hỏng | Nếu đếm riêng cái được và cái mất | Phòng thẩm định sửa đổi |
| Đối đầu · Trò chơi nút bấm · Góc phán đoán AI | Tự sinh dữ liệu có chịu được không, nếu mọi người cùng bấm, tóm tắt của AI có đúng không | Đối đầu, bảng lợi ích, 5 thẻ tóm tắt |

Tóm tắt một dòng: thành tựu tự cải thiện cho đến nay chỉ đến **từ nơi tín hiệu xác nhận mạnh**; với các trường hợp quy mô lớn, con người vẫn nắm bước phê duyệt; và rủi ro của RSI vẫn chưa được hiểu.

## Tài liệu dùng làm nguồn
1. Good (1965), Speculations Concerning the First Ultraintelligent Machine
2. Schmidhuber (2003), Gödel Machines — arXiv:cs/0309048
3. Zelikman và cộng sự (2022), STaR — NeurIPS 2022
4. Chen và cộng sự (2026), Recursive Self-Improvement in AI — arXiv:2607.07663 (tiền ấn phẩm)
5. Zhang và cộng sự (2025), Darwin Gödel Machine — ICLR 2026
6. Shumailov và cộng sự (2024), AI models collapse when trained on recursively generated data — *Nature* 631
7. Yuan và cộng sự (2024), Self-Rewarding Language Models — ICML 2024
8. SII & Xinxu AI (2026), No Second Run — arXiv:2611.10719 (tiền ấn phẩm)
9. Zhang và cộng sự (2026), GUARD — arXiv:2611.23476 (tiền ấn phẩm)
10. Conitzer (2026), Is Recursive Self-Improvement Safe? — arXiv:2611.10261 (tiền ấn phẩm)

Đồ thị và số liệu trên bảng điều khiển đều là giá trị của mô hình minh họa (hạt giống cố định). Chỉ những giá trị ghi "số liệu bài báo" là nguyên văn từ bài báo.

## Cấu trúc kho lưu trữ

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giải thích (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `kg/` | Bản gốc chỉ mục tri thức và ontology (`kg.json`, `refs.json`, `meta.json`, báo cáo kiểm tra) |
| `docs/` | Chỉ dẫn ảnh bìa, bản đặc tả hình, yêu cầu Genspark (pixel art 16-bit) |
| `cover_manifest.json` | Danh sách ảnh bìa và ảnh cảnh (được [ahnboat lab trạng thái ảnh bìa](https://adminmrobo.github.io/ahnboat_lab_cover_status/) đọc) |

## Hình
표지는 16비트 픽셀아트 그림(`img/cover_rsi.webp`, 공유 미리보기 `img/og_rsi.jpg`)을 씁니다. 4컷 만화는 지금 캐릭터 팩 표정 그림으로 만들었고, 픽셀아트 만화 16컷은 `docs/GENSPARK_요청서_RSI.md`로 제작 중입니다.


## Phần 2 — Tham vọng của AbaBot và một con dấu (Thực hành)

**Xem trang:** https://adminmrobo.github.io/Recursive-Self-Improvement/part2/

Nếu Phần 1 là "RSI là gì và đã đi đến đâu" (hiểu), thì Phần 2 là **"làm sao gắn vòng cải thiện vào tác tử AI của mình" (thực hành)**. Giữ nguyên mô hình, chỉ sửa một tệp quy tắc qua chuỗi phản hồi → sửa nhỏ → con người phê duyệt → ví dụ đáp án đúng để lần chạy sau tốt hơn. Bạn sẽ đọc câu chuyện các thành viên phòng nghiên cứu chỉnh lại tham vọng chiếm phòng nghiên cứu của AbaBot. Viết cho những ai lần đầu làm quen với LLM và AI.

| Bước | Hỏi | Thứ có thể thao tác trực tiếp |
|---|---|---|
| ① Gom quy tắc làm việc vào một tờ | Quy tắc càng nhiều càng tốt chăng | Bàn thí nghiệm tệp quy tắc |
| ② Lời phàn nàn nằm ở nơi làm việc | Nên thu phản hồi ở đâu | Phễu phản hồi |
| ③ Mỗi lần chỉ sửa một thứ | Mỗi lần nên sửa bao nhiêu mục | So sánh kích thước bản sửa |
| ④ Con người đóng dấu | Ai quyết định nhận bản sửa nào | Quầy phê duyệt · Góc phán đoán của AI (5 đề xuất sửa) |
| ⑤ Đo bằng ví dụ đáp án | Sửa tuần này có giúp ích không | Kích thước bộ ví dụ đáp án đúng |
| Đối đầu · Sân luyện thực chiến | Tự động áp dụng vs con người phê duyệt, vận hành tác tử phân loại issue trong 4 tuần | Đối đầu, 3 nhiệm vụ |

Khung năm bước lấy từ infographic thực tế 「How to Build Self-Improving Agents」(2026) của Rakesh Gohel, còn các khẳng định về hiệu quả và rủi ro chỉ dựa trên tài liệu ở Phần 1 (GUARD, 801, Shumailov và cộng sự, Chen và cộng sự, Conitzer). Mọi con số đều là giá trị ví dụ của mô hình minh họa.

| Đường dẫn | Nội dung |
|---|---|
| `part2/index.html` | Trang giải thích Phần 2 (một tệp duy nhất) |
| `kg/part2/` | Chỉ mục tri thức·bản gốc bản thể học và báo cáo kiểm tra của Phần 2 |
| `docs/part2/` | Yêu cầu Genspark (13 trang ảnh bìa·truyện tranh), hình tham khảo Phần 2, báo cáo kiểm tra nhân vật |

---

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Bản quyền tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot, Thực tập sinh Sia·Moa, các thành viên Bí mật) thuộc về Ahn Sangsun, không được sử dụng khi chưa được phép. Trang này là phần giải thích phục vụ giáo dục, không phải lời khuyên đầu tư hay khuyến nghị chính sách.
