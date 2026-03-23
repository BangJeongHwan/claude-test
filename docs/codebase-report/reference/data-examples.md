# 데이터 생성 가이드라인 v3.2

codebase-report 스킬에서 사용하는 노드/엣지 데이터 예시입니다.

## v3.2 핵심 변경사항

1. **`what` 필드**: 2-3문장으로 상세히 작성 (1문장 금지)
2. **`fields[].description`**: 필수 (빈 값 금지)
3. **`edges[].label`**: 필수 (모든 연결에 라벨 포함)

---

## 노드 타입별 예시

### Controller (API Endpoints)

HTTP endpoint 명세를 상세하게 포함합니다.

```json
{
  "data": {
    "id": "user-controller",
    "label": "UserController",
    "type": "controller",
    "metadata": {
      "what": "사용자 회원가입과 로그인을 처리하는 HTTP API 컨트롤러입니다. 클라이언트의 인증 요청을 받아 UserService로 위임하고, JWT 토큰을 응답합니다.",
      "why": "클라이언트와 서버 간 HTTP 통신 인터페이스를 제공하고, 요청 검증과 응답 변환을 담당합니다.",
      "file": "user/adapter/in/web/UserController.kt",
      "endpoints": [
        {
          "method": "POST",
          "path": "/api/users/register",
          "name": "register()",
          "request": "RegisterRequest { email, password, nickname }",
          "response": "201 RegisterResponse { id, email, nickname }",
          "description": "신규 사용자 등록"
        },
        {
          "method": "POST",
          "path": "/api/users/login",
          "name": "login()",
          "request": "LoginRequest { email, password }",
          "response": "200 LoginResponse { accessToken, userId } + HttpOnly Cookie",
          "description": "로그인 및 JWT 발급"
        }
      ],
      "uses": ["UserService"],
      "usedBy": ["Gateway"]
    }
  }
}
```

### Entity (Domains)

**필드마다 description을 반드시 포함**합니다.

```json
{
  "data": {
    "id": "filter-entity",
    "label": "Filter",
    "type": "entity",
    "metadata": {
      "what": "주식 스크리닝 조건을 정의하는 도메인 엔티티입니다. RSI, 이동평균 등 기술적 지표 조건을 저장하고, 실시간 시세와 매칭하여 알림을 트리거합니다.",
      "why": "사용자가 원하는 주식 필터링 조건을 영속화하고, 지표 매칭 로직의 기준 데이터를 제공합니다.",
      "file": "alert/domain/entity/Filter.kt",
      "fields": [
        { "name": "id", "type": "Long", "description": "필터 고유 식별자 (auto-generated)" },
        { "name": "userId", "type": "Long", "description": "필터 소유자의 사용자 ID" },
        { "name": "name", "type": "String", "description": "필터 이름 (사용자 입력, 중복 허용)" },
        { "name": "conditions", "type": "List<Condition>", "description": "RSI, MA 등 기술적 지표 조건 목록" },
        { "name": "symbols", "type": "List<String>", "description": "모니터링 대상 종목 코드 목록" },
        { "name": "enabled", "type": "Boolean", "description": "필터 활성화 여부 (비활성 시 매칭 제외)" },
        { "name": "createdAt", "type": "LocalDateTime", "description": "필터 생성 일시" }
      ],
      "uses": [],
      "usedBy": ["FilterService", "FilterMatchService", "FilterJpaAdapter"]
    }
  }
}
```

### Service

메서드 목록과 비즈니스 로직 설명을 포함합니다.

```json
{
  "data": {
    "id": "kis-websocket-service",
    "label": "KisWebSocketService",
    "type": "service",
    "metadata": {
      "what": "한국투자증권 실시간 시세 WebSocket 연결을 관리합니다. 토큰 인증, 연결 수립, 종목 구독, 연결 해제 등 WebSocket 생명주기를 제어합니다.",
      "why": "REST API 폴링 대신 WebSocket을 사용하여 지연 없이 실시간 시세를 받기 위해 필요합니다.",
      "file": "kis/application/service/KisWebSocketService.kt",
      "methods": [
        {
          "name": "connect()",
          "description": "WebSocket 연결 수립. 토큰을 헤더에 포함하여 KIS 서버에 인증"
        },
        {
          "name": "subscribe(symbols: List<String>)",
          "description": "종목 코드 목록으로 실시간 시세 구독. 최대 40종목까지 지원"
        },
        {
          "name": "disconnect()",
          "description": "WebSocket 연결 종료 및 리소스 정리"
        }
      ],
      "uses": ["KisTokenService", "KisWebSocketAdapter"],
      "usedBy": ["PriceStreamService"]
    }
  }
}
```

### Adapter

**what을 상세하게 작성**합니다.

