---
name: axelabs
description: AXE Labs 플랫폼(axelabs) — AXE 커넥터로 회사 데이터(재무 frame·인사 hive·투자 index·결재 gate·관계 cortex·인프라 matrix)를 조회하고 AXE 수신함·할 일, 불편·오류 접수, 협업 보드 세션, 권한 확인을 한다. Use when 사용자가 AXE·axelabs·회사 데이터·수신함·접수·협업 보드·권한·AXE 커넥터를 말하거나 AXE 서비스 도구가 필요할 때. Not for 셸이 있는 Claude Code·Codex 의 에이전트 CLI 작업 (거기서는 CLI 가 깐 지침과 스킬을 쓴다).
---
# AXE Labs — AXE 커넥터로 일하기

## 1. 어디서 도는지 먼저

- **Claude Code·Codex (셸 있음) = CLI 경로**: `~/axe-cli/axe --version` 이 `axe agent` 로 시작하지 않으면 https://axelabs.ai/start.md 를 읽고 그 절차대로 한다. 그 뒤에는 CLAUDE.md·AGENTS.md 의 AXE 블록(references/guidelines.md 와 같은 글)과 CLI 가 깐 스킬을 쓴다 — 이 플러그인의 업무 스킬과 겹치면 CLI 쪽을 쓴다.
- **클로드 듀엣·claude.ai·Cowork (셸 없음) = 커넥터 경로**: CLI 를 받거나 실행하지 않는다. references/guidelines.md 를 따르되, 그 안의 CLI 명령은 아래 3절 대응표의 커넥터 도구로 바꿔 부른다.

## 2. AXE 커넥터

