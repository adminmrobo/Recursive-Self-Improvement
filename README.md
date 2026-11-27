# 스스로 고치는 AI는 어디까지 왔나 — 재귀적 자기개선(RSI) 기초 정리

연구실 식구(박사 · 조수 하루 · 초파리 연구원 · 주판봇)와 함께 **재귀적 자기개선(Recursive Self-Improvement, RSI)**을 처음 접하는 분을 위해 정리한 해설 페이지입니다. 문헌 10편을 자료로 삼아, 움직이는 대시보드 6개와 4컷 만화로 읽습니다.

**페이지 보기:** https://adminmrobo.github.io/Recursive-Self-Improvement/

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
