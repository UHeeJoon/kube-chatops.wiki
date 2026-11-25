# 이미지 CI

> main 에 push 하면 바뀐 서비스만 컨테이너 이미지로 만들어 서명하고, 배포 저장소의 이미지 주소까지 자동으로 바꿔 주는 파이프라인.
> 기간 11-25 ~ 11-26 · GitHub Actions, Docker buildx, ghcr.io, cosign (keyless), gitleaks, ruff · 코드 `.github/workflows/build.yml`, `.github/workflows/test.yml`

## 풀려는 문제

이 저장소에는 서비스가 여러 개 있다 (에이전트, MCP 서버 3개, 데모 앱, 부하 생성기, 앞으로 더). 서비스 하나를 고칠 때마다 손으로 이미지를 만들고, 올리고, 배포 매니페스트를 고치는 건 번거롭고 실수하기 쉽다.

더 중요한 건 신뢰다. 클러스터에 뜨는 이미지가 정말 이 저장소의 main 브랜치 코드로 만든 것인지, 누가 중간에 바꿔치기하지 않았는지 증명할 수 있어야 했다. 특히 이 프로젝트의 에이전트는 Anthropic API 키를 들고 클러스터를 조사하기 때문에, 출처를 알 수 없는 이미지가 떠서는 안 된다.

## 동작 방식

```mermaid
flowchart LR
  P[main push<br/>services/** demo/**] --> C[바뀐 폴더 찾기]
  C --> B[바뀐 서비스만 빌드<br/>ghcr.io 에 올림]
  B --> S[cosign 서명<br/>digest 기준]
  S --> U[배포 저장소의<br/>digest 교체 커밋]
  U --> D[배포 저장소 CI<br/>서명 검증]
  D --> R[release 승격]
  R --> A[Argo CD 가<br/>클러스터에 반영]
```

