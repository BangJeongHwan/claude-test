---
name: dependency-analyzer
description: 프로젝트 의존성 분석 및 순환 참조 탐지를 통한 인터랙티브 리포트 생성
version: 1.0.0
triggers:
  - /dependency-analyzer
---

# Dependency Analyzer Skill v1.0

프로젝트의 **모듈 간 의존성**, **패키지 간 의존성**, **순환 참조**를 분석하여 시각적 인터랙티브 HTML 리포트를 생성합니다.

## 핵심 기능

- **모듈 의존성 분석**: Gradle/Maven 멀티모듈 프로젝트의 모듈 간 의존성 추출
- **패키지 의존성 분석**: 패키지 간 import 관계 분석
- **순환 참조 탐지**: Circular Dependency 자동 탐지 및 시각화
- **레이어 위반 감지**: 헥사고날 아키텍처 의존성 방향 위반 탐지
- **의존성 메트릭**: Fan-in, Fan-out, Instability 지표 계산

## 실행 조건

- `/dependency-analyzer` 명령 호출 시 실행

## 분석 순서

### 1단계: 프로젝트 구조 파악

```
분석 대상:
- settings.gradle.kts → 모듈 목록
- build.gradle.kts → 모듈 간 의존성 (implementation project)
- 디렉토리 구조 → 패키지 구성
```

### 2단계: 모듈별 병렬 분석

**Task 도구로 모듈 수만큼 서브에이전트를 동시에 실행합니다.**

각 에이전트에게 다음 프롬프트를 전달:

```
[모듈명] 모듈의 의존성을 분석하세요.

## 분석 대상
- 패키지 내 모든 .kt/.java 파일의 import 문 추출
- 패키지 간 의존 관계 매핑
- 외부 라이브러리 의존성 분류

## 출력 형식
JSON으로 반환:
{
  "module": "모듈명",
  "packages": [
    {
      "name": "패키지 전체 경로",
      "layer": "domain|application|adapter|infrastructure",
      "imports": ["의존하는 패키지 목록"],
      "classes": ["클래스 목록"]
    }
  ],
  "externalDeps": [
    {
      "group": "org.springframework",
      "artifact": "spring-boot-starter-web",
      "usedBy": ["사용하는 패키지 목록"]
    }
  ]
}
```

### 3단계: 의존성 그래프 구축

각 모듈의 분석 결과를 병합하여 전체 의존성 그래프 구축:

```json
{
  "nodes": [
    {
      "data": {
        "id": "패키지-id",
        "label": "패키지명",
        "type": "domain|application|adapter|infrastructure",
        "module": "소속 모듈",
        "metadata": {
          "classes": ["클래스 목록"],
          "fanIn": 3,
          "fanOut": 5,
          "instability": 0.625
        }
      }
    }
  ],
  "edges": [
    {
      "data": {
        "source": "source-package-id",
        "target": "target-package-id",
        "label": "depends",
        "weight": 5
      }
    }
  ]
}
```

### 4단계: 순환 참조 탐지

**Tarjan's Algorithm** 또는 **DFS**를 사용하여 순환 참조 탐지:

```json
{
  "cycles": [
    {
      "id": "cycle-1",
      "severity": "critical|warning",
      "nodes": ["package-a", "package-b", "package-c"],
      "description": "package-a → package-b → package-c → package-a"
    }
  ]
}
```

### 5단계: 레이어 위반 탐지

헥사고날 아키텍처 의존성 규칙 위반 감지:

```
정상 방향:
  Adapter → Application → Domain

위반 케이스:
  - Domain → Application (역방향)
  - Domain → Adapter (역방향)
  - Application → Adapter (역방향)
```

```json
{
  "violations": [
    {
      "id": "violation-1",
      "type": "layer-violation",
      "source": { "package": "...", "layer": "domain" },
      "target": { "package": "...", "layer": "application" },
      "description": "Domain 레이어에서 Application 레이어를 참조"
    }
  ]
}
```

### 6단계: HTML 리포트 생성

**HTML 템플릿:** [reference/template.html](reference/template.html)

---

## 의존성 메트릭

### Fan-in / Fan-out

| 메트릭 | 정의 | 의미 |
|--------|------|------|
| **Fan-in** | 해당 패키지에 의존하는 패키지 수 | 높을수록 많이 사용됨 (안정적이어야 함) |
| **Fan-out** | 해당 패키지가 의존하는 패키지 수 | 높을수록 변경에 취약 |

### Instability (불안정성 지표)

```
I = Fan-out / (Fan-in + Fan-out)
```

