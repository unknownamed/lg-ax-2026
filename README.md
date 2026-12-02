# LG AX · 주방 가전 상품기획 에이전트

주방 가전의 고객 후기를 읽을 때는 제품에 이미 있는 기능과 아직 남은 불편을 구분해야 합니다. 키친에서치킨먹기 팀은 후기와 제품 문서를 대조하고, 근거를 열어 보며 개선안을 작성하는 기획 작업실을 만들었습니다. 국립창원대 LG AX 해커톤 참가작입니다(미수상).

기획자는 다룰 제품과 질문을 고른 뒤, 근거 대조 화면에서 후기·제품 정보를 확인합니다. 제안이 만들어지면 특정 항목만 다시 요청하고 변경 이력을 비교할 수 있습니다.

<a href="https://cdn.jsdelivr.net/gh/unknownamed/lg-ax-2026@691ee91baa8b1f558453acc180010dede3409f23/docs/demo/walkthrough.mp4"><img src="docs/demo/walkthrough.gif" width="700" alt="로컬 웹 빌드의 테스트 자료 모드 · 근거 대조 화면에서 기획 요청 입력까지"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/lg-ax-2026@691ee91baa8b1f558453acc180010dede3409f23/docs/demo/walkthrough.mp4) · 로컬 웹 빌드의 테스트 자료 모드 · 근거 대조 화면에서 기획 요청 입력까지

## 기획안 한 부분만 다시 쓰고 싶을 때

검토자가 항목 하나를 수정하면 그 항목에 대한 제안만 바뀌어야 합니다. 황대겸은 재생성 과정에서 수정 횟수를 제한하고, 원문 근거와 비교·요약 및 다른 항목을 보존하는 처리를 구현했습니다. [구현과 검토 PR #251](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)

| 어디서 확인하나요? | 무엇을 볼 수 있나요? |
| --- | --- |
| [웹 작업실](apps/web) | 기획자가 콘셉트와 근거를 확인하는 화면 |
| [API](apps/api) · [MCP](apps/mcp) | 웹과 에이전트에서 같은 기획 과정을 사용하는 진입점 |
| [팀 설계 문서](기획/채택안_Agent설계.md) | 고객 불편과 기존 제품을 비교하는 흐름 |

[개발·검증 하네스](https://github.com/unknownamed/lg-ax-harness) · [제품 배포 안내](https://github.com/unknownamed/lg-ax-agent)

## 로컬 작업실 열기

Node.js 24에서 웹 프로젝트의 빌드를 확인했습니다. 처음에는 **근거 대조 → 계약 fixture**를 선택하면 예시 자료로 화면을 살펴볼 수 있습니다. 영상은 이 모드에서 질문을 입력하는 과정입니다. 실제 모델 답변을 생성하려면 작업실 서버와 실행기 설정이 추가로 필요합니다.

```sh
cd apps/web
npm ci
npm run build
npm run dev
```

[팀 원본 저장소](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026) · [기존 팀 README](https://github.com/unknownamed/lg-ax-2026/blob/eab85d48385f965eef48c07a6cdd8f6fd9851c62/README.md)
