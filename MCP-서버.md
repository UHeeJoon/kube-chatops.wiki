# MCP 서버

에이전트가 클러스터를 **읽는** 유일한 통로. 서버마다 한 가지 데이터 소스만 맡고, 쓰기 기능은 없다.
코드: `services/mcp-prometheus`, `services/mcp-loki`, `services/mcp-k8s`, 공통 `services/mcp-common`.

## 무엇을

| 서버 | 도구 | 제한 |
|---|---|---|
| mcp-prometheus | `query_instant`, `query_range`, `list_firing_alerts` | 기간 ≤ 360분, 시계열 ≤ 20, 점 ≤ 60개(간격 자동), PromQL 타임아웃 15~20초 |
| mcp-loki | `search_logs`, `error_summary` | 허용 ns(`demo`)만, 기간 ≤ 120분, 줄 ≤ 100, 줄 길이 600자 |
| mcp-k8s | `get_pod_status`, `get_events`, `describe_deployment`, `rollout_history` | 허용 ns(`demo`)만, RBAC 은 get/list 만 (secrets 없음) |

공통: 결과는 JSON 한 덩어리, 12,000자 넘으면 자르고 "범위를 좁혀 다시 조회" 안내를 붙인다.

## 요청 하나가 거치는 검사

```mermaid
flowchart LR
  A[agent<br/>aiops] -->|1. NetworkPolicy<br/>aiops ns 만 8080| H[2. Host 헤더<br/>허용 목록]
  H --> B[3. Bearer 토큰<br/>hmac 비교]
  B --> V[4. 입력 검사<br/>ns 허용 목록 · 기간 · 개수]
  V --> Q[쿼리 조립<br/>서버가 직접]
  Q -->|5. RBAC get/list<br/>+ 이그레스 1곳| D[(Prometheus / Loki / API 서버)]
  Q --> C[6. 결과 12,000자 제한]
```

하나가 뚫려도 다음 단계가 막는다. 예를 들어 토큰이 새도 demo ns 밖은 4번(코드)과 5번(RBAC)에서 막힌다.

![Hubble 에서 본 mcp ns](images/hubble-mcp.png)

Hubble 서비스 맵 (11-26). 들어오는 건 agent(aiops)와 메트릭 수집(prometheus → 9090)뿐이고, 나가는 건 각 서버가 맡은 백엔드 하나씩이다 (mcp-prometheus → prometheus:9090, mcp-loki → loki:3100). mcp-k8s 의 API 서버 연결은 서비스 맵에 따로 그려지지 않는다.

## 어떻게

- **SDK**: 공식 Python MCP SDK **2.3.0**. 2.x 에서 `FastMCP` 가 `mcp.server.mcpserver.MCPServer` 로 바뀌었다 (`mcp.server.fastmcp` import 는 오류).
- **전송**: Streamable HTTP `:8080/mcp`, `stateless_http=True`, `json_response=True`. 서버가 세션을 들고 있지 않아 재시작, 복제본 증가에 영향이 없다.
- **인증**: `mcp_common.BearerAuth` (ASGI 미들웨어). `Authorization: Bearer <MCP_TOKEN>` 이 아니면 401. 토큰이 없거나 32자 미만이면 **서버가 시작하지 않는다** (실수로 무인증 배포 방지). `/healthz` 만 예외.
- **Host 검사**: SDK 의 DNS rebinding 방지가 기본으로 켜져 있어 Host 헤더가 허용 목록에 없으면 거절한다. `serve()` 가 `<svc>`, `<svc>.mcp.svc(.cluster.local)`, localhost 를 `:*` 포트 패턴으로 등록한다.
- **메트릭**: `:9090/metrics` — `mcp_tool_calls_total{tool,status}`, `mcp_tool_duration_seconds`, `mcp_auth_failures_total`.
- **감사 로그**: 도구 호출마다 JSON 한 줄 (tool, status, seconds, args) → Alloy → Loki.
- **오류 처리**: 범위 밖 입력은 `ToolInputError` → "입력 오류: …" 문자열로 모델에게 돌려준다 (모델이 고쳐서 다시 부름). 백엔드 예외도 문자열로 바꿔 서버는 죽지 않는다.
- **공통 패키지 빌드**: 각 서버 Dockerfile 이 `COPY --from=mcp-common` 으로 가져온다. CI 의 build-push-action 에 `build-contexts: mcp-common=services/mcp-common`. `mcp-common` 이 바뀌면 `services/mcp-*` 를 모두 다시 빌드한다.
  로컬: `docker build --build-context mcp-common=services/mcp-common services/mcp-loki`

### Loki 라벨 주의

Alloy 가 붙이는 `service_name` 은 **컨테이너 이름**(`app`)이라 서비스 구분이 안 된다.
그래서 `service` 인자는 파드 이름 접두어로 고른다: `{namespace="demo", pod=~"demo-app-[a-z0-9]+(-[a-z0-9]+)?"}`.
모델은 LogQL 을 직접 쓰지 않는다. 서버가 라벨과 검색어를 받아 쿼리를 만들고(값은 JSON 문자열로 이스케이프), ns 를 허용 목록으로 검사한다 → 다른 ns 로그를 볼 수 없다.

## 왜

| 결정 | 이유 |
|---|---|
| 데이터 소스별 서버 분리 | 권한(RBAC, 네트워크)을 서버 단위로 최소화. mcp-k8s 만 API 서버에, mcp-loki 만 Loki 에 닿는다 |
| 쿼리를 서버가 조립 (Loki), ns 허용 목록 (전부) | RBAC/네트워크와 코드의 이중 제한. 프롬프트 인젝션으로 범위를 넓힐 수 없다 |
| 결과 크기 상한 | LLM 입력 토큰 = 비용. 큰 결과는 요약 통계(min/max/avg/last)와 줄인 값만 |
| stateless | 세션 고정(sticky) 불필요, 파드 교체 중에도 요청이 깨지지 않음 |

### A2A 대신 MCP 인 이유 (2026-11-26 검토)

- MCP 는 에이전트 → **도구**, A2A 는 에이전트 → **에이전트** 위임 규약이다. A2A 로 바꾸면 "조회 도구"가 각자 LLM 을 가진 "조회 에이전트"가 된다.
- 보안: A2A 도 인증은 HTTP 계층(OAuth2, Bearer, mTLS)이라 이득이 없고, 하위 에이전트마다 LLM 이 생겨 **프롬프트 인젝션이 닿는 곳이 늘어난다**. 결정적 코드 도구가 감사와 검증이 쉽다.
- 비용: 하위 에이전트마다 LLM 호출이 생겨 조사 1건 토큰이 대략 2~4배. MCP 도구는 토큰 비용 0 (결과 크기만 관리).
- A2A 가 맞는 자리: 외부 에이전트가 이 Copilot 에 조사를 맡길 때, 에이전트 **앞단**에 붙인다. 지금 호출자는 n8n 하나라 REST 로 충분.
- 추가 강화 후보: 정적 Bearer 토큰 대신 projected SA 토큰(audience, 1시간 만료) + TokenReview 검증. homelab 에 `system:auth-delegator` 바인딩이 필요해 보류.

## 검증 (2026-11-26, 로컬 + 클러스터 포트포워드)

- 토큰 없음 → 401, 허용 밖 ns(`aiops`) → "입력 오류", 잘못된 service 이름 → "입력 오류"
- 9개 도구 모두 MCP 클라이언트(`mcp.Client` + `streamable_http_client`)로 호출 성공