| 값 | 의미 |
|----|------|
| **I = 0** | 완전 안정 (다른 패키지만 의존, 직접 의존 없음) |
| **I = 1** | 완전 불안정 (의존만 하고 의존받지 않음) |
| **0.3 이하** | 안정적 (Domain 레이어 권장) |
| **0.7 이상** | 불안정 (Adapter 레이어 권장) |

### 안정성 위반 탐지

```
위반 조건: 안정적인 패키지(I 낮음)가 불안정한 패키지(I 높음)에 의존

예: Domain(I=0.1) → Adapter(I=0.9) ← 위반!
```

---

## 그래프 데이터 형식

### Node 데이터 구조

```json
{
  "data": {
    "id": "com-example-user-domain",
    "label": "user.domain",
    "type": "domain",
    "module": "core-service",
    "metadata": {
      "fullPath": "com.example.user.domain",
      "classes": ["User", "UserRepository", "UserService"],
      "classCount": 3,
      "fanIn": 5,
      "fanOut": 2,
      "instability": 0.286,
      "layer": "domain"
    }
  }
}
```

### Edge 데이터 구조

```json
{
  "data": {
    "source": "com-example-user-application",
    "target": "com-example-user-domain",
    "label": "depends",
    "weight": 3,
    "metadata": {
      "importCount": 3,
      "isViolation": false
    }
  }
}
```

### 순환 참조 데이터

```json
{
  "cycles": [
    {
      "id": "cycle-1",
      "severity": "critical",
      "path": ["pkg-a", "pkg-b", "pkg-c", "pkg-a"],
      "description": "3개 패키지 간 순환 참조",
      "suggestion": "pkg-a → pkg-c 의존성을 인터페이스로 분리하세요"
    }
  ]
}
```

---

## 보고서 섹션

### 1. Overview

```json
{
  "projectName": "프로젝트명",
  "analyzedAt": "2024-01-30T12:00:00",
  "summary": {
    "totalModules": 3,
    "totalPackages": 45,
    "totalDependencies": 128,
    "cycleCount": 2,
    "violationCount": 5
  },
  "healthScore": 78
}
```

### 2. Dependency Graph (인터랙티브)

- Cytoscape.js 기반 의존성 그래프
- 레이어별 색상 구분
- 순환 참조 하이라이트 (빨간색)
- 위반 엣지 하이라이트 (주황색 점선)

### 3. Cycles (순환 참조 목록)

- 심각도별 정렬 (critical → warning)
- 순환 경로 시각화
- 해결 제안 포함

### 4. Violations (위반 목록)

- 레이어 위반
- 안정성 위반
- 위반 위치 및 해결 방안

### 5. Metrics (메트릭 대시보드)

- 패키지별 Fan-in/Fan-out 차트
- Instability 분포 히스토그램
- 모듈별 의존성 히트맵

---

## 노드 타입별 색상

| 레이어 | 색상 | 설명 |
|--------|------|------|
| domain | `#4ade80` (green) | 도메인 레이어 (가장 안정적) |
| application | `#fb923c` (orange) | 애플리케이션 레이어 |
| adapter | `#a78bfa` (violet) | 어댑터 레이어 |
| infrastructure | `#22d3ee` (cyan) | 인프라 레이어 |
| external | `#94a3b8` (gray) | 외부 라이브러리 |

### 특수 상태 색상

| 상태 | 색상 | 설명 |
|------|------|------|
| cycle-node | `#ef4444` (red) 보더 | 순환 참조에 포함된 노드 |
| violation-source | `#f97316` (orange) 보더 | 위반의 소스 노드 |
| high-fanout | `#fbbf24` (yellow) 배지 | Fan-out이 높은 노드 |

---

## 출력

- 생성 파일: `docs/reports/dependency-report.html`
- 디렉토리가 없으면 생성

## 완료 후 안내

```
의존성 분석 리포트가 생성되었습니다: docs/reports/dependency-report.html

브라우저에서 열기:
  - Windows: start docs/reports/dependency-report.html
  - macOS: open docs/reports/dependency-report.html
  - Linux: xdg-open docs/reports/dependency-report.html

분석 결과:
  - 총 패키지: 45개
  - 순환 참조: 2개 (Critical: 1, Warning: 1)
  - 레이어 위반: 5개
  - 건강도 점수: 78/100
```

## 제한 사항

- Kotlin/Java 프로젝트 기준으로 설계됨
- JavaScript/TypeScript 프로젝트는 import 패턴 조정 필요
- 동적 의존성 (리플렉션, DI 컨테이너) 분석 제한
- 매우 큰 프로젝트 (1000+ 패키지)는 분석 시간 증가
