
# Ground Rule


## 함께하는 활동

### 스크럼

- 어제 했던 일,컨디션
- 어제 했던일, 오늘 할 일 정리
- 위키에 정리
    - HackMD로 정리하고 위키에 upload

### 회고
- 매일 6시 45분에 만나서 함께 회고록 작성

    
### 오프라인 & 온라인 회의
 - 시간 : 월,목 
 - 장소 : 스파크플러스 강남4호점 (월, 목 이외에 모일시 사당역!)
 - 온라인 회의는 시간을 명확히 말해주고 @here로 팀원들을 소환하고, 확인한 팀원은 Check 표시 해주기 !

<br> 

---

<br>

## Git 

### Issue

- Label : iOS, BE, FE, Common
- Milestone : 기능별 목표
- Kanban : iOS, Back, Front
- 작성방법
    - 스크럼 끝나고 본인의 오늘 할일을 작성하기
    - Bug는 그때 그때

- Issue Template
    - 제목
        - [iOS] 내용..
        - [FE] 내용..
        - [BE] 내용..
    - 내용
        ```
        ## :bulb: 이슈 내용
        - 해당 이슈의 내용과 기대되는 결과를 적어주세요.

        ## :white_check_mark: 작업 내용
        - [ ] Todo1
        - [ ] Todo2

        ## :rotating_light: 주의 사항
        - 작업 시 주의할 사항을 적어주세요.
        ```


### Commit

- 가능한 한글로 작성
- Commit Template
    ```
    # [TYPE] prefix: title
    
    # 내용 
    
    #-------------------------
    # type can be
    #   iOS : iOS
    #   FE : Frontend
    #   BE : Backend
    #-------------------------
    # prefix can be
    #   add : 기능 완성 X  
    #   feat : 기능 완성
    #   fix
    #   refactor
    #   chore
    #   docs
    #   test
    ```
    - 템플릿 적용하기
    각 개인 로컬 저장소에서 다음 명령어를 실행하여 커밋할 때 템플릿 내용을 보면서 커밋 메세지 작성
    ```
    $ git config commit.template .템플릿파일.txt 
    ```

### Branch

- Upstream 
    - master
    - dev
    - dev-iOS
    - dev-FE
    - dev-BE

- Origin
    - feat/...

### PR
- Pull Request Template
    - 제목
        - [iOS] 내용..
        - [FE] 내용..
        - [BE] 내용..
    - 내용
        ```
        ## :white_check_mark: 작업 내용
        - Todo1
        - Todo2

        ## :hammer: 변경로직 
        - 내용을 적어주세요. (리뷰 할 때 중요한 부분을 적어두도록 합시다.)

        ## :camera_flash: 스크린샷 (Optional)

        ## :lock: 관련 이슈(닫을 이슈)
        - close #issueNumber
        ```


### 리뷰

- Web
    - 1명이상 리뷰했을 때 Merge가 가능
    - 리뷰 이후에 수정한 코드를 commit하여 스스로 Merge

- iOS
    - PR단계에서 Reviewer로 설정된 Reviewer의 승인이 있기 전까지는 Merge를 할 수 없음!
    - 리뷰를 반영한 commit 날리고 다시한번 리뷰 확인
    - 본인 PR 스스로 Merge

<br>

---

<br>

## Document

### 스크럼

- 아침마다 HackMD를 켜서 각자의 내용을 작성
- 작성 완료후 Wiki 스크럼 페이지에 업로드

### 회고(개발일지, 개인회고, ...)

> 매일 6시 45분!

iOS, Front, Back 디렉터리 안에 `README.md` 파일에 매일 정리

- 개발일지
    - 그날 개발한 내용, 어려웠던 점, 해결 과정 기록

- 개인회고
    - 오늘 하루를 어떻게 보냈는지 소감 기록
    - 잘한 점이 있으면 스스로 칭찬해주고, 부족한 점은 개선점을 생각해보기


<br>

---

<br>
