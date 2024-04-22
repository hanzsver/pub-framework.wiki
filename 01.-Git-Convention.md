# 01. Git Branch
브랜치 전략은 가장 유명하고 심플한 Git-flow 전략을 사용합니다.

## 종류 
* `main` : 제품 출시 브랜치
* `develop` : 출시를 위해 개발하는 브랜치
* `feat/{기능명}` : 새로운 기능 개발하는 브랜치
* `refactor/{기능명}` : 개발된 기능을 리팩터링하는 브랜치
* `hotfix` : 출시 버전에서 발생한 버그를 수정하는 브랜치

## 참고 자료
[우아한 기술 블로그](https://techblog.woowahan.com/2553/)

*** 

# 02. Commit
## 커밋 형식
```
<type><is breakchange>: <subject> // 제목
<BLANK LINE> // 구분줄
<body>       // 내용
```

## Type
* `feat` : 기능 (feature)
* `fix` : 버그 수정
* `docs` : 문서 작업 (documentation)
* `style` : 포맷팅, 세미콜론 누락 등.
* `refactor` : 리팩터링
* `test` : 테스트
* `chore` : 관리(maintain), 핵심 내용은 아닌 잡일 등

## Is Breakchange
* 브레이크 체인지 여부
* 기존 개발하는 방식에 비해 많이 변경된 경우를 알리기 위한 표시
* 브레이크 체인지가 존재하는 커밋의 경우 Type 뒤에 "!" 를 추가합니다.
* ex ) `feat!: 공식 변경`

## Subject
* 제목은 명령조로 한글 작성 지양
* 현재 시제 사용
* 끝에 마침표 없이 작성

***

# 03. Issue / PR
## Issue
* 담당자(Assignees)를 명시 할 것
* Task list 기능을 적극 활용할 것
* ex )
  <img width="884" alt="image" src="https://github.com/hanzsver/pub-framework/assets/146055547/690d9344-c1f7-4c58-96d4-aefa1e4f5ec4">

## PR
* 제목은 '[#기능 번호] 변경 사항' 구조로 작성할 것
  * ex ) `[#1]로그인 기능 구현`
* 이슈와 연동할 것 