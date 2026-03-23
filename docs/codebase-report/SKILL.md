---
name: codebase-report
description: 코드베이스 아키텍처를 시각적 인터랙티브 HTML 보고서로 생성
version: 3.3.0
triggers:
  - /codebase-report
---

# Codebase Report Skill v3.3

코드베이스의 아키텍처, 코드 구조, 데이터 플로우를 시각적으로 이해할 수 있는 **인터랙티브 HTML 보고서**를 생성합니다.

## v3.3 주요 개선사항

- **Port 인터페이스 스킵**: 응답 크기 최적화를 위해 Port 분석 제외 (Adapter에 정보 포함)
- **노드 수 약 30% 감소**: 중복 정보 제거로 응답 초과 에러 방지

## v3.2 개선사항 (유지)

- **노드 설명 상세화**: `what` 2-3문장 필수, `fields[].description` 필수
- **연결선 라벨 복구**: 모든 edge에 `label` 필수 (`uses`, `implements` 등)
- **하이브리드 병렬 처리**: 모듈별 서브에이전트 병렬 실행으로 분석 속도 향상

## 실행 조건

- `/codebase-report` 명령 호출 시 실행

## 분석 순서 (v3.2 - 하이브리드 병렬)

### 1단계: 프로젝트 구조 파악 (메인)

```
분석 대상:
- settings.gradle.kts → 모듈 목록
- build.gradle.kts → 의존성, 기술 스택
- 디렉토리 구조 → 패키지 구성
```

### 2단계: 모듈별 병렬 분석

**Task 도구로 모듈 수만큼 서브에이전트를 동시에 실행합니다.**

각 에이전트에게 다음 프롬프트를 전달:

```
[모듈명] 모듈의 컴포넌트를 분석하세요.

## 분석 대상
- Controller (*Controller.kt) - endpoints 포함
- Service (*Service.kt) - methods 포함
- Entity (domain/**/entity/*.kt 또는 *Entity.kt) - fields + description 필수
- Adapter (*Adapter.kt) - what 상세 설명, 구현하는 Port 정보 포함
- Publisher (KafkaTemplate 사용) - topic, messageType
- Cache (Redis/Caffeine 관련) - cacheType, keyPattern, ttl
- S2S (외부 API 호출) - protocol, direction

## ⚠️ 분석 제외 (응답 크기 최적화)
- Port 인터페이스 (*Port.kt): Adapter가 구현 정보를 포함하므로 중복 제외
- JPA Repository 인터페이스 (*Repository.kt): 단순 인터페이스이므로 제외
- 순수 도메인 모델 (Entity가 아닌 도메인 객체): 핵심 컴포넌트에 집중

## 출력 형식
JSON으로 반환:
{
  "nodes": [
    {
      "data": {
        "id": "고유-id",
        "label": "표시명",
        "type": "controller|service|entity|adapter|publisher|cache|s2s",
        "metadata": {
          "what": "2-3문장으로 상세히 설명",
          "fields": [{ "name": "필드명", "type": "타입", "description": "필드 설명 필수" }],
          "methods": [{ "name": "메서드명()", "description": "설명" }],
          "uses": ["의존 컴포넌트"],
          "usedBy": ["사용하는 컴포넌트"]
        }
      }
    }
  ],
  "edges": [
    {
      "data": {
        "source": "source-id",
        "target": "target-id",
        "label": "uses|implements|extends"  // ⚠️ label 필수!
      }
    }
  ]
}
```

**실행 예시 (2개 모듈):**
```
[Task 1 - 병렬] core-service 모듈 분석
[Task 2 - 병렬] gateway 모듈 분석
```

### 3단계: 결과 병합 (메인)

각 모듈의 JSON 결과를 병합합니다:
- 모든 nodes를 하나의 배열로 병합
- 모든 edges를 하나의 배열로 병합
- 모듈 간 연결 추가 (예: Gateway → Core Service)
- 중복 노드 ID 검사

### 4단계: Features 생성 (메인)

