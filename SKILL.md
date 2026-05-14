---
name: pipeline-run
description: 코드 리뷰 파이프라인 실행기 - phase에 따라 올바른 서브에이전트를 띄워 물리적으로 역할을 제한
level: 2
triggers:
  - pipeline-run
---

# pipeline-run: 파이프라인 실행기

## 동작 방식

1. `.pipeline/state*.json` 목록 스캔
2. 사용자가 feature 선택 (1개면 자동 선택)
3. phase에 따라 **서브에이전트** 실행 (물리적 역할 제한)
4. 서브에이전트가 state.json 업데이트 + 로그 기록까지 직접 수행
5. 다음 phase 안내 후 종료 (다음 pipeline-run은 사용자가 입력)

## 로그 파일 규칙

서브에이전트가 각 phase 완료 시 직접 로그를 기록한다.

**로그 파일 경로**: `.pipeline/logs/NNN_YYYY-MM-DD_feature-slug.md`
- feature-slug: feature 이름을 소문자+하이픈으로 변환 (예: "Phase 4: TeamContext 분리" → "phase4-teamcontext")
- NNN: 기존 파일 수 + 1 (001, 002, ...)

**파일이 없으면 새로 생성 (Bash):**
```bash
mkdir -p .pipeline/logs
N=$(ls .pipeline/logs/*.md 2>/dev/null | wc -l)
NNN=$(printf "%03d" $((N + 1)))
SLUG="<feature-slug>"
LOG=".pipeline/logs/${NNN}_$(date +%Y-%m-%d)_${SLUG}.md"
echo "# <feature 전체 이름>" > "$LOG"
```

**파일이 이미 있으면 기존 파일에 append (Bash):**
```bash
SLUG="<feature-slug>"
LOG=$(ls .pipeline/logs/*_${SLUG}.md 2>/dev/null | head -1)
```

각 phase 완료 후 해당 섹션을 `$LOG` 파일에 append (Write 또는 Bash >> 사용).

## Phase → 에이전트 매핑

| Phase | 에이전트 | 툴 제한 | 역할 |
|-------|---------|---------|------|
| `planning` / `planning-revision` | `architect` | Read/Bash만 (Write 없음) | 기획서 작성 |
| `review-b-plan` | `code-reviewer` | Read/Bash만 (Write 없음) | 기획 검토 |
| `review-c` | `architect` (opus) | Read/Bash만 (Write 없음) | 최종 GO/NO-GO |
| `implementation` / `implementation-revision` | `executor` | 모든 툴 | 구현 + /simplify |
| `review-b-code` | `code-reviewer` | Read/Bash만 (Write 없음) | 코드 리뷰 |
| `deploy` | `executor` | 모든 툴 | 커밋 + 배포 |

## 실행 순서

### 1단계: state 파일 선택

```bash
ls .pipeline/state*.json 2>/dev/null
```

목록 출력 후 사용자 선택. 1개면 자동 선택.
선택된 파일 읽어 `phase` 확인.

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

역할: 기획/계획 수립. 코드 작성 절대 금지.

수행할 작업:
1. 현재 코드베이스 파악 (Read/Bash 사용)
2. 구현 계획 수립:
   - 변경/신규 파일 목록과 각 파일의 책임
   - 의존성 방향 (단방향 유지)
   - 예상 리스크
3. state.json 업데이트:
   phase='review-b-plan', plan.summary/architecture/files_to_change/risks/updated_at 기록
