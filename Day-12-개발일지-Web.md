




## 개인 회고

- 강진구

- 문석암
  - session check 미들웨어 적용 고려
  - DB에 Log table에 sid 값 및 로그인 로그아웃 상태값 확인
  - session key로 사용될 정보 고려

- 이도경

또 한주를 달렸군요.. 다음주는 세션 관리에 대해 좀 고민해볼 필요가 있을 것 같습니다.<br>
찾은 문제점들
1. 서버 코드중에 대소문자가 틀린 부분이 있습니다. 리눅스에서는 대소문자 구별을 하기 때문에 이부분에서 에러가 발생하네요
2. webpack production 환경에서 proxy 또는 baseURL 설정이 필요해 보이네요
3. 프론트에서 axios 문제를 해결했습니다. tsconfig.json에서 moduleResolution: node 설정해야 합니다