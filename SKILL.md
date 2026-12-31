---
name: orca-review-council
description: >-
  Run a multi-model, cross-agent review council over a markdown document, a PDF/slide deck,
  or a code/design spec using Orca worker agents, then synthesize the reviews by consensus.
  Use when the user asks for 교차 리뷰, 다중 모델 리뷰, 모델 위원회, 위원회/교수님 디펜스,
  다각도 문서·발표자료·슬라이드·PDF·코드 검토, 수정→재리뷰 루프, or says "review council",
  "multi-model review", "cross-review", "ask several models to review", "panel of models",
  or "second opinion from multiple models". Runs parallel Orca workers on pi / opencode-go
  (glm-5.4, grok-4.7, deepseek-v4.1-flash, minimax-m4) and optionally mixed sessions
  (copilot, claude, codex, antigravity). Requires the Orca orchestration guide.
---

# Orca Review Council

여러 모델·이종 세션을 Orca 워커로 병렬 기동해 하나의 산출물을 독립 검토시키고, 공통 합의와 단일 모델 의견을 구분한 종합 리포트로 묶는 교차 리뷰 스킬이다.

- 대상: 마크다운 문서·연구계획서·기획서, 슬라이드/PDF, 코드/설계 스펙
- 방식: 리뷰어마다 독립 렌즈(또는 동일 무편향 루브릭)를 배정해 서로의 결과를 보지 않고 검토 → 코디네이터가 수집·종합
- 산출: `reviews_<tag>_r<N>/review_<model>.md` + 합의 등급 종합 리포트

이 스킬은 Orca CLI 규칙을 복제하지 않는다. 실행 전에 반드시 버전 맞춤 가이드를 불러온다.

## 0. 준비: Orca CLI 해석과 가이드 로드

`ORCA`는 이 세션의 Orca 실행 파일을 뜻한다. `ORCA_CLI_COMMAND`가 있으면 그 값, 없으면 dev 체크아웃의 `ORCA_DEV_REPO_ROOT`면 `orca-dev`, Linux 비-Orca 터미널이면 `orca-ide`, 그 외에는 `orca`를 쓴다. 선택한 실행 파일을 이후 모든 명령에 쓴다.

```text
ORCA skills get orchestration
ORCA skills get orchestration --reference parallel-start
ORCA skills get orchestration --reference placement-and-remote
```

- 로컬 머신 작업이므로 `run-create`, `worker-start`, `worker-list`, `task-list`에 `--environment local`을 붙인다.
- 병렬 기동은 `parallel-start`의 POSIX 패턴을 그대로 따른다.
- 리뷰 워커는 `--worktree current`를 쓴다. 폴더 프로젝트에서는 `new-child`/`new-top-level`을 쓰지 않는다. `current`에는 `--name`, `--repo`, `--setup` 같은 워크트리 생성 플래그를 붙이지 않고 제목은 `--task-title`로 준다.

## 1. 검토 대상 준비 (읽기 전용)

작업 디렉터리는 대상 옆의 `reviews_<tag>_r<N>/`로 만든다. (예: `reviews_slides_v3_r1/`, 다음 라운드는 `reviews_slides_v3_r2/`)

| 유형 | 준비 |
| --- | --- |
| `.md` 문서·연구계획서·기획서 | 원문 절대 경로를 읽기 전용으로 전달. 근거 문서·선행연구·이전 버전은 별도 "대조 원본" 경로로 첨부 |
| `.pdf` 슬라이드/발표자료 | `fitz`(PyMuPDF)로 페이지 수와 페이지별 텍스트 길이를 먼저 확인하고, 모든 페이지를 **150 dpi PNG**(`pdf_page_1.png`, …)로 렌더링. 워커에게 PNG를 직접 열람하도록 지시. 스니펫은 [references/pdf-render.md](references/pdf-render.md) |
| 코드/설계 스펙 | `git diff` 결과물 파일 또는 지정 파일 목록을 읽기 전용으로 전달. diff가 크면 파일 목록과 핵심 hunk를 함께 명시 |

- Figma Slides 등 PDF 원본이 외부에 있으면: PDF export → (여러 파일이면) `pdfunite a.pdf b.pdf merged.pdf` → 위 렌더링 단계. 선택 사항이며 원본 편집은 하지 않는다.
- PDF는 텍스트 추출만으로 검토하지 않는다. 겹침·강조 흐름·여백·표·도식·글자 크기는 렌더링 PNG를 직접 열람해야 보인다.
- 렌더링 색인(페이지 수, 텍스트 길이, 이미지 경로)을 spec의 "검토 대상" 절에 적어 워커가 같은 파일을 보게 한다.

## 2. 리뷰어 프리셋

### 기본 4모델 (`opencode-go`, `--agent pi`, `--effort high`)

