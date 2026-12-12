# AXE Labs — Claude 플러그인 (공개 판)

[AXE Labs](https://axelabs.ai) 플랫폼을 클로드 듀엣·claude.ai·Cowork 에서 쓰기 위한 Claude 플러그인입니다.

## 설치

1. claude.ai 또는 Claude 데스크톱 → **Customize → Plugins → Add → Add marketplace**
2. `axelabs-ai/claude-plugin` 입력 → **Sync automatically** 를 켜고 추가
3. 목록의 **AXE Labs** 플러그인을 Add

플러그인이 AXE 데이터에 닿으려면 AXE 계정과 AXE 커넥터가 있어야 합니다. 커넥터 연결 방법과 확인 절차: https://docs.axelabs.ai/onboard/claude-duet

## 들어 있는 것

- 핵심 스킬 `axelabs` — 공통 지침, AXE 커넥터 표, CLI 명령 ↔ 커넥터 도구 대응표, 서비스별 조회 지침
- 공개 업무 스킬 — 보고서 작성

`plugins/axelabs/` 는 AXE 에이전트 CLI(`axe plugin publish --public-edition`)가 생성합니다. 손으로 고치지 않습니다.
