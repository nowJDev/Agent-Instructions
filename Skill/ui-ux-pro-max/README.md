# UI UX Pro Max 전역 설치와 사용

[스킬 인덱스](../README.md) · [분야별 선택](../BY-TASK.md) · [고정 원본](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills)

2026-12-20 확인 기준으로 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)의 커밋 `80fd422b1306cf0f0680810561858a2c22d9f877`에서 `.claude/skills/` 아래 독립 패키지 7개를 사용한다. 원본 저장소는 MIT이며 폰트 등 포함 자료와 `ui-styling/LICENSE.txt`의 별도 고지도 보존한다. CLI 배포용 사본은 중복 설치하지 않는다.

### 설치와 확인

1. [공통 설치 순서](../README.md#codex-web-skills)를 따라 고정 원본에서 각 항목의 폴더 전체를 가져온다. `.claude/skills`는 원본 저장소 내부 경로다. Codex에는 각 패키지를 제목과 같은 이름으로 설치한다.
2. Python 3에서 `ui-ux-pro-max` 설치 폴더를 기준으로 `python -B scripts/search.py "language learning app" --design-system`을 실행해 추천 결과를 확인한다. 저장 옵션을 지정하지 않으면 프로젝트에 디자인 파일을 만들지 않는다.
3. 새 세션에서 일곱 이름을 확인한다. Node.js·Python 도구와 외부 이미지 서비스의 준비 여부는 실행 항목별로 확인한다.

## banner-design

[원본 패키지 `banner-design`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/banner-design) · [분야별 안내](../BY-TASK.md#task-visual-design)

소셜 미디어·광고·웹·인쇄 배너의 크기, 문구와 이미지 배치를 설계한다. 사용 가능한 자산과 매체 규격을 확인한다.

## brand

[원본 패키지 `brand`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/brand) · [분야별 안내](../BY-TASK.md#task-visual-design)

브랜드의 어조·메시지와 시각적 정체성을 정리하고 여러 매체의 일관성을 확인한다.

## design

[원본 패키지 `design`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/design) · [분야별 안내](../BY-TASK.md#task-visual-design)

브랜드와 로고, 시각 자산, UI 스타일을 함께 설계한다. 외부 생성 도구는 연결 조건과 비용, 자료 전송 범위를 확인한다.

## design-system

[원본 패키지 `design-system`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/design-system) · [분야별 안내](../BY-TASK.md#task-web-ui)

색상·글꼴·간격을 토큰으로 구성하고 컴포넌트의 상태와 CSS 변수 규칙을 정리한다.

## slides

[원본 패키지 `slides`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/slides) · [분야별 안내](../BY-TASK.md#task-ppt)

발표 흐름과 슬라이드 배치를 설계해 반응형 HTML 발표 자료를 만든다. 차트 등 외부 의존성은 발표 환경에서 확인한다.

## ui-styling

[원본 패키지 `ui-styling`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/ui-styling) · [분야별 안내](../BY-TASK.md#task-web-ui)

Tailwind CSS와 shadcn/ui 기반의 스타일 및 접근성을 검토한다. 컴포넌트 설치 전 프로젝트의 기술 구성과 변경 범위를 확인한다.

## ui-ux-pro-max

[원본 패키지 `ui-ux-pro-max`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/80fd422b1306cf0f0680810561858a2c22d9f877/.claude/skills/ui-ux-pro-max) · [분야별 안내](../BY-TASK.md#task-web-ui)

요구사항으로 화면 스타일·색상·글꼴과 사용성 지침을 검색한다. `scripts/search.py`와 `data/`를 함께 사용한다.