전체 컴포넌트 목록을 기반으로 주요 기능 흐름 분석:
- API 기반 기능 (Controller 엔드포인트 플로우)
- 이벤트 기반 기능 (Kafka Consumer 플로우)
- 통합 기능 (End-to-End 플로우)

### 5단계: HTML 보고서 생성 (메인)

**HTML 템플릿 필요 시?** → [reference/template.html](reference/template.html)

병합된 데이터를 템플릿에 삽입하여 최종 HTML 생성

---

## 그래프 데이터 형식

### Node 데이터 구조

```json
{
  "data": {
    "id": "unique-id",
    "label": "표시명",
    "type": "controller|service|entity|adapter|infrastructure|publisher|consumer|cache|s2s",
    "metadata": {
      "what": "이 컴포넌트가 하는 일 (2-3문장으로 상세히)",
      "why": "이 컴포넌트가 필요한 이유",
      "file": "상대 경로",
      "fields": [
        { "name": "필드명", "type": "타입", "description": "필드 설명 (필수)" }
      ],
      "methods": [
        { "name": "메서드명()", "description": "설명" }
      ],
      "uses": ["이 컴포넌트가 사용하는 다른 컴포넌트"],
      "usedBy": ["이 컴포넌트를 사용하는 다른 컴포넌트"]
    }
  }
}
```

### v3.2 노드 메타데이터 필드 (공통)

| 필드 | 필수 | 설명 |
|------|------|------|
| `what` | ✅ **필수** | 역할 설명 - **2-3문장으로 구체적으로** 작성 |
| `why` | 권장 | 존재 이유 - "왜 이 컴포넌트가 필요한가?" |
| `file` | 권장 | 소스 파일 상대 경로 |
| `uses` | ✅ **필수** | 의존하는 컴포넌트 이름 배열 |
| `usedBy` | ✅ **필수** | 이 컴포넌트에 의존하는 컴포넌트 배열 |

**`what` 작성 가이드라인:**
```
❌ Bad: "스크리너 필터"
❌ Bad: "Alert PostgreSQL"

✅ Good: "주식 스크리닝 조건을 정의하는 필터입니다. RSI, 이동평균 등 기술적 지표 조건을 저장하고 매칭에 사용됩니다."
✅ Good: "Alert 엔티티를 PostgreSQL에 저장하고 조회합니다. JPA Repository를 통해 CRUD 작업을 수행하며 트랜잭션을 관리합니다."
```

### 타입별 전용 메타데이터

| 타입 | 전용 필드 | 설명 |
|------|----------|------|
| `entity` | `fields` | 필드 배열 `{ name, type, description }` - **description 필수** |
| `service` | `methods` | 메서드 배열 `{ name, description }` |
| `controller` | `endpoints` | HTTP API 배열 `{ method, path, name, request, response, description }` |
| `adapter` | `implementsPort` | 구현하는 Port 인터페이스 이름 (예: `"UserRepositoryPort"`) |
| `publisher` | `topic`, `messageType`, `keyStrategy`, `config` | Kafka 발행 설정 |
| `consumer` | `topic`, `groupId`, `messageType` | Kafka 소비 설정 |
| `cache` | `cacheType`, `keyPattern`, `ttl`, `operations` | 캐시 설정 (Redis/Caffeine) |
| `s2s` | `protocol`, `direction`, `auth`, `endpoints` | Server-to-Server 통신 |

---

## Edge (연결) 데이터 생성

### Edge 데이터 구조

```json
{
  "data": {
    "source": "source-id",
    "target": "target-id",
    "label": "uses"
  }
}
```

### ⚠️ 필수 규칙: 모든 Edge에 label 포함

**label이 없으면 그래프에서 연결 유형을 알 수 없습니다!**

### Edge Label 종류

| label | 의미 | 사용 예시 |
|-------|------|----------|
| `uses` | 의존/사용 관계 | Controller → Service, Service → Adapter |
| `implements` | 인터페이스 구현 | 클래스가 인터페이스 구현 시 |
| `extends` | 상속 관계 | 클래스 상속 시 |
| `contains` | 포함 관계 | Module → Component |

