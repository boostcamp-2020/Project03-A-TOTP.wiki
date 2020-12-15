# Helmet.js 란?
Express.js 사용시 Http 헤더 설정을 자동으로 바꾸어주어 잘 알려진 몇가지 앱의 취약성으로 부터 앱을 보호 할 수 있는 패키지이다.

 

## Helmet는 다음과 같은 미들웨어로 이루어 져 있다.
- csp: Content-Security-Policy 헤더 설정. XSS(Cross-site scripting) 공격 및 기타 교차 사이트 인젝션 예방.
- hidePoweredBy: X-Powered-By 헤더 제거.
- hpkp: Public Key Pinning 헤더 추가. 위조된 인증서를 이용한 중간자 공격 방지.
- hsts: SSL/TLS를 통한 HTTP 연결을 적용하는 Strict-Transport-Security 헤더 설정.
- noCache : Cache-Control 및 Pragma 헤더를 설정하여 클라이언트 측에서 캐싱을 사용하지 않도록 함.
- frameguard : X-Frame-Options 헤더 설정하여 clickjacking에 대한 보호 제공.
- ieNoOpen : (IE8 이상) X-Download-Options 설정.
- xssFilter :  X-XSS-Protection 설정. 대부분의 최신 웹 브라우저에서 XSS(Cross-site scripting) 필터를 사용.
- noSniff : X-Content-Type-Options 설정하여, 선언된 콘텐츠 유형으로부터 벗어난 응답에 대한 브라우저의 MIME 가로채기를 방지.

## 예제 코드
```javascript
// This...
app.use(helmet());

// ...is equivalent to this:
app.use(helmet.contentSecurityPolicy());
app.use(helmet.dnsPrefetchControl());
app.use(helmet.expectCt());
app.use(helmet.frameguard());
app.use(helmet.hidePoweredBy());
app.use(helmet.hsts());
app.use(helmet.ieNoOpen());
app.use(helmet.noSniff());
app.use(helmet.permittedCrossDomainPolicies());
app.use(helmet.referrerPolicy());
app.use(helmet.xssFilter());
```

## 주의사항

app.use(helmet()); 만 설정 할 경우 기본적인 보안(X-Powered-By 등)만 설정해 주며

csp, expectCt, hpkp, noCache, referrerPplicy는 적용되지 않는다.

이를 적용하려면 다음과 같이 별도로 설정한다. (각 미들웨어 마다 별도로 설정을 해야한다.)

## 주관적인 생각
현재 우리 프로젝트에서 CSRF Token은 생각처럼 잘 진행되지않는 고민거리이다. 그 이유가 Cookie로 저장된 CSRF Token은 httpOnly 옵션을 주게되면 값을 가지고 있을 수 없기 때문이다..😂  
httpOnly 옵션을 설정해주지않으면 XSS공격에 취약해지기 때문에 이문제로 고민하다 결국 httpOnly 옵션을 주지않고 CSRF를 방어하는 방향으로 가기로 결정했는데, 뭔가 찝찝한 마음이 한켠에 존재하고있었다.  
이번에 Express helmet을 사용하면서 CSP(Content-Security-Policy 헤더 설정. XSS(Cross-site scripting) 공격 및 기타 교차 사이트 인젝션 예방.) 을 찾아보게 되었고, XSS공격을 예방해준다는 것을 확인하고 조금 안심하고 사용할 수 있게 된 것 같다.