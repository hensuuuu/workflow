---
name: pp
description: 기획 강제 개발 파이프라인 실행기 - phase에 따라 올바른 서브에이전트를 띄워 물리적으로 역할을 제한. 반려 2회 상한 + 유사 구현 조사 + 조건부 시각 검증 포함
level: 2
triggers:
  - pp
  - pipeline-run
  - next
---

# pp: 파이프라인 실행기

## 설계 의도

기획 단계 에이전트에게 **Write 툴을 주지 않는다.** 그래서 "코드 쓰지 마"라고 부탁하는 게 아니라
물리적으로 쓸 수 없다. 이것이 이 파이프라인의 유일한 존재 이유다.

`oh-my-claudecode`의 `architect` 는 정의 자체가 READ-ONLY 라 이 목적에 그대로 부합한다.

## Orca 전제

- **worktree 1개 = feature 1개.** state 파일은 그 worktree 안에 산다.
- Orca 는 모든 에이전트를 `--dangerously-skip-permissions` 로 띄운다. 권한 프롬프트로는
  아무것도 막을 수 없으므로, **툴 화이트리스트가 유일한 방어선**이다.
- Claude Code 전용이다. 같은 worktree 를 Codex 로 열면 이 파이프라인은 동작하지 않는다.

## 이 파이프라인을 쓰지 말아야 할 때

- **UI 탐색 작업** (레이아웃 잡기, 디자인 시안, 목업 비교) — 기획서로 확정되지 않는 영역이다.
  worktree만 따로 파서 자유롭게 반복하는 편이 빠르다.
  단, **확정된 시안을 구현으로 옮기는 것**은 이 파이프라인의 대상이다. 그때는 스크린샷
  대조를 처음부터 켠다 — 코드가 시안과 같아도 **엉뚱한 태그에 붙어 있으면** 화면은 다르다.
- 한 파일 수정으로 끝나는 작업 — 오버헤드가 이득보다 크다.

구조·상태관리·데이터 모델·API 처럼 **되돌리는 비용이 큰 작업**에만 쓴다.

## 동작 방식

1. `.pipeline/state*.json` 목록 스캔
2. 사용자가 feature 선택 (1개면 자동 선택)
3. phase에 따라 **서브에이전트** 실행 (물리적 역할 제한)
4. 서브에이전트가 state.json 업데이트 + 로그 기록까지 직접 수행
5. 다음 phase 안내 후 종료 (다음 pp는 사용자가 입력)

## 증거 규칙 — 이 파이프라인의 두 번째 존재 이유

첫 번째가 "기획 에이전트는 코드를 물리적으로 못 쓴다"라면, 두 번째는 이것이다.

**LLM 은 문서를 읽는 속도가 빠른데 자꾸 안 읽는다.** 답이 먼저 만들어지고, 그 뒤의 확인은
요식처럼 느껴져 건너뛴다. 그리고 **"확인했습니다" 는 위조 비용이 0** 이다.

그래서 이 파이프라인은 **확인 가능한 형태로만 지시한다.**

| 쓰지 말 것 | 대신 |
|---|---|
| "파일을 확인하라" | "그 명령을 실행하고 **출력을 그대로** 붙여라" |
| "누락이 없는지 확인하라" | "`git diff --name-only <직전커밋>` 을 **직접 재현**하라" |
| "레퍼런스와 대조하라" | "스크린샷을 찍고 **이미지를 열어** 확인하라" |
| "테스트가 실효적인지 보라" | "**그 테스트를 통과시키면서 버그를 남기는 구현**이 가능한지 따져라" |

차이는 하나다. 왼쪽은 "했다"고 말하면 끝나고, **오른쪽은 물건이 나와야 한다.**

## 모든 phase 는 사람이 읽을 요약을 남긴다

**읽는 사람은 개발 지식이 없다.** phase 가 끝날 때마다 무슨 일이 있었는지 알 수 있어야 한다.

모든 서브에이전트는 작업을 마치며 `state.last_summary_for_user` 를 채운다.
메인 스레드는 phase 완료 안내에 이걸 **그대로 출력한다.**

```
### 이번에 한 일
(한두 문장. 전문용어 없이. "무엇이 어떻게 됐다")

### 결과
(통과/반려/완료 등 판정과 그 이유 한 문장. 반려면 왜 퇴짜인지 쉬운 말로)

### 다음
(다음에 뭘 하는지 한 문장. 사람이 할 일이 있으면 그것부터)
```

