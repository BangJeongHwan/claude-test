# 의존성 분석 패턴 가이드

## Import 문 분석

### Kotlin

```kotlin
// 패키지 선언
package com.example.user.application.service

// import 문 추출
import com.example.user.domain.User          // 내부 의존성
import com.example.user.domain.UserId
import com.example.common.exception.*        // 와일드카드 import
import org.springframework.stereotype.Service // 외부 라이브러리
import kotlinx.coroutines.flow.Flow          // 외부 라이브러리
```

### 추출 규칙

| 패턴 | 분류 | 설명 |
|------|------|------|
| `import com.example.*` | 내부 | 프로젝트 베이스 패키지로 시작 |
| `import org.springframework.*` | 외부 | Spring Framework |
| `import kotlinx.*` | 외부 | Kotlin 확장 라이브러리 |
| `import java.*` / `import kotlin.*` | 표준 | JDK/Kotlin 표준 라이브러리 (무시) |

---

## 레이어 식별

### 디렉토리 패턴

```
레이어 우선순위 (먼저 매칭되는 것 사용):

1. domain/     → domain
2. application/ → application
3. adapter/    → adapter
4. infrastructure/ → infrastructure
5. port/       → application (Port는 Application 레이어)
6. service/    → application (명시적 레이어 없으면)
7. controller/ → adapter
8. repository/ → adapter
```

### 파일 패턴

```
클래스명 기반 힌트:

*Entity.kt      → domain
*Repository.kt  → domain (인터페이스) 또는 adapter (구현체)
*Service.kt     → application
*UseCase.kt     → application
*Controller.kt  → adapter
*Adapter.kt     → adapter
*Config.kt      → infrastructure
```

---

## 순환 참조 탐지 알고리즘

### DFS 기반 탐지

```
function detectCycles(graph):
    visited = {}
    recStack = {}  // 현재 재귀 스택
    cycles = []

    for each node in graph:
        if node not in visited:
            dfs(node, visited, recStack, cycles, path=[])

    return cycles

function dfs(node, visited, recStack, cycles, path):
    visited[node] = true
    recStack[node] = true
    path.append(node)

    for each neighbor in graph[node]:
        if neighbor not in visited:
            dfs(neighbor, visited, recStack, cycles, path)
        else if neighbor in recStack:
            // 순환 발견!
            cycleStart = path.indexOf(neighbor)
            cycle = path[cycleStart:] + [neighbor]
            cycles.append(cycle)

    path.pop()
    recStack[node] = false
```

### 순환 심각도 분류

| 심각도 | 조건 | 설명 |
|--------|------|------|
| **critical** | 3개 이상 패키지 | 복잡한 순환, 리팩토링 필요 |
| **warning** | 2개 패키지 | 양방향 의존, 주의 필요 |

---

## 레이어 위반 탐지

### 허용되는 의존 방향

```
✅ 허용:
  adapter      → application → domain
  infrastructure → application → domain
  adapter      → domain (드물지만 허용)

❌ 위반:
  domain       → application
  domain       → adapter
  domain       → infrastructure
  application  → adapter
  application  → infrastructure
```

### 위반 탐지 로직

```
function detectLayerViolation(edge):
    sourceLayer = getLayer(edge.source)
    targetLayer = getLayer(edge.target)

    layerOrder = { domain: 0, application: 1, adapter: 2, infrastructure: 2 }

    if layerOrder[sourceLayer] < layerOrder[targetLayer]:
        return Violation(
            type: "layer-violation",
            message: "${sourceLayer} → ${targetLayer} 역방향 의존"
        )

    return null
```

---

## 메트릭 계산

### Fan-in / Fan-out

```
function calculateMetrics(graph, node):
    fanIn = count(edges where target == node)
    fanOut = count(edges where source == node)

    if fanIn + fanOut == 0:
        instability = 0.5  // 고립된 노드
    else:
        instability = fanOut / (fanIn + fanOut)

    return { fanIn, fanOut, instability }
```

### 안정성 위반 탐지

```
function detectStabilityViolation(edge, nodeMetrics):
    sourceI = nodeMetrics[edge.source].instability
    targetI = nodeMetrics[edge.target].instability

    // 안정적인 패키지(I 낮음)가 불안정한 패키지(I 높음)에 의존하면 위반
    if sourceI < 0.3 and targetI > 0.7:
        return Violation(
            type: "stability-violation",
            message: "안정적 패키지(I=${sourceI})가 불안정한 패키지(I=${targetI})에 의존"
        )

    return null
```

---

## 건강도 점수 계산

```
function calculateHealthScore(analysis):
    score = 100

    // 순환 참조 패널티
    for cycle in analysis.cycles:
        if cycle.severity == "critical":
            score -= 10
        else:
            score -= 5

    // 레이어 위반 패널티
    score -= analysis.layerViolations.length * 3

    // 안정성 위반 패널티
    score -= analysis.stabilityViolations.length * 2

    // 고립된 패키지 패널티
    score -= analysis.isolatedPackages.length * 1

    return max(0, score)

function getGrade(score):
    if score >= 90: return "A"
    if score >= 75: return "B"
    if score >= 60: return "C"
    if score >= 40: return "D"
    return "F"
```

---

## 외부 라이브러리 분류

### 주요 카테고리

| 그룹 | 라이브러리 | 분류 |
|------|-----------|------|
| org.springframework | Spring Framework | framework |
| org.springframework.boot | Spring Boot | framework |
| io.projectreactor | Project Reactor | reactive |
| kotlinx.coroutines | Kotlin Coroutines | async |
| org.jetbrains.exposed | Exposed ORM | persistence |
| org.hibernate | Hibernate | persistence |
| com.fasterxml.jackson | Jackson | serialization |
| org.apache.kafka | Kafka | messaging |
| redis.clients | Jedis | cache |
| io.lettuce | Lettuce | cache |
| org.redisson | Redisson | cache |

### 분류 기준

```
function classifyExternalDep(importPath):
    if importPath.startsWith("org.springframework"):
        return { category: "framework", name: "Spring" }
    if importPath.startsWith("kotlinx.coroutines"):
        return { category: "async", name: "Coroutines" }
    if importPath.startsWith("org.apache.kafka"):
        return { category: "messaging", name: "Kafka" }
    // ... 더 많은 분류

    return { category: "other", name: extractArtifact(importPath) }
```

---

## 모듈 의존성 추출

### Gradle (Kotlin DSL)

```kotlin
// build.gradle.kts에서 추출
dependencies {
    implementation(project(":common"))           // 모듈 의존성
    implementation(project(":core-service"))
    api(project(":shared-api"))                  // api는 전이적 의존성

    implementation("org.springframework.boot:spring-boot-starter-web")
    testImplementation(project(":test-fixtures"))
}
```

### 추출 패턴

```regex
// Kotlin DSL
implementation\(project\(":([^"]+)"\)\)
api\(project\(":([^"]+)"\)\)

// Groovy DSL
implementation project\(':([^']+)'\)
api project\(':([^']+)'\)
```
