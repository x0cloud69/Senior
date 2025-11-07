# 독거노인 Support Agent

LLM 기반 케어/안부 체크, 가족 알림, 복지 안내를 제공하는 원스톱 에이전트.

## 문서
- 정보구조/유저플로우: docs/ia-userflows.md
- 아키텍처: docs/architecture.md
- ERD: docs/erd.md
- 시퀀스(체크인): docs/sequence-checkin.md
- 테스트 계획서: docs/test-plan.md
- OpenAPI: openapi/support-agent.yaml (Swagger 배포 자동)

## 로컬 실행(문서 전용 단계)
- Node 18+ 혹은 Python 3.10+ (선택)
- `npm i -g redoc-cli` 또는 `npx @redocly/cli preview-docs openapi/support-agent.yaml`

## 브랜치/릴리즈
- main: 보호, PR 필수 / develop: 통합
- Conventional Commits, Semantic Versioning
