# TOTP !!

![](https://miro.medium.com/max/1540/1*77UlFIFlzc9ySqJOB8a4Cw.jpeg)

## 2FA (Two Factor Authentication)

한 번 인증 하고 끝~ 이 아니라 다른 수단으로 한 번 더 인증을 하도록 하는 인증 방법.

### 인증수단 

인증 수단에는 다음과 같은 것들이 있다.

    1. 정보 - 비밀 번호, 핀 번호
    2. 소유물 - 인증 카드, 스마트폰
    3. 생체 - 얼굴, 지문

보통 1번 수단으로만 인증을 한다. 하지만.. 하는 게 좋다. 

<br>

> 왜????

<br>


## 2FA를 해야하는 이유 

약 39%의 사람들이 다른 온라인 계정에도 같은 비밀번호를 사용한다. 이 중 안전하지 않은 사이트에서 비밀번호가 유출되면 39%의 확률로 보안이 잘 되어 있는 사이트도 함께 해킹되는 것이다.

그래서 한 번 더 인증을 하도록 하는 게 좋다!
(사실 가장 좋은 건 사이트마다 비밀번호를 다르게 하는 것...!)

[39% 근거 자료](https://assets.pewresearch.org/wp-content/uploads/sites/14/2017/01/26102016/Americans-and-Cyber-Security-final.pdf)

<br>

## TOTP 

TOTP는 2FA의 방법 중 소유물(디바이스)을 사용하는 2FA의 방법 중 하나이다. 바로 TOTP 사용법을 알아보면서 TOTP 이해 GO 👇

[RFC 4226](https://tools.ietf.org/html/rfc4226)
[RFC 6238](https://tools.ietf.org/html/rfc6238)

<br>


### TOTP로 2FA하기

<br>


1. **서버에 2FA 인증 요청하기**

    구글, 깃허브와 같은 사이트에서도 2FA를 제공한다. 2FA를 하겠다고 하면 서버는 해당 유저를 위한 고유한 키값을 생성한다. 그리고 이 키 값으로 QR코드를 만들어 유저에게 보여준다.
    
<br>
    
|![](https://user-images.githubusercontent.com/44443949/101112489-c2346880-3620-11eb-9826-22fa8c8d54c3.png)|![](https://user-images.githubusercontent.com/44443949/101112496-c6f91c80-3620-11eb-9df1-a64a851e109c.png)|![](https://user-images.githubusercontent.com/44443949/101112498-c82a4980-3620-11eb-8fa8-29c8f6819ec9.png)|
|---|---|---|
    
    
<br><br>
    
2. **디바이스에 키값 전달**

    QR코드를 찍으면 디바이스에 키값이 들어있는 URL이 디바이스에 전달된다. TOTP앱은 이 키값을 저장하고 현재 시간과 키값을 시드로 사용하여 6자리 비밀번호를 생성한다. 
    (QR코드와 함께 디바이스를 잃어버렸을 때를 대비하여 복구 코드를 제공해주는 경우도 있다. 이 코드는 따로 잘 보관해두어야 한다. 안그랬을 때에는... )
    
<center>
    
![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/44443949/101113148-1ee45300-3622-11eb-8b92-18967ef8e785.gif)

</center>

<br>

3. **키값 보관**

    유저는 이 번호를 서버에게 알려주고 2FA 등록을 완료한다. 그러면 서버는 이 키값을 보관한다. 유저와 서버 양쪽이 같은 키값을 보유하게 된 상태다. 
    
<br>
    
4. **2FA 로그인**

    이 후에 해당 사이트에 로그인을 하게되면, 비밀 번호 로그인 후에 6자리 번호를 입력하라는 화면이 나오게 된다. 유저는 TOTP 앱이 생성한 6자리 비밀번호를 확인하고 입력한다. 

<br>
<br>
<br>

## swift로 알아 보는 TOTP 알고리즘 

먼저 TOTP 비밀번호를 생성해주는 [SwiftOTP](https://github.com/lachlanbell/SwiftOTP)라는 라이브러리 있다. 아주 잘 만들어져 있다.


```swift
if let totp = TOTP(secret: data) {
    let otpString = totp.generate(secondsPast1970: 1234567890)
}
```

하지만 학습 차원에서 위 라이브러리의 코드를 참고하여 구현해보기로 했다. 

<br>

## TOTP 생성 시 필요한 두 개의 값

TOTP를 생성하기 위해 필요한 값이 두 개가 있다. 

1. 키 값 
2. 현재 시간 

이 값들을 바로 사용할 수 있으면 좋겠지만, 전처리가 필요하다.

<br>

### base32 

서버가 생성해 내는 키 값은 바이너리 데이터다. 이 데이터를 URL에 담아 QRCode로 전달하기 위해서 적절한 포맷 변경이 필요하다. 이 때 사용되는 방법이 바로 base32다.

- 변환

변환 대상인 데이터를 40bits 단위로 묶는다. 그리고 이 안에서 5bit로 또 다시 묶는다. 이 5bit를 아래 테이블을 참조하여 문자로 변환한다.

![](https://preview.redd.it/wycpdbme56j21.png?width=614&format=png&auto=webp&s=62f1f9deee55961667342e9b8ab28ecb75ff7530)

- 패딩

이 때 40bits로 딱 나누어 떨어지지 않는 경우가 있다. 이 때에는 그룹의 나머지 비트를 모두 0으로 채운다. 그리고 문자로 변환할 때에는 "="를 사용하여 표현한다. 

![](https://preview.redd.it/udwee9pg56j21.png?width=829&format=png&auto=webp&s=11d26d935ce1b3c4e0f85d3fcd14884ebd7aab80)


- 코드

swift에서는 base32를 지원해주지 않는 건가요?


```swift 
guard let keyData = base32DecodeToData("WEJ3NLTTYHF4XVXG") else {
    return nil
}
```

[참고 자료](http://www.herongyang.com/Encoding/Base32-Encoding-Algorithm.html)
[참고 사진 자료](https://www.reddit.com/r/OrbisObscura/comments/avhx2z/ciphers_for_beginners_chapter_2_binarytotext/)
[RFC 3548](https://tools.ietf.org/html/rfc3548)


<br>

### 현재 시간 

1970년 1월 1일 0시 0분 0초(Unix time)를 기준으로 현재 시간까지 지나온 초 값을 사용하여 서버와 유저가 동일한 시간 값을 사용할 수 있다. 이 초를 그대로 사용하진 않고 초를 갱신할 주기로 나눠서 그 몫을 사용하게 된다. Unix time으로 부터 몇 개의 주기를 가졌는지를 사용하는 것이다.


```swift 
let secondsPast1970 = Int(Date().timeIntervalSince1970)

let timeInterval = 30

let counterValue = Int(floor(Double(secondsPast1970) / Double(timeInterval)))
```

이 값은 그대로 사용될 수 없다. [RFC4226](https://tools.ietf.org/html/rfc4226)에 명시된 바에 따르면 TOTP에 사용되는 값은 Big endian으로 다뤄져야 한다고 한다. 키 값은 바이너리 데이터 이기 때문에 따로 변환이 필요 없다. 하지만 시간은 Int 값으로 표현되고 이를 Little Endian 방식으로 저장하는 Intel CPU를 사용하고 있다. 그래서 Big Endian으로 변환 과정이 필요하다.


```swift 


var bigEndianNumber = UInt64(counterValue).bigEndian
let counterData = Data(bytes: &bigEndianNumber, count: MemoryLayout.size(ofValue: bigEndianNumber))


```


<br>

## HMAC  

TOTP는 HOTP(HMAC-based One-time Password algorithm) 알고리즘을 사용한다. 앞서 구해 놓은 두 개의 값을 시드로 사용하여 20 byte 해시 값을 만드는 알고리즘이다.

> TOTP value(K) = HOTP value(K, CT)


#### MAC이란?

MAC(message authentication code)는 말 그대로 '메세지 인증 코드'다. 상대방이 보낸 메세지가 오면서 변하진 않았는지, 상대방이 보낸 것이 맞는지 확인하는 코드다. 양 쪽이 키 값과 MAC 계산 함수를 공유하여 상대방이 보낸 메세지의 MAC값이 내가 계산한 MAC값과 일치한지 확인하여 인증을 하게 된다.

> 너가 보낸거 맞아??🤔를 확인해주는 코드

서로 같은 키값을 가지고 있고, 이 키값을 가지고 같은 알고리즘으로 인증코드를 계산하여 일치한 경우 통과!

#### HMAC 이란?

해시 함수를 사용하여 인증코드를 만드는 MAC 알고리즘이다. TOTP에서는 HMAC-SHA-1 사용하여 비밀번호를 생성한다. 이 알고리즘을 거치고 나면 20Byte짜리 해시값이 생성된다.

- CrypttoKit 사용 

```swift
let secret = Array<UInt8>(keyData)
let realCounterMessage = Array<UInt8>(counterData)

let hash = HMAC<Insecure.SHA1>.authenticationCode(
    for: realCounterMessage, using: SymmetricKey(data: secret))
```

[TOTP 참고](https://en.wikipedia.org/wiki/Time-based_One-time_Password_algorithm#TOTP_value)

<br>

## 6자리 비밀번호 추출하기 

이렇게 추출된 20byte 해시값으로 부터 6자리 TOTP 비밀번호를 생성해야 한다. 

![](https://ldap.or.kr/wp-content/uploads/2020/09/Truncate3.jpg)

- 20 byte 데이터를 요소가 1Byte인 배열로 본다. 
- 마지막 요소의 마지막 4비트를 인덱스로 사용하여 이 배열에 접근한다. 
- 이 요소를 포함하여 4개의 요소를 추출한다. 
- 이렇게 추출된 4바이트에서 10^6 모듈러 연산을 통해 6자리 비밀번호를 추출한다.

[사진 출처](https://ldap.or.kr/1373-2/)
[base 32 설명](http://www.herongyang.com/Encoding/Base32-Encoding-Algorithm.html)

<br>

- 형변환

바이너리 데이터를 1byte씩 접근하기 쉽도록 Array<UInt8>로 형변환을 해준다.

```swift
let hmac = Array<UInt8>(hash)
```

- 4비트 

먼저 가장 마지막 4비트를 인덱스로 사용하기 위해 추출해준다.

```swift
let offset = Int((hmac.last ?? 0x00) & 0x0f)
```

<br>

- 추출

추출된 값을 인덱스로 사용하여 4바이트 데이터를 추출한다. 

```swift
let truncatedHMAC = Array(hmac[offset...offset + 3])

var number = truncatedHMAC.reduce(UInt32(0)) { 
    (lastValue, oneByteValue) -> UInt32 in
    
        (lastValue << 8) + UInt32(oneByteValue)
        
    }
```

> RFC 4226 예시 코드
    int offset   =  hmac_result[19] & 0xf ;
    int bin_code = (hmac_result[offset]  & 0x7f) << 24
           | (hmac_result[offset+1] & 0xff) << 16
           | (hmac_result[offset+2] & 0xff) <<  8
           | (hmac_result[offset+3] & 0xff) ;


> RFC 4226 설명
We treat the dynamic binary code as a 31-bit, unsigned, big-endian integer; the first byte is masked with a 0x7f.

<br>

- 부호비트 0으로 

RFC4226에는 모듈러 연산 시 발생하는 confusion을 피하기 위해 부호 비트를 0으로 바꿔준다고 명시되어 있다. (정확히 어떤 혼란이 발생하는지는 아직 잘 모르겠다.)

```swift
number &= 0x7fffffff
```

> The reason for masking the most significant bit of P is to avoid
   confusion about signed vs. unsigned modulo computations.  Different
   processors perform these operations differently, and masking out the
   signed bit removes all ambiguity.

<br>

- 모듈러

모듈러 연산으로 6자리 수를 추출한다.

```swift
let digits = 6
number = number % UInt32(pow(10, Float(digits)))
```

<br>

- Int to String 

숫자를 스트링으로 바꿔준다. 맨 앞에 6자리 수가 나오지 않는다면 "0"을 덧 붙여준다.

```swift
var result = ""

let strNum = String(number)
    
if strNum.count == digits {
    result = strNum
}
    
let prefixedZeros 
    = String(repeatElement("0", count: (digits - strNum.count)))
result = (prefixedZeros + strNum)

```

<br>

## 도전 과제 

- base32 decoder 
- HMAC, SHA-1 
