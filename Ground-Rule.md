### 팀 규칙
- Projects 탭에 있는 TodoList를 활용한다.
- 10:00 ~ 10:30 스크럼 + 회의 시간
  - 스크럼: 스크럼 시간엔 각자의 컨디션과 오늘 진행할 작업을 공유한다.
- 정규시간 내에는 함께 모각코를 하고 필요에 따라 추가 모각코를 진행하도록 한다.(항상 응답 가능 상태로 있기)
- PR 받은 이후에는 꼭 재점검을 한다.

### 협업 전략
- 기본 브랜치는 3개 구성한다 (BE, FE, 공통(PR용))
  - team-31: 배포 브랜치
  - dev: BE, FE 공통 브랜치 
  - dev-BE: BE 디폴트 브랜치
  - dev-FE: FE 디폴트 브랜치
```
예시) dev-BE/FE - todoList(기능별 브랜치) - 커밋(기능별)
```
- 로컬에서 기능별로 브랜치를 만들어서 PR을 보냄.
- (우리끼리) 작업 한 후 merge 할 때는 -no-ff 옵션으로 해서 feature의 기록을 남긴다.
- PR을 위해 dev-BE, dev-FE 브랜치(PR용) 안에서 각 작업을 진행한다.
- feature안에 소속은 상위 브랜치(dev-BE, dev-FE)로 대체한다.

(참고: http://dogfeet.github.io/articles/2011/a-successful-git-branching-model.html)

### API
- card : id, title, contents, status, member, time, (활동기록내역 미정: 등록,삭제,변경,이동)
- member : userId, password

### 커밋 컨벤션
<7가지 규칙>
1. 제목과 본문을 빈 행으로 구분합니다.
2. 제목을 50글자 이내로 제한합니다.
3. 제목의 첫 글자는 대문자로 작성합니다.
4. 제목의 끝에는 마침표를 넣지 않습니다.
5. 제목은 명령문으로! 과거형을 사용하지 않습니다.
6. 본문의 각 행은 72글자 내로 제한합니다.
7. 어떻게 보다는 무엇과 왜를 설명합니다.

* Init: 초기화
* Feat : 새로운 기능 추가
* Fix : 버그 수정
* Build : 빌드 관련 파일 수정
* Chore : 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)(ex: gitignore)
* CI: CI 관련 설정 수정
* Docs : 문서 수정
* Style : 코드 스타일 혹은 포맷 변경 (코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
* Refactor : 코드 리팩토링
* Design: CSS 등 사용자 UI 디자인 변경
* !BREAKING CHANGE: 커다란 API 변경의 경우
* !HOTFIX: 급하게 치명적인 버그를 고쳐야하는 경우
* Comment: 필요한 주석 추가 및 변경
* Test: 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
* Rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
* Remove: 파일을 삭제하는 작업만 수행한 경우

```
type: title

contents

이슈가 있는 경우 (예시: Closes #4)
```

### Projects
- 각자 진행 상황과 해야할 일 리스트를 만들어 관리 및 공유한다.

### Wiki
- 회의록 작성
- 중간 변경 사항 및 이슈 기록