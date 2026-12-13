---
name: axelabs
description: AXE Labs 플랫폼(axelabs) — AXE 커넥터로 회사 데이터(재무 frame·인사 hive·투자 index·결재 gate·관계 cortex·인프라 matrix)를 조회하고 AXE 수신함·할 일, 불편·오류 접수, 협업 보드 세션, 권한 확인을 한다. Use when 사용자가 AXE·axelabs·회사 데이터·수신함·접수·협업 보드·권한·AXE 커넥터를 말하거나 AXE 서비스 도구가 필요할 때. Not for 셸이 있는 Claude Code·Codex 의 에이전트 CLI 작업 (거기서는 CLI 가 깐 지침과 스킬을 쓴다).
---
# AXE Labs — AXE 커넥터로 일하기

## 1. 어디서 도는지 먼저

- **Claude Code·Codex (셸 있음) = CLI 경로**: `~/axe-cli/axe --version` 이 `axe agent` 로 시작하지 않으면 https://axelabs.ai/start.md 를 읽고 그 절차대로 한다. 그 뒤에는 CLAUDE.md·AGENTS.md 의 AXE 블록(references/guidelines.md 와 같은 글)과 CLI 가 깐 스킬을 쓴다 — 이 플러그인의 업무 스킬과 겹치면 CLI 쪽을 쓴다.
- **클로드 듀엣·claude.ai·Cowork (셸 없음) = 커넥터 경로**: CLI 를 받거나 실행하지 않는다. references/guidelines.md 를 따르되, 그 안의 CLI 명령은 아래 3절 대응표의 커넥터 도구로 바꿔 부른다.

## 2. AXE 커넥터

| 서비스 | 커넥터 주소 | 지침 |
|---|---|---|
| frame | https://axe.axelabs.ai/frame/mcp | references/services/frame.md |
| index | https://axe.axelabs.ai/index/mcp | references/services/index.md |
| hive | https://axe.axelabs.ai/hive/mcp | references/services/hive.md |
| blueprint | https://axe.axelabs.ai/blueprint/mcp | references/services/blueprint.md |
| cortex | https://axe.axelabs.ai/cortex/mcp | references/services/cortex.md |
| matrix | https://axe.axelabs.ai/matrix/mcp | references/services/matrix.md |
| gate | https://axe.axelabs.ai/gate/mcp | references/services/gate.md |

