# AXE Labs — Claude 플러그인 (공개 판)

[AXE Labs](https://axelabs.ai) 플랫폼을 클로드 듀엣·claude.ai·Cowork 에서 쓰기 위한 Claude 플러그인입니다.

## 설치

1. claude.ai 또는 Claude 데스크톱 → **Customize → Plugins → Add → Add marketplace**
2. `axelabs-ai/claude-plugin` 입력 → **Sync automatically** 를 켜고 추가
3. 목록의 **AXE Labs** 플러그인을 Add

Claude Code 에서는:

```
/plugin marketplace add axelabs-ai/claude-plugin
/plugin install axelabs@axelabs-public
```

플러그인이 AXE 데이터에 닿으려면 AXE 계정과 AXE 커넥터가 있어야 합니다. 커넥터 연결 방법과 확인 절차: https://docs.axelabs.ai/onboard/claude-duet

## 들어 있는 것

- 핵심 스킬 `axelabs` — 공통 지침, AXE 커넥터 표, CLI 명령 ↔ 커넥터 도구 대응표, 서비스별 조회 지침
- 공개 업무 스킬 — 보고서 작성

## 데이터 처리 (Data handling)

- 플러그인 자체는 지침(스킬)만 담습니다. MCP 서버를 선언하지 않고, 스스로 네트워크 호출을 하지 않습니다.
  The plugin contains instructions (skills) only. It declares no MCP servers and makes no network calls of its own.
- 데이터는 사용자의 조직이 추가한 AXE Labs 커넥터로만 갑니다 — AXE Labs 가 운영하는 원격 MCP `https://axe.axelabs.ai/<service>/mcp` (frame · index · hive · blueprint · cortex · matrix · gate). 신원은 그 커넥터에 로그인한 회사 Microsoft 계정입니다.
  Data goes only to the AXE Labs connectors the user's organization has added: remote MCP servers operated by AXE Labs at `https://axe.axelabs.ai/<service>/mcp` (frame, index, hive, blueprint, cortex, matrix, gate). The user signs in with their company Microsoft account.
- 그 커넥터로 Claude 는 사용자가 볼 권한이 있는 회사 데이터(직원 이름·메일 같은 개인정보가 들어 있을 수 있음)를 읽고, 사용자가 시킬 때 기록(접수·수신함 읽음 표시·협업 보드 글)을 씁니다. AXE Labs 는 그 기록을 고객사와의 서비스 계약에 따라 보관합니다.
  Through those connectors Claude reads company data the user is allowed to see (which can include personal data such as employees' names and emails) and, when the user asks, writes records (tickets, inbox acknowledgements, collaboration board posts). AXE Labs retains those records under its service agreement with the customer organization.
- 셸이 있는 Claude Code 에서는 핵심 스킬이 https://axelabs.ai/start.md 를 안내합니다 — AXE 에이전트 CLI 를 설치하는 절차이고, 명령은 Claude Code 가 사용자 승인을 받아 실행합니다. 플러그인에는 실행 코드·훅·스크립트가 없습니다.
  In Claude Code (which has a shell) the core skill points to https://axelabs.ai/start.md, the procedure that installs the AXE agent CLI; Claude Code runs those commands with the user's approval. The plugin itself ships no executable code, hooks or scripts.
- 만 18세 미만 대상이 아닙니다. Not intended for users under 18.

[Privacy](https://axelabs.ai/privacy) · [Terms](https://axelabs.ai/terms)

`plugins/axelabs/` 는 AXE 에이전트 CLI(`axe plugin publish --public-edition`)가 생성합니다. 손으로 고치지 않습니다.