| 리뷰어 | `--model` | 권장 렌즈(예시) |
| --- | --- | --- |
| GLM | `opencode-go/glm-5.4` | 비전문가/일반 청중 |
| Grok | `opencode-go/grok-4.7` | 지도교수·발표 코치 / 방법론 비평 |
| DeepSeek | `opencode-go/deepseek-v4.1-flash` | 방법론·논리 비평 / 시각·가독성 |
| MiniMax | `opencode-go/minimax-m4` | 시각·가독성 / 실행·구현 관점 |

- 모델 목록은 환경에 따라 달라질 수 있다. 실행 전 `pi --list-models | grep opencode-go`로 존재를 확인하고 없는 모델은 대체하거나 표에서 뺀다.
- 4개 전원에 같은 렌즈를 주지 않아도 된다. **이질 렌즈 배정**이 기본이고, 공정 비교가 필요하면 전원에게 **동일 무편향 루브릭**을 준다.
- 렌즈 예시: 비전문가/일반 청중(30~60초 이해), 지도교수/발표 코치(주장·근거·예상 질문), 방법론/논리 비평가(타당도·일관성), 시각/가독성(폰트·겹침·강조 흐름·표·도식), 실행/구현(코드 결함·염두 케이스·테스트).

### 이종 세션 혼합 (선택)

기본 4모델에 다른 에이전트 세션을 추가하거나 일부를 교체한다.

| 세션 | 기동 방법 | 용도 |
| --- | --- | --- |
| Pi (`opencode-go`) | `--agent pi --model opencode-go/<model> --effort high` | 기본 4모델 |
| Copilot | `--agent copilot` (모델은 세션 기본값) | 다른 제품/도구 관점의 제2 의견 |
| Claude / Codex / Antigravity | `--agent claude` / `--agent codex` / `--agent antigravity` | 선택 확장 |

- 에이전트·모델 조합이 유효한지 `orca orchestration worker-start --help`와 해당 에이전트의 모델 설정을 확인한다. Copilot 등은 `--model` 없이 기본값으로 둘 수 있다.
- 혼합 세션은 서로 다른 리뷰어가 같은 결함을 다른 어휘로 찾아내는지 비교할 때 유용하다.

## 3. 실행 레시피 (검증된 5단계)

### 3.1 Run 생성

```sh
orca orchestration run-create --environment local --objective "다중 모델 교차 리뷰: <대상> r1" --json
```

출력의 `runId`를 확보한다.

### 3.2 워커별 spec 파일 작성

- heredoc(`<<`)·here-string(`<<<`) 금지. **파일 작성 도구(`write`)로** `workdir/spec_<model>.md`를 각각 독립 작성한다.
- 템플릿: [references/spec-template.md](references/spec-template.md)
- 각 spec에 반드시 포함:
  - 역할/렌즈와 검토 초점
  - 읽기 전용 대상 경로 + 대조 원본 + 렌더링 PNG 경로 (PDF인 경우)
  - 새로 쓸 산출 파일 경로 **하나** (`review_<model>.md`), 기존 파일 수정·삭제 금지
  - 6섹션 고정 루브릭(아래 6절)
  - `worker_done` 3문장 보고 지시
  - 마지막 줄: `Placement: this machine (local), the user named it.`
- 렌더링 PNG를 열 수 있는지 도구가 확실하지 않으면 "이미지 열람이 불가능하면 추측하지 말고 그 사실을 먼저 밝혀라"를 명시한다.

### 3.3 병렬 기동 (`parallel-start` POSIX 패턴)

2~4개를 한 셸 명령에서 백그라운드로 기동하고, 영수증 `.out`/`.err`를 리뷰어별로 분리하며 exit code를 수집한다.

```sh
d="<workdir>/receipts_r1"; mkdir -p "$d"
s=0
orca orchestration worker-start --environment local --run "<runId>" \
  --spec-file "<workdir>/spec_glm54.md" --worktree current \
  --agent pi --model opencode-go/glm-5.4 --effort high \
  --task-title "Review r1 glm-5.4" >"$d/glm54.out" 2>"$d/glm54.err" & p1=$!
orca orchestration worker-start --environment local --run "<runId>" \
  --spec-file "<workdir>/spec_grok47.md" --worktree current \
  --agent pi --model opencode-go/grok-4.7 --effort high \
  --task-title "Review r1 grok-4.7" >"$d/grok47.out" 2>"$d/grok47.err" & p2=$!
orca orchestration worker-start --environment local --run "<runId>" \
  --spec-file "<workdir>/spec_deepseek41.md" --worktree current \
  --agent pi --model opencode-go/deepseek-v4.1-flash --effort high \
  --task-title "Review r1 deepseek-v4.1-flash" >"$d/deepseek41.out" 2>"$d/deepseek41.err" & p3=$!
orca orchestration worker-start --environment local --run "<runId>" \
  --spec-file "<workdir>/spec_minimax4.md" --worktree current \
  --agent pi --model opencode-go/minimax-m4 --effort high \
  --task-title "Review r1 minimax-m4" >"$d/minimax4.out" 2>"$d/minimax4.err" & p4=$!
wait "$p1" || s=$?; echo "glm54 exit $s"
wait "$p2" || s=$?; echo "grok47 exit $s"
wait "$p3" || s=$?; echo "deepseek41 exit $s"
wait "$p4" || s=$?; echo "minimax4 exit $s"
for f in "$d"/*; do echo "== $f"; cat "$f"; done
```