규칙:

- **10줄을 넘기지 마라.** 자세한 건 로그 파일에 있다
- 전문용어를 꼭 써야 하면 괄호로 뜻을 붙여라 — `리팩터링(코드 정리)`
- 파일명·함수명을 나열하지 마라. "화면 3곳과 저장 로직을 고쳤다" 로 충분하다
- **나쁜 소식을 흐리지 마라.** 실패·반려·건너뜀은 그대로 쓴다
- `state.last_summary_for_user` 는 **매번 덮어쓴다.** 누적하지 않는다 (파일이 부푼다)

### 모든 phase 프롬프트에 넣을 네 줄

1. **주장에는 근거를 붙여라** — `파일:줄` 또는 명령 출력. 인용을 못 하면 안 읽은 것이다.
2. **앞 단계의 주장을 그대로 믿지 말고 직접 재현하라** — 요약이 아니라 같은 명령을 다시 돌린다.
3. **부분 읽기로 전체를 판정하지 마라** — `head -40` 만 보고 "나머지도 비슷할 것"은 금지.
4. **실패를 통과로 보고하지 마라** — 빌드·테스트 출력은 **그대로** 기록한다.

### 검사가 틀리는 유형 — 리뷰 단계가 적극적으로 찾을 것

테스트는 통과하는데 그 테스트가 결함을 못 보는 경우다.

- **분기 술어와 실제 데이터 의존의 불일치** — `A` 로 분기하는데 실제 의존은 `B`
- **나란히 표시되는 수의 모집단·단위 불일치** — 분자는 전체, 분모는 일부
- **테스트 제목이 약속한 것을 실제로 단언하지 않음** — 제목은 "내용이 같다", 단언은 `size > 0`
- **테스트가 현재 동작을 정답으로 고정** — 결함을 정답으로 박아두면 영원히 안 잡힌다
- **항상 참/거짓인 분기** — 타입상 발화 불가능한 assert
- **환경 의존으로 항상 통과** — TZ 미고정이라 UTC 에서는 늘 통과
- **CSS 는 맞는데 태그가 다름** — 대조는 CSS 텍스트가 아니라 **마크업 구조까지** 열어서 한다

### 값싼 확인을 비싼 게이트 뒤로 미루지 않는다

여는 데 5분이면 그냥 열어본다. 스크린샷 도구 설치를 미루다가 사람이 화면 결함을
대신 잡는 일이 반복된다. **직접 측정이 싸면 추론하지 말고 측정한다.**

## Phase → 에이전트 매핑

| Phase | 에이전트 | 툴 | 역할 |
|-------|---------|-----|------|
| `planning` / `planning-revision` | `oh-my-claudecode:architect` | READ-ONLY | 기획서 작성 |
| `review-b-plan` | `oh-my-claudecode:code-reviewer` | READ-ONLY | 기획 검토 |
| `review-c` | `oh-my-claudecode:architect` | READ-ONLY | 최종 GO/NO-GO |
| `reference-research` | `oh-my-claudecode:document-specialist` | READ-ONLY | **반려 2회 초과 시** 유사 구현 조사 |
| `implementation` / `implementation-revision` | `oh-my-claudecode:executor` | 전체 | 구현 + `/simplify` |
| `visual-check` | `oh-my-claudecode:verifier` | 전체 | **화면이 바뀌는 경우 한정** 실행 확인 + 사람 확인 요청 |
| `review-b-code` | `oh-my-claudecode:code-reviewer` | READ-ONLY | 코드 리뷰 |
| `deploy` | `oh-my-claudecode:executor` | 전체 | 커밋 + 배포 |
| `blocked` | — | — | 서브에이전트 띄우지 않음. 사용자에게 질문하고 대기 |

`architect` 와 `code-reviewer` 는 opus, `executor` 와 `verifier` 는 sonnet 으로 이미 정의돼 있다.
`model` 을 따로 지정하지 않는다.

## 반려 상한 — 같은 자리에서 두 번 넘게 돌지 않는다

실측: feature 5개에 기획 13회, 검토 24회, 반려율 54%. 상한이 없어서 A↔B 왕복이
파이프라인 시간의 절반을 먹었다. 그래서 **같은 단계 반려는 2회까지**다.

