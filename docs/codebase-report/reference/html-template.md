# HTML Template Guide for Codebase Report v3.1

Cytoscape.js 기반 인터랙티브 보고서 템플릿 가이드입니다.

**실제 템플릿 파일**: [template.html](template.html)

## v3.1 주요 변경사항

### 디자인 개선
- **Glassmorphism**: 반투명 패널, backdrop-filter: blur
- **그라데이션 보더**: 호버 시 애니메이션 효과
- **부드러운 트랜지션**: 모든 인터랙션에 ease 적용
- **더 나은 타이포그래피**: Inter 폰트, 가독성 개선
- **새로운 노드 색상**: publisher (민트), cache (라벤더), s2s (라임)

### 레이아웃 개선
- **Dagre 기본 적용**: 계층형 레이아웃으로 깔끔한 노드 배치
- **network-simplex ranker**: 더 나은 계층 배치 알고리즘
- **간격 증가**: nodeSep 100, rankSep 120, edgeSep 50
- ⚠️ **섹션별 레이아웃 변경 없음**: 노드를 모으지 않고 fade만 적용

### 포커싱 개선 (v3.1 핵심 변경)
- **숨기기 대신 페이드**: 선택하지 않은 노드는 opacity 0.15로 페이드
- **전체 컨텍스트 유지**: 모든 노드가 항상 보임
- **선택 노드 강조**: 핑크 보더 + 글로우 효과
- ⚠️ **노드를 재배치하지 않음**: 섹션 선택 시 레이아웃 유지 (하이라이트만)

### 상세 설명 강화
- **도메인**: 모든 필드와 타입 표시
- **컨트롤러**: HTTP endpoint 명세 (Method, Path, Request, Response)
- **서비스**: 주요 메서드와 비즈니스 로직 설명
- **Publisher/Consumer**: 토픽, 메시지 타입, 설정
- **Cache**: 캐시 타입, 키 패턴, TTL
- **S2S**: 프로토콜, 방향, 인증 정보

### Components 카테고리
- **Domains (Entity)**: 도메인 엔티티만
- **API Endpoints**: Controller만 (Service 제외)
- **Publishers**: Kafka Producer
- **Consumers**: Kafka Consumer
- **Cache**: Redis/Caffeine 캐시
- **Server-to-Server**: 모듈 간/외부 API 통신
- **Infrastructure**: Adapter, Filter, Aspect, Port 등

## 템플릿 변수

| 변수 | 설명 |
|------|------|
| `{{PROJECT_NAME}}` | 프로젝트 이름 |
| `{{GRAPH_DATA}}` | Cytoscape.js elements 배열 (JSON) |
| `{{PROJECT_OVERVIEW}}` | 프로젝트 개요 정보 (JSON) |
| `{{FEATURES_DATA}}` | 기능별 설명 데이터 (JSON) |

## 데이터 구조

### PROJECT_OVERVIEW

```json
{
  "description": "프로젝트에 대한 간략한 설명",
  "keyComponents": [
    { "name": "Frontend", "description": "React 기반 SPA 애플리케이션" }
  ],
  "techStack": ["Kotlin", "Spring Boot 3.x", "PostgreSQL", "Redis"],
  "dataFlowSummary": "클라이언트 → API Gateway → Controller → UseCase → Repository → Database"
}
```

### FEATURES_DATA

```json
[
  {
    "id": "realtime-price",
    "name": "실시간 시세 수신",
    "summary": "KIS WebSocket으로 최대 40종목 실시간 시세 수신",
    "description": "한국투자증권 Open API의 WebSocket을 통해 해외주식 실시간 체결가를 수신합니다.",
    "flow": [
      {
        "step": 1,
        "nodeId": "kis-token-service",
        "component": "KisTokenService",
        "action": "API 토큰 조회/발급",
        "detail": "Redis에서 캐시된 토큰 조회, 만료 시 KIS API로 새 토큰 발급"
      }
    ],
    "relatedNodes": ["kis-token-service", "kis-websocket-adapter"]
  }
]
```

