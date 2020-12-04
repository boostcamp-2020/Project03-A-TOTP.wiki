### 회원가입 페이지 API 및 QR Code 페이지 구현 및 학습
- 회원가입 페이지의 결과로 QR Code 생성을 위한 URL을 받아와야해서 qrcode라는 API를 사용해서 보여주기로 했다. 이 때 보내주는 것이 문제 !!!! URL을 Params로 보내주고 싶은데 URL 자체가 전달 인자로 URI에 포함되면 escape 문자 때문에 전달이 안된다... 

![qr실패](https://user-images.githubusercontent.com/41230031/101128815-bdcd7700-3643-11eb-9b06-9ba998a4798b.JPG)

그래서 선택한 방법은  
URL -> Base32 -> escape 문자 변환 을 거친 문자열을 Params로 전달해주기로 하였다. 결과는 성공 !! 바꾼 것을 역방향으로 escape -> Base32 -> URL로 바꿔주고 QR Code Page에서 canvas로 만들어 보여줬습니다 ~! 

![qrcode](https://user-images.githubusercontent.com/41230031/101128832-c920a280-3643-11eb-9fca-13b19f1bfb15.JPG)