- 사용자가 그 워커와 직접 이어서 대화할 때만 `--keep-open`을 붙인다.
- 영수증에 `next`, `failedStage`, 복구 안내가 있으면 그 안내만 따라간다. 시작 실패를 임의 재시도하지 않는다.
- 기동 직후 **턴을 종료하고 Orca의 깨움을 기다린다.** 폴링·watch·sleep 루프를 돌리지 않는다.

### 3.4 수집

Orca가 깨우면 안내된 명령을 실행한다. 수동 수집은 다음 형태다.

```sh
orca orchestration check --environment local --run "<runId>" --terminal "<handle>"
```

- 리뷰 산출물은 `workdir/review_<model>.md`를 직접 읽는다. 메시지 요약만 믿지 않는다.
- 상태 확인은 `orca orchestration worker-list --environment local --run "<runId>" --json`, 개별 최근 출력은 `orca orchestration worker-read --dispatch "<dispatchId>"`.
- `worker_done` 없이 멈춘 워커가 있으면 `stopReason`을 확인하고, 산출 파일이 완성됐는지 먼저 본다. 부분 실패는 숨기지 않고 `완료 k/N`으로 종합 리포트에 기록한다.
- 사용량 한도(429 등)로 일부 모델이 빈손이면 그 사실과 재실행 필요 여부를 보고한다.

### 3.5 종합

모든 리뷰 파일을 읽고 [references/report-template.md](references/report-template.md)에 맞춰 종합 리포트를 `workdir/synthesis_r1.md`에 쓴다.

1. 리뷰어별 점수·최종 판정을 표로 정리한다.
2. 지적 사항을 의미 단위로 묶고 동의 수로 등급을 매긴다.
   - `Consensus N/N` — 전원이 같은 지적
   - `Majority k/N` — 과반 동의
   - `Single-model note` — 1개 모델만 지적(유효할 수 있으니 버리지 말고 별도 표기)
3. 공통 수정안을 우선순위로 합친다. 모델 간 모순은 양쪽 근거를 병기하고 판단을 사용자 몫으로 남긴다.
4. 판정 분포와 다음 라운드 계획을 적는다.

## 4. 운영 모드 3가지

### A. 단일 라운드 교차 리뷰

섹션 3의 1~5단계를 한 번 실행하고 합의안을 보고한다. 사용자가 "여러 모델로 한번 검토해줘"라고 할 때의 기본값.

### B. 수정→재리뷰 루프 (`r1 → r2 → …`)

1. r1 종합의 `Consensus`/`Majority` 수정안을 원본에 반영한다. (원본 수정은 사용자가 승인한 경우에만. 이 스킬의 워커는 원본을 수정하지 않는다.)
2. 새 디렉터리 `reviews_<tag>_r2/`를 만들고 PDF면 150 dpi로 다시 렌더링한다.
3. spec에 **이전 라운드 지적 목록과 반영 여부**를 대조 항목으로 넣고, 같은 리뷰어 풀에 재심사를 요청한다.
4. 종료 조건: 전원 `Pass`/`Accept`(만장일치) 또는 사용자가 지정한 조건. 종료 시 라운드별 판정 변화 표를 남긴다.
5. r2 리뷰는 "해소됨 / 부분 해소 / 미해소 / 신규"로 분류하게 한다.

### C. 위원회·교수님 디펜스

1. 라운드 리뷰에서 나온 반박·질문에 대한 수정 근거와 응답을 `반박_및_수정응답_<버전>.md` 같은 파일로 정리한다.
2. 워커가 `worker_done`을 보낸 뒤에도 해당 워커의 `dispatch:<dispatchId>`에 수정본과 응답을 보내 재평가를 요청한다.

```sh
orca orchestration send --to "dispatch:<dispatchId>" \
  --subject "r2 수정본 및 반박 근거" \
  --body-file "<workdir>/defense_body.md"
```

- `dispatchId`는 `worker-list --json` 또는 시작 영수증에서 찾는다.
- 받은 수정 근거를 긴 본문으로 보낼 때는 셸 인용 대신 `--body-file`을 쓴다.
- 워커가 재평가 결과를 `worker_done`으로 보내면 다시 수집해 판정 변화를 종합한다.
- 응답이 받아들여지지 않으면 억지로 반영하지 말고, 남은 이견을 `Single-model note`/미해결로 기록한다.

