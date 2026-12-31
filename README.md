# orca-review-council

Orca 워커 에이전트 여러 개를 병렬로 기동해 하나의 산출물을 교차 리뷰하고, 합의 등급으로 종합하는 에이전트 스킬입니다.
마크다운 문서·연구계획서, 슬라이드/PDF, 코드/설계 스펙을 대상으로 합니다.

- 기본 리뷰어 풀: Pi + `opencode-go` 4모델 (`glm-5.4`, `grok-4.7`, `deepseek-v4.1-flash`, `minimax-m4`)
- 선택적 이종 세션: Copilot, Claude, Codex, Antigravity
- 운영 모드: 단일 라운드 교차 리뷰 / 수정→재리뷰 루프(`r1 → r2 → …`) / 위원회·교수님 디펜스
- 산출물: `reviews_<tag>_r<N>/review_<model>.md` + `synthesis_r<N>.md` (Consensus N/N · Majority · Single-model note)

## 설치

스킬은 단일 폴더입니다. `~/.agents/skills/`가 Pi·Antigravity의 공용 스킬 홈이면 clone만으로 두 곳에 동시에 노출됩니다.

```sh
git clone https://github.com/uqer1244/orca-review-council.git \
  ~/.agents/skills/orca-review-council
```

- `~/.agents/skills`가 없는 환경: 사용하는 에이전트의 스킬 폴더에 clone하거나 폴더를 복사·심볼릭 링크합니다.
- Orca의 스킬 발견: 설치 후 `orca skills installed`에 `orca-review-council`이 보이면 정상입니다.
- 업데이트: `git -C ~/.agents/skills/orca-review-council pull --ff-only`

### Orca 언리스트 공유 링크

Orca 데스크톱 앱의 Settings → Share Skills에서 "Allow agents and the Orca CLI to publish skill links"를 켠 뒤,
`orca skills share --skill orca-review-council --bundle-name "Orca Review Council"`로 발급할 수 있습니다.
발급된 링크는 이 절에 추가됩니다.

## 요구 사항

- **Orca** (오케스트레이션 스킬 포함). 스킬 실행 시 `orca skills get orchestration`으로 현재 버전의 플래그·규칙을 불러옵니다.
- **리뷰어 에이전트**: `pi`와 `opencode-go` 모델 인증(또는 `--agent copilot` 등 혼합 세션). 모델 목록은 `pi --list-models`로 확인합니다.
- **PDF 검토 시**: Python 3 + PyMuPDF(`fitz`). 렌더링 스니펫은 `references/pdf-render.md`.
- 리뷰 워커는 로컬 머신의 현재 워크스페이스에서 실행됩니다 (`--worktree current`, `--environment local`).

## 사용법

에이전트에게 자연어로 요청하면 스킬 설명의 트리거로 로드됩니다.

- "이 연구계획서.md를 여러 모델로 교차 리뷰해줘"
- "발표자료 PDF를 4개 모델로 검토하고 합의안 정리해줘 (r1)"
- "수정본을 다시 4모델로 재리뷰해줘 (r2)"
- "교수님 디펜스처럼 예상 질문에 대한 수정 근거를 각 리뷰어에게 보내서 재평가받아줘"
- English: "run a multi-model review council on deck.pdf", "cross-review this spec with 4 models"

스킬 본문이 실행 단계(렌더링 → Run 생성 → spec 작성 → 병렬 기동 → 깨움 수신 후 수집 → 종합)와 가드레일을 정의합니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `SKILL.md` | 스킬 본문: 입력 준비, 모델 프리셋, 5단계 실행 레시피, 3개 운영 모드, 6섹션 루브릭, 합의 템플릿, 가드레일 |
| `references/spec-template.md` | 리뷰 워커 spec 복사용 템플릿과 렌즈별 초점, r2 반영 점검 절 |
| `references/report-template.md` | 합의 종합 리포트 양식 (`Consensus N/N` / `Majority k/N` / `Single-model note`) |
| `references/pdf-render.md` | PyMuPDF 150 dpi PNG 렌더링·페이지 점검 스니펫, `pdfunite` 병합 |
| `references/ecosystem-and-examples.md` | 공개 레퍼런스 출처와 검증된 사용 사례 |

## 커스터마이징

- **모델 프리셋 변경**: `SKILL.md`의 2절 표에서 모델·에이전트를 교체합니다. 실행 전 `pi --list-models`로 확인.
- **렌즈 구성**: `references/spec-template.md`의 렌즈별 초점 표를 프로젝트에 맞게 수정합니다.
- **종료 조건**: `SKILL.md` 4-B의 만장일치 `Accept` 기준이나 라운드 수를 조정합니다.
- **익명 상호 비평**: `references/ecosystem-and-examples.md`에 선택 단계로 정리되어 있습니다.

## 참고

- 공개 스킬 레퍼런스(아이디어 참고만, 설치 불필요): `warpdotdev/common-skills@council`, `affaan-m/ecc@council-multi-model`, `sentimony/skills@cross-review`, `aiwithremy/claude-skills-llm-council@llm-council`
- Orca 플러그인은 현재 스킬을 컴포넌트로 기여할 수 없어(`skills`는 reserved) 이 저장소는 순수 스킬 배포를 사용합니다.

## 라이선스

MIT — [LICENSE](LICENSE)
