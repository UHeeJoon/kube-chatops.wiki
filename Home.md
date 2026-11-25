# kube-chatops 위키

Slack 에서 쿠버네티스 장애를 조사하고, **사람이 승인한 조치만** 실행하는 ChatOps 코파일럿.
이 저장소는 소스(서비스 코드, 이미지 CI)이고, 배포 매니페스트는 [kube-chatops-deploy](https://github.com/UHeeJoon/kube-chatops-deploy/wiki)에 있다.

## 구조

```mermaid
flowchart LR
  U([운영자]) <-->|Slack| GW[chat-gateway<br/>Socket Mode]
  GW <--> N8N[n8n<br/>워크플로 · 승인 버튼]
  N8N -->|/route /investigate| AG[agent<br/>LangGraph + Claude]
  AG -->|읽기만| MP[mcp-prometheus]
  AG --> ML[mcp-loki]
  AG --> MK[mcp-k8s]
  AG -.->|Day 4~5| MA[mcp-anomaly / mcp-runbook]
  N8N ==>|승인 후에만<br/>restart · rollback · scale| K8S[(demo 워크로드)]
  MP --> PR[(Prometheus)]
  ML --> LO[(Loki)]
  MK --> K8S

  classDef done fill:#d1fae5,stroke:#059669;
  classDef todo fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:4;
  class AG,MP,ML,MK done;
  class GW,MA todo;
```

초록은 배포된 것(11-26 기준), 점선은 아직 만들지 않은 것.
MLOps 쪽은 Prometheus 메트릭 → Argo Workflows 학습 → MLflow 등록 → KServe 서빙 → mcp-anomaly 순서로 붙는다 (Day 4).

| 원칙 | 이유 |
|---|---|
| AI 는 조사와 제안만, 실행은 승인 후 n8n 이 | LLM 오판으로 클러스터가 바뀌지 않게. 누가 무엇을 승인했는지 감사 로그 |
| 도구 호출은 MCP 서버로 분리 | 권한(RBAC)을 도구별로 최소화, 에이전트 교체가 쉬움 |
| 이미지 digest 고정 + 서명 | 배포되는 이미지가 이 저장소 main 에서 빌드된 것임을 보장 |

## 문서

| 문서 | 내용 |
|---|---|
| [이미지 CI](이미지-CI) | 빌드 → ghcr.io → cosign 서명 → 배포 저장소 digest 갱신 |
| [데모 앱과 부하 생성기](데모-앱과-부하-생성기) | demo-app 장애 주입, load-gen 부하 패턴 |
| [MCP 서버](MCP-서버) | prometheus, loki, k8s 읽기 전용 도구, 인증, 제한, A2A 검토 |
| [에이전트](에이전트) | LangGraph 조사 흐름, Claude 호출, 체크포인터, 예산과 상한 |
| [진행 기록](진행-기록) | 날짜별로 한 일 |

## 디렉터리

| 경로 | 내용 |
|---|---|
| `services/<이름>/` | chat-gateway, agent, mcp-* (Dockerfile 이 있으면 CI 가 이미지로 빌드) |
| `demo/<이름>/` | 장애 재현용 demo-app, load-gen |
| `ml/` | 학습 코드, Argo Workflows 파이프라인 |
| `n8n/workflows/` | n8n 워크플로 JSON |
| `docs/runbooks/` | RAG 로 검색할 런북 |
| `scenarios/` | 평가용 장애 시나리오 |