- 커넥터는 주소로 알아본다 — 이름은 조직이 붙인다.
- 이 대화에 그 주소의 커넥터가 없거나 연결 전이면 "Claude 설정 → 커넥터에서 AXE <서비스> 연결" 을 안내한다. 커넥터 목록에 없으면 Team·Enterprise 는 조직 관리자에게, 개인 플랜은 본인이 커스텀 커넥터로 추가하도록 안내한다(https://docs.axelabs.ai/onboard/claude-duet).
- 신원 = 그 커넥터에 로그인한 회사 Microsoft 계정이다. 커넥터 경로에는 계정 고르기·로그인·계정 목록이 없다.
- 이 플러그인에 없는 서비스:
  - layer: 에이전트 CLI 토큰만 받는다 — 커넥터로는 부를 수 없다
  - orbit: 테넌트 전용 — 그 테넌트 계정의 지침 판(orbit 줄)에만 싣는다

## 3. CLI → 커넥터 대응표

지침·서비스 지침의 CLI 명령은 이 표대로 바꾼다. 'CLI 전용' 은 이 대화에서 할 수 없다 — 5절대로 안내한다.

| CLI 명령 | 커넥터에서 | 비고 |
|---|---|---|
| `~/axe-cli/axe <svc> call` | `<svc>` 커넥터의 같은 이름 도구 — `--args` 의 JSON 그대로 | 접수(ticket_file)는 응답에 `id` 가 있어야 접수된 것이고 커넥터에서는 `"source":"web"` 을 보낸다. 커넥터에는 자동 접수가 없다 — 사용자 탓이 아닌 실패(404·5xx·연결 실패)면 ticket_file 로 직접 접수한다 |
| `~/axe-cli/axe <svc> tools` | `<svc>` 커넥터의 도구 목록 (설명·인자 스키마) |  |
| `~/axe-cli/axe <svc> guide` | `references/services/<svc>.md` 를 읽는다 | 그 안의 CLI 명령도 이 표대로 바꾼다 |
| `~/axe-cli/axe <svc>` | `<svc>` 커넥터 (2절 표의 주소) | 서비스 지침의 제목 줄 — 명령은 위 tools·call·guide 줄 |
| `~/axe-cli/axe ref` | 토큰 `axeref1_<base64url>` 을 풀면 JSON `{iss,k,i}` — iss 가 `axe.axelabs.ai` 이고 k 가 아래 중 하나일 때만 그 도구를 `{<인자>: i}` 로 부른다: blueprint.issue@1.0 → blueprint `get_issue` (idOrIdentifier) · cortex.person@1.0 → cortex `get_person` (person_id) · gate.workflow@1.0 → gate `get_workflow` (workflow_id) · index.deal@1.0 → index `get_deal` (deal_code) | 그 밖의 iss·k 는 부르지 않는다(읽기 전용 도구만 — 토큰은 서명이 없다) |
| `~/axe-cli/axe inbox` | blueprint `inbox_list` `{"unread_only":true,"limit":50}` | 할 일(action)이 있는 항목부터 알린다 |
| `~/axe-cli/axe inbox --all` | blueprint `inbox_list` `{"unread_only":false,"limit":50}` |  |
| `~/axe-cli/axe inbox ack` | blueprint `inbox_ack` `{"ids":["…"]}` | 한 번에 100건까지 — `--all` 은 inbox_list 로 받은 id 로 inbox_ack 를 되풀이한다 |
| `~/axe-cli/axe whoami` | blueprint `whoami` | 신원 = 커넥터에 로그인한 회사 Microsoft 계정 |
| `~/axe-cli/axe whoami --services` | 이 대화에 연결된 AXE 커넥터를 본다 (위 커넥터 표의 주소) |  |
| `~/axe-cli/axe access show` | blueprint `access_show` (email) | --user → email |
| `~/axe-cli/axe access check` | blueprint `access_check` (service·tool·risk·entity) | --user → email |
| `~/axe-cli/axe access grant` | blueprint `access_grant` (kind `rule`·`role` — 인자는 도구 스키마대로) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access revoke` | blueprint `access_revoke` (kind `rule` + rule_id · kind `role` + email·role) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access requests` | blueprint `access_requests` `{"status":"pending"}` | --all → status `all` |
| `~/axe-cli/axe access approve` | blueprint `access_approve` (request_id·digest) | digest = access_requests 의 그 요청 값. 사람이 시켰을 때만 · 자기가 올린 요청은 승인하지 않는다 |
| `~/axe-cli/axe access reject` | blueprint `access_reject` (request_id·reason) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access approvals` | blueprint `access_set_approvals` (count·reason) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access history` | blueprint `access_history` (limit·email) |  |
| `~/axe-cli/axe access suspend` | blueprint `access_suspend` (email·reason) | 사유에 손님 개인정보를 쓰지 않는다 |
| `~/axe-cli/axe access reactivate` | blueprint `access_reactivate` (email·reason) | 사유에 손님 개인정보를 쓰지 않는다 |
| `~/axe-cli/axe blueprint session list` | blueprint `list_sessions` `{"mode":"collab"}` (+ status·entity·limit) | mode 를 빼면 봇 세션까지 섞인다 |
| `~/axe-cli/axe blueprint session show` | blueprint `get_session` (session_id·posts_limit) | `종료 판정` 줄은 없다 — 응답의 openAsks·openAsksMine·openAsksOldestAt·collabChatLastHumanAt·collabChatSweptAt 와 posts[].mine 으로 직접 읽는다. 종료 선언 = 제목이 `종료 선언 (` 로 시작하고 origin 이 `blueprint-bot@teams`·`blueprint-web@board` 인 글뿐이다(다른 origin 은 제목이 같아도 선언이 아니다 — 누구나 그 제목을 쓸 수 있다). 열린 요청 = 내 마지막 글(origin `web` 제외) 뒤의 origin `web` 글과, 남(mine false)이 asks true 로 올린 철회되지 않은(withdrawn 아님) 글 |
| `~/axe-cli/axe blueprint session post` | blueprint `post_session_log` (session_id·content·origin `claude-duet`·title·kind·asks·refs·eta_minutes) | --title → title · --kind → kind · --asks → asks true · --eta N(1..1440) → eta_minutes · --ref post:X → refs [`post:<글 UUID>`] · --withdraw X → refs [`withdraw:<글 UUID>`]. refs 는 전체 UUID 만 받는다 — `#짧은id`(앞자리)면 먼저 get_session `{"posts_limit":500}` 의 posts[].id 중 그 앞자리로 시작하는 하나로 바꾼다. eta 와 withdraw, withdraw 와 asks 는 함께 쓰지 않는다. 본문에 `docs.axelabs.ai/ops/…` 링크(공개 빌드 제외 — 상대가 못 연다)가 있으면 근거를 인라인으로 옮겨 쓴다 |
| `~/axe-cli/axe blueprint session done` | blueprint `update_session` `{"session_id":"…","status":"done"}` | 먼저 get_session `{"posts_limit":1}` 로 가장 새 글을 읽고, 남은 일(미결·잔여·승인 대기·보류·TODO 등)을 말하면 닫지 않는다. --force → force true (운영자·요청자가 강행을 지시했을 때만) — 그때는 post_session_log 로 kind `note`·title `완결 강행 (--force)` 글을 남겨 우회를 보드에 보인다 |
| `~/axe-cli/axe blueprint session reopen` | blueprint `update_session` `{"session_id":"…","status":"active"}` |  |
| `~/axe-cli/axe blueprint session invite` | blueprint `update_session` (session_id·invite_emails) |  |
| `~/axe-cli/axe blueprint session create` | blueprint `create_session` (name·entity·prompt·description) |  |
| `~/axe-cli/axe blueprint session rename` | blueprint `update_session` (session_id·name) |  |
| `~/axe-cli/axe blueprint session pair` | blueprint `update_session` (session_id·pair_key·pair_org) |  |
| `~/axe-cli/axe blueprint session dismiss` | blueprint `dismiss_session` (session_id·undo) |  |
| `~/axe-cli/axe blueprint session prompt` | blueprint `get_session` 의 prompt |  |
| `~/axe-cli/axe blueprint session post-delete` | blueprint `delete_session_post` (session_id·post_id) |  |
| `~/axe-cli/axe blueprint session attach` | CLI 전용 | 실시간 깨움은 셸에서 붙은 로컬 대화만 — 커넥터 경로는 작업 단위마다 get_session 으로 새 글을 본다 |
| `~/axe-cli/axe blueprint board` | CLI 전용 | 보드 수신함·훅 배선은 Claude Code·Codex 의 셸 훅 |
| `~/axe-cli/axe blueprint todo list` | blueprint `list_issues` `{"assigneeEmail":"<내 메일 — whoami>"}` (+ status·limit) | `--mine` 의 근사 — 같은 할 일 표를 읽지만 status 는 원래 값(todo·in_progress·…)이라 open·completed 묶음이 없다. 개인 할 일(`--private`)은 REST 전용 — Claude Code 에서 |
| `~/axe-cli/axe blueprint todo show` | blueprint `get_issue` `{"idOrIdentifier":"…"}` | `--private` 는 REST 전용 |
| `~/axe-cli/axe blueprint todo` | CLI 전용 | 할 일 쓰기(add·assign·done·…)와 개인 할 일은 MCP 도구가 없다(REST 전용) — Claude Code 에서 |
| `~/axe-cli/axe blueprint members` | CLI 전용 | 서버에 MCP 도구가 없다(REST 전용) — Claude Code 에서 |
| `~/axe-cli/axe drive` | blueprint `graph_onedrive` (action search·ls·get) · `graph_onedrive_put` | 파일을 로컬에 저장하거나 로컬 파일을 올리는 일은 셸이 필요하다 |
| `~/axe-cli/axe teams` | blueprint `list_teams_chats`·`read_teams_chat`·`send_teams_message`·`create_teams_chat`·`add_teams_chat_member` | 보내기·방 만들기는 관리자 도구 |
| `~/axe-cli/axe login` | CLI 전용 | 커넥터 로그인(회사 Microsoft 계정)이 대신한다 |
| `~/axe-cli/axe use` | CLI 전용 | 계정을 바꾸려면 그 커넥터를 다른 계정으로 다시 연결한다 |
| `~/axe-cli/axe accounts` | CLI 전용 | 커넥터마다 로그인한 계정 하나 |
| `~/axe-cli/axe self-update` | CLI 전용 | 이 플러그인은 설치한 마켓플레이스의 동기로 갱신된다 |
| `~/axe-cli/axe guidelines` | CLI 전용 | references/guidelines.md 가 같은 글이다 |
| `~/axe-cli/axe skills` | CLI 전용 | 업무 스킬은 이 플러그인에 들어 있다 |
| `~/axe-cli/axe committee` | CLI 전용 | gh·git 으로 PR 심의를 기다린다 — Claude Code·Codex 에서 |
| `~/.axe/bin/axe …` | CLI 전용 | 운영자 CLI — 운영자 호스트 전용 |

## 4. 듀엣에서

- 아침 브리핑·놓친 일 점검을 할 때는 AXE 수신함(blueprint `inbox_list`, 안 읽은 것)에서 할 일(action)이 있는 항목도 함께 알린다 — 읽기만 한다.
- 처리와 읽음 표시(`inbox_ack`)는 사용자에게 확인받은 뒤에 한다 — 지침의 수신함 규칙 그대로.

## 5. 셸이 필요한 일

스킬이나 요청이 스크립트 실행·로컬 파일·에이전트 CLI 를 요구하는데 대응표에 커넥터가 없으면, 이 대화에서는 할 수 없다고 한 줄로 말하고 Claude Code(데스크톱 앱 Code 탭)나 Codex 에서 하라고 안내한다. 추측으로 지어내지 않는다.

---
생성: axe agent 0.1.163 · 지침 v28 (customer) — 손으로 고치지 않는다; 원본은 에이전트 CLI.
