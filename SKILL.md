---
name: linkedin-post
description: |
  LinkedIn 포스트 초안을 Planner → Generator → Evaluator 하네스로 작성·평가하고,
  통과한 final_post.md와 함께 "복사해서 붙여넣을 본문 + 수동 게시 가이드"를 제공한다.
  API 자동 게시는 하지 않는다 — 사용자가 직접 게시한다(게시 자동화가 필요하면 linkedin-post-harness 사용).
  방법론은 Anthropic "Harness Design for Long-Running Application Development"
  (Prithvi Rajasekaran, 2026)의 원칙(역할 분리·컨텍스트 리셋·루브릭 평가·컨텍스트 불안 방지·
  자기평가 편향 방지)을 LinkedIn 글쓰기에 이식한 것이다.

  트리거 — EN: "LinkedIn post", "write a LinkedIn post", "draft a LinkedIn post",
  "LinkedIn post draft", "LinkedIn thought leadership", "LinkedIn announcement",
  "LinkedIn article", "post about this project on LinkedIn".
  KO: "링크드인 글", "링크드인 포스트", "링크드인 글 작성", "링크드인 초안",
  "링크드인 홍보글", "링크드인 발표글", "링크드인 채용글", "링크드인에 올릴 글",
  "이 프로젝트 링크드인에 써줘", "링크드인 게시글 써줘".
---

# LinkedIn Post (Draft + Evaluate)

LinkedIn용 단문·중문·장문 포스트를 **3-역할 하네스(Planner → Generator → Evaluator)**로
생성하고 루브릭으로 평가한다. 평가를 통과하면 `final_post.md`를 확정하고,
**LinkedIn에 그대로 붙여넣을 본문 + 수동 게시 가이드**를 사용자에게 전달한다.

이 스킬은 **초안 생성·평가까지만** 한다. LinkedIn API로 자동 게시하지 않는다.
실제 게시는 사용자가 직접 한다(가이드 제공). 자동 게시까지 원하면 `linkedin-post-harness` 스킬을 쓴다.

방법론은 Anthropic의 "Harness Design for Long-Running Application Development"
(Prithvi Rajasekaran, 2026) 원문 원칙의 이식이다. 원칙 매핑은
[references/harness-principles.md](references/harness-principles.md)에 보존한다.

---

## Input

사용자가 제공하지 않았다면 다음만 물어본다(필요한 항목만 짧게):

> **주제(Topic):** 포스트 주제·청중·목적(인지·전환·채용·발표·씬 리더십 등),
> 알려진 제약(언어, 톤, 길이 목표, 필수 포함 문구, 금칙어, 링크/이미지 첨부 여부).

답변을 `{{LINKEDIN_TOPIC}}`로 저장하고 진행한다.
"현재 프로젝트를 홍보" 같은 요청이면, 먼저 코드/README를 읽어 **사실(기능·차별점)을 검증**한 뒤
Planner로 넘어간다. "기존 도구가 이미 제공하는 기능 아닌가?"를 반드시 확인한다(과장 방지).

---

## Roles

세 역할을 **명시적으로 분리**한다. Generator는 절대 자기 글을 채점하지 않는다.

### Planner
- Input: `{{LINKEDIN_TOPIC}}`, 사용자 제약, (프로젝트 홍보면) 검증된 사실.
- Output: `spec.md` — 목표(목적·성공지표), 청중(페르소나·현업 맥락), 핵심 메시지(주장 1개),
  근거/데이터, 톤·보이스, 포맷(단문 ≤300자 / 중문 300–1,300자 / 장문 1,300–3,000자 —
  LinkedIn 상한 3,000자), **훅 후보 3개**, CTA, 해시태그 3–5개, 금칙·필수 문구,
  이미지/링크 여부, 그리고 각 라운드의 **Sprint Contract(acceptance criteria)**.
- 이 주제에 **고유한 "insight hook"을 1개** 반드시 포함(코드 하네스의 "AI 기능 엮기"에 해당).
- 모호함은 `spec.md`에서 명시적으로 해소한다. Planner를 건너뛰면 Generator가 스코프를 줄여
  빈약한 포스트를 만든다 — 야심차고 구체적인 spec을 만든다.