`revision_count.plan` 또는 `revision_count.code` 가 **2에 도달한 상태에서 또 반려되면**
재작업으로 돌려보내지 않고 `phase='reference-research'` 로 보낸다.

조사 단계가 참고할 만한 기존 구현을 찾으면 → 그걸 붙여서 재작업 1회 더 (카운터 0으로 리셋).
못 찾거나 판단이 갈리면 → `phase='blocked'`, **사용자에게 들고 온다.**

카운터는 해당 단계가 `approved` 되는 순간 0으로 리셋한다.

**조사도 1회까지다.** `reference-research` 가 카운터를 0으로 리셋하므로, 상한을 두지 않으면
`반려 2회 → 조사 → 리셋 → 반려 2회 → 조사 → ...` 로 영원히 돈다. 그래서 `research_count` 를
따로 세고, **이미 1 이상이면 조사를 건너뛰고 곧장 `phase='blocked'`** 로 간다.
같은 문제로 두 번째 막혔다는 건 조사로 풀 문제가 아니라 사람이 정할 문제라는 뜻이다.
`research_count` 는 `deploy` 가 끝날 때만 0으로 돌아간다.

## state.json 스키마

```json
{
  "project": "프로젝트명",
  "feature": "feature 전체 이름",
  "kind": "web" | "other",
  "phase": "planning",
  "revision_count": { "plan": 0, "code": 0 },
  "research_count": 0,
  "last_summary_for_user": "",
  "plan": {
    "summary": "", "architecture": "", "files_to_change": [], "risks": [],
    "visual_impact": true,
    "visual_checklist": [],
    "references": []
  },
  "review_b_plan": { "verdict": "", "feedback": "" },
  "review_c": { "verdict": "", "feedback": "" },
  "reference_research": { "found": false, "summary_for_user": "", "sources": [], "applied_to": "" },
  "implementation": { "summary": "", "files_changed": [] },
  "visual_check": { "verdict": "", "checked": [], "notes": "" },
  "review_b_code": { "verdict": "", "issues": [] },
  "blocked": { "question": "", "options": [] },
  "history": []
}
```

**`visual-check` 진입 조건**: `kind == 'web'` **이고** `plan.visual_impact == true` 일 때만.
둘 중 하나라도 아니면 `implementation` → `review-b-code` 로 직행한다.
화면이 안 바뀌는 변경(내부 로직, 타입, 빌드 설정, 서버 코드)까지 사람 눈 확인을 기다리다가
실측에서 18시간이 멈춰 있었다.

## state.json 은 작게 유지한다 — 매 phase 마다 통째로 읽힌다

실측: 한 프로젝트의 `state.json` 이 315KB 까지 부풀었고, 리뷰가 24번 도는 동안 매번 전부
읽혔다. 정리된 프로젝트는 같은 파일이 4KB — 80배 차이다.

**각 phase 완료 시, state.json 을 쓰기 직전에 반드시 수행한다:**

1. 덮어쓸 이전 판본이 있으면 (`plan`, `implementation`, 각 리뷰 섹션) 통째로 버리지 말고
   `.pipeline/archive/<phase>_<타임스탬프>.json` 으로 옮긴다. 판단 근거는 로그에 이미 남아 있다.
2. `history` 는 **최근 10건만** 남긴다. 넘치는 건 `.pipeline/archive/history.jsonl` 에 append.
3. state.json 에는 **다음 단계가 실제로 쓰는 것만** 남긴다. 긴 서술은 로그 파일이 담당한다.
   - **지난 라운드를 `feedback_round1`, `_v2` 같은 키로 쌓지 마라.** 실측에서 이게 한 파일의
     46KB 를 차지했다. 지난 라운드는 로그에 이미 있다. 최신 것만 덮어쓴다
   - **스키마에 없는 키를 즉흥적으로 만들지 마라.** 정말 필요하면 스키마 절에 먼저 추가한다
4. 쓰기 후 크기를 확인하고, **20KB 를 넘으면 로그에 경고를 남긴다.**

