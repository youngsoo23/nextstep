# 구직 활동 관리 서비스 (Job Application Tracker)

지원한 회사와 면접 일정을 관리하는 간단한 REST API. 목적은 기능 확장이 아니라
**Kotlin 문법 전반과 Kotlin스러운 코드 작성법**을 익히는 것, 그리고 가볍게
**TDD / DDD(도메인 패키지 분리)**를 연습하는 것이다.

## ⚠️ 현재 저장소 상태 (중요)

이 저장소는 Spring Initializr로 **Java + Groovy Gradle DSL**로 생성된 스켈레톤 상태다
(`build.gradle`은 `id 'java'` + Lombok, 소스는 `src/main/java/com/practice/nextstep`).
아래 스펙은 **Kotlin + Gradle Kotlin DSL** 기준이므로, 본격적인 기능 구현 전에
다음 마이그레이션이 선행되어야 한다.

- `build.gradle` → `build.gradle.kts` (Kotlin 플러그인, `kotlin("jvm")`, `kotlin("plugin.spring")`, `kotlin("plugin.jpa")`)
- `settings.gradle` → `settings.gradle.kts`
- `src/main/java`, `src/test/java` → `src/main/kotlin`, `src/test/kotlin`
- Lombok 의존성 제거 (Kotlin의 `data class`가 대체)
- 패키지명은 기존 `com.practice.nextstep` 유지 여부를 사용자와 확인 후 결정
  (아래 예시들은 `com.youngsoo.jobtracker` 기준으로 작성되어 있으니 실제 작업 시 패키지명을 통일할 것)

## 기술 스택

- Kotlin
- Spring Boot
- Spring Data JPA
- H2 (인메모리 DB)
- Gradle Kotlin DSL
- JUnit5 + MockK
- Swagger (springdoc-openapi)

**의도적으로 제외**: QueryDSL, Redis, Kafka, JWT — 기술 개수를 늘리는 게 목적이 아니라
Kotlin 문법 자체에 집중하기 위함. 나중에 여유가 생기면 확장 기능 섹션 참고.

## 주요 기능

- 회사 등록
- 채용공고 등록
- 지원 상태 변경 (`PLANNED` → `APPLIED` → `DOCUMENT_PASSED` → `INTERVIEW` → `ACCEPTED`/`REJECTED`)
- 면접 일정 등록
- 지원 현황 통계
- 회사별 메모 작성

### 도메인 예시

```
이그니스
- 포지션: 백엔드 개발자
- 상태: 면접 예정
- 면접일: 2026-07-30
- 메모: Kotlin, MSA 질문 준비
```

## 프로젝트 구조 (도메인별 패키지, 엄격한 DDD 레이어링은 지양)

```
src/main/kotlin/com/youngsoo/jobtracker
├── application
│   ├── controller
│   ├── service
│   └── dto
├── company
│   ├── Company.kt
│   └── CompanyRepository.kt
├── jobapplication
│   ├── JobApplication.kt
│   ├── ApplicationStatus.kt
│   └── JobApplicationRepository.kt
└── common
    ├── exception
    └── response
```

## API

```
POST   /api/applications
GET    /api/applications
GET    /api/applications/{id}
PATCH  /api/applications/{id}/status
DELETE /api/applications/{id}
```

## 구현 순서

1. **Kotlin 문법만 사용 (콘솔 프로그램)** — Spring 없이 `data class`, `enum class`,
   nullable, 컬렉션 함수, 람다, `when` 등 핵심 문법을 먼저 손에 익힌다.
2. **Spring Boot REST API** — 위 API부터 순서대로 구현.
3. **테스트 (JUnit5 + MockK)** — 백틱 테스트 메서드명(`` `지원 정보를 등록할 수 있다`() ``)
   활용. 서비스 계층부터 TDD로 접근 (실패하는 테스트 → 최소 구현 → 리팩터링).
4. **Kotlin스럽게 리팩터링** — 기능 완성 후 체크리스트:
   - 불필요한 `var` → `val`
   - `if`를 식으로 반환
   - 반복문 → 컬렉션 함수 (`filter`, `map`, `sortedBy`, `groupBy`, `associate`, `firstOrNull`)
   - nullable 처리는 `?.`, `?:`, `let`으로 (가능한 한 `!!` 금지)
   - DTO는 `data class`로
   - Java 스타일 getter/setter 제거

## Kotlin 학습 포인트 (코드 작성 시 항상 의식할 것)

- `data class`로 DTO 작성 (`val`, 기본값, nullable 타입 `String?` 적극 활용)
- 상태 관련 로직은 `enum class` + `when` (else 없이 exhaustive하게)
- null 처리: safe call(`?.`), elvis(`?:`) 우선, `!!`는 최후 수단으로도 쓰지 않는 것을 목표
- 컬렉션 함수형 스타일: `filter`, `map`, `sortedBy`, `groupingBy().eachCount()`, `associate`, `firstOrNull`

## 확장 기능 (기본 기능 완료 후, 하나씩)

- 오늘 면접 일정 조회
- 지원 후 며칠 지났는지 계산
- 회사별 지원 횟수 통계
- 면접 질문과 답변 저장
- 불합격 사유 기록
- 지원 상태 변경 이력
- 일정 하루 전 알림
- CSV 내보내기
- 간단한 React 화면 연결