```json
{
  "data": {
    "id": "alert-jpa-adapter",
    "label": "AlertJpaAdapter",
    "type": "adapter",
    "metadata": {
      "what": "Alert 엔티티를 PostgreSQL에 저장하고 조회하는 영속성 어댑터입니다. JPA Repository를 통해 CRUD 작업을 수행하며, 사용자별/상태별 알림 조회 쿼리를 제공합니다.",
      "why": "도메인 로직과 데이터베이스 접근을 분리하여 테스트 용이성과 유연성을 확보합니다.",
      "file": "alert/infrastructure/persistence/AlertJpaAdapter.kt",
      "methods": [
        { "name": "save(alert: Alert)", "description": "알림 저장 또는 업데이트" },
        { "name": "findById(id: Long)", "description": "ID로 알림 조회" },
        { "name": "findByUserId(userId: Long)", "description": "사용자의 모든 알림 조회" },
        { "name": "findUnreadByUserId(userId: Long)", "description": "사용자의 미읽음 알림 조회" }
      ],
      "uses": ["AlertJpaRepository", "Alert"],
      "usedBy": ["AlertService"]
    }
  }
}
```

### Publisher (Kafka Producer)

토픽, 메시지 타입, 설정을 포함합니다.

```json
{
  "data": {
    "id": "stock-price-publisher",
    "label": "StockPriceKafkaAdapter",
    "type": "publisher",
    "metadata": {
      "what": "KIS WebSocket에서 수신한 실시간 주가를 Kafka 토픽으로 발행합니다. JSON 직렬화 후 종목코드를 파티션 키로 사용하여 순서를 보장합니다.",
      "why": "실시간 시세 데이터를 후속 처리 파이프라인(지표 계산, 필터 매칭)에 비동기로 전달합니다.",
      "file": "kis/infrastructure/messaging/StockPriceEventKafkaAdapter.kt",
      "topic": "stock-prices",
      "messageType": "StockPriceEvent { symbol, price, change, changePercent, volume, timestamp }",
      "keyStrategy": "symbol (종목코드) - 동일 종목 메시지는 같은 파티션으로",
      "config": "ACKS=all, Idempotence=true, Retries=3",
      "uses": ["KafkaTemplate"],
      "usedBy": ["KisWebSocketService"]
    }
  }
}
```

### Consumer (Kafka Consumer)

토픽, 그룹 ID, 메시지 타입을 포함합니다.

```json
{
  "data": {
    "id": "indicator-consumer",
    "label": "IndicatorEventListener",
    "type": "consumer",
    "metadata": {
      "what": "stock-indicators 토픽에서 기술 지표 이벤트를 수신하여 필터 매칭을 수행합니다. 매칭된 조건이 있으면 AlertService를 통해 알림을 생성합니다.",
      "why": "실시간 지표와 사용자 필터를 비동기로 매칭하여 알림을 트리거합니다.",
      "file": "stream/infrastructure/messaging/IndicatorEventListener.kt",
      "topic": "stock-indicators",
      "groupId": "filter-match-group",
      "messageType": "IndicatorEvent { symbol, price, rsi, ma5, ma20, ma60, volumeRatio, timestamp }",
      "uses": ["FilterMatchService"],
      "usedBy": []
    }
  }
}
```

### Cache (Redis/Caffeine)

캐시 타입, 키 패턴, TTL을 포함합니다.

```json
{
  "data": {
    "id": "refresh-token-cache",
    "label": "RefreshTokenRedisAdapter",
    "type": "cache",
    "metadata": {
      "what": "JWT Refresh Token을 Redis에 저장하고 관리합니다. 토큰 발급 시 저장, 갱신 요청 시 검증, 로그아웃 시 삭제를 수행합니다.",
      "why": "Refresh Token을 서버 측에서 관리하여 토큰 무효화(로그아웃, 탈취 대응)를 가능하게 합니다.",
      "file": "auth/infrastructure/persistence/RefreshTokenRedisAdapter.kt",
      "cacheType": "Redis (Redisson)",
      "keyPattern": "refresh:{userId}",
      "ttl": "30일",
      "operations": ["save(userId, token)", "get(userId)", "delete(userId)", "exists(userId)"],
      "uses": ["RedissonClient"],
      "usedBy": ["AuthService"]
    }
  }
}
```

### Server-to-Server (S2S)

프로토콜, 방향, 인증 정보를 포함합니다.

```json
{
  "data": {
    "id": "kis-websocket-adapter",
    "label": "KisWebSocketAdapter",
    "type": "s2s",
    "metadata": {
      "what": "한국투자증권 Open API의 WebSocket 서버와 통신하는 어댑터입니다. WSS 프로토콜로 연결하고, 바이너리 메시지를 파싱하여 StockPrice 도메인 객체로 변환합니다.",
      "why": "외부 시스템(KIS)과의 통신 상세를 캡슐화하고, 도메인 로직에 깨끗한 인터페이스를 제공합니다.",
      "file": "kis/infrastructure/websocket/KisWebSocketAdapter.kt",
      "protocol": "WSS (WebSocket Secure)",
      "direction": "Core Service → KIS Open API",
      "auth": "Bearer Token (OAuth 2.0)",
      "endpoints": "wss://ops.koreainvestment.com:21000",
      "uses": ["KIS Open API"],
      "usedBy": ["KisWebSocketService"]
    }
  }
}
```

