
## 개발 일지


### Backlog 생성

### 회원가입 페이지 API 및 QR Code 페이지 구현 및 학습
- 회원가입 페이지의 결과로 QR Code 생성을 위한 URL을 받아와야해서 qrcode라는 API를 사용해서 보여주기로 했다. 이 때 보내주는 것이 문제 !!!! URL을 Params로 보내주고 싶은데 URL 자체가 전달 인자로 URI에 포함되면 escape 문자 때문에 전달이 안된다... 

![qr실패](https://user-images.githubusercontent.com/41230031/101128815-bdcd7700-3643-11eb-9b06-9ba998a4798b.JPG)

그래서 선택한 방법은  
URL -> Base32 -> escape 문자 변환 을 거친 문자열을 Params로 전달해주기로 하였다. 결과는 성공 !! 바꾼 것을 역방향으로 escape -> Base32 -> URL로 바꿔주고 QR Code Page에서 canvas로 만들어 보여줬습니다 ~! 

![qrcode](https://user-images.githubusercontent.com/41230031/101128832-c920a280-3643-11eb-9fca-13b19f1bfb15.JPG)


## 개인 회고

- 강진구  
음 URI에 URL이 들어가면 문제가 된다는 부분을 너무 늦게 알았다 ... 우선 보여주고 싶어서 빨리 만들고 확신을 하고 있었지만, 막상 확인을 하니 안되는 부분들이 있고, 왜 그런지 이해조차 하지 못하고 있었다 .. 흠 좀 더 침착하고 집중해서 학습을하고 정리하면 더 좋을 것 같다고 생각이 들었다.

- 문석암  
backlog 작성에 공을 들였고 이에 따라 할당 작업을 분배하였다 backlog에 따라 작업 분류가 굉장히 도움이 된다고 생각이 들었다. 