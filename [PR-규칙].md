## PR 규칙
- 새로운 기능 추가 시 **develop**을 기반로 **feature/#이슈번호**의 브랜치명으로 생성 후 작업한다.
- 현재 개발 진행 중이라면 In Progress 라벨.
- 코드리뷰가 필요한 경우 Asking for Review 라벨.
- 리뷰 후 리팩토링이 필요하다면 추가로 refactoring 라벨.
- 모든 PR은 반드시 지정한 리뷰어에게 코드리뷰를 받아야만 합니다.
- 리뷰어 중 1명 이상의 Approve 를 받아야 Merge pull request 를 할 수 있다.
- commit 을 할 때마다 Jenkins CI가 자동으로 실행되며 단위테스트, 통합테스트에 모두 통과되어야 Merge pull request가 가능합니다. **(TODO)**
