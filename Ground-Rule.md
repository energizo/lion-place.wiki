1. ### git commit 규칙
주제 (작업내용 한줄 요약)

내용 (추가 된 내용 상세하게 기재)

푸터 (이슈 번호 및 참고사항 기재)

---

2. ### git flow branch 전략

```mermaid
flowchart LR
    main[main]
    develop[develop]
    feature[feature]
    page[page]

main-->develop-->feature-->page
page-->feature
feature-->develop


```



---
3. ### 코딩 컨벤션
- ASI를 이용하지 않고 세미콜론을 필수적으로 써준다. (prettier로 관리)
- 함수 작성시 일반함수를 기본규칙으로 하되, 코드 길이가 짧은 함수는 화살표 함수로 작성한다.
- var를 쓰지 않고, const와 let으로 구성한다.(단, const를 주로 쓰되 변수의 값 변경이 필요할 경우 let을 쓴다.)
- image, svg는 단어와 단어사이 -를 사용해 네이밍한다. (ex. erase-check.svg).
- 변수명은 camelCase로 작성한다. (issueLabel).
- webpack alias를 이용해서 파일 절대 경로로 import, export 사용한다.
- 코딩시 단락 구분이 쉽도록 주석을 잘 작성한다. 수정한 내용이 있을 경우 날짜와 함께 작업한 내용을 적어준다.
- 이벤트 핸들러는 on + 메소드명 + Handler로 정의한다. (ex. onClickHandler).
- 액션 크리에이터 함수는 함수명 뒤에 무조건 Action을 붙혀줍니다. (ex. signAction).
- sign in sign up 단어는 두개의 단어로 생각하여 카멜케이스를 사용할 때 signIn signUp으로 사용해준다.
- 서버요청 관련 코드에서는 무조건 status 값을 받아 체크해주고 try catch문으로 묶어준다.