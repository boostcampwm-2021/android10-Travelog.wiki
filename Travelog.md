# Welcome to TheQuietz WIKI!!
## Members
| K014 | K035 | K037 | K043 | K058 |
| ---- | ---- | ---- | ---- | ---- | 
| 김혜련 | 양철주 | 이노원 | 이승수 | 최재영 |

## 기획
https://www.figma.com/file/CTdl5gMrRULedXTQDf9qFN/Travelog?node-id=2%3A2

## 그라운드 룰
### 시간 약속 
   - 체크인 / 스크럼 시간 : 공식 시간에 진행
   - 회의 시간 : 50분 + 10분 휴식 간격
   - 회의 필요 시 Slack 메시지 남기기
   - 지각하면 다음주 서기

### 팀 분위기를 위한 것들
- 상대방 의견 비난하지 않기
- 서로 아낌없이 알려주기
- 코어타임 끝나기 10분전 수다타임

### 의사결정 방법
- 데이터 수집 방식
    - 사용가능한 오픈 API 탐색하여 팀원과 논의 후 사용
- 피드백 전달 방식
    - 풀 리퀘스트 질의응답
- 프로젝트 관리방식
    - Github Project + Issue 사용
    - 풀 리퀘스트는 2명 이상이 승인한 뒤 리퀘스트한 사람이 머지할 것

### 코드 리뷰
- 스크럼 시간에 1명 이상 지정해서 리뷰해주기
- 리뷰하고 싶은 코드 있으면 선택!

### 회고 방식
- 계획과 실천 사항 비교
- 진행 상황 관련 피드백 주고 받기
- 업무에 소요된 시간 공유
- 어려웠던 점 공유

## 협업에 필요한 것들
### 코딩 스타일
- XML naming
    - xml id: tv_name, et_name
    - CustomView

- Function naming
    - 불러올 때: loadData
    - 생성할 때: createData
    - 수정할 때: updateData
    - 삭제할 때: deleteData
    - 확인할 때: isOK(Boolean)
    - 초기화 할 때 : initData
    - 데이터의 종류: Enum Class

### 브랜치 전략
- Git Flow 적용
    - Develop 브랜치 / Feature 브랜치
    ![예시](https://user-images.githubusercontent.com/48234603/138669759-02f11ee4-a9e2-4665-9d8a-296b204c2f6f.png)

### Commit Convention
ex) `#1 [Feature] 데이터 불러오기 기능 추가`
- Feature : 기능개발
- Fix : 버그 수정
- Refactor : 리팩토링
- Test : 테스트 코드 추가
- Docs : Readme 수정
- Chore : 빌드 스크립트 수정, 기타 변경사항 등

## 개발 환경
- Android Studio
    - Gradle JDK - 11


***
## 변경 이력
- 2021-10-25 18:18 최초 작성
- 2021-10-27 11:05 Figma 기획서 링크 추가