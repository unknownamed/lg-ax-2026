# LG AX · 주방 가전 상품기획 에이전트

고객 후기에 나온 불편을 기존 제품의 설명서와 대조하고, 개선안을 근거와 함께 검토하는 상품기획 도구입니다. 국립창원대학교 LG AX 해커톤에 **키친에서치킨먹기** 팀으로 참가했습니다(미수상).

<img src="evals/web/20261005/p2-web-003-live-results/live-results-concepts.png" width="680" alt="팀이 웹 검증에서 기록한 콘셉트 결과 화면">

## 기획안 한 부분만 다시 쓰고 싶을 때

검토자가 항목 하나를 수정하면 그 항목에 대한 제안만 바뀌어야 합니다. 황대겸은 재생성 과정에서 수정 횟수를 제한하고, 원문 근거와 비교·요약 및 다른 항목을 보존하는 처리를 구현했습니다. [구현과 검토 PR #251](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)

| 어디서 확인하나요? | 무엇을 볼 수 있나요? |
| --- | --- |
| [웹 작업실](apps/web) | 기획자가 콘셉트와 근거를 확인하는 화면 |
| [API](apps/api) · [MCP](apps/mcp) | 웹과 에이전트에서 같은 기획 과정을 사용하는 진입점 |
| [팀 설계 문서](기획/채택안_Agent설계.md) | 고객 불편과 기존 제품을 비교하는 흐름 |

[개발·검증 하네스](https://github.com/unknownamed/lg-ax-harness) · [제품 배포 안내](https://github.com/unknownamed/lg-ax-agent)

[팀 원본 저장소](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026) · [기존 팀 README](https://github.com/unknownamed/lg-ax-2026/blob/eab85d48385f965eef48c07a6cdd8f6fd9851c62/README.md)
