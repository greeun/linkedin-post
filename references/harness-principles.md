# Harness Principles → LinkedIn 글쓰기 매핑

원문: **"Harness Design for Long-Running Application Development"**
(Prithvi Rajasekaran, Anthropic, 2026). 코드 하네스의 개념을 LinkedIn 글쓰기 도메인에 이식한다.
이 표는 SKILL.md의 역할·루브릭·프로토콜이 "왜 그렇게 설계됐는지"의 근거다.

| 원문 개념 | LinkedIn 포스트 하네스 매핑 |
|---|---|
| GAN식 generator/evaluator 분리 | Draft-writer와 비평가 역할을 명시적으로 분리. 한 에이전트가 쓰고 채점하면 자기칭찬 편향이 생긴다. |
| 주관적 판단의 채점화 | "이 글이 좋은가?"를 4개 채점 기준(coherence/originality/craft/action)으로 변환. |
| Context anxiety (조기 종결 편향) | "충분히 길어 보인다"는 이유로 드래프트를 조기에 닫지 말 것 — 루브릭 통과로만 종료. |
| Context reset + 구조화 핸드오프 | 각 라운드 말미에 `handoff.md` 작성. 다음 라운드는 그 파일을 기준으로 시작. |
| Compaction과의 구분 | 조용한 요약으로 라운드를 대신하지 말 것 — 반드시 명시적 handoff 파일. |
| Sprint contract negotiation | Planner가 각 라운드의 "완성(done)" 기준(acceptance criteria)을 드래프트 전에 문서화. |
| Design quality | Strategic coherence — 훅·주장·근거·CTA가 한 덩어리로 읽히는가. |
| Originality | Non-obvious insight — 템플릿·클리셰·AI 티 문장 배제. 이 주제 고유의 관점. |
| Craft | 문장 밀도·리듬·서식(줄바꿈·불릿)·어조 일관성·오탈자. |
| Functionality | Action clarity — 독자가 다음에 뭘 할지 즉시 안다. |
| 평가자 프로빙(원문 Playwright MCP) | Evaluator가 수치·인용·링크·기능 주장을 실제로 검증(코드/문서 확인, 의심 시 WebFetch). |
| 5–15 iteration | 1–5라운드 내 수렴을 목표. 단순 공지는 1라운드로 축약. |
| "simplest solution first" | 루브릭·라운드는 과제에 필요한 만큼만. 과한 스캐폴딩 금지. |
| "every component encodes an assumption" | 라운드 중 가정이 틀렸다고 판단되면 Planner가 계약을 문서로 재협상. |
| Evaluator tuning loop | 비평가가 관대하다고 판단되면 루브릭 하드 스레숄드를 강화. |
| 자기평가 편향 | Generator는 **절대** 자기 채점 금지 — 평가는 오직 Evaluator. |
| Generator 전략적 pivot | 매 평가 후: 점수 상승세면 다듬기, 정체·하락이면 관점·어조·구조를 **전면 전환**. |
| 비선형 반복 발견 | 중간 라운드가 최종보다 나을 수 있다 — `handoff.md`에 "가장 좋았던 버전"을 기록. |
| Evaluator 자기설득 패턴 | 원문: "합법적 문제를 발견한 뒤 '별일 아니다'로 스스로 설득, 엣지 케이스 대신 피상적 테스트." 감지 시 루브릭 강화. |
| Planner 없으면 under-scoping | Planner를 건너뛰면 Generator가 스코프를 줄여 빈약한 포스트를 만든다. 야심차고 구체적인 spec 필수. |
| Evaluator 유용성 = 태스크 경계 | 단순 공지(경계 안쪽)는 단일 패스로 축약. 씬 리더십(경계 바깥)은 다중 라운드 필수. |

## 원문 핵심 사실(보존)

- **영감:** GAN(Generative Adversarial Networks) — generator와 evaluator 멀티 에이전트.
- **실패 모드 1 (컨텍스트):** 윈도우가 차면 일관성 상실. context anxiety는 한계 근처에서 작업을 조기 종결.
  해법은 깨끗한 context reset + 구조화 핸드오프(compaction과 다름).
- **실패 모드 2 (자기평가):** 에이전트가 보통 품질도 자신 있게 칭찬. 작업/평가 에이전트 분리로 해결.
  독립 평가자를 회의적으로 튜닝하는 게 generator를 자기비판적으로 만드는 것보다 쉽다.
- **4 채점 기준(프론트엔드 원본):** design quality, originality, craft, functionality.
  design quality·originality에 가중치. 기준이 "AI slop"을 명시적으로 벌점.
- **Dutch Museum 사례:** 9라운드 다크 랜딩 → 10라운드에서 접근을 전면 폐기하고 3D 갤러리로 재구상.
  "단일 패스에서는 볼 수 없던 창의적 도약" — Generator 전략적 pivot의 근거.
- **V1 → V2 진화:** 모델 개선(Opus 4.6)으로 스프린트 분해 없이도 장시간 일관 실행 가능 →
  스프린트 구조 제거, Evaluator를 최종 단일 패스로. 단 **Planner·Evaluator는 각각 가치가 있어 유지.**
- **단순화 교훈:** 하네스를 한꺼번에 줄이면 성능 재현 불가. **한 번에 하나씩 제거**해야 load-bearing 부품 식별.
- **저자 결론:** 유용한 하네스 조합의 공간은 모델 개선에 따라 **축소되지 않고 이동**한다.
