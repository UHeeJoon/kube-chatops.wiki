# 이미지 CI

> main 에 push 하면 시험을 통과한 커밋에서 바뀐 서비스만 컨테이너 이미지로 만들어 서명하고, 배포 저장소의 이미지 주소까지 자동으로 바꿔 주는 파이프라인.
> 기간 11-25 ~ 12-14 · GitHub Actions, Docker buildx, ghcr.io, cosign (keyless), gitleaks, ruff, clippy·cargo-deny · 코드 `.github/workflows/build.yml`, `test.yml`, `release.yml`

## 풀려는 문제

이 저장소에는 서비스가 열 개가 넘는다 (에이전트, 게이트웨이, MCP 서버 3개, 학습·서빙·정책 제안, 데모 앱, 부하 생성기, 웹 방화벽 등). 서비스 하나를 고칠 때마다 손으로 이미지를 만들고, 올리고, 배포 매니페스트를 고치면 번거롭고 실수하기 쉽다.

더 중요한 것은 신뢰다. 클러스터에 뜨는 이미지가 정말 이 저장소의 main 브랜치 코드로 만든 것인지, 누가 중간에 바꿔치기하지 않았는지 증명할 수 있어야 했다. 이 프로젝트의 에이전트는 Anthropic API 키를 들고 클러스터를 조사하고, 게이트웨이는 Slack·GitHub 자격 증명을 쥔다. 출처를 알 수 없는 이미지가 떠서는 안 된다.

## 동작 방식

```mermaid
flowchart LR
  P[main push<br/>services/** demo/** ml/**] --> T[시험<br/>test.yml]
  T -->|통과| C[바뀐 폴더 찾기]
  C --> B[바뀐 서비스만 빌드<br/>ghcr.io 에 올림]
  B --> S[cosign 서명<br/>digest 기준]
  S --> U[배포 저장소의<br/>digest 교체 커밋]
  U --> D[배포 저장소 CI<br/>서명 검증]
  D --> R[release 승격]
  R --> A[Argo CD 가<br/>클러스터에 반영]
```

