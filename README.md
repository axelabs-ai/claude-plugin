# AXE Labs — Claude 플러그인 (공개 판)

[AXE Labs](https://axelabs.ai) 플랫폼을 클로드 듀엣·claude.ai·Cowork 에서 쓰기 위한 Claude 플러그인입니다. 설치하면 AXE 커넥터(`https://axelabs.ai/mcp`)가 함께 들어옵니다.

## 설치

1. claude.ai 또는 Claude 데스크톱 → **Customize → Plugins → Add → Add marketplace**
2. `axelabs-ai/claude-plugin` 입력 → **Sync automatically** 를 켜고 추가
3. 목록의 **AXE Labs** 플러그인을 Add
4. 플러그인 페이지의 **Connectors** 에서 **AXE** 를 연결하고 AXE 계정(회사 Microsoft 계정)으로 로그인합니다. Team·Enterprise 는 조직 Owner 가 한 번 추가하면 구성원이 각자 연결합니다.

Claude Code 에서는:

```
/plugin marketplace add axelabs-ai/claude-plugin
/plugin install axelabs@axelabs-public
```

예전에 `https://axe.axelabs.ai/blueprint/mcp` 로 추가한 커스텀 커넥터도 그대로 동작합니다 — 새로 설치할 때는 AXE 커넥터를 쓰고, 둘 다 연결돼 있으면 하나만 남기세요. 자세한 절차: https://docs.axelabs.ai/onboard/claude-duet

## 들어 있는 것

- AXE 커넥터 `AXE` — `https://axelabs.ai/mcp` (`.mcp.json`). 이 커넥터 하나로 수신함·접수·협업 보드·할 일과 회사 서비스(재무·인사·투자·결재·관계·인프라·문서)를 부릅니다.
- 핵심 스킬 `axelabs` — 공통 지침, CLI 명령 ↔ AXE 커넥터 도구 대응표, 서비스별 조회 지침
- 공개 업무 스킬 — 보고서 작성

## 데이터 처리 (Data handling)

- 플러그인은 지침(스킬)과 원격 MCP 커넥터 선언 하나(`AXE`, `https://axelabs.ai/mcp`)를 담습니다. 스스로 네트워크 호출을 하지 않습니다.
  The plugin contains instructions (skills) and declares one remote MCP connector (`AXE`, `https://axelabs.ai/mcp`). It makes no network calls of its own.
- 데이터는 AXE 커넥터로만 갑니다 — AXE Labs 가 운영하는 원격 MCP `https://axelabs.ai/mcp`. 신원은 그 커넥터에 로그인한 AXE 계정(회사 Microsoft 계정)입니다.
  Data goes only through the AXE connector, a remote MCP server operated by AXE Labs at `https://axelabs.ai/mcp`. The user signs in with their AXE account (company Microsoft account).
- 그 커넥터로 Claude 는 사용자가 볼 권한이 있는 회사 데이터(직원 이름·메일 같은 개인정보가 들어 있을 수 있음)를 읽고, 사용자가 시킬 때 기록(접수·수신함 읽음 표시·협업 보드 글·할 일)을 씁니다. AXE Labs 는 그 기록을 고객사와의 서비스 계약에 따라 보관합니다.
  Through that connector Claude reads company data the user is allowed to see (which can include personal data such as employees' names and emails) and, when the user asks, writes records (tickets, inbox acknowledgements, collaboration board posts, to-dos). AXE Labs retains those records under its service agreement with the customer organization.
- 셸이 있는 Claude Code 에서는 핵심 스킬이 https://axelabs.ai/start.md 를 안내합니다 — AXE 에이전트 CLI 를 설치하는 절차이고, 명령은 Claude Code 가 사용자 승인을 받아 실행합니다. 플러그인에는 실행 코드·훅·스크립트가 없습니다.
  In Claude Code (which has a shell) the core skill points to https://axelabs.ai/start.md, the procedure that installs the AXE agent CLI; Claude Code runs those commands with the user's approval. The plugin itself ships no executable code, hooks or scripts.
- 만 18세 미만 대상이 아닙니다. Not intended for users under 18.

[Privacy](https://axelabs.ai/privacy) · [Terms](https://axelabs.ai/terms)

`plugins/axelabs/` 는 AXE 에이전트 CLI(`axe plugin publish --public-edition`)가 생성합니다. 손으로 고치지 않습니다.
