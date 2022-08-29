# 소개

<p align="center">
  <a href="https://github.com/Algorithm-Book/Algorithm-Book.github.io/tree/41-todo-doc/assets">
    //<img src="logo.png" alt="Algorithm Book logo" width="200" height="200">
  </a>
</p>

<h3 align="center">알고리즘 북</h3>

<p align="center">
  코딩 문제들을 초급, 중급, 고급으로 분류하여 정리한 사이트
  <br>
  <a href="https://algorithm-book.github.io/"><strong>알고리즘 북 사이트 바로가기</strong></a>
</p>

## 알고리즘 북
알고리즘 북은 [프로그래머스](https://school.programmers.co.kr/learn/challenges), [백준](https://www.acmicpc.net/problemset)에서 코딩 문제를 모아 초급, 중급, 고급 난이도로 분류하여 보기편하게 정리한 사이트 입니다.

# 프로젝트 기여 방법
- 프로젝트를 기여할 수 있는 방법에 대해 소개합니다.
## Branch 네이밍 규칙
### master branch
제품으로 출시될 수 있는 브랜치

### develop branch
- develop/<Issue_number> or <develop_name>/ Short Description

다음 출시 버전을 개발하는 브랜치
기능 개발을 위한 브랜치들을 병합하기 위해 사용한다.
즉, 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태라면 develop 브랜치를 master 브랜치에 merge(병합)한다.
평소에는 이 브랜치를 기반으로 개발을 진행한다.

### Feature branch
- Feature/<Issue_number> or <Feature_name>/ Short Description

기능을 개발하는 브랜치 (Local)
feature 브랜치는 새로운 기능 개발 및 버그 수정이 필요할 때마다 ‘develop’ 브랜치로부터 분기합니다. feature 브랜치에서의 작업은 기본적으로 공유할 필요가 없기 때문에, 주로 자신의 로컬 저장소에서 관리합니다. 


## 커밋 메시지,PR 네이밍 규칙 
FEAT : 새로운 기능의 추가

FIX: 버그 수정

DOCS: 문서 수정

STYLE: 스타일 관련 기능(코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)

REFACTOR: 코드 리펙토링

TEST: 테스트 코드, 리펙토링 테스트 코드 추가

CHORE: 빌드 업무 수정, 패키지 매니저 수정(ex .gitignore 수정 같은 경우)

ex> [FEAT] 초급 자료구조 
