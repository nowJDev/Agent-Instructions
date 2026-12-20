# Vercel Agent Skills 전역 설치와 사용

[스킬 인덱스](../README.md) · [분야별 선택](../BY-TASK.md) · [고정 원본](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills)

2026-12-20 확인 기준으로 [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)의 커밋 `18e8440f8e9eebe072fe1617bf19af957e942a97`에서 `skills/` 아래 독립 패키지 9개를 사용한다. 기존 [Claude Code 플러그인 기록](../_disabled/vercel/README.md)과는 출처가 다르다. 원본 README의 라이선스 표기는 MIT다.

### 설치와 확인

1. [공통 설치 순서](../README.md#codex-web-skills)를 따라 고정 원본에서 각 항목의 폴더 전체를 가져온다. 일부 폴더명에는 `vercel-`이 없다. 아래 각 절의 제목이 Codex 설치 이름이다.
2. `web-design-guidelines/references/command.md`의 SHA-256을 패키지의 `SKILL.md`와 대조한다. React 관련 패키지의 참고 자료와 `vercel-optimize`의 스크립트도 보존한다.
3. 새 세션에서 아홉 이름을 확인한다. CLI 설치, 인증, 계정 연결, 프로젝트 전송과 배포는 각각 요청과 실행 환경을 확인한 뒤 진행한다.

## vercel-composition-patterns

[원본 패키지 `composition-patterns`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/composition-patterns) · [분야별 안내](../BY-TASK.md#task-web-ui)

React의 컴포넌트 조합과 상태 공유 방식을 검토한다. 옵션이 계속 늘어나는 컴포넌트를 분리할 때 사용한다.

## deploy-to-vercel

[원본 패키지 `deploy-to-vercel`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/deploy-to-vercel) · [분야별 안내](../BY-TASK.md#task-deployment)

프로젝트 연결 상태와 팀을 확인해 Vercel 미리보기 배포를 안내한다. Git 연동 시 운영 브랜치 푸시는 운영 배포가 될 수 있다. 운영 반영은 별도 요청 범위에서 진행한다.

## vercel-react-best-practices

[원본 패키지 `react-best-practices`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/react-best-practices) · [분야별 안내](../BY-TASK.md#task-web-ui)

React·Next.js에서 데이터 요청 순서, 번들 크기, 렌더링 비용을 검토한다. 수정 전후를 같은 화면에서 비교한다.

## vercel-react-native-skills

[원본 패키지 `react-native-skills`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/react-native-skills) · [분야별 안내](../BY-TASK.md#task-web-ui)

React Native·Expo 앱의 목록, 애니메이션과 네이티브 UI 구현을 검토한다. 대상 플랫폼에서 확인한다.

## vercel-react-view-transitions

[원본 패키지 `react-view-transitions`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/react-view-transitions) · [분야별 안내](../BY-TASK.md#task-web-ui)

React 화면 전환과 애니메이션을 설계한다. 해당 React 버전의 API 지원과 동작 줄이기 설정을 확인한다.

## vercel-cli-with-tokens

[원본 패키지 `vercel-cli-with-tokens`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/vercel-cli-with-tokens) · [분야별 안내](../BY-TASK.md#task-deployment)

토큰 기반 Vercel CLI 작업을 안내한다. 대상 팀·권한을 확인하고 비밀값은 사용자의 인증 환경에서 관리한다.

## vercel-optimize

[원본 패키지 `vercel-optimize`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/vercel-optimize) · [분야별 안내](../BY-TASK.md#task-deployment)

Vercel의 비용과 성능을 지표와 프로젝트 코드로 분석한다. 동봉된 Node.js 스크립트는 분석 범위와 데이터 접근 권한을 확인한 뒤 실행한다.

## web-design-guidelines

[원본 패키지 `web-design-guidelines`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/web-design-guidelines) · [분야별 안내](../BY-TASK.md#task-web-ui)

UI 코드의 키보드 탐색, 접근성, 입력과 시각적 피드백을 검토한다. 동봉된 `references/command.md`를 읽고 발견 위치를 파일과 줄 번호로 보고한다.

## writing-guidelines

[원본 패키지 `writing-guidelines`](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/writing-guidelines) · [분야별 안내](../BY-TASK.md#task-documents)

문서의 문체와 표현을 Vercel 작성 지침에 맞춰 검토한다. 검토할 파일과 지침 출처에 접근할 수 있는지 먼저 확인한다.