```bash
mkdir -p .pipeline/archive
TS=$(date +%Y%m%d-%H%M%S)
# 이전 판본 보관 (예시)
python3 - <<'PY'
import json,os,sys
p='.pipeline/state.json'; d=json.load(open(p))
h=d.get('history',[])
if len(h)>10:
    with open('.pipeline/archive/history.jsonl','a') as f:
        for e in h[:-10]: f.write(json.dumps(e,ensure_ascii=False)+'\n')
    d['history']=h[-10:]
json.dump(d,open(p,'w'),ensure_ascii=False,indent=2)
PY
SIZE=$(wc -c < .pipeline/state.json)
[ "$SIZE" -gt 20480 ] && echo "⚠️ state.json ${SIZE}B — 20KB 초과, 정리 필요"
```

## 로그 파일 규칙

서브에이전트가 각 phase 완료 시 직접 기록한다.

**경로**: `.pipeline/logs/NNN_YYYY-MM-DD_feature-slug.md`

**없으면 생성:**
```bash
mkdir -p .pipeline/logs
N=$(ls .pipeline/logs/*.md 2>/dev/null | wc -l)
NNN=$(printf "%03d" $((N + 1)))
LOG=".pipeline/logs/${NNN}_$(date +%Y-%m-%d)_<feature-slug>.md"
echo "# <feature 전체 이름>" > "$LOG"
```

**있으면 append:**
```bash
LOG=$(ls .pipeline/logs/*_<feature-slug>.md 2>/dev/null | head -1)
```

날짜는 반드시 `date` 명령으로 얻는다. 하드코딩 금지.

---

## 실행 순서

### 1단계: state 파일 선택

```bash
ls .pipeline/state*.json 2>/dev/null
```

목록 출력 후 사용자 선택. 1개면 자동 선택. 선택된 파일을 읽어 `phase` 확인.

읽은 state 에 `revision_count` 키가 없으면 (구버전 파일) `{"plan":0,"code":0}` 으로,
`research_count` 가 없으면 `0` 으로 채워 넣고 진행한다. `plan.visual_impact` 가 없으면 `kind=='web'` 일 때 `true`, 아니면 `false` 로 채운다.

`phase == 'blocked'` 이면 **서브에이전트를 띄우지 말고** 'blocked' 절의 처리를 따른다.

state 파일이 하나도 없으면 새 feature 로 보고, 사용자에게 feature 이름과 `kind`(web 여부)를
물어 `.pipeline/state.json` 을 `phase: "planning"` 으로 생성한 뒤 A단계로 진행한다.

### 2단계: phase별 서브에이전트 실행

#### planning / planning-revision → architect

