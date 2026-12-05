# Git Workflow Rules

## 기본 규칙

- **커밋 내용은 한국어**로 작성한다.
- **커밋 제목은 명사형 종결.** 문장형으로 끝내지 않는다.
  - ✅ `feat: README.md 파일 수정`
  - ❌ `feat: README.md 파일을 수정했습니다.`
- **커밋 제목 접두사:** `feat:`, `fix:`, `chore:`, `docs:` 중 하나만 사용
- **버전이 확정된 커밋의 제목:** `<접두사>: <버전> <요약>` — 접두사는 변경 유형을 따른다 ([versioning.md](versioning.md) 참고)
  - 예: `feat: 26.10.0 단일 스킬 jamong 통합`, `docs: 26.10.1 README 현행화`
- **`main`에 직접 커밋·푸시·머지 금지** — 모든 변경은 작업 브랜치에서 커밋하고 PR로 `main`에 반영한다 ([PR과 머지](#pr과-머지) 참고).
- **브랜치 이름 형식:** `feat/`, `fix/`, `chore/`, `docs/` 접두사 사용
  - 예: `feat/oauth-login`, `fix/npe-error`, `chore/deps-update`
- **명시 요청 없이 commit / tag / push / deploy 절대 금지**
  - 작업이 완료되어도 커밋하지 않는다.
  - 사용자가 "커밋해줘", "푸시해줘", "배포해줘" 등 명시적으로 요청할 때만 실행한다.
  - 한 번 승인을 받았다고 이후 작업에서도 자동으로 실행하지 않는다. 매번 별도 요청이 필요하다.

## PR과 머지

- **`main`에는 PR로만 반영한다.** 로컬에서 `git merge`로 `main`에 합치거나 `main`으로 바로 push하지 않는다.
  - 작업 시작 시 현재 브랜치가 `main`이면 먼저 작업 브랜치를 만든다: `git switch -c <접두사>/<작업명>`
- **PR 생성·머지도 명시 요청이 있을 때만 한다.** push 요청이 PR 생성 요청을 포함하지 않고, PR 생성 요청이 머지 요청을 포함하지 않는다.
- **PR 제목은 커밋 제목 형식을 따른다** (`<접두사>: <요약>`, 버전 확정 시 `<접두사>: <버전> <요약>`). squash 머지 커밋 제목이 되기 때문이다.
- **머지는 squash 머지만 사용한다.** merge commit, rebase 머지는 사용하지 않는다.
- **머지 후 작업 브랜치는 원격과 로컬 모두 삭제한다.** 아래 명령은 squash 머지와 브랜치 삭제를 한 번에 처리한다.

```bash
gh pr merge <PR번호> --squash --delete-branch
```

- 머지 후 로컬을 정리한다: `git switch main && git pull --ff-only && git fetch --prune`
  - squash 머지된 브랜치는 `git branch -d`가 "not fully merged"로 거부한다. `gh pr view <PR번호> --json state`로 `MERGED`를 확인한 경우에만 `git branch -D`로 지운다.
- **저장소 설정 (권장)** — squash만 허용하고 머지 후 head 브랜치를 자동 삭제한다. 원격 설정 변경이므로 명시 요청이 있을 때만 실행한다.

```bash
gh repo edit --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge
```

## 되돌리기 어려운 명령

아래 명령은 명시 요청 없이 실행하지 않는다. 요청을 받았더라도 실행 전에 영향 범위(사라지는 커밋·파일)를 확인하고 알린다.

- `git push --force` / `--force-with-lease`
- `git reset --hard`, `git checkout -- .`, `git restore .`, `git clean -fd`
- `git branch -D`, 원격 브랜치·태그 삭제 (예외: PR이 `MERGED`로 확인된 작업 브랜치의 머지 후 정리 — [PR과 머지](#pr과-머지) 절차)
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
