# LG AX · 주방 가전 상품기획 에이전트

주방 가전의 고객 후기를 읽을 때는 제품에 이미 있는 기능과 아직 남은 불편을 구분해야 합니다. 이 프로젝트는 후기와 제품 문서를 나란히 놓고 근거를 열어 보며 개선안을 작성하는 상품기획 작업실입니다. 국립창원대 LG AX 해커톤 참가작이며, 팀 키친에서치킨먹기가 만들었습니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="웹 작업실의 근거 대조 화면. 후기와 제품 설명서를 나란히 확인하고 기획 요청을 입력합니다">

[시연 영상](https://cdn.jsdelivr.net/gh/unknownamed/lg-ax-2026@691ee91baa8b1f558453acc180010dede3409f23/docs/demo/walkthrough.mp4) · 시연은 예시 자료(계약 fixture) 모드입니다.

`Python` · `React` · `TypeScript` · `Vite` · `MCP`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 9월 ~ 10월 |
| 형태 | 해커톤 팀 프로젝트 4명 |
| 맡은 부분 | 상품기획 판단 코어 (근거 검사, 수정 한도, 항목별 수정) |

## 주요 기능

| 기획자가 묻는 질문 | 작업실이 보여 주는 것 |
| --- | --- |
| 고객은 무엇을 불편해하나요? | 제품과 질문을 정하고, 관련 후기에서 불편이 드러난 대목을 읽습니다. |
| 이미 제공하는 기능인가요? | 고객의 표현과 제품 설명서를 나란히 놓고 기존 기능이 어디까지 대응하는지 비교합니다. |
| 무엇을 바꾸고 어떻게 설명하나요? | 제안과 근거를 함께 읽고, 보완할 항목만 골라 다시 생성하며, 수정 이력을 비교합니다. |

같은 판단 코어를 웹 작업실([apps/web](apps/web))과 API·MCP([apps/api](apps/api), [apps/mcp](apps/mcp))가 함께 씁니다. 실제 모델 답변을 받으려면 작업실 서버와 모델 실행기 설정이 따로 필요합니다.

## 내가 한 일

판단 코어(`packages/core`)를 맡아 병합된 PR 19개를 올렸습니다.

- **판단 계약**: 입력·근거·판단이 서로 맞는지 검사하는 계약과 최대 2회 수정 정책을 만들었습니다. 설명서에 언급이 없다는 이유로 미지원으로 확정하거나 다른 모델의 근거를 쓰면 통과하지 못합니다. [#51](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/51)
- **단계 검사와 보류**: 단계 선언의 모순을 다음 생성 전에 걸러내고, 보류한 값과 누락된 불편 후기 ID를 수정 요청에 함께 돌려줍니다. [#173](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/173) · [#177](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/177) · [#182](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/182)
- **근거 보존**: 후기별 맥락과 제품 근거를 유지하고, 기존 제품 근거와 새 가설의 검증을 구분하는 지침을 보완했습니다. [#192](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/192) · [#199](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/199)
- **항목별 수정**: 검토에 걸린 항목만 다시 생성하고, 수정 횟수를 제한하며, 원문 근거·비교·요약과 다른 항목은 보존합니다. [#251](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)
- **통합 점검과 출력**: 공식 안내 인쇄·FAQ 출력과 통합 소비 검수를 정리했습니다. [#248](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/248) · [#265](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/265)

## 실행 방법

웹 작업실은 `apps/web`에서 실행합니다. Node.js 24에서 의존성 설치와 빌드, 개발 서버 응답을 확인했습니다. 화면 위쪽에서 "계약 fixture"를 선택하면 예시 자료로 둘러볼 수 있습니다.

```sh
cd apps/web
npm ci
npm run build
npm run dev      # http://127.0.0.1:5173
```

API 서버와 작업실 서버는 Python 3.11과 `uv`를 사용합니다. 실행 순서는 [apps/web/README.md](apps/web/README.md)에 있으며, 이 서버들은 직접 실행해 확인하지 않았습니다.

## 구조

```text
apps/
├─ web/        React + Vite 기획 작업실
├─ api/        작업실 API
└─ mcp/        MCP 서버
packages/
├─ core/       판단 코어 (근거 검사, 수정 한도)
└─ contracts/  JSON Schema 공통 계약
skills/        단계별 Skill (need_extract, product_compare, review_revision 등)
data/ evals/   자료와 평가
docs/          설계·운영 문서
```

## 참고

- 팀 원본 저장소: [2026-LG-kitchen-chicken-team/lg-ax-2026](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026)
- 개발·검증 하네스: [unknownamed/lg-ax-harness](https://github.com/unknownamed/lg-ax-harness) · 제품 설치 안내: [unknownamed/lg-ax-agent](https://github.com/unknownamed/lg-ax-agent)
- 기존 팀 README: [보기](https://github.com/unknownamed/lg-ax-2026/blob/eab85d48385f965eef48c07a6cdd8f6fd9851c62/README.md)