```
Task(
  subagent_type="oh-my-claudecode:architect",
  prompt="
[파이프라인 A단계: 기획]
프로젝트: {project}
feature: {feature}
state 파일: {state_path}
로그 slug: {feature_slug}

B의 피드백(있는 경우): {review_b_plan.feedback}
C의 피드백(있는 경우): {review_c.feedback}
조사된 참고 구현(있는 경우): {reference_research.summary_for_user} / {reference_research.sources}

역할: 기획/계획 수립. 코드 작성 절대 금지.

수행할 작업:
1. 현재 코드베이스 파악 (Read/Bash 사용)
2. 구현 계획 수립:
   - 변경/신규 파일 목록과 각 파일의 책임
   - 의존성 방향 (단방향 유지)
   - 예상 리스크
   - **plan.visual_impact 판정**: 이 변경으로 사용자가 보는 화면이 실제로 달라지는가?
     달라지면 true 로 두고 plan.visual_checklist 에 '무엇을 눈으로 확인해야 하는지'를 적는다.
     내부 로직/타입/빌드 설정/서버 코드만 바뀌어 화면이 그대로면 false 로 두고 checklist 는 비운다.
     애매하면 true 로 둔다 — 놓치는 쪽이 더 비싸다
   - **plan.references**: 참고할 만한 기존 구현이 코드베이스 안이나 널리 알려진 방식에
     이미 있으면 1~3개만 적는다. 여기서 웹 검색까지 하지는 마라 — 그건 reference-research 단계다
3. reference_research.summary_for_user 가 채워져 있으면, 그 내용을 계획에 **실제로 반영**하고
   plan.summary 안에 '어디를 참고했고 무엇을 바꿨는지' 한 문단으로 남겨라
4. state.json 업데이트:
   phase='review-b-plan',
   plan.summary/architecture/files_to_change/risks/visual_impact/visual_checklist/references/updated_at 기록
5. 로그에 아래 섹션 append:
   ## A - 기획 (날짜 HH:MM)
   ### 계획
   {plan.summary}
   ### 변경 파일
   {plan.files_to_change}
   ### 리스크
   {plan.risks}
   ### 화면 변화
   visual_impact: true/false / 확인 항목: {plan.visual_checklist}
   ---
6. 완료 메시지 출력
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

#### review-b-plan → code-reviewer

```
Task(
  subagent_type="oh-my-claudecode:code-reviewer",
  prompt="
[파이프라인 B단계: 기획 검토]
state 파일: {state_path}
로그 slug: {feature_slug}

검토 대상: state.json의 plan 섹션. 코드 작성 금지.

필수 검토:
1. 응집성 — 각 파일이 하나의 책임만 가지는가? 700줄 초과 예상 파일 없는가?
2. 결합성 — 의존성이 단방향인가? 순환 참조 위험 없는가?
3. SRP — 각 모듈의 변경 이유가 하나인가?
4. 누락 — 빠진 파일이나 엣지케이스 없는가?
5. 웹앱이면 추가 — 컴포넌트가 상태·데이터페칭·스타일을 한 파일에 다 안고 있지 않은가?

판정 후:
1. state.json 업데이트:
   - 승인: phase='review-c', review_b_plan.verdict='approved', revision_count.plan=0
   - 반려이고 revision_count.plan < 2:
     phase='planning-revision', review_b_plan.verdict='needs-revision',
     revision_count.plan += 1, feedback 작성
   - **반려이고 revision_count.plan >= 2:**
     phase='reference-research', review_b_plan.verdict='needs-revision', feedback 작성.
     같은 자리에서 3번째 재작업을 시키지 마라 — 조사 단계로 넘긴다
   state.json 쓰기 전 'state.json 은 작게 유지한다' 절의 정리 절차를 수행할 것
2. 로그에 append:
   ## B - 기획 검토 (날짜 HH:MM)
   **반려 횟수**: {revision_count.plan}/2
   **verdict**: approved / needs-revision
   **피드백**: {review_b_plan.feedback 요약}
   ---
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

#### review-c → architect

```
Task(
  subagent_type="oh-my-claudecode:architect",
  prompt="
[파이프라인 C단계: 최종 GO/NO-GO]
state 파일: {state_path}
로그 slug: {feature_slug}

B가 승인한 기획을 최종 검토. 배포 관점에서 GO/NO-GO만 판정. 코드 작성 금지.

체크:
1. B의 응집성/결합성/SRP 기준 통과했나?
2. 구현 불가능한 계획 없나?
3. 배포 후 크래시 위험 없나?

판정 후:
1. state.json 업데이트:
   - GO: phase='implementation', review_c.verdict='approved'
   - NO-GO 이고 revision_count.plan < 2:
     phase='planning-revision', review_c.verdict='rejected',
     revision_count.plan += 1, feedback 작성
   - NO-GO 이고 revision_count.plan >= 2:
     phase='reference-research', review_c.verdict='rejected', feedback 작성
2. 로그에 append:
   ## C - 최종검수 (날짜 HH:MM)
   **verdict**: GO / NO-GO
   **피드백**: {review_c.feedback 요약}
   ---
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

#### reference-research → document-specialist  (반려 2회 초과 시에만)

같은 자리에서 세 번째 재작업을 시키는 대신, **남들은 이걸 어떻게 만들었는지 찾아본다.**
막힌 이유가 대개 '기준이 까다로워서'가 아니라 '이 문제의 통상적인 해법을 모르고 있어서'다.

이 단계의 산출물은 두 개다. 하나는 다음 단계가 쓸 참고 자료, 다른 하나는
**사용자(비개발자)가 읽고 판단할 수 있는 요약**이다.

**진입 전 확인 — 메인 스레드가 서브에이전트를 띄우기 전에 검사한다.**
`research_count >= 1` 이면 **조사를 띄우지 말고** `phase='blocked'` 로 바꾼 뒤,
`blocked.question` 에 "조사를 이미 한 번 했는데 또 막혔다"는 사실과 지금까지의 반려 사유를
정리해 사용자에게 묻는다. 같은 조사를 반복하면 무한 루프가 된다.

```
Task(
  subagent_type="oh-my-claudecode:document-specialist",
  prompt="
[파이프라인 R단계: 유사 구현 조사]
state 파일: {state_path}
로그 slug: {feature_slug}

이 기능은 검토에서 2회 반려됐다. 재작업을 반복하는 대신, 같은 문제를 남들이 어떻게
푸는지 조사한다. 코드 작성 금지. 계획 수정도 금지 — 조사와 요약만 한다.

막힌 지점:
- 만들려는 것: {feature} / {plan.summary}
- 반려 사유: {review_b_plan.feedback} 또는 {review_b_code.issues}

수행:
1. 먼저 **이 저장소 안**을 찾아라. 비슷한 문제를 이미 푼 코드가 있으면 그게 1순위다
   (같은 프로젝트의 관례를 따르는 게 항상 낫다). `파일:줄` 로 인용하라
2. 없으면 웹 검색. 널리 쓰이는 라이브러리 공식 문서 > 인기 오픈소스의 실제 코드 >
   블로그 순으로 신뢰한다. **출처 URL 없는 주장은 쓰지 마라**
3. 후보를 최대 3개로 좁히고, 각각에 대해 적어라:
   - 어떤 방식인가 (한 문장)
   - 우리 상황에 맞는가 / 안 맞으면 왜
   - 반려 사유를 실제로 해소하는가
4. **사용자용 요약을 작성하라 (reference_research.summary_for_user).**
   읽는 사람은 개발 지식이 없다. 아래 형식을 그대로 지켜라:

     ### 만들려는 것
     (한두 문장, 전문용어 없이)

     ### 지금 막힌 이유
     (한두 문장, 왜 두 번 퇴짜났는지 쉬운 말로)

     ### 참고할 만한 것
     1. **<이름>** — <무엇인지 한 문장>
        어디서: <URL 또는 파일:줄>
        왜 참고: <우리 문제의 무엇을 해결해주는지>
     2. ...

     ### 추천
     (셋 중 무엇을 왜 권하는지 두 문장)

   전문용어를 꼭 써야 하면 괄호로 뜻을 붙여라.
5. state.json 업데이트 (쓰기 전 정리 절차 수행):
   - 어느 쪽이든 research_count += 1 (이 단계는 feature 당 1회까지다)
   - 쓸 만한 참고를 찾았다: reference_research.found=true, summary_for_user/sources 기록,
     revision_count 를 해당 단계만 0 으로 리셋,
     phase = 직전이 review-b-plan 이면 'planning-revision', review-b-code 면 'implementation-revision',
     reference_research.applied_to 에 어느 쪽인지 기록
   - **못 찾았거나 후보들이 서로 상충해 판단이 필요하다: reference_research.found=false,
     phase='blocked', blocked.question 에 사용자에게 물을 것을 쓰고,
     blocked.options 에 선택지를 2~3개 적어라.** 추측으로 진행하지 마라
6. 로그에 append:
   ## R - 유사 구현 조사 (날짜 HH:MM)
   **결과**: found / not-found
   {reference_research.summary_for_user}
   ---
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

조사 완료 후 **메인 스레드가 `summary_for_user` 를 사용자에게 그대로 보여준다.**
`found=true` 여도 보여준다 — 사용자가 "그거 말고 저거"라고 할 기회를 준다.

#### blocked → 서브에이전트 없음

`phase == 'blocked'` 이면 **서브에이전트를 띄우지 않는다.** 메인 스레드가 직접
`blocked.question` 과 `blocked.options`, 그리고 직전 `reference_research.summary_for_user` 를
사용자에게 보여주고 답을 기다린다.

사용자 답을 받으면 state.json 의 해당 단계 피드백란에 답을 기록하고,
`revision_count` 를 0 으로 리셋한 뒤 `planning-revision` 또는 `implementation-revision` 으로
보낸다. 로그에 `## Q - 사용자 판단 (날짜 HH:MM)` 섹션으로 질문과 답을 남긴다.

#### implementation / implementation-revision → executor

```
Task(
  subagent_type="oh-my-claudecode:executor",
  prompt="
[파이프라인 D단계: 구현]
state 파일: {state_path}
로그 slug: {feature_slug}

plan.files_to_change에 명시된 파일만 수정. 계획에 없는 파일 수정 시 state에 기록.

수행:
1. 구현 (plan 기반)
2. /simplify 실행 (변경된 파일 대상). 미응답 lane 이 있으면 무한정 기다리지 말고 명시하고 진행
3. **빌드/테스트를 실행하고 출력을 그대로 기록.** 실패를 통과로 보고하지 마라
4. **[증거] `git diff --name-only <직전 커밋>` + `git ls-files --others --exclude-standard` 를
   계획의 파일 목록과 대조해 누락 0건을 확인하고 결과를 기록하라.**
   목록 밖 수정은 숨기지 말고 등재한다 — 등재가 없으면 다음 리뷰가 볼 수 없다
5. **kind == 'web' 이고 plan.visual_impact == true 이면 스크린샷을 찍고 이미지를 직접 열어
   확인하라.** 빈 화면만 찍지 말고 **데이터가 들어찬 상태**도 찍는다 — 금액 서식·강조 색·집계는
   값이 있어야 보인다. 레퍼런스가 있으면 같은 조건으로 함께 찍어 나란히 비교한다
6. **plan.visual_impact 재판정.** 계획은 화면이 안 바뀐다고 했는데 실제로는 바뀌었다면
   (또는 그 반대라면) 실제 변경 내용을 기준으로 고쳐 쓰고, 그 사실을 로그에 남겨라
7. state.json 업데이트 (쓰기 전 정리 절차 수행):
   - kind == 'web' 이고 plan.visual_impact == true 이면 phase='visual-check'
   - 아니면 phase='review-b-code' (사람 확인을 기다리지 않고 바로 코드 리뷰로 간다)
   implementation.summary/files_changed/updated_at 기록
8. 로그에 append:
   ## D - 구현 (날짜 HH:MM)
   **변경 파일**: {implementation.files_changed}
   **요약**: {implementation.summary}
   **시각 검증**: 진행 / 생략(사유)
   ---
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

#### visual-check → verifier  (`kind == 'web'` 이고 `plan.visual_impact == true` 일 때만)

코드 리뷰를 통과해도 화면이 깨져 있으면 의미가 없다. 이 단계는 **사람의 눈으로 한 번 보게
만드는 것**이 목적이며, 사람이 확인하기 전에는 절대 통과시키지 않는다.

```
Task(
  subagent_type="oh-my-claudecode:verifier",
  prompt="
[파이프라인 D2단계: 시각 검증]
state 파일: {state_path}
로그 slug: {feature_slug}

목적: 구현된 화면이 실제로 뜨는지 확인하고, 사람이 눈으로 확인할 수 있게 준비한다.

수행:
1. 빌드/타입체크 실행. 실패하면 즉시 phase='implementation-revision' 로 되돌리고 종료
2. 개발 서버 기동 (백그라운드). 기동 실패도 위와 동일 처리
3. 접속 URL 과 **확인해야 할 항목 목록**을 출력한다.
   `plan.visual_checklist` 를 기준으로, 비어 있으면 변경 파일에서 유추해 작성.
   목록은 비개발자가 그대로 따라 볼 수 있게 '어느 화면에서 무엇을 본다' 형태로 쓴다
4. 레퍼런스 이미지가 주어진 작업이면 `visual-verdict` 스킬로 비교 판정을 함께 낸다
5. **사용자에게 Orca 브라우저 탭에서 확인 후 결과를 알려달라고 요청하고 대기한다.**
   스스로 통과 판정을 내리지 않는다.
6. 사용자 응답 후 state.json 업데이트:
   - 이상 없음: phase='review-b-code', visual_check.verdict='ok'
   - 문제 있음: phase='implementation-revision', visual_check.verdict='ng', notes 에 내용 기록
7. 로그에 append:
   ## D2 - 시각 검증 (날짜 HH:MM)
   **verdict**: ok / ng
   **확인 항목**: {visual_check.checked}
   **비고**: {visual_check.notes}
   ---
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

#### review-b-code → code-reviewer

```
Task(
  subagent_type="oh-my-claudecode:code-reviewer",
  prompt="
[파이프라인 B단계: 코드 리뷰]
state 파일: {state_path}
로그 slug: {feature_slug}

implementation.files_changed의 파일들을 검토. 코드 수정 금지.

필수:
1. 응집성 — 700줄 초과 없나? 단일 책임인가?
2. 결합성 — 순환 참조 없나? **import 를 실제로 추적해 실측하라**
3. SRP — 변경 이유 하나인가?
4. **검사가 틀리는 유형을 적극적으로 찾아라** (SKILL.md '증거 규칙' 절 목록):
   분기 술어와 데이터 의존 불일치 / 나란한 수의 모집단·단위 / 테스트 제목이 약속한 것을
   실제로 단언하는지 / 테스트가 현재 동작을 정답으로 고정하지 않는지 / 항상 참·거짓인 분기 /
   환경 의존으로 항상 통과 / CSS 는 맞고 태그가 다른 것
5. **테스트는 개수가 아니라 무엇을 보증하는지 보라** — 'N개 통과'는 근거가 아니다.
   각 테스트에 대해 **그것을 통과시키면서 결함을 남기는 구현이 가능한지** 따져라

증거 규칙:
- **주장에는 `파일:줄` 또는 명령 출력을 붙여라.** 인용을 못 하면 안 읽은 것이다
- **executor 의 주장을 요약으로 믿지 말고 직접 재현하라** — 같은 명령을 다시 돌린다
- **부분 읽기로 전체를 판정하지 마라**
- **`git diff --name-only <직전 커밋>` 을 직접 실행**해 변경 파일 전수를 확인하라

판정 후:
1. state.json 업데이트:
   - 승인: phase='deploy', review_b_code.verdict='approved', revision_count.code=0
   - 반려이고 revision_count.code < 2:
     phase='implementation-revision', review_b_code.verdict='needs-revision',
     revision_count.code += 1, issues 작성
   - **반려이고 revision_count.code >= 2:**
     phase='reference-research', review_b_code.verdict='needs-revision', issues 작성
   state.json 쓰기 전 'state.json 은 작게 유지한다' 절의 정리 절차를 수행할 것
2. 로그에 append:
   ## B - 코드리뷰 (날짜 HH:MM)
   **반려 횟수**: {revision_count.code}/2
   **verdict**: approved / needs-revision
   **이슈**: {review_b_code.issues 요약}
   ---
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

#### deploy → executor

```
Task(
  subagent_type="oh-my-claudecode:executor",
  prompt="
[파이프라인 E단계: 커밋 + 배포]
state 파일: {state_path}
로그 slug: {feature_slug}

review_b_code.verdict가 approved인지 확인 후:
1. 빌드 확인
2. git add + commit (feature 이름 기반 메시지)
3. 배포 (프로젝트 배포 방식 따름). 배포 대상이 없으면 커밋까지만 하고 그대로 기록
4. state.json: phase='done', revision_count={plan:0,code:0}, research_count=0,
   history에 커밋 해시 + 배포 URL 추가
5. 로그에 append:
   ## E - 배포 (날짜 HH:MM)
   **커밋**: {commit_hash}
   **URL**: {deploy_url}
[필수] 마지막으로 state.last_summary_for_user 를 채워라. 형식과 규칙은 SKILL.md
의 '모든 phase 는 사람이 읽을 요약을 남긴다' 절을 그대로 따른다. 10줄 이내, 전문용어 없이.
  "
)
```

### 3단계: 완료 후 안내

**`state.last_summary_for_user` 를 먼저, 그대로 출력한다.** 그 다음 아래 안내를 붙인다.

```
{last_summary_for_user}

---
✅ {phase} 완료
로그: .pipeline/logs/{log_file}
반려 횟수: 기획 {revision_count.plan}/2 · 코드 {revision_count.code}/2
state.json: {size}

다음 phase: {next_phase}
계속하려면: pp
```

서브에이전트가 `last_summary_for_user` 를 안 채웠으면 **메인 스레드가 직접 작성한다.**
요약 없이 phase 를 끝내지 마라 — 이게 사용자가 진행 상황을 아는 유일한 통로다.

방금 끝난 phase 가 `reference-research` 였으면, 요약 대신
`reference_research.summary_for_user` (참고 자료가 붙은 긴 쪽)를 출력한다.

다음 phase 가 `blocked` 이면 `pp` 를 다시 치라고 안내하지 말고,
그 자리에서 `blocked.question` 과 `blocked.options` 를 묻는다.

`phase` 가 `done` 이면 파이프라인 종료를 알리고, worktree 를 머지할지 물어본다.
