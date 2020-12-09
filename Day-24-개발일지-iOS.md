
[개발일지](https://github.com/boostcamp-2020/Project03-A-TOTP/wiki/Day-24-%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%80-iOS)



<br>

# App 배포과정
> [참고 링크](https://blog.thereis.xyz/67)


![image](https://user-images.githubusercontent.com/26567846/101656121-b3690e00-3a85-11eb-9788-5006c4016867.png)



<br>

### 우리 앱 선택
![image](https://user-images.githubusercontent.com/26567846/101656354-f1fec880-3a85-11eb-8a1c-614303aa52a3.png)



![image](https://user-images.githubusercontent.com/26567846/101656651-499d3400-3a86-11eb-98ff-400cdfdfd952.png)

![image](https://user-images.githubusercontent.com/26567846/101656725-62a5e500-3a86-11eb-90a0-9258274de824.png)



![image](https://user-images.githubusercontent.com/26567846/101659838-d1387200-3a89-11eb-8264-726df25411d6.png)


![image](https://user-images.githubusercontent.com/26567846/101660096-21afcf80-3a8a-11eb-9310-e9c8e27d5402.png)

Certificates를
For use in Xcode 11 or later이 있는
마지막 인증서로 바꿔주었더니 됐다.

![image](https://user-images.githubusercontent.com/26567846/101660336-66d40180-3a8a-11eb-82e8-f8a4c513557c.png)

![image](https://user-images.githubusercontent.com/26567846/101660707-cc27f280-3a8a-11eb-8a02-30c07cf49c84.png)



<br>

## 카메라 이슈

테스트용 앱을 설치하고 살펴 보던 중 버그인지 아닌지 싶은 것을 발견했다. 큐알 코드를 찍을 때 카메라 권한을 물어본다. 이 때 아니요를 눌러서 카메라 사용 권한을 얻지 못할 경우 큐알 인식 화면으로 넘어가지 않게 해야 할 것 같다. 그런데 지금은 그냥 검은 화면이 나온다. 이를 수정해주어야 겠다. 

학습 사항 : Representable, AVFoundation

[카메라 권한 설정](https://developer.apple.com/documentation/avfoundation/cameras_and_media_capture/requesting_authorization_for_media_capture_on_ios)


```swift
import AVFoundation

    func authoriztionCapture() -> Bool {
        switch AVCaptureDevice.authorizationStatus(for: .video) {
            case .authorized: // The user has previously granted access to the camera.
                return true
                //self.setupCaptureSession()
                break;
            case .notDetermined: // The user has not yet been asked for camera access.
                AVCaptureDevice.requestAccess(for: .video) { granted in
                    if granted {
                      //  self.setupCaptureSession()
                    }
                }
                break;
            case .denied: // The user has previously denied access.
                return false

            case .restricted: // The user can't grant access due to restrictions.
                return false
        }
        return true
    }

```


<br>

## 개인 회고
***(솔직히 쓰기 - 현재 파트너 또는 누군가가 본다고 생각하지 말고 미래의 내가 본다고 생각하며 쓰면 어떨까요??😏)***

#### 어진
- 오늘은.. 아침에 30분 늦게 일어났다..... ㅠㅠ 절대 늦지 않으리~~
- 팀원들과 함께 앱에 붙여야 할 서버 구조를 작성했다. 알고있고, 맞다고 생각했던 것들이 계속계속 뒤바뀌었다. 그래도 고민했던 문제인 동기화 문제에 대한 결론을 내고 마칠 수 있어서 다행이었다.
- 그리고 테스트플라이트 배포를 진행해보았다 중간에 Profile에 관한 문제에 봉착하지만 않았더라면 더 빠르게끝마칠 수 있었을텐데,,,! 그래도 내 계정을 새로 인증받는것이 아니라 이미 codesquad가 했어서 예상보다 훨씬 빨리 끝마칠 수 있었다.

#### 재명 

- 웹 팀원들과 앱 백엔드 API 구성을 함께 했다. 어제 거의 해 놓아서 금방 끝날 줄 알았다. 그런데 날카롭게 질문이 이어질 때 마다 이야기가 길어졌다. 
- 특히 '동기화'문제에 대해 두 세시간 이야기를 나눴다. 마지막에 조금 지쳤지만, 그래도 결론이 내려져서 다행이다. 
- 어제부터 코드 생산 노동자였다. 어려운 문제는 아니었으나 기계적인 작업량이 많았다. 타자가 느린 편이라 오래 걸렸다. 이제 거의 끝났고 내일은 네트워크 API를 붙이면 된다. 거의 끝나간다. 👊