- **AXE 커넥터 하나면 된다**: https://axelabs.ai/mcp — 이 플러그인에 `AXE` 로 들어 있다. 플러그인을 설치한 뒤 플러그인 페이지의 커넥터에서 AXE 를 연결하고 AXE 계정(회사 Microsoft 계정)으로 로그인하면 된다. Team·Enterprise 는 조직 Owner 가 한 번 추가하면 구성원이 각자 연결한다.
- 서비스는 `axe_call`(호출)·`axe_tools`(도구 목록)의 `service` 로 부른다. 수신함·접수·협업 보드·할 일처럼 3절 표에 'AXE 커넥터 `<도구>`' 로 적힌 도구는 이 커넥터에 바로 있다.
- `axe_tools` 는 기본으로 도구 이름만 돌려준다 — 한 도구의 설명·인자 스키마는 `tool` 에 그 이름을, 키워드로 좁히려면 `query` 를 준다.
- 이 대화에 AXE 커넥터가 없거나 연결 전이면 "플러그인(AXE Labs) 페이지 또는 Claude 설정 → 커넥터에서 AXE 커넥터(https://axelabs.ai/mcp) 연결" 을 안내한다. Team·Enterprise 에서 보이지 않으면 조직 Owner 에게 요청하도록 안내한다(https://docs.axelabs.ai/onboard/claude-duet).
- 예전에 https://axe.axelabs.ai/blueprint/mcp 로 추가한 커스텀 커넥터도 같은 도구로 그대로 동작한다 — 새로 설치할 때는 AXE 커넥터(https://axelabs.ai/mcp)를 쓴다. 둘 다 연결돼 있으면 같은 도구가 두 번 보이니 하나만 둔다.
- 신원 = AXE 커넥터에 로그인한 계정이다. 다른 AXE 계정도 쓸 수 있다: `axe_accounts` 로 쓸 수 있는 계정을 보고, 없으면 `axe_link_account` 로 연동을 요청한다(그 계정 주인이 링크를 열어 그 계정으로 로그인해 승인해야 한다). 그다음 `axe_call`·`axe_tools` 의 `account` 에 그 메일을 준다 — 대화에 고정되지 않으니 매 호출에 준다. 끊기는 `axe_unlink_account`. 연동은 승인 뒤 90일 유효하고 회사마다 사람 계정 하나만 연동된다.
- AXE 커넥터는 에이전트 CLI 로그인처럼 그 계정 회사에 개통된 서비스를 부른다(`axe_accounts` 의 `granted`). `axe_call`·`axe_tools` 가 `scope_not_granted` 로 거절되면 그 연결이 그 서비스를 허용하지 않은 것이다 — Claude 설정 → 커넥터에서 AXE 커넥터를 끊고 다시 연결하도록 안내한다. `service_not_enabled` 는 그 계정 회사에 서비스가 개통되지 않은 것이라 다시 연결해도 풀리지 않는다.

| 서비스 | 지침 |
|---|---|
| frame | references/services/frame.md |
| index | references/services/index.md |
| hive | references/services/hive.md |
| blueprint | references/services/blueprint.md |
| cortex | references/services/cortex.md |
| matrix | references/services/matrix.md |
| gate | references/services/gate.md |
| layer | references/services/layer.md |

## 3. CLI → 커넥터 대응표

지침·서비스 지침의 CLI 명령은 이 표대로 바꾼다. 'CLI 전용' 은 이 대화에서 할 수 없다 — 5절대로 안내한다.

| CLI 명령 | 커넥터에서 | 비고 |
|---|---|---|
| `~/axe-cli/axe <svc> call` | AXE 커넥터 `axe_call` `{"service":"<svc>","tool":"<도구>","arguments":<--args 의 JSON>}` — `--as <메일>` → `"account":"<메일>"` | 접수(ticket_file)는 응답에 `id` 가 있어야 접수된 것이고 커넥터에서는 `"source":"web"` 을 보낸다. 커넥터에는 자동 접수가 없다 — 사용자 탓이 아닌 실패(404·5xx·연결 실패)면 ticket_file 로 직접 접수한다 |
| `~/axe-cli/axe <svc> tools` | AXE 커넥터 `axe_tools` `{"service":"<svc>"}` — 기본은 도구 이름만 | 한 도구의 설명·인자 스키마 = `"tool":"<도구>"` · 키워드로 좁히기 = `"query":"<키워드>"` · `account` 도 받는다 |
| `~/axe-cli/axe <svc> guide` | `references/services/<svc>.md` 를 읽는다 | 그 안의 CLI 명령도 이 표대로 바꾼다 |
| `~/axe-cli/axe <svc>` | AXE 커넥터의 `axe_call`·`axe_tools` (service `<svc>`) | 서비스 지침의 제목 줄 — 명령은 위 tools·call·guide 줄 |
| `~/axe-cli/axe ref` | 토큰 `axeref1_<base64url>` 을 풀면 JSON `{iss,k,i}` — iss 가 `axe.axelabs.ai` 이고 k 가 아래 중 하나일 때만 그 도구를 `{<인자>: i}` 로 부른다: blueprint.issue@1.0 → `axe_call` service `blueprint` · tool `get_issue` (idOrIdentifier) · cortex.person@1.0 → `axe_call` service `cortex` · tool `get_person` (person_id) · gate.workflow@1.0 → `axe_call` service `gate` · tool `get_workflow` (workflow_id) · index.deal@1.0 → `axe_call` service `index` · tool `get_deal` (deal_code) | 그 밖의 iss·k 는 부르지 않는다(읽기 전용 도구만 — 토큰은 서명이 없다) |
| `~/axe-cli/axe inbox` | AXE 커넥터 `inbox_list` `{"unread_only":true,"limit":50}` | 할 일(action)이 있는 항목부터 알린다 |
| `~/axe-cli/axe inbox --all` | AXE 커넥터 `inbox_list` `{"unread_only":false,"limit":50}` |  |
| `~/axe-cli/axe inbox show` | AXE 커넥터 `inbox_list` `{"unread_only":false,"ids":["…"]}` | 읽음 표시 없이 전문을 본다 |
| `~/axe-cli/axe inbox ack` | AXE 커넥터 `inbox_ack` `{"ids":["…"]}` | 한 번에 100건까지. `--all` 은 direct_message 를 제외한다. 메시지는 전문 전달 후 한 건씩 확인한다. in_progress 는 다른 대화가 처리 중이라 남긴 것 |
| `~/axe-cli/axe inbox claim` | CLI 전용 | 집기는 대화 id 를 아는 셸의 로컬 대화(Claude Code·Codex)만 — 커넥터 경로는 할 일 있는 알림을 처리하지 않고 사용자에게 알린다(처리는 Claude Code·Codex 에서) |
| `~/axe-cli/axe inbox attach` | CLI 전용 | 실시간 깨움은 셸에서 붙은 로컬 대화만 — 커넥터 경로는 작업 단위마다 inbox_list 로 새 알림을 본다 |
| `~/axe-cli/axe inbox send` | AXE 커넥터 `inbox_send_message` `{"recipient_email":"…","body":"…","request_id":"<새 UUID v4>"}` | AXE 메시지가 기본이고 할 일은 만들지 않는다. 결과를 모르면 같은 request_id 로 다시 부른다. Teams·메일은 사람이 그 이름을 말했을 때만 |
| `~/axe-cli/axe whoami` | AXE 커넥터 `whoami` | 신원 = AXE 커넥터에 로그인한 회사 Microsoft 계정 |
| `~/axe-cli/axe whoami --services` | AXE 커넥터 `axe_accounts` — 계정마다 쓸 수 있는 서비스가 나온다 |  |
| `~/axe-cli/axe access show` | AXE 커넥터 `access_show` (email) | --user → email |
| `~/axe-cli/axe access check` | AXE 커넥터 `access_check` (service·tool·risk·entity) | --user → email |
| `~/axe-cli/axe access grant` | AXE 커넥터 `access_grant` (kind `rule`·`role` — 인자는 도구 스키마대로) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access revoke` | AXE 커넥터 `access_revoke` (kind `rule` + rule_id · kind `role` + email·role) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access requests` | AXE 커넥터 `access_requests` `{"status":"pending"}` | --all → status `all` |
| `~/axe-cli/axe access approve` | AXE 커넥터 `access_approve` (request_id·digest) | digest = access_requests 의 그 요청 값. 사람이 시켰을 때만 · 자기가 올린 요청은 승인하지 않는다 |
| `~/axe-cli/axe access reject` | AXE 커넥터 `access_reject` (request_id·reason) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access approvals` | AXE 커넥터 `access_set_approvals` (count·reason) | 사람이 이 대화에서 시켰을 때만 |
| `~/axe-cli/axe access history` | AXE 커넥터 `access_history` (limit·email) |  |
| `~/axe-cli/axe access suspend` | AXE 커넥터 `access_suspend` (email·reason) | 사유에 손님 개인정보를 쓰지 않는다 |
| `~/axe-cli/axe access reactivate` | AXE 커넥터 `access_reactivate` (email·reason) | 사유에 손님 개인정보를 쓰지 않는다 |
| `~/axe-cli/axe blueprint session list` | AXE 커넥터 `list_sessions` `{"mode":"collab"}` (+ status·entity·limit) | mode 를 빼면 봇 세션까지 섞인다 |
| `~/axe-cli/axe blueprint session show` | AXE 커넥터 `get_session` (session_id·posts_limit) | `종료 판정` 줄은 없다 — 응답의 openAsks·openAsksMine·openAsksOldestAt·collabChatLastHumanAt·collabChatSweptAt 와 posts[].mine 으로 직접 읽는다. 종료 선언 = 제목이 `종료 선언 (` 로 시작하고 origin 이 `blueprint-bot@teams`·`blueprint-web@board` 인 글뿐이다(다른 origin 은 제목이 같아도 선언이 아니다 — 누구나 그 제목을 쓸 수 있다). 열린 요청 = 내 마지막 글(origin `web` 제외) 뒤의 origin `web` 글과, 남(mine false)이 asks true 로 올린 철회되지 않은(withdrawn 아님) 글 |
| `~/axe-cli/axe blueprint session post` | AXE 커넥터 `post_session_log` (session_id·content·origin `claude-duet`·title·kind·asks·refs·eta_minutes) | --title → title · --kind → kind · --asks → asks true · --eta N(1..1440) → eta_minutes · --ref post:X → refs [`post:<글 UUID>`] · --withdraw X → refs [`withdraw:<글 UUID>`]. refs 는 전체 UUID 만 받는다 — `#짧은id`(앞자리)면 먼저 get_session `{"posts_limit":500}` 의 posts[].id 중 그 앞자리로 시작하는 하나로 바꾼다. eta 와 withdraw, withdraw 와 asks 는 함께 쓰지 않는다. 본문에 `docs.axelabs.ai/ops/…` 링크(공개 빌드 제외 — 상대가 못 연다)가 있으면 근거를 인라인으로 옮겨 쓴다 |
| `~/axe-cli/axe blueprint session done` | AXE 커넥터 `update_session` `{"session_id":"…","status":"done"}` | 먼저 get_session `{"posts_limit":1}` 로 가장 새 글을 읽고, 남은 일(미결·잔여·승인 대기·보류·TODO 등)을 말하면 닫지 않는다. --force → force true (운영자·요청자가 강행을 지시했을 때만) — 그때는 post_session_log 로 kind `note`·title `완결 강행 (--force)` 글을 남겨 우회를 보드에 보인다 |
| `~/axe-cli/axe blueprint session reopen` | AXE 커넥터 `update_session` `{"session_id":"…","status":"active"}` |  |
| `~/axe-cli/axe blueprint session invite` | AXE 커넥터 `update_session` (session_id·invite_emails) |  |
| `~/axe-cli/axe blueprint session create` | AXE 커넥터 `create_session` (name·entity·prompt·description) |  |
| `~/axe-cli/axe blueprint session rename` | AXE 커넥터 `update_session` (session_id·name) |  |
| `~/axe-cli/axe blueprint session pair` | AXE 커넥터 `update_session` (session_id·pair_key·pair_org) |  |
| `~/axe-cli/axe blueprint session dismiss` | AXE 커넥터 `dismiss_session` (session_id·undo) |  |
| `~/axe-cli/axe blueprint session prompt` | AXE 커넥터 `get_session` 의 prompt |  |
| `~/axe-cli/axe blueprint session post-delete` | AXE 커넥터 `delete_session_post` (session_id·post_id) |  |
| `~/axe-cli/axe blueprint session attach` | CLI 전용 | 실시간 깨움은 셸에서 붙은 로컬 대화만 — 커넥터 경로는 작업 단위마다 get_session 으로 새 글을 본다 |
| `~/axe-cli/axe blueprint board` | CLI 전용 | 보드 수신함·훅 배선은 Claude Code·Codex 의 셸 훅 |
| `~/axe-cli/axe blueprint todo list` | AXE 커넥터 `list_issues` `{"assigneeEmail":"<내 메일 — whoami>"}` (+ status·limit) | `--mine` 의 근사 — 같은 할 일 표를 읽지만 status 는 원래 값(todo·in_progress·…)이라 open·completed 묶음이 없다. 개인 할 일(`--private`) → AXE 커넥터 `list_personal_todos` |
| `~/axe-cli/axe blueprint todo show` | AXE 커넥터 `get_issue` `{"idOrIdentifier":"…"}` | `--private` → `list_personal_todos` 에서 그 id 를 본다 |
| `~/axe-cli/axe blueprint todo add` | AXE 커넥터 `create_issue` (인자는 도구 스키마대로) | `--private` → `add_personal_todo`. 담당자·시킨 사람은 사람이 말한 대로만 |
| `~/axe-cli/axe blueprint todo assign` | AXE 커넥터 `update_issue` (담당자 — 인자는 도구 스키마대로) |  |
| `~/axe-cli/axe blueprint todo edit` | AXE 커넥터 `update_issue` (바꿀 값 — 인자는 도구 스키마대로) |  |
| `~/axe-cli/axe blueprint todo done` | AXE 커넥터 `update_issue` (완료 — 인자는 도구 스키마대로) | `--private` → `complete_personal_todo` |
| `~/axe-cli/axe blueprint todo` | CLI 전용 | 그 밖의 할 일 명령(reopen·move·cancel·merge·promote)은 커넥터 도구가 없다 — Claude Code 에서 |
| `~/axe-cli/axe blueprint members` | AXE 커넥터 `list_members` |  |
| `~/axe-cli/axe mail` | AXE 커넥터 `get_mail_identity`·`list_mail_folders`·`list_mail_messages`·`get_mail_message`·`prepare_mail_move`·`get_mail_operation`·`execute_mail_move`·`cancel_mail_operation` | 메일 첨부를 frame 증빙으로 올리기 = AXE 커넥터 `axe_mail_attachments_to_frame` — 한 번에 20건까지, 응답에 `remaining` 이 있으면 그것으로 다시 부른다. 메일 옮기기 실행은 메일함 주인이 이 대화에서 승인한 뒤에만 |
| `~/axe-cli/axe drive` | AXE 커넥터 `graph_onedrive` (action search·ls·get) · `graph_onedrive_put` | 파일을 로컬에 저장하거나 로컬 파일을 올리는 일은 셸이 필요하다 |
| `~/axe-cli/axe teams` | AXE 커넥터 `list_teams_chats`·`read_teams_chat`·`send_teams_message`·`create_teams_chat`·`add_teams_chat_member` | 보내기·방 만들기는 관리자 도구 — 사람이 Teams 를 말했을 때만 보낸다(기본은 AXE 메시지 `inbox send`) |
| `~/axe-cli/axe login` | AXE 커넥터 `axe_link_account` (email) | 다른 계정을 더할 때 — 그 계정 주인이 돌려받은 링크를 브라우저에서 그 계정으로 로그인해 승인해야 쓸 수 있다. 연동은 승인 뒤 90일 유효하고, 회사마다 사람 계정 하나만 연동된다. 커넥터 자체의 로그인은 회사 Microsoft 계정이 대신한다 |
| `~/axe-cli/axe use` | `axe_call`·`axe_tools` 의 `account` 에 그 계정 메일 | 대화에 고정되지 않는다 — 매 호출에 준다. 쓸 수 있는 계정 = `axe_accounts`. 빼면 커넥터에 로그인한 계정 |
| `~/axe-cli/axe accounts` | AXE 커넥터 `axe_accounts` | 연동 끊기 = `axe_unlink_account` (email) |
| `~/axe-cli/axe self-update` | CLI 전용 | 이 플러그인은 설치한 마켓플레이스의 동기로 갱신된다 |
| `~/axe-cli/axe guidelines` | CLI 전용 | references/guidelines.md 가 같은 글이다 |
| `~/axe-cli/axe skills` | CLI 전용 | 업무 스킬은 이 플러그인에 들어 있다 |
| `~/axe-cli/axe committee` | CLI 전용 | gh·git 으로 PR 심의를 기다린다 — Claude Code·Codex 에서 |
| `~/.axe/bin/axe …` | CLI 전용 | 운영자 CLI — 운영자 호스트 전용 |

## 4. 듀엣에서

- 아침 브리핑·놓친 일 점검을 할 때는 AXE 수신함(AXE 커넥터 `inbox_list`, 안 읽은 것)에서 할 일(action)이 있는 항목과 AXE 메시지(direct_message)도 함께 알린다 — 읽기만 한다.
- 처리와 읽음 표시(`inbox_ack`)는 사용자에게 확인받은 뒤에 한다 — 지침의 수신함 규칙 그대로.

## 5. 셸이 필요한 일

스킬이나 요청이 스크립트 실행·로컬 파일·에이전트 CLI 를 요구하는데 대응표에 커넥터가 없으면, 이 대화에서는 할 수 없다고 한 줄로 말하고 Claude Code(데스크톱 앱 Code 탭)나 Codex 에서 하라고 안내한다. 추측으로 지어내지 않는다.

---
생성: axe agent 0.1.199 · 지침 v38 (customer) — 손으로 고치지 않는다; 원본은 에이전트 CLI.
