# Git Workflow Rules

## 기본 규칙

- **커밋 내용은 한국어**로 작성한다.
- **커밋 제목은 명사형 종결.** 문장형으로 끝내지 않는다.
  - ✅ `feat: README.md 파일 수정`
  - ❌ `feat: README.md 파일을 수정했습니다.`
- **커밋 제목 접두사:** `feat:`, `fix:`, `chore:`, `docs:` 중 하나만 사용
- **버전이 확정된 커밋의 제목:** `<접두사>: <버전> <요약>` — 접두사는 변경 유형을 따른다 ([versioning.md](versioning.md) 참고)
  - 예: `feat: 26.10.0 단일 스킬 jamong 통합`, `docs: 26.10.1 README 현행화`
- **`main`에 직접 커밋·푸시 허용** — 브랜치 작업은 선택 사항이다.
- **브랜치 이름 형식 (브랜치를 사용할 경우):** `feat/`, `fix/`, `chore/`, `docs/` 접두사 사용
  - 예: `feat/oauth-login`, `fix/npe-error`, `chore/deps-update`
- **명시 요청 없이 commit / tag / push / deploy 절대 금지**
  - 작업이 완료되어도 커밋하지 않는다.
  - 사용자가 "커밋해줘", "푸시해줘", "배포해줘" 등 명시적으로 요청할 때만 실행한다.
  - 한 번 승인을 받았다고 이후 작업에서도 자동으로 실행하지 않는다. 매번 별도 요청이 필요하다.

## 되돌리기 어려운 명령

아래 명령은 명시 요청 없이 실행하지 않는다. 요청을 받았더라도 실행 전에 영향 범위(사라지는 커밋·파일)를 확인하고 알린다.

- `git push --force` / `--force-with-lease`
- `git reset --hard`, `git checkout -- .`, `git restore .`, `git clean -fd`
- `git branch -D`, 원격 브랜치·태그 삭제
- 이미 push한 커밋의 `rebase` / `commit --amend`

## 커밋 전 확인

- `git status`와 `git diff --staged`로 커밋 범위를 확인하고, 작업과 무관한 파일은 스테이징하지 않는다.
- `.env`, 키·인증서 파일, 토큰 등 **비밀정보를 스테이징하지 않는다.** 발견하면 커밋을 중단하고 알린다.
- `git add -A` / `git add .` 대신 변경 파일을 지정해 스테이징한다.

## AI 공동 작성자 표기

- AI 도구가 작성한 커밋은 도구가 기본으로 붙이는 `Co-Authored-By:` trailer를 **유지**한다. 임의로 제거하거나 다른 이름으로 바꾸지 않는다.

## 관련 규칙

- **[versioning.md](versioning.md)**: 버전 태그 생성·CHANGELOG 작성이 포함된 커밋 시 함께 확인한다.
- **완료 보고 (SKILL.md)**: 작업 커밋 완료 후 보고 형식을 작성할 때 함께 확인한다.