---

## Edge (연결) 예시

### ⚠️ 모든 Edge에 label 필수

```json
{
  "data": {
    "source": "filter-service",
    "target": "filter-entity",
    "label": "uses"
  }
}
```

### Edge 유형별 예시

```json
[
  { "data": { "source": "user-controller", "target": "user-service", "label": "uses" } },
  { "data": { "source": "filter-service", "target": "filter-entity", "label": "uses" } },
  { "data": { "source": "filter-service", "target": "filter-port", "label": "uses" } },
  { "data": { "source": "filter-jpa-adapter", "target": "filter-port", "label": "implements" } },
  { "data": { "source": "filter-jpa-adapter", "target": "filter-entity", "label": "uses" } },
  { "data": { "source": "indicator-consumer", "target": "filter-match-service", "label": "uses" } },
  { "data": { "source": "filter-match-service", "target": "stock-price-publisher", "label": "uses" } }
]
```

---

## Feature Flow 예시

단계별 상세 설명을 포함합니다.

```json
{
  "id": "realtime-price",
  "name": "실시간 시세 수신",
  "summary": "KIS WebSocket으로 최대 40종목 실시간 시세 수신",
  "description": "한국투자증권 Open API의 WebSocket을 통해 해외주식 실시간 체결가를 수신하고, Kafka 토픽으로 발행하여 후속 처리 파이프라인에 전달합니다.",
  "flow": [
    {
      "step": 1,
      "nodeId": "kis-token-service",
      "component": "KisTokenService",
      "action": "API 토큰 조회/발급",
      "detail": "Redis에서 캐시된 토큰 조회, 만료 시 KIS API로 새 토큰 발급"
    },
    {
      "step": 2,
      "nodeId": "kis-websocket-service",
      "component": "KisWebSocketService",
      "action": "WebSocket 연결 및 종목 구독",
      "detail": "토큰으로 인증 후 WebSocket 연결, 최대 40종목 실시간 시세 구독"
    },
    {
      "step": 3,
      "nodeId": "kis-websocket-adapter",
      "component": "KisWebSocketAdapter",
      "action": "KIS API로부터 실시간 체결가 수신",
      "detail": "바이너리 메시지 파싱, StockPrice 도메인 객체로 변환"
    },
    {
      "step": 4,
      "nodeId": "stock-price-kafka-adapter",
      "component": "StockPriceKafkaAdapter",
      "action": "stock-prices 토픽으로 이벤트 발행",
      "detail": "JSON 직렬화, 종목코드를 파티션 키로 사용"
    }
  ],
  "relatedNodes": [
    "kis-token-service",
    "kis-websocket-service",
    "kis-websocket-adapter",
    "stock-price-kafka-adapter"
  ]
}
```

---

## Features 선정 기준

Features는 **사용자 관점의 주요 기능 흐름**을 기준으로 선정합니다.

### 선정 기준

1. **사용자 시나리오 기반**: 실제 사용자가 수행하는 주요 작업 흐름
   - ✅ 회원가입/로그인, 알림 조회, 필터 생성
   - ❌ 내부 배치 작업, 로깅

2. **End-to-End 흐름**: 시작점부터 최종 결과까지 추적 가능
   - ✅ HTTP 요청 → 비즈니스 로직 → DB/Cache/Kafka
   - ❌ 단일 컴포넌트 내부 동작

3. **핵심 비즈니스 로직**: 프로젝트의 핵심 가치 전달
   - ✅ 실시간 시세 수신, 기술 지표 계산, 필터 매칭
   - ❌ 공통 유틸리티, 예외 처리

4. **데이터 흐름 포함**: 데이터가 어떻게 변환/이동하는지 보여줌
   - ✅ WebSocket 수신 → Kafka 발행 → 지표 계산 → 알림 생성
   - ❌ 단순 CRUD

### 권장 Features 예시

| 카테고리 | Features 예시 |
|---------|--------------|
| 인증 | 회원가입, 로그인, 토큰 갱신, 로그아웃 |
| 실시간 | WebSocket 연결, 시세 수신, 구독 관리 |
| 처리 | 지표 계산, 필터 매칭, 알림 생성 |
| 조회 | 알림 목록, 필터 목록, 포트폴리오 |

---

## 체크리스트

데이터 생성 전 확인사항:

- [ ] 모든 `what` 필드가 2-3문장인가?
- [ ] 모든 `fields[].description`이 작성되었는가?
- [ ] 모든 `edges`에 `label`이 포함되었는가?
- [ ] Entity가 고립되지 않고 Service와 연결되었는가?
- [ ] `uses`와 `usedBy`가 양방향으로 일치하는가?
