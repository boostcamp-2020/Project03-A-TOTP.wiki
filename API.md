API 명세
===

# 목차

- [WEB](#WEB)
    - [회원가입](#회원가입)
    - [로그인](#로그인)
    - [내정보](#내정보)
    
- [iOS](#iOS)

# 기본 API

- #### prefix : `/api`

로그인을 제외한 모든 인증에 session 정보 필요

# WEB

- #### prefix :  `/web`

## 회원가입

- #### prefix : `/users`

| URL           | Method | Description                                      |
| ------------- | ------ | ------------------------------------------------ |
| /             | post   | 회원가입                                           |
| /dup-id       | post   | ID 중복확인                                        |
| /dup-email    | post   | email 중복확인                                     |
| /find-id      | post   | ID 찾기                                           |
| /find-pw      | post   | PW 찾기                                           |
| /secret-key   | get    | SecretKey 요청                                    |
| /secret-key   | put    | SecretKey 재발급 요청                            |

- ### `/`
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - req
    
    ``` json
    {
        test:,
    }
    ```
    - res
    
    ``` json
    {
        result: {},
    }
    ```
    </details>


- ### `/dup-id`

## 로그인
- #### prefix :`/auth`

| URL           | Method | Description                                      |
| ------------- | ------ | ------------------------------------------------ |
| / | post  | 로그인                                       |



    
## 내정보

- #### prefix : `/info`

| URL           | Method | Description                                      |
| ------------- | ------ | ------------------------------------------------ |
| /        | get      |  개인정보 리스트 조회                 |
| /        | patch    |  개인정보 수정                       |
| /logs    | get      |  로그 리스트 조회                    |
| /session | delete   |  접속 무력화                         |


---

# iOS
