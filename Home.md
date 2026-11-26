# kube-chatops

> Slack 에서 "주문 조회가 느려졌어요" 라고 물으면 AI 가 쿠버네티스 클러스터를 조사해 원인과 근거를 답하고, 조치는 **사람이 승인한 것만** 실행하는 ChatOps 코파일럿.
> 기간 11-25 ~ 진행 중 · Python, LangGraph, Claude API, MCP, n8n, GitHub Actions, cosign, MLflow, Argo Workflows, KServe · 코드 [UHeeJoon/kube-chatops](https://github.com/UHeeJoon/kube-chatops)

## 프로젝트 소개

장애가 나면 사람은 대시보드를 보고, 로그를 뒤지고, 최근 배포를 확인한다. 이 반복 작업을 AI 에게 맡기는 프로젝트다.
흐름은 **Slack → n8n → LangGraph 에이전트 → MCP 서버** 순서다. 운영자가 Slack 에 질문하거나 알림이 오면 n8n 워크플로가 에이전트를 부르고, 에이전트는 MCP 서버를 통해 메트릭·로그·파드 상태를 읽어 보고서를 쓴다.

가장 중요한 원칙은 하나다. **AI 는 조사하고 제안만 한다.** 재시작이나 롤백 같은 실제 조치는 Slack 의 승인 버튼을 사람이 누른 뒤에야 n8n 이 실행한다. LLM 이 잘못 판단해도 클러스터는 바뀌지 않고, 누가 무엇을 승인했는지 기록이 남는다.

클러스터는 집에서 운영하는 홈랩 쿠버네티스다. 이 저장소는 서비스 소스와 이미지 CI 이고, 배포 매니페스트와 클러스터 플랫폼은 각각 별도 저장소로 나눴다.

## 아키텍처

```mermaid
flowchart LR
  U([운영자]) <-->|Slack| GW[chat-gateway<br/>Socket Mode]
  GW <--> N8N[n8n<br/>워크플로 · 승인 버튼]
  N8N -->|/route /investigate| AG[agent<br/>LangGraph + Claude]
  AG -->|읽기만| MP[mcp-prometheus]
  AG --> ML[mcp-loki]
  AG --> MK[mcp-k8s]
  AG --> MA[mcp-anomaly]
  MA --> KS[KServe<br/>이상 탐지 모델]
  AG -.->|Day 5| MR[mcp-runbook]
  N8N ==>|승인 후에만<br/>restart · rollback · scale| K8S[(demo 워크로드)]
  MP --> PR[(Prometheus)]
  ML --> LO[(Loki)]
  MK --> K8S

  classDef done fill:#d1fae5,stroke:#059669;
  classDef todo fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:4;
  class AG,MP,ML,MK,GW,N8N,MA,KS done;
  class MR todo;
```

*초록은 11-26 (Day 4) 기준으로 클러스터에 배포된 것, 점선은 아직 만들지 않은 것이다. 굵은 화살표(실제 조치)는 사람이 승인해야만 지나간다.*

이상 탐지 모델은 Prometheus 메트릭으로 Argo Workflows 에서 학습하고, MLflow 에 등록한 뒤, KServe 로 서빙해서 `mcp-anomaly` 도구로 에이전트에게 준다. 다음은 런북 검색(RAG, Day 5)이다.

## 하이라이트

- **AI 가 실제 장애 원인을 맞혔다.** 데모 앱에 에러 30% 와 지연 800ms 를 일부러 넣고 조사시켰더니 둘 다 원인을 맞혔다 (신뢰도 0.9). 조사 한 건에 34~41초, 비용은 $0.15~0.18 였다. → [에이전트](에이전트)
- **Slack 에서 바로 묻고, 알림이 오면 먼저 조사한다.** 봇을 멘션하면 같은 스레드에 답이 달리고, 장애 알림이 뜨면 사람이 묻기 전에 조사 결과가 달린다. 단순 조회는 한 줄로, 장애는 영향·원인·조치 개조식 보고서로 답한다. → [Slack 챗봇](Slack-챗봇)
- **호출 단위로 재서 LLM 비용을 절반 이하로 줄였다.** 캐시가 깨지는 원인 세 가지를 찾아 고쳐 조사 한 건 $0.153 → $0.067, 후속 질문 $0.043 → $0.008, 캐시 적중률 49% → 77%. → [LLM 비용 최적화](LLM-비용-최적화)
- **이상 탐지 모델을 MLOps 흐름으로 붙였다.** Prometheus 지표와 장애 주입 정답으로 학습 → 평가 → 등록을 Argo Workflows 가 매주 돌리고, MLflow 에 기록하고, KServe 로 서빙한다. 평가 F1 1.0, 오탐 0. 학습 중 "정답 없는 장애가 정상으로 학습됨", "분산 0 특성을 못 보는 z-score" 같은 데이터 문제를 찾아 고쳤다. 에이전트 보고서 근거에 "이상 탐지 19:48~ p95 z=53.5" 가 들어간다. → [이상 탐지 모델](이상-탐지-모델)
- **웹셸 공격을 먼저 끊고 나중에 보고한다.** 웹 서버가 셸을 실행하려는 순간 Tetragon(eBPF)이 커널에서 그 프로세스만 종료하고, 알림 → AI 조사 → Slack 보고로 이어진다. PHP·Java 웹셸 재현에서 둘 다 명령 결과가 나가지 않았고 서버는 계속 돌았다. 공격 → Slack 보고 65초. → [보안 탐지와 차단](보안-탐지와-차단)
- **비용 한도가 코드로 걸려 있다.** 하루 $5, 조사 한 건 $0.60, LLM 호출 10회, 도구 호출 15회, 180초를 넘으면 멈춘다. 쓴 돈은 Grafana 대시보드로 본다. → [에이전트](에이전트)
- **AI 는 클러스터를 읽기만 한다.** 도구는 읽기 전용 MCP 서버 3개(9개 도구)로만 쓰고, 서버마다 토큰 인증, 네임스페이스 허용 목록, 쿠버네티스 읽기 권한, 네트워크 정책이 겹겹이 걸려 있다. 토큰이 없으면 401, demo 네임스페이스 파드는 MCP 서버에 접근할 수 없음을 확인했다. → [MCP 서버](MCP-서버)
- **배포되는 이미지는 서명되고 검증된다.** main 에 push 하면 바뀐 서비스만 빌드해 ghcr.io 에 올리고, cosign 으로 서명한 뒤 배포 저장소의 이미지 digest 를 자동으로 바꾼다. 배포 저장소 CI 는 서명이 이 저장소 main 에서 나온 것인지 검증한 뒤에만 반영한다. → [이미지 CI](이미지-CI)
- **장애를 마음대로 재현할 수 있다.** 데모 앱은 API 하나로 지연, 에러, 메모리 누수를 켜고 끈다. 부하 생성기는 1시간 주기로 오르내리는 트래픽을 계속 보낸다. → [데모 앱과 부하 생성기](데모-앱과-부하-생성기)

## 읽는 순서

1. [데모 앱과 부하 생성기](데모-앱과-부하-생성기): AI 가 조사할 "장애 난 서비스" 를 어떻게 만들었는지.
2. [이미지 CI](이미지-CI): 코드가 서명된 이미지가 되어 클러스터까지 가는 길.
3. [MCP 서버](MCP-서버): AI 에게 클러스터를 안전하게 읽게 해 주는 도구 서버와 여러 겹의 보안 장치.
4. [에이전트](에이전트): AI 가 스스로 조사 순서를 정하는 방식, 비용 통제, 실제 조사 결과.
5. [Slack 챗봇](Slack-챗봇): Slack 질문과 장애 알림이 AI 조사로 이어지는 흐름, 답 형식과 비용 개선.
6. [LLM 비용 최적화](LLM-비용-최적화): 비용이 새는 곳을 호출 단위로 찾아 고친 과정과 전후 비교.
7. [이상 탐지 모델](이상-탐지-모델): 지표로 학습한 모델을 평가·등록·서빙하고 에이전트 도구로 붙인 과정.
8. [보안 탐지와 차단](보안-탐지와-차단): 웹셸 실행을 커널에서 끊고 보고하는 흐름, 재현 결과와 겪은 문제.
9. [진행 기록](진행-기록): 날짜별로 한 일과 다음 할 일.

## 관련 위키

- [kube-chatops-deploy 위키](https://github.com/UHeeJoon/kube-chatops-deploy/wiki): 이 서비스들을 클러스터에 배포하는 매니페스트, 서명 검증, 네트워크 정책.
- [homelab 위키](https://github.com/UHeeJoon/homelab/wiki): 프로젝트가 올라가는 홈랩 쿠버네티스 플랫폼 (Argo CD, Vault, 관측 스택).

## 저장소 구조

| 경로 | 내용 |
|---|---|
| `services/` | agent, mcp-* 서버, chat-gateway. Dockerfile 이 있는 폴더는 CI 가 이미지로 만든다 |
| `demo/` | 장애 재현용 demo-app, load-gen |
| `.github/workflows/` | 이미지 빌드·서명(`build.yml`), 비밀 값과 문법 검사(`test.yml`) |
| `ml/`, `n8n/workflows/`, `docs/runbooks/`, `scenarios/` | 학습 파이프라인, n8n 워크플로, 런북, 평가 시나리오 (이후 단계) |
