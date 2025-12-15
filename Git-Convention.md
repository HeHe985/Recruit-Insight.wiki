# Branch Naming Convention

- 형식: type/issue-number/short-description
- 예시: feature/163/pagination-for-search
- type
  - feature: 새로운 기능 개발
  - fix: 버그 수정
  - refactor: 코드 리팩토링(기능 변경 없음)
  - design: UI/스타일 관련 작업
  - style: 코드 스타일만 변경(동작 변화 X)
  - docs: 문서 수정
  - test: 테스트 코드 추가/수정
  - chore: 환경설정, 패키지 업데이트 등

# Commit Message Convention

- 형식: type: short-description
- 예시: feature: 검색 페이지 페이지네이션 적용
- type
  - feature: 새로운 기능 개발
  - fix: 버그 수정
  - refactor: 코드 리팩토링(기능 변경 없음)
  - design: UI/스타일 관련 작업
  - style: 코드 스타일만 변경(동작 변화 X)
  - docs: 문서 수정
  - test: 테스트 코드 추가/수정
  - chore: 환경설정, 패키지 업데이트 등

# Merge commit Message Convention
- 형식: merge: 브랜치이름/ -> develop(이슈 번호 앞에 '#' 붙이기)
- 예시: merge: chore/#1/ruff-precommit-setting -> develop
<img width="622" height="425" alt="image" src="https://github.com/user-attachments/assets/abb8465e-a911-45ca-9775-6b0384de80b7" />