# HTTP Library 비교
- Fetch, Axios, Bent, Got를 비교하고 왜 Axios를 선택하였는지 설명을 진행할 것입니다.

### fetch API
- ES6의 비동기 통신 방법이다.
- 사용이 쉽고 간단하다.
- Promise 객체로 값을 반환받는다.
- Response 타입별로 쉽게 적용이 가능하다. (Json, blob 등)
- 브라우저 호환성
  - fetch API 대부분의 최신 브라우저에서 정상동작한다.
  - 하지만 IE(익스플로어)같이 ES6를 완벽하게 지원하지 않는 곳에서는 fetch API가 동작하지 않는다.

### Axios

### Bent

### Got

### Axios를 선택한 이유


```
IE를 지원하기 위해서 사용 가능하도록 Fetch API를 지원 가능하도록 변환하는 npm 등의 패키지를 설치할 수도 있고 아니면 fetch가 아닌 axios 등의 라이브러리를 사용하는 것이 가장 간단하고 빠른 해결책입니다.
```