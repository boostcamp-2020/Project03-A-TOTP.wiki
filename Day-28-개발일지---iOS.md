# 28 일요일

## 날짜 형식

2020-12-10T08:20:44.000Z

```swift
extension String {
    func timeFormatToDate() -> Date? {
        let dateFormatter = DateFormatter()
        dateFormatter.dateFormat = "yyyy-MM-dd'T'HH:mm:ss.SSS'Z'"
        let date = dateFormatter.date(from: self)
        return date
    }
}
```



## main 화면 진입 시

메인 화면에 진입했을 때 발생할 수 있는 상황들을 적어보았다. 굉장히 복잡하지만 할 수 있다는 생각으로 도전해 보려고 한다. 

```swift
// 멀티 디바이스일 때 backup을 디폴트로 true로 설정해서 받아온다. 
if backup { 
	from서버에서 
	fetch {
        가져와서 복호화 
            -> 복호화 실패 
                -> 비밀번호 입력
                    -> 복호화 성공 
                        -> 메인화면, + 비밀번호 키체인 저장
	}()
} else {
	from로컬
}
```

## 키보드 반응하기

키보드가 올라왔을 때 텍스트 뷰가 보이도록 해주고 싶었다. 어디선가는 한 줄 이면 된다는 이야기가 있었지만, 절대 되지 않았다. 아래 코드를 사용하여 해결했다. 

[TextField in SwiftUI and Keyboard ... | Apple Developer Forums](https://developer.apple.com/forums/thread/129714)

```swift
struct KeyboardManagment: ViewModifier {
    
    @State private var offset: CGFloat = 0
    
    @State var keboardShowObserver: NSObjectProtocol?
    @State var keboardHideObserver: NSObjectProtocol?
    
    func body(content: Content) -> some View {
        GeometryReader { geo in
            content
                .onAppear {
                    keboardShowObserver =
                        NotificationCenter.default.addObserver(
                            forName: UIResponder.keyboardWillShowNotification,
                            object: nil, queue: .main) { (notification) in
                            guard let keyboardFrame
                                    = notification.userInfo?[UIResponder.keyboardFrameEndUserInfoKey]
                                    as? CGRect else { return }
                            withAnimation(Animation.easeOut(duration: 0.5)) {
                                offset = keyboardFrame.height - geo.safeAreaInsets.bottom
                            }
                        }
                    keboardHideObserver =
                        NotificationCenter.default.addObserver(
                            forName: UIResponder.keyboardWillHideNotification,
                            object: nil, queue: .main) { (notification) in
                            withAnimation(Animation.easeOut(duration: 0.1)) {
                                offset = 0
                            }
                        }
                }
                .onDisappear {
                    NotificationCenter.default.removeObserver(keboardShowObserver)
                    NotificationCenter.default.removeObserver(keboardHideObserver)
                }
                .padding(.bottom, offset)
        }
    }
}
extension View {
    func keyboardManagment() -> some View {
        self.modifier(KeyboardManagment())
    }
}
```

<br>

## 개인 회고
***(솔직히 쓰기 - 현재 파트너 또는 누군가가 본다고 생각하지 말고 미래의 내가 본다고 생각하며 쓰면 어떨까요??😏)***

#### 어진


#### 재명 
- 어진님 컴퓨터가 맛이 가서 매우 걱정스러웠지만, 저녁 쯤에 그래도 작업은 할 수 있을 정도로 복원되어서 다행이었다. 