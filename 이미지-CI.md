# 이미지 CI

`.github/workflows/build.yml`, `test.yml`

## 흐름

```mermaid
flowchart LR
  P[main push<br/>services/** demo/**] --> C[changes<br/>바뀐 폴더 찾기]
  C --> B[build matrix<br/>buildx → ghcr.io]
  B --> S[cosign keyless 서명<br/>digest 기준]
  S --> U[bump<br/>배포 저장소 digest 교체]
  U --> D[배포 저장소 CI<br/>서명 검증]
  D --> R[release 승격]
  R --> A[Argo CD 동기화]
```

`mcp-common` 이 바뀌면 `services/mcp-*` 전부가 빌드 대상에 들어간다. 커밋 하나에 이미지 4개가 같이 올라가는 경우가 이것이다.

## 설정과 이유

| 항목 | 설정 | 이유 |
|---|---|---|
| 빌드 대상 | 이전 push 와 비교해 바뀐 폴더만. 워크플로 파일이 바뀌거나 수동 실행(`all`)이면 전부 | 서비스가 늘어도 빌드 시간 유지 |
| 이미지 이름 | 폴더 이름 (`demo/demo-app` → `.../demo-app`) | 규칙만으로 추가. 설정 파일 불필요 |
| 레지스트리 | ghcr.io, `GITHUB_TOKEN` (`packages: write`) | 별도 자격 불필요. **패키지는 Public** 으로 바꿔 둠 → 클러스터 pull secret 불필요 |
| 서명 | cosign keyless (`id-token: write`, GitHub OIDC → Fulcio 인증서, Rekor 투명성 로그) | 키 관리 없이 "이 저장소의 main 워크플로가 만든 이미지"를 증명 |
| 배포 매니페스트 | 태그가 아닌 **digest** (`@sha256:...`) | 태그는 바뀔 수 있음. digest 는 내용 그 자체. 서명도 digest 에 붙음 |
| bump 인증 | kube-chatops-deploy 의 쓰기 deploy key, 이 저장소 secret `DEPLOY_REPO_KEY` | 다른 저장소에 push 하려면 `GITHUB_TOKEN` 으로는 안 됨. 저장소 하나에만 쓰기 권한 |
| bump 대상 | 배포 저장소에서 `ghcr.io/uheejoon/kube-chatops/<이름>@sha256:` 를 쓰는 yaml 전부 | 처음 배포는 매니페스트를 직접 추가 (bump 는 기존 것만 갱신) |
| `provenance: false` | | 멀티 매니페스트(attestation) 대신 단일 이미지 → digest 하나로 단순화 |
| test.yml | gitleaks, ruff (`E9,F`: 문법 오류, 미정의 이름) | 비밀 값 유출과 명백한 버그만 막는 최소 검사 |

## 서명 검증 기준 (배포 저장소 CI)

```
--certificate-identity-regexp '^https://github\.com/UHeeJoon/kube-chatops/\.github/workflows/.+@refs/heads/main$'
--certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## 겪은 문제

- `changes` 단계가 아무 출력 없이 실패: GitHub Actions 는 `bash -e`로 실행해서 `[ -f x ] && echo` 가 거짓이면 스크립트가 끝난다. `if ...; then ...; fi`로 바꿈.
- 익명 pull 확인 시 404: 태그 조회 실수. digest 로 조회하면 200.
