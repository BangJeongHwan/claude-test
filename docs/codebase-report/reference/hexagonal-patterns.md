# Hexagonal Architecture Patterns v3.1

헥사고날 아키텍처 컴포넌트 식별 가이드입니다.

## 레이어별 디렉토리 구조

```
Domain Layer (중심)
├── domain/model/        → Entity
├── domain/service/      → Domain Service
└── domain/exception/    → Domain Exception

Application Layer (유스케이스)
├── application/port/in/    → Input Port (UseCase 인터페이스)
├── application/port/out/   → Output Port (Repository 인터페이스)
└── application/service/    → UseCase 구현체

Adapter Layer (외부)
├── adapter/in/web/         → Controller (Input Adapter)
├── adapter/out/persistence/→ Repository 구현 (Output Adapter)
├── adapter/out/external/   → 외부 API Client
└── infrastructure/         → v3.1 신규 (아래 참조)
```

## 파일 패턴

### 기존 컴포넌트

| 유형 | 패턴 | 추출 정보 |
|------|------|----------|
| Controller | `**/adapter/in/web/*Controller.kt` | @RequestMapping, HTTP 메서드 |
| UseCase | `**/application/port/in/*UseCase.kt` | 인터페이스, 메서드 시그니처 |
| Service | `**/application/service/*Service.kt` | 구현체, 주입 의존성 |
| Entity | `**/domain/model/*.kt` 또는 `**/domain/*.kt` | 필드, 연관관계 |
| Port (out) | `**/application/port/out/*Port.kt` | 인터페이스 메서드 |
| Adapter (out) | `**/adapter/out/**/*Adapter.kt` | JPA/외부 연동 구현 |

### v3.1 신규 컴포넌트

| 유형 | 패턴 | 추출 정보 | group 값 |
|------|------|----------|----------|
| **Publisher** | `**/infrastructure/messaging/*KafkaAdapter.kt` | @KafkaTemplate, 토픽명, 메시지 타입 | `publishers` |
| **Consumer** | `**/infrastructure/messaging/*Listener.kt` | @KafkaListener, 토픽, groupId | `consumers` |
| **Cache (Redis)** | `**/infrastructure/cache/*RedisAdapter.kt` 또는 `**/infrastructure/persistence/*RedisAdapter.kt` | Redisson, 키 패턴, TTL | `cache` |
| **Cache (Spring)** | `@Cacheable`, `@CacheEvict` 사용 클래스 | 캐시 이름, 키, TTL | `cache` |
| **S2S** | 모듈 간 통신 또는 외부 API 호출 | 프로토콜, 방향, 인증 | `s2s` |

### Publisher 식별 기준

```kotlin
// KafkaTemplate을 주입받아 send()를 호출하는 클래스
@Component
class StockPriceEventKafkaAdapter(
    private val kafkaTemplate: KafkaTemplate<String, Any>
) : StockPriceEventPort {
    fun publish(stockPrice: StockPrice) {
        kafkaTemplate.send(TOPIC, key, event)  // ← Publisher
    }
}
```

### Consumer 식별 기준

```kotlin
// @KafkaListener 어노테이션이 있는 클래스
@Component
class IndicatorEventListener(
    private val filterMatchService: FilterMatchService
) {
    @KafkaListener(topics = ["stock-indicators"], groupId = "filter-match")
    fun onIndicatorReceived(event: IndicatorEvent) {  // ← Consumer
        filterMatchService.matchIndicators(event)
    }
}
```

### Cache 식별 기준

```kotlin
// Redis: Redisson 사용
@Component
class TokenCacheRedisAdapter(
    private val redissonClient: RedissonClient  // ← Redis Cache
) : TokenCachePort {
    private val bucket = redissonClient.getBucket<CachedToken>("kis:token")
}

// Spring Cache: @Cacheable 어노테이션
@Cacheable(value = ["active-filters"], key = "'all'")  // ← Spring Cache
fun getActiveFilters(): List<Filter>
```

### S2S 식별 기준

```kotlin
// 모듈 간 통신: Gateway → Core Service
// Gateway의 라우팅 설정에서 추출

// 외부 API: Core → KIS API
@Component
class KisApiAdapter(
    private val webClient: WebClient  // ← S2S (외부 API 호출)
) : KisApiPort {
    fun issueToken(): KisToken {
        return webClient.post()
            .uri("https://openapi.koreainvestment.com/oauth2/tokenP")
            .retrieve()
    }
}
```

## Edge 생성 규칙

### 필수 연결 (반드시 생성)

| Source | Target | label | 설명 |
|--------|--------|-------|------|
| Controller | Service | `uses` | HTTP 요청 → 비즈니스 로직 |
| Service | Service | `uses` | 서비스 간 의존 |
| Service | Entity | `creates` / `uses` | **도메인 모델 생성/사용** |
| Service | Port (out) | `uses` | 출력 포트 호출 |
| Service | Adapter | `uses` | 어댑터 직접 사용 시 |
| Service | Publisher | `uses` | Kafka 발행 |
| Service | Cache | `uses` | 캐시 조회/저장 |
| Adapter | Entity | `persists` | DB 저장 시 |
| Publisher | Entity | `publishes` | 이벤트 발행 대상 |

### Service → Entity 연결 기준

```kotlin
// Service가 Entity를 생성하면 → creates
class UserService {
    fun register(command): User {
        val user = User(...)  // ← creates
        return userRepositoryPort.save(user)
    }
}

// Service가 Entity를 사용/처리하면 → uses / processes
class PriceStreamService {
    fun processPrice(stockPrice: StockPrice) {  // ← processes
        val indicators = calculateIndicators(stockPrice)
    }
}
```

### Edge label 종류

| label | 의미 |
|-------|------|
| `uses` | 일반적인 의존/호출 |
| `creates` | 도메인 객체 생성 |
| `processes` | 데이터 처리 |
| `receives` | 데이터 수신 |
| `persists` | DB 저장 |
| `publishes` | 이벤트 발행 |
| `routes` | 라우팅 |
| `calls` | 외부 API 호출 |
| `connects` | 연결 (WebSocket 등) |

## 의존성 방향 검증

```
정상 방향:
  Adapter → Application → Domain

역방향 의존 (위반):
  Domain → Application (X)
  Application → Adapter (X)
```

### 위반 감지 방법

```kotlin
// Domain 레이어에서 이런 import가 있으면 위반
import ...application...  // Domain → Application 위반
import ...adapter...      // Domain → Adapter 위반

// Application 레이어에서 이런 import가 있으면 위반
import ...adapter...      // Application → Adapter 위반
```

## 그래프 그룹 매핑

| 컴포넌트 | group 값 | 설명 |
|----------|----------|------|
| Module | `overview` | 프로젝트 모듈 (Gateway, Core) |
| Layer | `architecture` | Service, Port 등 아키텍처 레이어 |
| Entity | `domains` | 도메인 엔티티 |
| Controller | `api-endpoints` | HTTP API 진입점 |
| **Publisher** | `publishers` | Kafka Producer (v3.1) |
| **Consumer** | `consumers` | Kafka Consumer (v3.1) |
| **Cache** | `cache` | Redis/Caffeine 캐시 (v3.1) |
| **S2S** | `s2s` | Server-to-Server 통신 (v3.1) |
| Adapter, Filter, Aspect | `infrastructure` | 인프라 구현체 |
