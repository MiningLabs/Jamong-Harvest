# Jamong-Harvest 글로벌 개발 환경 적용 가이드

이 문서는 Jamong-Harvest의 스킬, 템플릿, safety hook을 Jamong의 글로벌 AI 개발 환경에 적용하는 방법을 설명합니다.

> 원칙: 전역 설정은 영향 범위가 크므로 먼저 백업하고, 검증을 통과한 뒤 적용합니다.

---

## 1. 구성 요소

| 경로 | 용도 |
|------|------|
| `jamong/` | Jamong 개발 규칙 스킬 (`SKILL.md` + `references/`) |
| `no-ai-slop/` | 글쓰기 편집 스킬 (`SKILL.md` + `eval.md`) |
| `.claude-plugin/marketplace.json` | Claude Code 마켓플레이스 `jamong-harvest` (자체 플러그인 `jamong` + 외부 플러그인 출처) |
| `env/templates/CLAUDE.md` | Claude Code 프로젝트별 운영 규칙 템플릿 |
| `env/templates/AGENTS.md` | Codex/OMX 및 범용 에이전트 운영 규칙 템플릿 |
| `env/hooks/claude/block-sudo-bash.mjs` | Claude Code Bash PreToolUse 관리자 명령 차단 hook |
| `env/hooks/codex/block-sudo-bash.mjs` | Codex/OMX Bash PreToolUse 관리자 명령 차단 hook |

---

## 2. 스킬 설치

| 도구 | 방법 | 설치 대상 |
|------|------|-----------|
| Claude Code | 플러그인 마켓플레이스 `jamong-harvest` (권장) | 자체 스킬 + 외부 플러그인 |
| Codex | `npx skills` | 자체 스킬 |
| 공통 (`jamong`만) | curl + 릴리스 아카이브 | `jamong` |

### Claude Code — 플러그인 마켓플레이스 (권장)

