# 생태계 레퍼런스와 검증 사례

## 공개 스킬 레퍼런스 (참고만, 강제 설치 금지)

| 레포 | 차용한 아이디어 |
| --- | --- |
| `warpdotdev/common-skills@council` | 다수 모델 병렬 소집 → 합의안 종합 |
| `affaan-m/ecc@council-multi-model` | 이종 에이전트 세션 혼합, 렌즈별 역할 배정 |
| `sentimony/skills@cross-review` | 독립 교차 검토와 수정→재검토 루프 |
| `aiwithremy/claude-skills-llm-council@llm-council` | 익명 상호 비평(선택 단계), 합의 등급 분류 |

## 익명 상호 비평 (선택 단계)

r1 리뷰가 모인 뒤 원하면 한 번 더 경량 라운드를 돌린다.

1. 각 리뷰 파일에서 모델명·작성자 표식을 지우고 `A`/`B`/`C`/`D`로 익명화한다.
2. 각 워커에게 "다른 익명 리뷰를 읽고 동의/반박할 지적 3개와 놓친 쟁점 1개"를 요청한다.
3. 수집 결과를 종합에 반영한다. 이 단계는 생략해도 된다.

## 검증된 실제 사례 (읽기 전용 경로)

- `/Users/a0000/orca/projects/llm_wiki/비문학_시각화_연구계획서/reviews_slides_v3/`
  - 2페이지 PDF를 150 dpi PNG 2장으로 렌더링, Pi `opencode-go` 1명 + Copilot 1명 리뷰
- `/Users/a0000/orca/projects/llm_wiki/비문학_시각화_연구계획서/reviews_slides_v3_r2/`
  - 수정본 재렌더링, 4모델(`glm-5.4`, `grok-4.7`, `deepseek-v4.1-flash`, `minimax-m4`) 병렬 리뷰
- `/Users/a0000/orca/projects/llm_wiki/비문학_시각화_연구계획서/연구계획서.md`
  - 다중 라운드(`reviews_v2`, `reviews_v3`, `reviews_v7`) 교차 검토와 종합(`검증_최종_종합.md`)
- `/Users/a0000/orca/projects/llm_wiki/비문학_시각화_연구계획서/reviews_copilot_v4/`, `reviews_copilot_v5/`
  - Copilot 단일 세션의 다중 렌즈(실행/IRB, HCI, 방법론) 분할 리뷰 및 디펜스 응답

이 경로들은 사례 참고용이며 이 스킬이 수정하지 않는다.