4. 로그 기록:
   - LOG 파일: .pipeline/logs/*_{feature_slug}.md (없으면 새로 생성)
   - 새로 생성 시: mkdir -p .pipeline/logs && N=$(ls .pipeline/logs/*.md 2>/dev/null | wc -l) && NNN=$(printf \"%03d\" $((N+1))) && LOG=\".pipeline/logs/${NNN}_$(date +%Y-%m-%d)_{feature_slug}.md\" && echo \"# {feature}\" > \"$LOG\"
   - 기존 파일이면: LOG=$(ls .pipeline/logs/*_{feature_slug}.md 2>/dev/null | head -1)
   - 아래 섹션을 append:
     ## A - 기획 (날짜 HH:MM)
     ### 계획
     {plan.summary}
     ### 변경 파일
     {plan.files_to_change}
     ### 리스크
     {plan.risks}
     ---
5. 완료 메시지 출력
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

검토 대상: state.json의 plan 섹션

필수 검토:
1. 응집성 — 각 파일이 하나의 책임만 가지는가? 700줄 초과 예상 파일 없는가?
2. 결합성 — 의존성이 단방향인가? 순환 참조 위험 없는가?
3. SRP — 각 모듈의 변경 이유가 하나인가?
4. 누락 — 빠진 파일이나 엣지케이스 없는가?

판정 후:
1. state.json 업데이트:
   - 승인: phase='review-c', review_b_plan.verdict='approved'
   - 반려: phase='planning-revision', review_b_plan.verdict='needs-revision', feedback 작성
2. 로그 기록 (LOG=$(ls .pipeline/logs/*_{feature_slug}.md 2>/dev/null | head -1)):
   아래 섹션을 append:
   ## B - 기획 검토 (날짜 HH:MM)
   **verdict**: approved / needs-revision
   **피드백**: {review_b_plan.feedback 요약}
   ---
  "
)
```

#### review-c → architect (opus)

```
Task(
  subagent_type="oh-my-claudecode:architect",
  model="opus",
  prompt="
[파이프라인 C단계: 최종 GO/NO-GO]
state 파일: {state_path}
로그 slug: {feature_slug}

B가 승인한 기획을 최종 검토. 배포 관점에서 GO/NO-GO만 판정.

체크:
1. B의 응집성/결합성/SRP 기준 통과했나?
2. 구현 불가능한 계획 없나?
3. 배포 후 크래시 위험 없나?

판정 후:
1. state.json 업데이트:
   - GO: phase='implementation', review_c.verdict='approved'
   - NO-GO: phase='planning', review_c.verdict='rejected', feedback 작성
2. 로그 기록 (LOG=$(ls .pipeline/logs/*_{feature_slug}.md 2>/dev/null | head -1)):
   아래 섹션을 append:
   ## C - 최종검수 (날짜 HH:MM)
   **verdict**: GO / NO-GO
   **피드백**: {review_c.feedback 요약}
   ---
  "
)
```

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
2. /simplify 실행 (변경된 파일 대상)
3. state.json 업데이트:
   phase='review-b-code'
   implementation.summary/files_changed/updated_at 기록
4. 로그 기록 (LOG=$(ls .pipeline/logs/*_{feature_slug}.md 2>/dev/null | head -1)):
   아래 섹션을 append:
   ## D - 구현 (날짜 HH:MM)
   **변경 파일**: {implementation.files_changed}
   **요약**: {implementation.summary}
   ---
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

implementation.files_changed의 파일들을 검토.

필수:
1. 응집성 — 700줄 초과 없나? 단일 책임인가?
2. 결합성 — 순환 참조 없나?
3. SRP — 변경 이유 하나인가?

판정 후:
1. state.json 업데이트:
   - 승인: phase='deploy', review_b_code.verdict='approved'
   - 반려: phase='implementation-revision', review_b_code.verdict='needs-revision', issues 작성
2. 로그 기록 (LOG=$(ls .pipeline/logs/*_{feature_slug}.md 2>/dev/null | head -1)):
   아래 섹션을 append:
   ## B - 코드리뷰 (날짜 HH:MM)
   **verdict**: approved / needs-revision
   **이슈**: {review_b_code.issues 요약}
   ---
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
3. 배포 (프로젝트 배포 방식 따름)
4. state.json: phase='done', history에 커밋 해시 + 배포 URL 추가
5. 로그 기록 (LOG=$(ls .pipeline/logs/*_{feature_slug}.md 2>/dev/null | head -1)):
   아래 섹션을 append:
   ## E - 배포 (날짜 HH:MM)
   **커밋**: {commit_hash}
   **URL**: {deploy_url}
  "
)
```

### 3단계: 로그 기록

에이전트 완료 후 `.pipeline/logs/NNN_YYYY-MM-DD_feature-name.md` 에 섹션 추가.

**파일이 없으면 새로 생성:**
```bash
mkdir -p .pipeline/logs
# 다음 순번 확인
N=$(ls .pipeline/logs/*.md 2>/dev/null | wc -l)
NNN=$(printf "%03d" $((N + 1)))
LOG=".pipeline/logs/${NNN}_$(date +%Y-%m-%d)_${FEATURE}.md"
echo "# ${FEATURE}" > "$LOG"
```

**파일이 있으면 섹션 추가 (같은 feature의 기존 파일에):**
```bash
LOG=$(ls .pipeline/logs/*_${FEATURE}.md 2>/dev/null | head -1)
```

**각 phase 완료 시 아래 형식으로 append:**

```markdown
## A - 기획 (YYYY-MM-DD HH:MM)
### 계획
{plan.summary}

### 변경 파일
{plan.files_to_change}

### 리스크
{plan.risks}

---

## B - 기획 검토 (YYYY-MM-DD HH:MM)
**verdict**: approved / needs-revision
**피드백**: {review_b_plan.feedback}

---

## C - 최종검수 (YYYY-MM-DD HH:MM)
**verdict**: approved / rejected
**피드백**: {review_c.feedback}

---

## D - 구현 (YYYY-MM-DD HH:MM)
**변경 파일**: {implementation.files_changed}
**요약**: {implementation.summary}

---

## B - 코드리뷰 (YYYY-MM-DD HH:MM)
**verdict**: approved / needs-revision
**이슈**: {review_b_code.issues}

---

## E - 배포 (YYYY-MM-DD HH:MM)
**커밋**: {commit_hash}
**URL**: {deploy_url}
```

### 4단계: 완료 후 안내

```
✅ {phase} 완료
로그: .pipeline/logs/{log_file}

다음 phase: {next_phase}
계속하려면: pipeline-run
```
