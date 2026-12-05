# Jamong-Harvest

**AI로 키우는 개발농장** — Jamong의 AI 개발 환경에서 쓰는 스킬 모음입니다.
루트의 폴더 하나가 스킬 하나이며, 각 폴더에 에이전트가 읽는 `SKILL.md`가 있습니다.
스킬이 아닌 hook·템플릿·환경 적용 가이드는 [`env/`](env/)에 있습니다.

- 최신 릴리스: [GitHub Releases](https://github.com/MiningLabs/Jamong-Harvest/releases/latest) (자산: `jamong.tar.gz`)
- 변경 이력: [CHANGELOG.md](CHANGELOG.md)

## Skills

- **jamong** — Jamong 개발 작업 공통 규칙. 관리자 권한 명령 금지, 코딩 규율, 완료 보고 형식은
  `SKILL.md`에, git·버전·배포 규칙은 `references/`에 있어 해당 상황에서만 읽습니다.
- **no-ai-slop** — 초안을 글쓴이 말투는 살리고 AI 티 나는 패턴만 걷어내 다듬거나, 패턴만 짚어 줍니다.
  영어 글용이며 한글 윤문은 외부 플러그인 `humanize-korean`을 씁니다.

## How to use

**Claude Code** — 플러그인 마켓플레이스 (권장)

```bash
claude plugin marketplace add MiningLabs/Jamong-Harvest
claude plugin install jamong@jamong-harvest        # jamong, no-ai-slop
```

플러그인 스킬은 `/jamong:jamong`, `/jamong:no-ai-slop`으로 직접 호출할 수도 있습니다.

**Codex** — [`skills` CLI](https://skills.sh/)

```bash
npx skills add MiningLabs/Jamong-Harvest -g -y -s '*' -a codex
```

**curl** — `jamong`만, 최신 릴리스 기준

```bash
rm -rf ~/.claude/skills/jamong && mkdir -p ~/.claude/skills && \
curl -fsSL https://github.com/MiningLabs/Jamong-Harvest/releases/latest/download/jamong.tar.gz | tar xz -C ~/.claude/skills
```

**직접 복사** — 스킬 폴더(`jamong/`, `no-ai-slop/`)를 에이전트의 skills 폴더
(`~/.claude/skills/`, `~/.agents/skills/` 등)에 그대로 복사합니다.

**일반 챗봇** — `SKILL.md` 본문을 채팅이나 시스템 프롬프트에 붙여 넣고 원하는 작업을 이어서 적습니다.

업데이트·삭제, Windows 명령, 중복 설치 주의, 이전 버전 정리는 [env/guide.md 2장](env/guide.md#2-스킬-설치)을 참고하세요.

## 외부 플러그인

마켓플레이스 `jamong-harvest`에 원본 저장소 위치만 등록되어 있고, 설치할 때 원본에서 직접 받습니다.

| 이름 | 설치 | 용도 | 출처 | 라이선스 |
|------|------|------|------|----------|
| `oh-my-claudecode` | `claude plugin install oh-my-claudecode@jamong-harvest` | 멀티 에이전트 오케스트레이션 | [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | MIT |
| `agent-skills` | `claude plugin install agent-skills@jamong-harvest` | 스펙부터 배포까지 개발 생애주기 스킬 | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT |
| `humanize-korean` | `claude plugin install humanize-korean@jamong-harvest` | AI가 쓴 한글 윤문 | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) | MIT |
| `find-skills` | `npx skills add vercel-labs/skills -g -y -s find-skills -a claude-code codex` | 설치할 만한 스킬 검색 | [vercel-labs/skills](https://github.com/vercel-labs/skills) | MIT |

각 플러그인의 주요 스킬과 설치 후 설정은 [env/guide.md 10장](env/guide.md#10-외부-스킬플러그인)에 있습니다.

## 개발 환경 적용

스킬은 description이 작업과 맞을 때만 읽히므로, 항상 지켜야 할 규칙은 전역 지침에 두고 sudo 차단은 hook으로 강제합니다.
템플릿 적용, 전역 지침(`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`) 반영, safety hook 설정, 릴리스 절차는
[env/guide.md](env/guide.md)를 참고하세요.

## License

이 저장소에서 직접 작성한 파일은 [MIT](LICENSE.md)를 따릅니다. 외부에서 가져오거나 참고한 부분은 원본 라이선스를 따릅니다.

| 대상 | 원본 | 라이선스 | 사용 방식 |
|------|------|----------|-----------|
| `no-ai-slop/` (`SKILL.md`, `eval.md`) | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | MIT, © 2026 Peter Yang ([no-ai-slop/LICENSE](no-ai-slop/LICENSE)) | 원본 복사, frontmatter description만 수정 |
| `jamong/SKILL.md` 2장 코딩 규율 | [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | MIT (원본 README 표기) ([jamong/NOTICE.md](jamong/NOTICE.md)) | 4원칙을 한국어로 옮겨 수정 |
| 저장소 구조 | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | MIT, © 2026 Jane Street Group, LLC | 구조만 참고, 파일 복사 없음 |
| 외부 플러그인 4종 | 위 표 참고 | 각 원본 라이선스 | 이 저장소에 파일 없음, 설치 시 원본에서 받음 |