### 필수 Edge 생성 규칙

| Source Type | Target Type | label | 조건 |
|-------------|-------------|-------|------|
| Controller | Service | `uses` | 항상 생성 |
| Service | Service | `uses` | 의존성 있을 때 |
| **Service** | **Entity** | `uses` | **반드시 생성** (도메인 모델 사용 시) |
| Service | Adapter | `uses` | Adapter를 의존성 주입 받을 때 |
| Service | Publisher | `uses` | Kafka 발행 시 |
| Adapter | Entity | `uses` | DB 저장/조회 시 |
| Consumer | Service | `uses` | 이벤트 수신 후 처리 |

**중요**: Entity(Domain)가 고립되지 않도록 반드시 Service → Entity 연결을 생성해야 합니다.

---

## Overview 및 Features 데이터 생성

### PROJECT_OVERVIEW

```json
{
  "description": "프로젝트에 대한 설명 (1-2문장)",
  "keyComponents": [
    { "name": "컴포넌트명", "description": "역할 설명" }
  ],
  "techStack": ["기술1", "기술2"],
  "dataFlowSummary": "데이터 흐름 요약 (화살표로 연결)"
}
```

### FEATURES_DATA

```json
[
  {
    "id": "feature-id",
    "name": "기능명",
    "summary": "한 줄 요약 (목록에 표시)",
    "description": "상세 설명 (선택 시 표시)",
    "flow": [
      {
        "step": 1,
        "nodeId": "노드-id",
        "component": "컴포넌트명",
        "action": "동작 설명",
        "detail": "상세 설명 (입출력, 처리 내용 등)"
      }
    ],
    "relatedNodes": ["관련 노드 ID 목록"]
  }
]
```

### Features 추출 기준

Features는 **사용자 관점의 핵심 기능 흐름**을 기준으로 추출합니다:

1. **API 기반 기능**: Controller의 주요 엔드포인트가 처리하는 비즈니스 플로우
2. **이벤트 기반 기능**: Kafka Consumer가 수신하여 처리하는 플로우
3. **백그라운드 기능**: 스케줄러나 비동기 처리 플로우
4. **통합 기능**: 여러 모듈이 협력하는 End-to-End 플로우

**Features로 추출하지 않는 것:**
- 단순 CRUD (조회만 하고 끝나는 것)
- 내부 유틸리티 기능
- 인프라 설정 (Config, Filter 등)

---

## HTML 보고서 생성

**HTML 템플릿:** [reference/template.html](reference/template.html)

v3.2 템플릿 특징:
- **디자인**: Glassmorphism, 그라데이션, round-rectangle 노드
- **레이아웃**: Dagre (계층형) 기본
- **포커싱**: fade만 적용 (opacity 0.15), 전체 컨텍스트 유지
- **상세 패널**: Entity 필드 테이블, Controller endpoint 명세, Service 메서드 카드
- **연결선**: label 표시 (`uses`, `implements` 등)

---

## 출력

- 생성 파일: `docs/reports/codebase-report.html`
- 디렉토리가 없으면 생성

## 완료 후 안내

```
보고서가 생성되었습니다: docs/reports/codebase-report.html

브라우저에서 열기:
  - Windows: start docs/reports/codebase-report.html
  - macOS: open docs/reports/codebase-report.html
  - Linux: xdg-open docs/reports/codebase-report.html
```

## 데이터 생성 가이드라인

**상세 예시는?** → [reference/data-examples.md](reference/data-examples.md)

노드 타입별 JSON 예시와 Features 선정 기준을 별도 파일에서 확인하세요.

## 제한 사항

- Kotlin/Java 프로젝트 기준으로 설계됨
- JavaScript/TypeScript 프로젝트는 파일 패턴 조정 필요
- 동적 의존성 (리플렉션 등)은 분석 불가
