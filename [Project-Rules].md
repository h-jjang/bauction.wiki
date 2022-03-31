## git commit 규칙
- feat: 새로운 기능을 추가한 경우 사용합니다.
- fix: 버그를 수정한 경우 사용합니다.
- refactor: 코드 refactoring한 경우 사용합니다.
- style: 코드 형식, 정렬, 주석 등의 변경(동작에 영향을 주는 코드 변경 없음)한 경우 사용합니다.
- test: 테스트 추가, 테스트 리팩토링(제품 코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)한 경우 사용합니다.
- docs: 문서를 수정(제품 코드 수정 없음)한 경우 사용합니다.
- perf: 성능 개선
- !hotfix: 급하게 치명적인 버그 고쳐야 하는 경우
- remove: 파일을 삭제하는 작업만 수행한 경우
- chore: 빌드 업무 수정, 패키지 매니저 설정 등 위에 해당되지 않는 모든 변경(제품 코드 수정 없음)일 경우 사용합니다, 위에 명시되지 않은 모든 것

## PR 규칙
- 새로운 기능 추가 시 **develop**을 기반로 **[#이슈번호] 추가한 기능**의 브랜치명으로 생성 후 작업한다.
- pr 제목 ex) [#8] front, backend 프로젝트 초기화
- 현재 개발 진행 중이라면 In Progress 라벨.
- 코드리뷰가 필요한 경우 Asking for Review 라벨.
- 리뷰 후 리팩토링이 필요하다면 추가로 refactoring 라벨.
- 모든 PR은 반드시 지정한 리뷰어에게 코드리뷰를 받아야만 합니다.
- 리뷰어 중 1명 이상의 Approve 를 받아야 Merge pull request 를 할 수 있다.
- commit 을 할 때마다 Jenkins CI가 자동으로 실행되며 단위테스트, 통합테스트에 모두 통과되어야 Merge pull request가 가능합니다. **(TODO)**

## branch 규칙
- 새로운 기능 추가 시 **develop**을 기반로 **feature/#이슈번호_기능**의 브랜치명으로 생성 후 작업한다.
- feature/#8_project_package_init 
- (#8 -> 이슈 번호)
- branch에서 띄어쓰기는 _(under Bar)로 통일한다.

## backend code convention
google-java-format
[intellij plugin을 활용하여 적용](https://plugins.jetbrains.com/plugin/8527-google-java-format)

## 패키지 구조

### 선택 1. 계층형

```java
**└── src
    ├── main
    │   ├── java
    │   │   └── com.hjjang
    │   │       ├── controller
    │   │       ├── service
    │   │       ├── repository
    │   │       ├── util
    │   │       ├── exception
    │   │       └── infra
    │   └── resources
    │       ├── application-dev.yml
    │       ├── application-local.yml
    │       ├── application-prod.yml
    │       └── application.yml**
```

### ✅선택 2. 도메인형 🎉🎉🎉

```java
**└── src
    ├── main
    │   ├── java
    │   │   └── com.hjjang
    │   │       ├── domain
    │   │       │   ├── user
    │   │       │   │   ├── controller
    │   │       │   │   ├── service
    │   │       │   │   ├── repository
    │   │       │   │   ├── entity
    │   │       │   │   ├── dto
    │   │       │   │   └── exception
    │   │       │   ├── chatting
    │   │       │   │   ├── controller
    │   │       │   │   ├── service
    │   │       │   │   ├── repository
    │   │       │   │   ├── entity
    │   │       │   │   ├── dto
    │   │       │   └────── exception
    │   │       ├── global
    │   │       │   ├── common
    │   │       │   │   ├── ResultResponse.java
    │   │       │   │   └── ResultCode.java
    │   │       │   ├── config
    │   │       │   │   └── securitConfig.java
    │   │       │   ├── error
    │   │       │   │   ├── ErrorResponse.java
    │   │       │   │   ├── GlobalExceptionHandler.java
    │   │       │   │   ├── ErrorCode.java
    │   │       │   │   └── exception
    │   │       │   │       ├── BusinessException.java
    │   │       │   │       ├── EntityNotFoundException.java
    │   │       │   │       └── InvalidValueException.java
    │   │       │   └── util
    │   │       └── infra
    │   │           └── aws
    │   └── resources
    │       ├── application-dev.yml
    │       ├── application-local.yml
    │       ├── application-prod.yml
    │       └── application.yml**
```

### 2안 선택

### 이유

- 프로젝트 규모가 커지면 1안의 경우 파일이 많이 쌓이게 되어 관리가 어려워진다.
- 1안은 규모가 아주 작은 프로젝트일 때 사용하면 편하다고 생각된다.
- 향후 MSA의 전환 가능성을 고려하였을 때도 도메인 별로 묶여 있는 게 도움이 됨
- 도메인 주도 개발, ORM, 객체지향 프로그래밍 등에서 더 적합하다.(트랜드인거 같다)

## 패키지 구조 설명

- 크게 `domain`, `common`, `infra`로 나눠서 관리한다.
- **`domain`은 해당 도메인에 관련된 패키지를 관리한다.**
- `**global`은 여러 도메인에 공통으로 사용되는 class를 관리한다.**
    - `common` : 공통으로 사용되는 Value 객체들로 구성됩니다. 페이징 처리를 위한 Request, 공통된 응답을 주는 Response 객체들이 있습니다.
    - `config` : 스프링 각종 설정들로 구성됩니다.
    - `error` : 예외 핸들링을 담당하는 클래스로 구성됩니다. [Exception Guide](https://github.com/cheese10yun/spring-guide/blob/master/docs/exception-guide.md)에서 설명했던 코드들이 있습니다.
    - `util` : 유틸성 클래스들이 위치합니다.
- `**infra` 는 외부와 관련된 서비스 파일을 관리한다.**
    - ex) AWS S3 관련 service
- **`application.yml`는 dev , local, prod, 공통 application.yml로 나눠서 관리한다.**
