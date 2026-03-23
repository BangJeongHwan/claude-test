# 의존성 분석 데이터 예시

dependency-analyzer 스킬에서 사용하는 데이터 형식 예시입니다.

---

## 패키지 노드 예시

### Domain Layer

```json
{
  "data": {
    "id": "com-example-user-domain",
    "label": "user.domain",
    "type": "domain",
    "module": "core-service",
    "metadata": {
      "fullPath": "com.example.user.domain",
      "classes": ["User", "UserId", "Email", "UserRepository"],
      "classCount": 4,
      "fanIn": 8,
      "fanOut": 1,
      "instability": 0.111,
      "layer": "domain",
      "what": "사용자 도메인 모델과 리포지토리 인터페이스를 정의합니다."
    }
  }
}
```

### Application Layer

```json
{
  "data": {
    "id": "com-example-user-application",
    "label": "user.application",
    "type": "application",
    "module": "core-service",
    "metadata": {
      "fullPath": "com.example.user.application",
      "classes": ["RegisterUserUseCase", "GetUserUseCase", "UserService"],
      "classCount": 3,
      "fanIn": 4,
      "fanOut": 3,
      "instability": 0.429,
      "layer": "application",
      "what": "사용자 관련 유스케이스와 서비스 구현을 포함합니다."
    }
  }
}
```

### Adapter Layer

```json
{
  "data": {
    "id": "com-example-user-adapter-web",
    "label": "user.adapter.web",
    "type": "adapter",
    "module": "core-service",
    "metadata": {
      "fullPath": "com.example.user.adapter.in.web",
      "classes": ["UserController", "UserRequest", "UserResponse"],
      "classCount": 3,
      "fanIn": 1,
      "fanOut": 4,
      "instability": 0.8,
      "layer": "adapter",
      "what": "HTTP REST API 엔드포인트를 제공하는 웹 어댑터입니다."
    }
  }
}
```

---

## Edge (의존성) 예시

### 정상 의존성

```json
{
  "data": {
    "source": "com-example-user-application",
    "target": "com-example-user-domain",
    "label": "depends",
    "weight": 5,
    "metadata": {
      "importCount": 5,
      "imports": ["User", "UserId", "Email", "UserRepository", "UserNotFoundException"],
      "isViolation": false
    }
  }
}
```

### 레이어 위반 의존성

```json
{
  "data": {
    "source": "com-example-user-domain",
    "target": "com-example-user-application",
    "label": "depends",
    "weight": 1,
    "metadata": {
      "importCount": 1,
      "imports": ["UserService"],
      "isViolation": true,
      "violationType": "layer-violation",
      "violationMessage": "Domain → Application 역방향 의존"
    }
  }
}
```

---

## 순환 참조 예시

### Critical Cycle (3+ 패키지)

```json
{
  "id": "cycle-1",
  "severity": "critical",
  "nodeCount": 3,
  "path": [
    "com-example-order-domain",
    "com-example-payment-domain",
    "com-example-user-domain",
    "com-example-order-domain"
  ],
  "description": "주문 → 결제 → 사용자 → 주문 순환 참조 발견",
  "impact": "변경 전파 범위가 넓어져 유지보수가 어려움",
  "suggestion": "중간에 이벤트 기반 통신을 도입하거나, 공통 인터페이스를 별도 패키지로 분리하세요",
  "affectedClasses": [
    { "package": "order.domain", "classes": ["Order", "OrderService"] },
    { "package": "payment.domain", "classes": ["Payment", "PaymentService"] },
    { "package": "user.domain", "classes": ["User"] }
  ]
}
```

### Warning Cycle (2 패키지)

```json
{
  "id": "cycle-2",
  "severity": "warning",
  "nodeCount": 2,
  "path": [
    "com-example-alert-service",
    "com-example-notification-service",
    "com-example-alert-service"
  ],
  "description": "알림 서비스와 노티피케이션 서비스 간 양방향 의존",
  "impact": "두 서비스가 강하게 결합되어 독립 배포가 어려움",
  "suggestion": "인터페이스를 통한 의존성 역전을 적용하세요"
}
```

---

## 레이어 위반 예시

```json
{
  "id": "violation-1",
  "type": "layer-violation",
  "severity": "error",
  "source": {
    "package": "com.example.user.domain",
    "layer": "domain",
    "class": "User.kt",
    "line": 15
  },
  "target": {
    "package": "com.example.user.application",
    "layer": "application",
    "class": "UserService"
  },
  "description": "Domain 레이어에서 Application 레이어를 import",
  "rule": "Domain → Application 의존 금지",
  "suggestion": "Domain에서 필요한 기능은 Port 인터페이스로 정의하고 Application에서 구현하세요"
}
```

---

## 안정성 위반 예시

```json
{
  "id": "stability-violation-1",
  "type": "stability-violation",
  "severity": "warning",
  "source": {
    "package": "com.example.core.domain",
    "instability": 0.1,
    "stability": "stable"
  },
  "target": {
    "package": "com.example.adapter.external",
    "instability": 0.9,
    "stability": "unstable"
  },
  "description": "안정적인 패키지(I=0.1)가 불안정한 패키지(I=0.9)에 의존",
  "rule": "Stable Dependency Principle (SDP) 위반",
  "suggestion": "인터페이스를 통한 추상화로 의존성 방향을 역전하세요"
}
```

---

## 메트릭 요약 예시

```json
{
  "summary": {
    "totalModules": 3,
    "totalPackages": 45,
    "totalClasses": 234,
    "totalDependencies": 128,
    "avgFanIn": 2.84,
    "avgFanOut": 2.84,
    "avgInstability": 0.52
  },
  "healthIndicators": {
    "cycleCount": 2,
    "layerViolations": 5,
    "stabilityViolations": 3,
    "highFanOutPackages": 4,
    "isolatedPackages": 2
  },
  "healthScore": 78,
  "grade": "B",
  "gradeDescription": "개선이 필요한 부분이 있지만 전반적으로 양호합니다"
}
```

---

## 모듈 의존성 예시

```json
{
  "modules": [
    {
      "name": "core-service",
      "path": "core-service",
      "packageCount": 25,
      "dependsOn": ["common"],
      "dependedBy": ["gateway", "batch"]
    },
    {
      "name": "gateway",
      "path": "gateway",
      "packageCount": 8,
      "dependsOn": ["core-service", "common"],
      "dependedBy": []
    },
    {
      "name": "common",
      "path": "common",
      "packageCount": 12,
      "dependsOn": [],
      "dependedBy": ["core-service", "gateway", "batch"]
    }
  ],
  "moduleDependencies": [
    { "source": "gateway", "target": "core-service", "type": "implementation" },
    { "source": "core-service", "target": "common", "type": "api" },
    { "source": "gateway", "target": "common", "type": "implementation" }
  ]
}
```

---

## 건강도 점수 계산

```
healthScore = 100 - (penalties)

penalties:
  - 순환 참조 (Critical): -10점/개
  - 순환 참조 (Warning): -5점/개
  - 레이어 위반: -3점/개
  - 안정성 위반: -2점/개
  - 고립된 패키지: -1점/개

등급:
  A: 90-100 (우수)
  B: 75-89 (양호)
  C: 60-74 (보통)
  D: 40-59 (주의)
  F: 0-39 (위험)
```
