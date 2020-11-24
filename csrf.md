
## csrf란?

> Cross-site request forgery, 사이트 간 요청 위조

사이트 간 요청 위조는 웹사이트 취약점 공격의 하나로, 사용자가 자신의 의지와는 무관하게 공격자가 의도한 행위를 특정 웹사이트에 요청하게 하는 공격을 말한다.

<br>

## csrf의 예시

### 일반적인 csrf 공격

사용자가 로그인된 상태인 것을 이용하여 사용자가 대신 어떤 행동을 하도록 공격하는 방식

- img 태그를 이용한 방법<br>
  사용자는 아래와 같은 html이 포함된 악의적인 사이트/이메일을 열람할 시 자신도 모르게 요청을 보내게 된다
  
  ```html
  <img src="https://mysite.com/user?action=set-pw&pw=1234" width="0" height="0" />
  ```
- form 을 이용한 방법<br>
  사용자는 아래와 같은 form이 포함된 악의적인 사이트를 열람할 시 자동으로 페이스북에 광고성 글을 작성하게 된다
  
  ```html
  <form action="http://facebook.com/api/content" method="post"> 
    <input type="hidden" name="body" value="여기 가입하면 돈 10만원 드립니다." />
    <input type="submit" value="Click Me"/>
  </form>
  <script>
    document.forms[0].submit();
  </script>
  ```

<br>

### 로그인 csrf 공격

사용자를 해커의 계정으로 몰래 로그인시키는 방식. 그 사실을 모르는 사용자가 남긴 활동기록들은 해커의 계정에 저장된다

- form을 이용한 방법<br>
  사용자는 아래와 같은 form이 포함된 악의적인 사이트를 열람할 시 자동으로 해커 계정으로 로그인하는 요청을 보내게 된다

  ```html
  <form method="POST" action="http://honest.site/login">
    <input type="text" name="user" value="h4ck3r" />
    <input type="password" name="pass" value="passw0rd" />
  </form>
  <script>
    document.forms[0].submit();
  </script>
  ```

<br>

## csrf 방어

csrf는 다른 사이트에서 요청을 보내는 공격이기 때문에 다른 사이트에서 오는 요청을 막거나, 올바른 사이트에서 보내는지 확인하는 수단이 필요하다

1. CORS 적용
  
CORS를 이용해서 사이트 간 요청을 불가능하게 만든다. <br>
만약에 CORS를 허용한다면, 사이드 이펙트가 없을 것으로 예상되는 OPTIONS, HEAD, GET 메소드에 대해서만 허용하는 것이 좋다.    
하지만 CORS는 <script></script> 사이에서 생성된 요청에만 해당되기 때문에 위에서 예시로 든 공격을 막을 수 없다.

2. referrer 헤더 설정



<br>

## 참조
- [CORS](https://homoefficio.github.io/2015/07/21/Cross-Origin-Resource-Sharing/)
- [understanding csrf](https://github.com/pillarjs/understanding-csrf)

<br>