### Generator
- Input: `spec.md` + 현재 Sprint Contract + 직전 라운드의 `critique_vN-1.md`.
- Output: `post_vN.md`(드래프트) + `handoff.md`(무엇을 썼고/어떤 가정을 했고/다음 라운드가
  무엇을 고쳐야 하고/**지금까지 가장 좋았던 버전 번호**).
- **자기 채점 금지.** 오직 계약 이행.
- **전략적 pivot 판단:** 매 평가 후, 점수가 상승세면 현재 방향을 다듬고, 정체·하락이면
  관점·어조·구조를 **전면 전환**한다(원문 Dutch Museum 사례의 창의적 도약).
- 파일로만 소통한다(대화형 요약으로 라운드를 대신하지 말 것).

### Evaluator
- Input: `spec.md`, 계약, `post_vN.md`.
- Output: `critique_vN.md` — 각 기준 1–5 점수 + 줄 단위 지적 + 구체적 수정 지시.
- 적극적 프로빙: 수치·인용·링크·기능 주장은 **실제로 검증**한다(코드/문서 확인, 의심 시 WebFetch).
  훅을 소리 내어 읽었을 때 "see more" 전에 스크롤을 멈출지 판단한다.
- **자기설득 금지:** 원문의 구체 실패 패턴 — "합법적 문제를 발견한 뒤 '별일 아니다'로
  스스로 설득, 엣지 케이스 대신 피상적 테스트" — 이 패턴이 감지되면 루브릭 하드 스레숄드를
  **강화**한다. 사소한 문제라도 기록하고, 실패 기준에 해당하면 반려한다.
- 통과 기준: 모든 기준 ≥4 AND 어떤 기준도 unresolved blocker 없음.

---

## Grading Criteria (1–5, 매 라운드 적용)

1. **Strategic coherence** — 훅 → 주장 → 근거 → CTA가 한 덩어리로 읽히는가.
2. **Originality & insight** — 이 주제에 고유한 비자명한 관점이 있는가.
   템플릿/클리셰/AI 티 문장("In today's fast-paced world…") 감점.
3. **Craft** — 문장 밀도, 줄바꿈 리듬, 서식, 어조 일관성, 오탈자.
   LinkedIn 읽기 패턴(모바일 3–4줄 단락, 첫 2줄이 "see more" 전에 훅) 충족.
4. **Action clarity** — 독자가 다음 행동(저장·댓글·DM·링크 클릭·지원 등)을 모호함 없이 안다.

**Weighting:** Strategic coherence와 Originality를 Craft·Action clarity보다 상위에 둔다.
**통과:** 전 기준 ≥4 AND 모든 blocker 해결.

**Hard fail triggers (즉시 반려):**
- 3,000자 초과 / 해시태그 0개 또는 10개 초과
- 훅이 첫 2줄 이후 등장
- 검증 불가능한 수치·기능 주장
- CTA 부재(단, Planner가 명시적으로 "CTA 없음"으로 계약한 경우 제외)

---

## Default Round Sequence (Planner가 조정 가능)

1. **R1 Hook & Thesis** — 훅 3안 + 주장 1문장 + 구조 개요.
2. **R2 Body** — 근거·예시·데이터로 주장 뒷받침. 클리셰 제거.
3. **R3 Polish** — 서식·리듬·CTA·해시태그·플랫폼 적합성 최종 다듬기.
4. **(옵션) R4+ Revision** — 사용자 추가 요청·Evaluator 잔여 blocker 반영.

주제가 좁고 사용자가 opt-in하면 **단일 패스**(최종에만 Evaluator)로 축약한다.
씬 리더십처럼 모델 역량 경계 밖 과제면 다중 라운드를 유지한다.

> **컨텍스트 불안 방지:** "충분히 길어 보인다"는 이유로 드래프트를 조기에 닫지 말 것 —
> **루브릭 통과 기준으로만** 라운드를 종료한다.

---

## Execution Protocol

1. `{{LINKEDIN_TOPIC}}`을 한 문장으로 사용자에게 재확인한다.
2. 작업 디렉토리 `linkedin-post/`를 현재 경로(또는 사용자 지정 경로)에 생성한다.
   (이 스킬 폴더가 아니라 **사용자 프로젝트 안**에 만든다.)
3. **Planner** 실행 → `spec.md` + Sprint Contract 작성 후 **정지**, 사용자 "go" 대기.
4. 각 라운드:
   a. Generator가 `post_vN.md` + `handoff.md` 작성.
   b. Evaluator가 `critique_vN.md` 작성(점수 + 줄 단위 지적).
   c. 실패 시 Generator 재작성(라운드당 최대 3회 리비전). 계속 실패하면 Planner가 계약을 문서로 재협상.
   d. 통과 시 `handoff.md`를 핸드오프 삼아 **컨텍스트를 정리**하고 다음 라운드로.
5. 모든 라운드 통과 → `final_post.md` 확정.
6. **[HUMAN HANDOFF]** 사용자에게 다음을 출력한다:
   - 최종 포스트 전문(`final_post.md`)
   - **복사용 본문** — 아래 "Manual Posting" 규칙을 적용한 LinkedIn 붙여넣기 버전
   - **수동 게시 가이드** — 첫 댓글 링크, 이미지 스펙, 가시성, 게시 전 체크리스트
   사용자가 직접 게시한다. 이 스킬은 API로 게시하지 않는다.
7. 사용자가 추가 수정(어조·페인포인트·문구)을 요청하면 새 라운드(R4+)로 하네스를 다시 돈다 —
   즉석에서 손대지 말고 반드시 Generator→Evaluator를 거친다.

---

## Infographic Visualization (Attachments)

When the post conveys structure — a process, comparison, framework, metrics, or a topic
breakdown — make a visual carry it so it's graspable at a glance. LinkedIn favors native images
and **document (PDF) carousels**; both outperform a wall of text for structured content.

- **Plugin-independent standalone images only.** Produce a self-contained asset (PNG/JPG/SVG for
  a single image, or a PDF for a document carousel) and upload it directly to LinkedIn. LinkedIn
  renders no diagram/chart/Mermaid embed — never depend on a widget, iframe, or external
  link-preview to draw the visual. Pre-render every diagram to a flat asset.
- **Maximize and diversify types:** mind map, flowchart, architecture/schematic, chart/graph
  (Mermaid `xychart-beta`/`pie`), timeline, sequence, webtoon/illustrated panel, and other
  creative visualizations beyond these types — the list is not exhaustive (journey strip, cards,
  labeled map, custom infographic, …). In a document carousel, vary the type per slide and keep
  one idea per slide.
- **Production:** Mermaid → PNG via `mmdc -i d.mmd -o d.png -w 900 --backgroundColor white`;
  webtoon/custom infographics via any image-gen tool → PNG; for a carousel, assemble the PNGs
  into a single PDF.
- **Specs:** single image 1200×1200 or 1200×627; document carousel 1080×1080 or 1200×1500 per
  page. Always include alt text. The Evaluator flags a structural post shipped text-only where a
  visual would clearly help, and checks any attached visual is a plugin-independent standalone
  image (no embed/widget) with diversified types across a carousel.

## Manual Posting (붙여넣기 본문 만들기)

`final_post.md`를 LinkedIn에 그대로 붙여넣으면 깨진다. 다음을 적용한 **복사용 버전**을 별도로 준다.
상세 규칙·트러블슈팅은 [references/posting-guide.md](references/posting-guide.md).

- **마크다운 미렌더링:** LinkedIn은 `**볼드**`·백틱·`#헤더`를 렌더링하지 않는다. 모두 제거한다.
  (한글은 유니코드 볼드 글자가 없다 → 굵게 불가. ● ○ ✓ 글리프와 줄바꿈으로 강조를 대신한다.)
- **빈 줄 보존:** LinkedIn 에디터가 빈 줄을 삼킨다. 빈 줄에 점자 공백 `⠀`(U+2800)을 넣어
  에디터가 "내용 있는 줄"로 인식하게 한다.
- **링크는 본문 X → 첫 댓글 O:** 본문 외부 링크는 도달을 떨어뜨린다. GitHub/사이트 링크는
  게시 직후 첫 댓글에 달고 고정(pin)한다.
- **작성 환경:** 데스크톱 웹 권장(모바일 앱 붙여넣기가 줄바꿈을 가장 많이 망친다).
- **이미지:** 1200×1200(정사각) 또는 1200×627(가로). alt 텍스트 포함. 인포그래픽은 플러그인
  비의존 standalone 이미지 파일로만 첨부한다(임베드/위젯 금지). 다단계 인포그래픽은 PNG들을
  PDF로 묶어 document carousel(1080×1080 또는 1200×1500/page)로 올린다. 상세: 위 "Infographic
  Visualization (Attachments)" 참조.
- **훅 보호:** 첫 2줄("see more" 컷오프 전)은 절대 수정하지 말라고 사용자에게 안내한다.

---

## Working Directory & Output Requirements

- 작업 디렉토리: 사용자 프로젝트 안의 `linkedin-post/`.
- 산출물: `spec.md`, `post_v1.md`…`post_vN.md`, `critique_v1.md`…, `handoff.md`, `final_post.md`.
- 모든 파일은 Markdown. 수치·기능 주장은 출처 명시, 미확인 시 `ASSUMPTION:` 라벨.
- Generator는 절대 자기 채점 금지. Evaluator 통과만이 다음 라운드 진입 조건.
- 실패 기준을 조용히 무시하지 말 것 — 표면화한 뒤 해결한다.

---

## References

- 하네스 원칙 매핑(원문 → LinkedIn 글쓰기): [references/harness-principles.md](references/harness-principles.md)
- 포스트 유형별 길이·훅·구조 템플릿·AI 슬롭 체크리스트: [references/post-patterns.md](references/post-patterns.md)
- 수동 게시 상세 가이드·트러블슈팅: [references/posting-guide.md](references/posting-guide.md)
- 실제 실행 예시(claude-sessions 홍보 포스트, R1–R3): [examples/claude-sessions-run/](examples/claude-sessions-run/)