## 5. 6섹션 리뷰 루브릭 (모든 리뷰 파일 고정)

PDF/슬라이드 기준이며, 문서·코드는 2~4섹션의 이름만 대상에 맞게 바꾼다(예: "섹션별 지점", "스펙 대비 이탈", "예상 반론/질문").

1. **총평 및 점수** — 3개 축(예: 초심자 이해도 / 논리·설득력 / 시각·가독성; 코드는 정확성 / 설계 일관성 / 유지보수성) 각 5점 + 한 줄 근거, `최종 판정: Accept / Minor Revision / Major Revision / Reject`.
2. **잘된 점** — 구체 위치를 인용해 최소 3개.
3. **섹션·슬라이드별 막히거나 개선이 필요한 지점** — 위치 / 현재 문구·코드 / 무엇이 문제인지 / 수정 방향.
4. **원본·스펙 대비 왜곡·누락·과장 점검** — 표: `항목 | 원본·스펙 | 검토본 | 판정(정확/과장/누락/왜곡)`.
5. **즉시 반영할 구체 수정 제안 (Top 5)** — 우선순위, 위치, before → after.
6. **예상 질문·반론** — 발표·심사에서 바로 나올 질문·반박 2~5개.

리뷰어 공통 규칙: 추측을 사실처럼 쓰지 않는다. 렌더링 이미지를 못 열었으면 그 사실을 밝힌다. 대상 파일을 수정하지 않는다.

## 6. 합의 종합 템플릿 (요약)

전체 양식은 [references/report-template.md](references/report-template.md).

```markdown
# 교차 리뷰 종합: <대상> (r<N>)
- 검토 대상 / 대조 원본 / 리뷰어 완료 k/N

## 판정 분포
| 리뷰어(모델·렌즈) | 점수(3축) | 최종 판정 | 핵심 쟁점 |

## 합의 지적 비교
| # | 지적 사항 | 합의 등급 | 동의 리뷰어 | 근거 위치 | 수정 제안 |
| 1 | … | Consensus 4/4 | 전체 | p.2 (b) | … |
| 2 | … | Majority 3/4 | GLM·Grok·DeepSeek | p.1 (a) | … |
| 3 | … | Single-model note | MiniMax | p.2 표 | … |

## 우선 수정 Top N / 모델 간 이견 / 다음 라운드
```

## 7. 가드레일

- **원본 읽기 전용**: 검토 대상·대조 원본·참조 파일은 수정·삭제하지 않는다. 새로 쓰는 것은 `reviews_<tag>_r<N>/` 안의 spec, 렌더링 PNG, 리뷰 파일, 종합 리포트뿐이다.
- **heredoc 금지**: spec·메시지 본문은 파일 작성 도구로 쓰고 `--spec-file`, `--body-file`로 전달한다.
- **Placement 줄**: 모든 spec 마지막 줄에 `Placement: this machine (local), the user named it.`
- **현재 워크스페이스만**: `--worktree current`. unrelated 활성 탭·워크트리·작업을 탈취하지 않는다. 다른 워크트리 재사용은 사용자가 명시한 경우만.
- **keep-open 최소화**: 사용자가 직접 이어서 대화할 세션에만 `--keep-open`.
- **폴링 금지**: 병렬 기동 후 턴을 종료한다. Orca 깨움 또는 안내된 `check`로 수집한다.
- **실패 처리**: `failedStage`/복구 안내가 있으면 그대로 따른다. 임의 재시도·중복 기동하지 않는다. 부분 실패는 `k/N`으로 투명하게 기록한다.
- **worker_done 1회**: 태스크당 정확히 한 번, `--outcome`을 정확히 채운다. 결과가 나빠도 작업을 마쳤으면 `succeeded`.
- **공개 생태계 레퍼런스는 아이디어 참고만**: 아래 레포를 설치하라고 강제하지 않는다.

## 8. 참고 파일·사례

- [references/spec-template.md](references/spec-template.md) — 워커 spec 복사용 템플릿
- [references/report-template.md](references/report-template.md) — 종합 리포트·합의 비교 표 템플릿
- [references/pdf-render.md](references/pdf-render.md) — 150 dpi 렌더링·페이지 점검 스니펫, `pdfunite` 병합
- [references/ecosystem-and-examples.md](references/ecosystem-and-examples.md) — 공개 레포 아이디어 출처, 검증된 실제 사례 경로

공개 레퍼런스(참고만): `warpdotdev/common-skills@council`, `affaan-m/ecc@council-multi-model`, `sentimony/skills@cross-review`, `aiwithremy/claude-skills-llm-council@llm-council`.
