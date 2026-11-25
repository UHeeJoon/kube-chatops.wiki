# kube-chatops 위키

Slack 에서 쿠버네티스 장애를 조사하고, **사람이 승인한 조치만** 실행하는 ChatOps 코파일럿.
이 저장소는 소스(서비스 코드, 이미지 CI)이고, 배포 매니페스트는 [kube-chatops-deploy](https://github.com/UHeeJoon/kube-chatops-deploy/wiki)에 있다.

## 구조

```
Slack ─(Socket Mode)─ chat-gateway ─ n8n ─ LangGraph agent ─ MCP 서버들
                                      │        prometheus / loki / k8s / anomaly / runbook
                                      └─ 승인 후 실행 (restart, rollback, scale) + 감사 로그
MLOps: Prometheus 메트릭 → Argo Workflows 학습 → MLflow 등록 → KServe 서빙 → mcp-anomaly
```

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
