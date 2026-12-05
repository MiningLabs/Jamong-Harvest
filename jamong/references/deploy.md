# Deploy Rules

## 기본 규칙

- **명시 요청 없이 배포 절대 금지** — [git-workflow.md](git-workflow.md)의 deploy 규칙과 동일하게 적용한다.
- 서버의 컨테이너 재시작(`docker compose up -d`, `docker restart` 등)도 배포로 간주한다. 아래 자동 업데이트 명령은 서버의 자동화 스크립트가 실행하는 것이며, Agent가 직접 실행하지 않는다.

## Docker 이미지 배포

### Watchtower 사용 금지

- Watchtower를 통한 자동 업데이트를 **사용하지 않는다.**
- 이유: 업데이트 대상·시점이 컨테이너 단위로 흩어져 통제·추적이 어렵다. 업데이트는 아래 digest 비교 스크립트처럼 동작이 명시적이고 로그로 확인 가능한 방식으로만 구성한다. 같은 성격의 다른 자동 갱신 도구에도 동일하게 적용한다.

### Digest 기반 자동 업데이트

DockerHub에 새 이미지를 push하면 이미지 manifest digest(SHA256)가 변경된다.
서버에서 이 digest 변경을 감지해 최신 이미지로 업데이트되도록 구성한다.

**동작 방식:** 로컬과 레지스트리의 **manifest digest끼리** 비교한다. (`docker inspect --format='{{.Image}}'`는 로컬 이미지 ID라 레지스트리 digest와 항상 달라 비교에 쓰면 안 된다.)

1. 로컬에 받아둔 이미지의 digest를 확인한다.
   ```bash
   docker image inspect --format='{{index .RepoDigests 0}}' <image>:latest | cut -d@ -f2
   ```
2. DockerHub의 최신 digest를 확인한다. (멀티 아키텍처 이미지도 단일 manifest list digest로 출력됨)
   ```bash
   docker buildx imagetools inspect <image>:latest --format '{{.Manifest.Digest}}'
   ```
3. 두 값이 다르면 이미지를 pull하고 컨테이너를 재생성한다.
   ```bash
   docker compose pull && docker compose up -d
   ```

**구현 옵션:**

| 방식 | 설명 |
|------|------|
| 커스텀 폴링 스크립트 | cron/systemd timer로 위 1~3단계를 주기 실행하고 결과를 로그로 남김 (기본 권장) |
| `diun` | digest 변경을 감지해 **알림**을 보냄. 자동 재시작은 하지 않으므로 필요하면 알림 후 스크립트를 별도로 연결 |

### 이미지 빌드·태그 규칙

- `latest` 태그와 함께 버전 태그(`YY.메이저.마이너`)를 **함께 push**한다.
- digest 감지는 `latest` 태그를 기준으로 한다.
- 대상 서버의 아키텍처로 빌드한다. Apple Silicon(arm64) Mac에서 그냥 `docker build`하면 arm64 이미지가 만들어져 amd64 서버에서 실행되지 않으므로 `--platform`을 지정한다.

```bash
docker buildx build --platform linux/amd64 \
  -t <image>:latest -t <image>:26.1.0 --push .
```

## 관련 규칙

- **[git-workflow.md](git-workflow.md)**: 배포 전 커밋·태그 규칙을 함께 확인한다.
- **[versioning.md](versioning.md)**: DockerHub push 전 버전 태그 확정을 확인한다.