### 노드 데이터 (Entity 예시)

```json
{
  "id": "user-entity",
  "label": "User",
  "type": "entity",
  "group": "domains",
  "metadata": {
    "what": "사용자 계정 정보를 저장하는 도메인 엔티티입니다.",
    "why": "회원가입, 로그인, 권한 관리에 사용됩니다.",
    "file": "user/domain/entity/User.kt",
    "fields": [
      { "name": "id", "type": "Long", "description": "사용자 고유 식별자" },
      { "name": "email", "type": "String", "description": "로그인용 이메일 (unique)" }
    ],
    "uses": [],
    "usedBy": ["UserService", "AuthService"]
  }
}
```

### 노드 데이터 (Controller 예시)

```json
{
  "id": "user-controller",
  "label": "UserController",
  "type": "controller",
  "group": "api-endpoints",
  "metadata": {
    "what": "사용자 관련 REST API를 제공합니다.",
    "file": "user/adapter/in/web/UserController.kt",
    "endpoints": [
      { "method": "GET", "path": "/users/me", "description": "현재 로그인한 사용자 정보 조회" },
      { "method": "PUT", "path": "/users/me", "description": "사용자 정보 수정", "request": "UpdateUserRequest", "response": "UserResponse" }
    ],
    "uses": ["GetUserUseCase", "UpdateUserUseCase"],
    "usedBy": []
  }
}
```

### 노드 데이터 (Service 예시)

```json
{
  "id": "kis-websocket-service",
  "label": "KisWebSocketService",
  "type": "service",
  "group": "architecture",
  "metadata": {
    "what": "KIS 실시간 시세 WebSocket 연결을 관리합니다.",
    "why": "REST API 폴링 대신 WebSocket을 사용하여 지연 없이 실시간 시세를 받기 위해 필요합니다.",
    "file": "kis/application/service/KisWebSocketService.kt",
    "methods": [
      { "name": "connect()", "description": "WebSocket 연결 수립. 토큰을 헤더에 포함하여 인증" },
      { "name": "subscribe(symbols: List<String>)", "description": "종목 코드 목록으로 실시간 시세 구독. 최대 40종목" }
    ],
    "uses": ["GetKisTokenUseCase", "KisWebSocketPort"],
    "usedBy": ["PriceStreamService"]
  }
}
```

## 노드 유형별 스타일

| 유형 | 색상 | 모양 | 설명 |
|------|------|------|------|
| controller | `#fb7185` (rose) | round-rectangle | REST API 엔드포인트 |
| service | `#fb923c` (orange) | ellipse | 비즈니스 로직 |
| entity | `#4ade80` (green) | round-rectangle | 도메인 엔티티 |
| port | `#fbbf24` (yellow) | diamond | 인터페이스 (포트) |
| adapter | `#a78bfa` (violet) | hexagon | 외부 시스템 어댑터 |
| infrastructure | `#22d3ee` (cyan) | round-rectangle | 인프라 컴포넌트 |
| module | `#818cf8` (indigo) | round-rectangle | 모듈/패키지 |
| **publisher** | `#2dd4bf` (teal) | round-triangle | Kafka Producer |
| **consumer** | `#34d399` (emerald) | round-triangle (↓) | Kafka Consumer |
| **cache** | `#c4b5fd` (lavender) | barrel | Redis/Caffeine 캐시 |
| **s2s** | `#bef264` (lime) | rhomboid | Server-to-Server 통신 |

## 사용 방법

1. [template.html](template.html) 파일을 읽어서 복사
2. 변수 치환:
   - `{{PROJECT_NAME}}` → 프로젝트 이름
   - `{{GRAPH_DATA}}` → 노드/엣지 JSON 배열
   - `{{PROJECT_OVERVIEW}}` → 개요 JSON 객체
   - `{{FEATURES_DATA}}` → 기능 JSON 배열
3. `docs/reports/codebase-report.html`에 저장