이 저장소의 [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json)에 자체 스킬 플러그인 `jamong`과 함께 쓰는 외부 플러그인이 등록되어 있습니다. 마켓플레이스를 한 번 추가한 뒤 필요한 플러그인을 골라 설치합니다. 외부 플러그인은 이 저장소에 복사되어 있지 않고 설치 시 원본 저장소에서 직접 받습니다 ([10장](#10-외부-스킬플러그인)).

```bash
claude plugin marketplace add MiningLabs/Jamong-Harvest

# 자체 스킬 (jamong, no-ai-slop)
claude plugin install jamong@jamong-harvest

# 외부 플러그인 (필요한 것만)
claude plugin install oh-my-claudecode@jamong-harvest
claude plugin install agent-skills@jamong-harvest
claude plugin install humanize-korean@jamong-harvest
```

Claude Code 세션 안에서는 `/plugin install jamong --marketplace MiningLabs/Jamong-Harvest` 한 줄로도 설치할 수 있습니다 (Claude Code 2.1.275 이상).

플러그인 스킬은 플러그인 이름이 붙어 `/jamong:jamong`, `/jamong:no-ai-slop`으로 직접 호출합니다.

```bash
# 업데이트 / 삭제
claude plugin marketplace update jamong-harvest
claude plugin update jamong@jamong-harvest
claude plugin uninstall jamong@jamong-harvest
```

> **중복 설치 주의** — 같은 플러그인을 원본 마켓플레이스(`oh-my-claudecode@omc`, `agent-skills@addy-agent-skills`, `humanize-korean@im-not-ai`)로 이미 설치했다면 먼저 `claude plugin uninstall <플러그인>@<원본 마켓플레이스>`로 지운 뒤 설치합니다. `~/.claude/skills/`에 직접 복사하거나 npx로 링크한 `jamong`, `no-ai-slop`도 지웁니다.

### Codex — npx

[`skills` CLI](https://skills.sh/)로 자체 스킬을 `~/.agents/skills/<name>`에 설치합니다. `-a codex`만 지정하면 Claude Code 쪽(`~/.claude/skills`)에는 링크하지 않으므로 플러그인과 중복되지 않습니다.

```bash
# 설치 가능한 스킬 목록 확인
npx skills add MiningLabs/Jamong-Harvest --list

# 전체 설치 / 특정 스킬만 설치
npx skills add MiningLabs/Jamong-Harvest -g -y -s '*' -a codex
npx skills add MiningLabs/Jamong-Harvest -g -y -s no-ai-slop -a codex

# 업데이트 / 삭제
npx skills update -g
npx skills remove -g no-ai-slop
```

### curl로 설치 (`jamong`만)

GitHub Release의 `jamong.tar.gz`를 받아 스킬 경로에 바로 풉니다. 재설치(업데이트)도 같은 명령이며, 기존 `jamong` 폴더를 먼저 지워 이전 파일이 남지 않게 합니다.

**Claude Code**

```bash
rm -rf ~/.claude/skills/jamong && mkdir -p ~/.claude/skills && \
curl -fsSL https://github.com/MiningLabs/Jamong-Harvest/releases/latest/download/jamong.tar.gz | tar xz -C ~/.claude/skills
```

**Codex** (`~/.codex/skills`, `~/.agents/skills` 두 경로 모두 설치)

```bash
for d in ~/.codex/skills ~/.agents/skills; do
  rm -rf "$d/jamong" && mkdir -p "$d" && \
  curl -fsSL https://github.com/MiningLabs/Jamong-Harvest/releases/latest/download/jamong.tar.gz | tar xz -C "$d"
done
```

**Windows** (PowerShell, Windows 10 이상 기본 내장 `curl.exe`/`tar.exe` 사용)

```powershell
curl.exe -fsSL -o "$env:TEMP\jamong.tar.gz" https://github.com/MiningLabs/Jamong-Harvest/releases/latest/download/jamong.tar.gz
foreach ($d in "$HOME\.claude\skills", "$HOME\.codex\skills", "$HOME\.agents\skills") {
  Remove-Item -Recurse -Force "$d\jamong" -ErrorAction SilentlyContinue
  New-Item -ItemType Directory -Force $d | Out-Null
  tar.exe xzf "$env:TEMP\jamong.tar.gz" -C $d
}
```

설치 결과:

```text
~/.claude/skills/jamong/
├── SKILL.md
└── references/
    ├── git-workflow.md
    ├── versioning.md
    └── deploy.md
```

### 이전 버전 스킬 정리 (1회)

26.10.0 이전의 개별 스킬 6개가 설치되어 있다면 삭제합니다.

```bash
for d in ~/.claude/skills ~/.codex/skills ~/.agents/skills; do
  rm -rf "$d"/{admin-safety,code-discipline,completion-report,git-workflow,versioning,deploy}
done
```

MCP 서버(`jamong-skills`)를 연결해 두었다면 함께 해제합니다.

```bash
claude mcp remove jamong-skills
```

Codex는 `~/.codex/config.toml`에서 아래 블록을 삭제합니다.

```toml
[mcp_servers.jamong-skills]
url = "https://<your-domain>/mcp"
```

### 설치 경로

| LLM | 경로 |
|-----|------|
| Claude Code (플러그인) | `~/.claude/plugins/cache/jamong-harvest/jamong/<커밋>/jamong/` |
| Claude Code (curl) | `~/.claude/skills/jamong/` |
| Codex | `~/.agents/skills/jamong/` |
| Codex (curl 호환) | `~/.codex/skills/jamong/` |

---

## 3. 새 프로젝트에 템플릿 적용

대상 프로젝트가 `/home/dev/project/<project>`에 있다고 가정합니다.

```bash
PROJECT=/home/dev/project/<project>
cp /home/dev/project/Jamong-Harvest/env/templates/CLAUDE.md "$PROJECT/CLAUDE.md"
cp /home/dev/project/Jamong-Harvest/env/templates/AGENTS.md "$PROJECT/AGENTS.md"
```

그 다음 대상 파일에서 placeholder를 교체합니다.

- `<PROJECT_NAME>` → 실제 프로젝트 이름
- `<PROJECT_ROOT>` → 실제 프로젝트 경로

권장 확인:

```bash
cd "$PROJECT"
git diff -- CLAUDE.md AGENTS.md
```

---

## 4. Claude Code 글로벌 메모리에 Jamong 규칙 반영

Claude Code 글로벌 설정 파일:

```text
/home/dev/.claude/CLAUDE.md
```

적용 원칙:

1. 기존 파일을 먼저 백업합니다.
2. OMC 같은 도구가 관리하는 블록이 있다면 내부를 수정하지 않습니다.
3. Jamong 전용 규칙은 관리 블록 바깥(`<!-- User customizations -->` 아래)에 `# Jamong Global Project Working Guidelines` 섹션으로 추가합니다.

섹션 구성:

| 절 | 핵심 규칙 |
|----|-----------|
| Language and Communication | 한국어 기본 응답, 근거 있는 간결한 보고, 모호하면 질문 |
| Project Location and Git Boundaries | 프로젝트 루트 `/home/dev/project/<project>`, 명시 요청 없는 commit/tag/push/release/deploy 금지, 변경 후 diff·검증 보고 |
| Administrator Privilege Boundary | `sudo`/관리자 명령 직접 실행 금지, 정해진 중지 문구 + 실행할 명령 안내 |
| Karpathy-Style Coding Discipline | Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution |
| Claude Code / Agent Usage | Claude Code 우선 사용, 사용량 한도 근처면 Codex로 전환, compact는 요청 시에만 |

이 섹션은 세션마다 항상 로드됩니다. `jamong` 스킬은 모델이 필요하다고 판단할 때만 로드되므로, 항상 지켜야 하는 핵심 규칙은 여기에 두고 세부 규칙(커밋 메시지 형식, 버전·CHANGELOG, 배포)은 스킬에 둡니다.

---

## 5. Codex/OMX 글로벌 AGENTS에 Jamong 규칙 반영

Codex/OMX 글로벌 지침 파일:

```text
/home/dev/.codex/AGENTS.md
```

Codex는 `~/.codex/AGENTS.md`를 세션마다 항상 로드합니다. 이 파일에 Jamong 규칙이 없으면 Codex에서는 sudo 차단 hook을 제외한 모든 규칙이 `jamong` 스킬 로드 여부에 의존하게 되므로, 4장의 Jamong 섹션을 그대로 옮겨 둡니다.

### 5.1 적용 절차

1. 기존 파일을 백업합니다.

   ```bash
   cp ~/.codex/AGENTS.md ~/.codex/AGENTS.md.bak
   ```

2. 파일 끝(OMX 생성 내용 뒤)에 `<!-- User customizations -->` 마커와 함께 4장의 Jamong 섹션을 붙입니다. OMX 블록(`<!-- OMX:...:START/END -->`) 내부는 수정하지 않습니다.

   ```bash
   {
     printf '\n<!-- User customizations -->\n---\n\n'
     awk '/^# Jamong Global/{f=1} /^## Claude Code \/ Agent Usage/{f=0} f' ~/.claude/CLAUDE.md
   } >> ~/.codex/AGENTS.md
   ```

3. 마지막에 Codex 전용 절을 추가합니다. OMX 지침에는 "되돌릴 수 있는 작업은 사람에게 미루지 말고 직접 실행"하라는 내용이 있으므로, Jamong 경계 규칙이 우선한다는 점을 명시합니다.

   ```markdown
   ## Codex / Agent Usage
   - Jamong uses Codex/OMX when Claude Code is unavailable or near its usage limit; follow the same rules as in Claude Code.
   - The Git boundary and Administrator Privilege Boundary above take precedence over OMX guidance to execute reversible actions autonomously: commit, tag, push, release, deploy, service restart, and administrator commands always require Jamong's explicit request.
   - Detailed rules (commit message format, versioning/CHANGELOG, deploy) live in the `jamong` skill (`~/.codex/skills/jamong/`); load it for those tasks.
   ```

### 5.2 검증

```bash
# 추가만 되고 기존 OMX 내용은 그대로인지 확인 (출력이 모두 '>' 줄이어야 함)
diff ~/.codex/AGENTS.md.bak ~/.codex/AGENTS.md

# Jamong 본문이 Claude 쪽과 동일한지 확인 (출력 없음이면 동일)
ext(){ awk -v stop="$2" '/^# Jamong Global/{f=1} $0==stop{f=0} f' "$1"; }
diff <(ext ~/.claude/CLAUDE.md '## Claude Code / Agent Usage') <(ext ~/.codex/AGENTS.md '## Codex / Agent Usage')

# 마커 중복 여부 (1이어야 함)
grep -c 'User customizations' ~/.codex/AGENTS.md
```

### 5.3 주의사항

- `~/.codex/AGENTS.md`는 `omx setup`이 생성한 파일(`<!-- omx:generated:agents-md -->`)입니다. `omx setup`을 다시 실행하면 파일이 재생성되어 Jamong 섹션이 사라질 수 있으니, 실행 후 5.2로 확인하고 없으면 5.1을 다시 적용합니다.
- Jamong 규칙을 수정할 때는 `~/.claude/CLAUDE.md`와 `~/.codex/AGENTS.md`를 함께 수정합니다.
- 적용 후 Codex를 재시작해야 반영됩니다.

---

## 6. Claude Code safety hook 적용

### 6.1 hook 파일 복사

```bash
mkdir -p /home/dev/.claude/hooks
cp /home/dev/project/Jamong-Harvest/env/hooks/claude/block-sudo-bash.mjs /home/dev/.claude/hooks/block-sudo-bash.mjs
```

### 6.2 settings.json 예시

대상 파일: `/home/dev/.claude/settings.json`

권장 hook 순서: Jamong 관리자 권한 차단 → RTK rewrite

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node /home/dev/.claude/hooks/block-sudo-bash.mjs",
            "timeout": 5
          },
          {
            "type": "command",
            "command": "rtk hook claude",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

이미 다른 hook이 있다면 덮어쓰지 말고 병합합니다.

### 6.3 Claude hook 검증

```bash
node --check /home/dev/.claude/hooks/block-sudo-bash.mjs
python3 -m json.tool /home/dev/.claude/settings.json >/dev/null
```

sudo 차단 시뮬레이션:

```bash
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"sudo apt update"}}' \
  | node /home/dev/.claude/hooks/block-sudo-bash.mjs
```

예상 결과: `"permissionDecision":"deny"` 포함, 한국어 안내 문구 포함

safe command 통과 확인:

```bash
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"git status"}}' \
  | node /home/dev/.claude/hooks/block-sudo-bash.mjs
```

예상 결과: 아무 출력 없이 통과

---

## 7. Codex/OMX safety hook 적용

### 7.1 hook 파일 복사

```bash
mkdir -p /home/dev/.codex/hooks
cp /home/dev/project/Jamong-Harvest/env/hooks/codex/block-sudo-bash.mjs /home/dev/.codex/hooks/block-sudo-bash.mjs
```

### 7.2 hooks.json 예시

대상 파일: `/home/dev/.codex/hooks.json`

권장 hook 순서: OMX native policy → Jamong 관리자 권한 차단 → RTK rewrite

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node /home/dev/.codex/hooks/block-sudo-bash.mjs",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

기존 `hooks.json`이 있으면 덮어쓰지 말고 병합합니다.

### 7.3 Codex hook 검증

```bash
node --check /home/dev/.codex/hooks/block-sudo-bash.mjs
```

sudo 차단 시뮬레이션:

```bash
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"sudo apt update"}}' \
  | node /home/dev/.codex/hooks/block-sudo-bash.mjs
```

---

## 8. RTK 적용 시 주의사항

- 관리자 권한 차단 hook은 항상 RTK rewrite보다 먼저 둡니다.
- `rtk hook codex`가 없을 수 있습니다. 확인 없이 설정에 넣지 않습니다.
- Claude/Codex 내장 파일 읽기 도구는 Bash hook을 거치지 않을 수 있습니다.
- hook timeout은 짧게 유지합니다 (권장: `5`초).

---

## 9. 적용 후 점검 체크리스트

- [ ] curl 설치 후 `jamong/SKILL.md`와 `references/`가 Claude Code / Codex 경로에 설치되었다.
- [ ] 새 프로젝트에 `CLAUDE.md`, `AGENTS.md`가 복사되었다.
- [ ] `<PROJECT_NAME>`, `<PROJECT_ROOT>` placeholder가 실제 값으로 교체되었다.
- [ ] `/home/dev/.claude/CLAUDE.md`에 Jamong 글로벌 규칙이 반영되었다.
- [ ] `/home/dev/.codex/AGENTS.md`에 Jamong 글로벌 규칙과 `Codex / Agent Usage` 절이 반영되었다 (5.2 검증 통과).
- [ ] Claude hook: `sudo apt update` payload가 deny 된다.
- [ ] Claude hook: `git status` payload는 통과한다.
- [ ] Codex hook: `sudo apt update` payload가 deny 된다.
- [ ] 기존 OMC/OMX/RTK 설정을 덮어쓰지 않고 병합했다.

---

## 10. 외부 스킬·플러그인

Jamong 개발 환경에서 함께 쓰는 외부 스킬과 플러그인입니다. 이 저장소에는 파일을 복사하지 않으며, 마켓플레이스 `jamong-harvest`에는 원본 저장소 위치만 등록되어 설치 시 각 원본 프로젝트에서 직접 받습니다. (Orca 앱 관련 스킬, Codex 내장 스킬, Figma 플러그인은 목록에서 제외)

| 이름 | 종류 | 한 줄 설명 | 출처 | 라이선스 |
|------|------|-----------|------|----------|
| `oh-my-claudecode` | Claude Code 플러그인 | 멀티 에이전트 오케스트레이션 | [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | MIT |
| `agent-skills` | Claude Code 플러그인 | 스펙부터 배포까지 개발 생애주기 스킬 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT |
| `humanize-korean` | Claude Code 플러그인 | AI가 쓴 한글 윤문 | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) | MIT |
| `find-skills` | 스킬 (npx) | 설치할 만한 스킬 검색·설치 | [vercel-labs/skills](https://github.com/vercel-labs/skills) | MIT |

### 10.1 oh-my-claudecode

Claude Code용 멀티 에이전트 오케스트레이션 플러그인입니다. 작업 성격에 따라 전문 에이전트(planner, executor, reviewer, verifier 등)에 일을 나누고, 계획 → 실행 → 리뷰 → 검증 흐름을 스킬로 제공합니다. 스킬 48개(5.7.x 기준)와 에이전트, hook, MCP 도구(상태·메모·LSP 등)가 함께 설치됩니다.

| 용도 | 주요 스킬 |
|------|-----------|
| 기본 워크플로 | `plan` → `execute` → `review` → `verify` |
| 요구사항 정리·합의 계획 | `deep-interview`, `ralplan` |
| 자율 실행 | `autopilot`(아이디어→동작하는 코드), `ralph`(완료까지 반복), `ultragoal`(다중 목표) |
| 병렬 협업 | `team`(여러 에이전트가 공유 작업 목록으로 진행) |
| 기타 | `tdd`, `trace`, `research`, `wiki`, `remember`, `ai-slop-cleaner` |

```bash
claude plugin install oh-my-claudecode@jamong-harvest
# 원본 마켓플레이스: claude plugin marketplace add Yeachan-Heo/oh-my-claudecode && claude plugin install oh-my-claudecode@omc
```

- 설치 후 Claude Code 세션에서 `/oh-my-claudecode:omc-setup`(또는 "setup omc")으로 초기 설정을 진행합니다.
- 일부 기능에 [bun](https://bun.sh)이 필요합니다. 없으면 설치 시 "needs bun" 안내가 나오며 해당 패키지 설치를 건너뜁니다.

### 10.2 agent-skills

Addy Osmani가 정리한 개발 생애주기 스킬 모음입니다. 시니어 엔지니어의 작업 흐름과 품질 기준을 스킬로 담아, 에이전트가 정의 → 계획 → 구현 → 검증 → 리뷰 → 배포 단계를 일관되게 따르게 합니다. 스킬 25개(0.6.13 기준)와 리뷰·보안·테스트·웹 성능 에이전트, 슬래시 명령이 함께 설치됩니다.

| 단계 | 명령 | 관련 스킬 |
|------|------|-----------|
| 정의 | `/spec` | `idea-refine`, `spec-driven-development`, `interview-me` |
| 계획 | `/plan` | `planning-and-task-breakdown` |
| 구현 | `/build` (`/build auto`는 승인 1회 후 전체 실행) | `incremental-implementation`, `api-and-interface-design`, `frontend-ui-engineering` |
| 검증 | `/test` | `test-driven-development`, `debugging-and-error-recovery`, `browser-testing-with-devtools` |
| 리뷰 | `/review`, `/code-simplify` | `code-review-and-quality`, `code-simplification`, `security-and-hardening` |
| 배포 | `/ship` | `shipping-and-launch`, `ci-cd-and-automation` |

```bash
claude plugin install agent-skills@jamong-harvest
# 원본 마켓플레이스: claude plugin marketplace add addyosmani/agent-skills && claude plugin install agent-skills@addy-agent-skills
```

- 스킬은 작업 내용에 맞춰 자동으로 쓰입니다 (예: API 설계 시 `api-and-interface-design`).
- `browser-testing-with-devtools`는 Chrome DevTools MCP 서버가 설정되어 있어야 동작합니다.

### 10.3 humanize-korean

AI(ChatGPT·Claude·Gemini 등)가 쓴 한글 글을 사실·주장·수치는 그대로 두고 문체·리듬·표현만 자연스러운 한국어로 되돌리는 윤문 플러그인입니다. 번역투, 기계적 병렬, AI 특유 관용구, 피동태·접속사 남용 등 10대 카테고리 85개 패턴을 탐지해 고칩니다. 진단·윤문을 나눠 맡는 서브에이전트 9개가 함께 설치됩니다.

| 스킬 | 용도 |
|------|------|
| `humanize-scan` | AI 티가 얼마나 있는지 빠르게 점검하고 고친 예시를 표본으로 보여줌 ("이 글 AI 같아?") |
| `humanize` / `humanize-korean` | 전체 윤문 (`/humanize [텍스트 또는 파일]`, `--strict`로 가장 꼼꼼한 경로 고정) |
| `humanize-redo` | 직전 윤문 결과를 다시 다듬기 ("번역투만 다시", "이 문단만") |

```bash
claude plugin install humanize-korean@jamong-harvest
# 원본 마켓플레이스: claude plugin marketplace add epoko77-ai/im-not-ai && claude plugin install humanize-korean@im-not-ai
```

- Codex·Gemini CLI·Copilot CLI는 원본 저장소의 [INSTALL.md](https://github.com/epoko77-ai/im-not-ai/blob/main/INSTALL.md)를 따릅니다.
- 영어 글 편집은 자체 스킬 `no-ai-slop`, 한글 글 윤문은 `humanize-korean`으로 나눠 씁니다.

### 10.4 find-skills

[skills.sh](https://skills.sh/) 생태계에서 필요한 스킬을 찾아 설치까지 도와주는 스킬입니다. "X 하는 스킬 있어?"처럼 물으면 `npx skills find`로 검색하고 설치 수·출처를 확인해 추천합니다. 플러그인이 아닌 단일 스킬이라 npx로 Claude Code와 Codex에 함께 설치합니다.

```bash
npx skills add vercel-labs/skills -g -y -s find-skills -a claude-code codex
```

---

## 11. 규칙이 적용되는 방식

스킬은 항상 로드되지 않습니다. 세션 시작 시 `name`/`description`만 컨텍스트에 올라가고, 모델이 작업이 description에 해당한다고 판단할 때 `SKILL.md` 본문을 읽습니다. 그래서 항상 지켜야 하는 핵심 규칙은 전역 지침 파일에 두고, sudo 차단은 hook으로 강제합니다.

| 계층 | Claude Code | Codex | 로드 시점 |
|------|-------------|-------|-----------|
| 전역 지침 (한국어, git·관리자 권한 경계, 코딩 규율) | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` | 매 세션 항상 |
| `jamong` 스킬 (완료 보고, 커밋 형식, 버전·배포 규칙) | 플러그인 `jamong@jamong-harvest` (curl 설치 시 `~/.claude/skills/jamong/`) | `~/.agents/skills/jamong/` (curl 설치 시 `~/.codex/skills/jamong/`도) | 모델 판단 시 (직접 호출: Claude `/jamong:jamong`, curl 설치 시 `/jamong` · Codex `$jamong`) |
| safety hook (sudo/doas/pkexec 차단) | `~/.claude/hooks/block-sudo-bash.mjs` | `~/.codex/hooks/block-sudo-bash.mjs` | 모든 Bash 실행 전 강제 |

전역 지침과 hook 적용 절차는 이 문서 4~7장을 참고하세요.

---

## 12. 릴리스

`CHANGELOG.md`에 버전 항목을 작성하고 `YY.메이저.마이너` 태그를 push하면 GitHub Actions가 `jamong/` 폴더를 `jamong.tar.gz`로 묶어 GitHub Release를 만들고, 해당 버전의 CHANGELOG 내용을 릴리스 본문으로 사용합니다. curl 설치 명령은 항상 최신 릴리스를 받습니다.

플러그인 마켓플레이스와 `npx skills`는 릴리스가 아니라 기본 브랜치(`main`)를 그대로 받으므로, `main`에 push한 시점부터 바로 반영됩니다. (`jamong` 플러그인 버전은 커밋 SHA로 표시되며, `claude plugin marketplace update` 후 `claude plugin update`로 갱신)

---

## 13. 인코딩 기준

모든 스킬 파일은 **UTF-8 / BOM 없음 / LF** 기준으로 저장합니다. `.editorconfig`가 이 기준을 자동 적용합니다.

Windows에서 수정 시 VS Code 하단 인코딩이 `UTF-8`인지 확인하세요. `UTF-8 with BOM`이면 한글 깨짐이 발생합니다.