왼쪽 다섯 단계가 이 저장소의 일이고, 서명 검증부터는 [kube-chatops-deploy](https://github.com/UHeeJoon/kube-chatops-deploy/wiki) 저장소의 일이다.

실제 예로, 11-26 에 에이전트 코드만 고친 커밋(`825ad91`)을 push 하자 agent 이미지 하나만 빌드되고, 배포 저장소에 `chore(agent): 이미지 갱신 825ad91` 커밋이 자동으로 올라갔다. 바로 다음 커밋(`cccfab0`)은 에이전트와 공통 패키지 `mcp-common` 을 함께 고쳤는데, 이때는 agent 와 MCP 서버 3개까지 이미지 4개가 같이 빌드되어 `chore(agent mcp-k8s mcp-loki mcp-prometheus): 이미지 갱신 cccfab0` 커밋이 생겼다.

## 한 일

**바뀐 폴더만 빌드한다.** 직전 push 와 비교해 `services/` 나 `demo/` 아래에서 바뀐 폴더를 찾고, 그중 Dockerfile 이 있는 것만 빌드 목록(matrix)에 넣어 병렬로 빌드한다. 서비스가 늘어도 빌드 시간이 같이 늘지 않는다. 워크플로 파일 자체가 바뀌었거나 수동 실행에서 "전부" 를 고르면 모두 다시 빌드한다.

**설정 파일 없이 규칙만으로 서비스를 추가한다.** 이미지 이름은 폴더 이름이다 (`demo/demo-app` → `ghcr.io/uheejoon/kube-chatops/demo-app`). 새 서비스는 폴더와 Dockerfile 만 만들면 CI 가 알아서 집어 간다.

**공통 패키지가 바뀌면 쓰는 쪽을 모두 다시 빌드한다.** MCP 서버 3개는 공통 패키지 `mcp-common` 을 함께 쓴다. 이 패키지는 이미지가 아니라서 위 규칙으로는 잡히지 않는다. 그래서 `mcp-common` 이 바뀌면 `services/mcp-*` 를 모두 빌드 대상에 넣고, 빌드할 때 공통 패키지 폴더를 추가 빌드 컨텍스트로 넘겨 각 Dockerfile 이 가져가게 했다.

**키 없이 서명한다.** cosign 의 keyless 서명을 썼다. 따로 서명 키를 보관하지 않고, GitHub Actions 가 발급하는 신원 토큰(OIDC)으로 짧게 유효한 인증서를 받아 서명한다. 서명 기록은 공개 투명성 로그(Rekor)에 남는다. 결과적으로 "이 이미지는 UHeeJoon/kube-chatops 저장소의 main 브랜치 워크플로가 만들었다" 는 것이 증명된다. 관리할 비밀 키가 없으니 키가 새는 일도 없다.

**태그 대신 digest 로 배포한다.** `:latest` 같은 태그는 나중에 다른 이미지를 가리키도록 바뀔 수 있다. digest(`@sha256:...`)는 이미지 내용 자체의 해시라서 바뀌지 않고, 서명도 digest 에 붙는다. 그래서 배포 매니페스트는 항상 digest 로 이미지를 가리킨다. 빌드할 때 부가 정보(provenance)를 끄고 단일 이미지로 만들어 digest 가 하나로 딱 떨어지게 했다.

**배포 저장소까지 자동으로 갱신한다.** 빌드가 끝나면 배포 저장소를 받아 해당 이미지를 쓰는 yaml 을 모두 찾아 digest 를 새 값으로 바꾸고 커밋한다. 다른 저장소에 push 하는 데는 GitHub 기본 토큰을 쓸 수 없어서, 배포 저장소 하나에만 쓰기 권한이 있는 deploy key 를 따로 만들었다. 처음 배포하는 서비스는 매니페스트를 직접 추가하고, 이후 갱신만 자동이다.

**레지스트리 인증을 없앴다.** 이미지는 GitHub 의 ghcr.io 에 올리고, 패키지를 Public 으로 바꿔 두었다. 클러스터가 이미지를 받을 때 별도 pull secret 이 필요 없다.

**최소한의 검사.** 별도 워크플로(`test.yml`)에서 push 와 PR 마다 gitleaks 로 비밀 값이 커밋되지 않았는지, ruff 로 문법 오류나 정의되지 않은 이름 같은 명백한 버그가 없는지만 본다.

## 결과

- Day 1 에 demo-app, load-gen 이미지를, Day 2 에 MCP 서버 3개와 에이전트 이미지를 이 파이프라인으로 빌드·서명했다. 이후 수정은 위 예처럼 digest 교체 커밋까지 자동으로 이어졌다.
- 서명된 이미지가 배포 저장소 CI 의 서명 검증을 통과한 뒤에 배포됐다. 검증 기준은 "인증서의 주체가 이 저장소 main 브랜치의 워크플로이고, 발급자가 GitHub Actions 인 서명" 이다.

```
--certificate-identity-regexp '^https://github\.com/UHeeJoon/kube-chatops/\.github/workflows/.+@refs/heads/main$'
--certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## 겪은 문제

**빌드 대상 찾기 단계가 아무 메시지 없이 실패했다.** GitHub Actions 는 셸 스크립트를 `bash -e` 로 실행한다. 명령 하나라도 실패하면 바로 끝나는 모드다. Dockerfile 이 있는 폴더를 고르려고 `[ -f x ] && echo ...` 를 썼는데, 파일이 없으면 이 줄 전체가 "실패" 로 끝난다. 그래서 Dockerfile 이 없는 폴더(당시에는 자리만 잡아 둔 `services/agent`, `services/chat-gateway` 등)가 있으면 스크립트가 에러 메시지 없이 멈췄다. `if ...; then ...; fi` 로 바꿔 해결했다.

**익명으로 이미지를 받아 보니 404 가 났다.** 패키지를 Public 으로 바꾼 뒤 확인하는데 404 가 나서 권한 문제인 줄 알았다. 실제로는 존재하지 않는 태그로 조회한 실수였고, digest 로 조회하니 200 이었다.

## 기술 선택

- **cosign keyless vs 키 기반 서명.** 키 기반은 개인 키를 어딘가에 보관하고 교체해야 한다. keyless 는 GitHub 신원으로 서명하므로 관리할 키가 없고, 검증할 때 "어느 저장소, 어느 브랜치" 까지 조건으로 걸 수 있다.
- **소스 저장소와 배포 저장소 분리.** CI 가 배포 저장소에 digest 커밋을 남기고, 실제 반영은 Argo CD 가 배포 저장소를 보고 한다. 클러스터 접근 권한이 CI 에 필요 없고, 무엇이 언제 배포됐는지가 배포 저장소의 커밋 이력으로 남는다.