배포 저장소의 digest 를 바꾸는 커밋까지가 이 저장소의 일이고, 서명 검증부터는 [kube-chatops-deploy](https://github.com/UHeeJoon/kube-chatops-deploy/wiki) 저장소의 일이다.

실제 예로, 11-26 에 에이전트 코드만 고친 커밋(`825ad91`)을 push 하자 agent 이미지 하나만 빌드되고, 배포 저장소에 `chore(agent): 이미지 갱신 825ad91` 커밋이 자동으로 올라갔다. 바로 다음 커밋(`cccfab0`)은 에이전트와 공통 패키지 `mcp-common` 을 함께 고쳤다. 이때는 agent 와 당시의 Python MCP 서버 3개까지 이미지 4개가 같이 빌드되어 `chore(agent mcp-k8s mcp-loki mcp-prometheus): 이미지 갱신 cccfab0` 커밋이 생겼다.

## 한 일

**바뀐 폴더만 빌드한다.** 직전 push 와 비교해 `services/`, `demo/`, `ml/` 아래에서 바뀐 폴더를 찾는다. 그중 Dockerfile 이 있는 것만 빌드 목록(matrix)에 넣어 병렬로 빌드한다. 서비스가 늘어도 빌드 시간이 같이 늘지 않는다. 워크플로 파일 자체가 바뀌었거나 수동 실행에서 "전부" 를 고르면 모두 다시 빌드한다.

**설정 파일 없이 규칙만으로 서비스를 추가한다.** 이미지 이름은 폴더 이름이다 (`demo/demo-app` → `ghcr.io/uheejoon/kube-chatops/demo-app`). 새 서비스는 폴더와 Dockerfile 만 만들면 CI 가 알아서 집어 간다.

**공통 패키지가 바뀌면 쓰는 쪽을 다시 빌드한다.** Python MCP 서버는 공통 패키지 `mcp-common` 을 쓴다. 이 패키지는 이미지가 아니라서 위 규칙으로는 잡히지 않는다. 그래서 `mcp-common` 이 바뀌면 Dockerfile 이 이 패키지를 복사하는 `services/mcp-*` 를 빌드 대상에 넣고, 공통 패키지 폴더를 추가 빌드 컨텍스트로 넘긴다. 처음에는 MCP 서버 셋이 다 썼고, 조회 서버를 Rust 로 옮긴 뒤로는 `mcp-anomaly` 하나만 쓴다.

**키 없이 서명한다.** cosign 의 keyless 서명을 썼다. 따로 서명 키를 보관하지 않고, GitHub Actions 가 발급하는 신원 토큰(OIDC)으로 짧게 유효한 인증서를 받아 서명한다. 서명 기록은 공개 투명성 로그(Rekor)에 남는다.

그래서 "이 이미지는 UHeeJoon/kube-chatops 저장소의 main 브랜치 워크플로가 만들었다" 가 증명된다. 관리할 비밀 키가 없으니 키가 새는 일도 없다.

**태그 대신 digest 로 배포한다.** `:latest` 같은 태그는 나중에 다른 이미지를 가리키도록 바뀔 수 있다. digest(`@sha256:...`)는 이미지 내용 자체의 해시라서 바뀌지 않고, 서명도 digest 에 붙는다. 그래서 배포 매니페스트는 항상 digest 로 이미지를 가리킨다. 빌드할 때 부가 정보(provenance)를 끄고 단일 이미지로 만들어 digest 가 하나로 떨어지게 했다.

**이미지에 출처 라벨을 붙인다 (12-14).** `org.opencontainers.image.source` 와 `revision`(커밋 SHA)을 이미지 라벨로 넣는다. [장애 수정안](장애-수정안)이 돌고 있는 이미지에서 저장소와 커밋을 찾아 코드 원인을 고칠 때 쓴다.

**배포 저장소까지 자동으로 갱신한다.** 빌드가 끝나면 배포 저장소를 받아 해당 이미지를 쓰는 yaml 을 모두 찾아 digest 를 새 값으로 바꾸고 커밋한다. 다른 저장소에 push 하는 데는 GitHub 기본 토큰을 쓸 수 없어서, 배포 저장소 하나에만 쓰기 권한이 있는 deploy key 를 따로 만들었다. 처음 배포하는 서비스는 매니페스트를 직접 추가하고, 이후 갱신만 자동이다.

12-13 에 이 키를 저장소 비밀에서 main 전용 environment(`deploy-bump`)로 옮겼다. 저장소 비밀은 어느 브랜치의 워크플로에서도 꺼낼 수 있다. 수정안 루프가 `fix/` 브랜치에서 CI 를 돌리게 되면서, 그 브랜치에서 배포 키를 읽을 수 없게 막아야 했다.

**레지스트리 인증을 없앴다.** 이미지는 GitHub 의 ghcr.io 에 올리고, 패키지를 Public 으로 바꿔 두었다. 클러스터가 이미지를 받을 때 별도 pull secret 이 필요 없다.

**최소한의 검사에서 시작했다.** 처음 `test.yml` 은 push 와 PR 마다 두 가지만 봤다. gitleaks 로 비밀 값이 커밋되지 않았는지, ruff 로 문법 오류나 정의되지 않은 이름 같은 명백한 버그가 없는지다. 지금은 같은 워크플로가 서비스별 시험도 돌린다 (아래 "시험을 통과한 커밋만 빌드한다").

## 결과

- Day 1 에 demo-app, load-gen 이미지를, Day 2 에 MCP 서버 3개와 에이전트 이미지를 이 파이프라인으로 빌드·서명했다. 이후 수정은 위 예처럼 digest 교체 커밋까지 자동으로 이어졌다.
- 이미지 라벨을 더하느라 `build.yml` 이 바뀐 커밋(`c4f7e7d`)에서는 서비스 12개 이미지가 모두 다시 빌드되어 배포 저장소 커밋 하나로 갱신됐다.
- 서명된 이미지가 배포 저장소 CI 의 서명 검증을 통과한 뒤에 배포됐다. 검증 기준은 "인증서의 주체가 이 저장소 main 브랜치의 워크플로이고, 발급자가 GitHub Actions 인 서명" 이다.

```
--certificate-identity-regexp '^https://github\.com/UHeeJoon/kube-chatops/\.github/workflows/.+@refs/heads/main$'
--certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## 시험을 통과한 커밋만 빌드한다 (12-03)

**시험과 빌드가 서로 모르는 두 워크플로였다.** 시험이 실패한 커밋도 이미지가 되고, 서명되고, 배포 저장소까지 갔다. 서명은 "이 저장소의 main 에서 나왔다" 만 증명하지 "시험을 통과했다" 는 증명하지 않는다. 프로젝트가 자라면서 시험은 검사 두 개에서 꽤 늘어 있었는데, 그 결과가 배포를 막지 못하고 있었다.

세 가지를 고쳤다.

- 빌드 워크플로가 `test.yml` 을 그대로 불러 먼저 돌리고, 통과해야 빌드한다. 시험이 실패하면 digest 반영도 하지 않는다.
- 서비스 하나의 빌드가 실패해도 성공한 서비스는 반영한다. 전에는 하나가 실패하면 같이 바뀐 다른 서비스도 배포되지 않았다.
- 쓰는 action 을 태그가 아니라 커밋 SHA 로 고정했다. 태그는 나중에 다른 코드를 가리키도록 바뀔 수 있다. 이미지를 digest 로 고정하는 것과 같은 이유다.

```mermaid
flowchart LR
  subgraph TEST["test.yml"]
    T1[gitleaks · ruff]
    T2["Python 시험<br/>학습 · 서빙 · 정책 제안<br/>agent (실제 Postgres)<br/>chat-gateway 설치 도구"]
    T3["Rust<br/>mcp-observe · mcp-runbook<br/>chat-gateway-rs<br/>서식 · clippy · 시험 · cargo-deny"]
    T4["n8n<br/>생성 결과 비교 · Code 노드 시험"]
    T5[demo-app 시험]
  end
  M[main push] --> TEST
  F["fix/** push<br/>(수정안 브랜치)"] --> TEST
  PRQ[PR] --> TEST
  TEST -->|"main 이고 통과"| BLD["build.yml<br/>빌드 · 서명 · digest bump"]
  TEST -->|"fix/ 결과"| AG["수정안 판정<br/>(agent 가 읽음)"]
```

지금 `test.yml` 이 돌리는 것은 이렇다.

- 비밀 값 검사(gitleaks)와 ruff.
- 이상 탐지 학습·서빙 계약·정책 제안 학습 시험.
- Rust 서비스 셋(`mcp-observe`, `mcp-runbook`, `chat-gateway-rs`)의 서식, clippy(경고도 실패), 시험, cargo-deny(취약점·라이선스·출처). MCP 조회 서버의 "범위 밖 요청을 거절하는가" 시험과 게이트웨이의 고정 사례 시험이 여기에 든다.
- n8n 워크플로: 생성 결과가 저장소의 JSON 과 같은지, Code 노드를 꺼내 가짜 입력으로 돌린 판단 시험.
- 에이전트 시험 (작업 대기열은 실제 PostgreSQL 에서).
- `demo-app` 단위 시험. 이 잡의 이름은 코드 수정안 연결 `demo-code` 의 판정 검사 이름이라, 바꾸면 연결 목록도 바꿔야 한다.

**`fix/` 브랜치에서도 시험이 돈다 (12-14).** [장애 수정안](장애-수정안)은 에이전트가 `fix/` 브랜치에 커밋한 결과를 저장소 CI 로 판정한다. 그래서 `test.yml` 은 main 과 `fix/**` push 에서 모두 돈다. 빌드는 main 에서만 하고, 배포 키는 main 전용 environment 에 있어 `fix/` 브랜치의 CI 는 읽지 못한다.

## 이정표 릴리스 (12-12)

**배포는 digest 로 하지만, 이정표에서 돌던 이미지는 이름으로 찾고 싶었다.** `release.yml` 은 사람이 main 의 커밋에 `v0.5.0` 같은 태그를 찍으면 돈다. 다시 빌드하지 않는다. 그때 배포 저장소에 적힌 이미지 digest 마다 같은 버전 태그를 붙이고, 지난 태그 뒤로 머지된 PR 을 라벨별로 묶은 노트(`.github/release.yml`)와 이미지 표로 GitHub Release 를 만든다.

12-12 에 지난 단계를 v0.1.0(알림 → AI 조사 → Slack 보고)부터 v0.5.0(알림 공통 틀과 Rust 조회 서버)까지 다섯 릴리스로 묶었다.

## 겪은 문제

**빌드 대상 찾기 단계가 아무 메시지 없이 실패했다.** GitHub Actions 는 셸 스크립트를 `bash -e` 로 실행한다. 명령 하나라도 실패하면 바로 끝나는 모드다. Dockerfile 이 있는 폴더를 고르려고 `[ -f x ] && echo ...` 를 썼는데, 파일이 없으면 이 줄 전체가 "실패" 로 끝난다. 그래서 Dockerfile 이 없는 폴더(당시에는 자리만 잡아 둔 `services/agent`, `services/chat-gateway` 등)가 있으면 스크립트가 에러 메시지 없이 멈췄다. `if ...; then ...; fi` 로 바꿔 해결했다.

**익명으로 이미지를 받아 보니 404 가 났다.** 패키지를 Public 으로 바꾼 뒤 확인하는데 404 가 나서 권한 문제인 줄 알았다. 실제로는 존재하지 않는 태그로 조회한 실수였고, digest 로 조회하니 200 이었다.

## 기술 선택

- **cosign keyless vs 키 기반 서명.** 키 기반은 개인 키를 어딘가에 보관하고 교체해야 한다. keyless 는 GitHub 신원으로 서명하므로 관리할 키가 없고, 검증할 때 "어느 저장소, 어느 브랜치" 까지 조건으로 걸 수 있다.
- **소스 저장소와 배포 저장소 분리.** CI 가 배포 저장소에 digest 커밋을 남기고, 실제 반영은 Argo CD 가 배포 저장소를 보고 한다. 클러스터 접근 권한이 CI 에 필요 없고, 무엇이 언제 배포됐는지가 배포 저장소의 커밋 이력으로 남는다.
