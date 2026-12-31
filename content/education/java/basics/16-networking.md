---
title: "Chapter 16. 네트워킹 (Networking)"
description: "통신의 한쪽 끝은 IP 주소와 포트로 나타낸다는 것, 소켓으로 오가는 것은 바이트뿐이고 그 바이트를 무엇으로 읽을지는 양쪽이 미리 정한 약속이 정한다는 것, 상대가 언제 보낼지 보내기는 할지를 이쪽에서 알 수 없어 읽을 것이 없으면 읽는 호출이 기다릴 수 있다는 것을 바탕으로 IP 주소와 포트, InetAddress, TCP 연결과 ServerSocket과 Socket, 소켓의 스트림, 기다림과 기한, 메시지의 경계, 연결마다 스레드, UDP와 데이터그램, URI, HTTP와 HttpClient를 정리한다"
summary: "건물의 창구와 두 줄의 관, 주소와 포트, TCP 연결, 소켓의 스트림, 기다림과 기한, 메시지의 경계, 연결마다 스레드, UDP, URI, HTTP와 HttpClient"
date: 2026-02-15
weight: 16
---

네트워크에 붙어 다른 기계와 바이트를 주고받는 기계를 호스트라 한다. 프로그램은 운영체제에서 소켓이라는 것을 얻고, 그 소켓을 통해 다른 호스트의 프로그램과 바이트를 주고받는다. 이 일을 하는 코드에서는 이상해 보이는 일을 몇 가지 만난다. 서버 소켓 하나로 연결을 둘 받았는데, 받은 두 소켓의 포트 번호가 같다. 두 번에 나누어 쓴 바이트가 받는 쪽에서는 한 번에 읽히기도 한다. 한 줄을 쓰고 답을 기다리는데 상대도 그 줄을 기다리고 있어서 양쪽이 함께 멈춘다. 소켓에서 얻은 입력 스트림을 닫았는데 쓰는 쪽까지 닫힌다. 받는 소켓이 없는 포트로 데이터그램을 보냈는데 보내는 호출이 예외 없이 돌아온다. 이 장은 세 가지 원리를 바탕으로 이 일들을 살펴본다.

첫째, **통신의 한쪽 끝은 IP 주소와 포트로 나타낸다.** IP 주소는 네트워크에서 호스트를 찾는 번호이고, 포트는 그 호스트에 닿은 바이트를 받을 곳을 가리는 번호다. 한 호스트에서 여러 프로그램이 함께 네트워크를 쓰므로, 주소만으로는 어느 프로그램에 줄 바이트인지 정해지지 않는다. 연결 하나에는 끝이 둘 있다. 그래서 TCP 연결 하나는 양 끝의 주소와 포트, 네 값으로 구별되고, 서버가 받은 여러 연결이 서버 쪽의 주소와 포트를 함께 쓸 수 있다. 사람이 쓰는 호스트 이름은 주소가 아니며, 연결하기 전에 주소로 바뀐다.

둘째, **소켓으로 오가는 것은 바이트뿐이다. 그 바이트를 무엇으로 읽을지는 양쪽이 미리 정한 약속이 정한다.** 통신하는 양쪽이 무엇을 어떤 모양과 차례로 주고받을지 정한 약속을 프로토콜이라 한다. TCP 소켓에서 얻는 것은 읽는 바이트 스트림 하나와 쓰는 바이트 스트림 하나다. TCP는 바이트의 차례를 지키고, 보내는 쪽이 한 번에 쓴 묶음은 지키지 않는다. 그래서 TCP에서는 메시지를 어디에서 끊을지도 약속에 들어간다. 줄 끝에서 끊는다거나 길이를 먼저 보낸다는 약속이 있어야 받는 쪽이 메시지 하나를 알아본다. UDP는 보낸 한 덩이의 경계를 지킨다. 어느 쪽에서든 글자는 정해 둔 문자셋으로 적고 읽는다. HTTP도 이런 약속 가운데 하나다.

셋째, **상대가 언제 보낼지, 보내기는 할지를 이쪽에서는 알 수 없다. 읽을 것이 없으면 읽는 호출은 기다릴 수 있다.** 와 있는 바이트가 없고 스트림이 끝나지도 않았으면, 읽는 호출은 바이트가 오거나 스트림이 끝나거나 실패가 드러날 때까지 돌아오지 않는다. 받을 연결이 없으면 연결을 받는 호출도 기다린다. 기다리는 동안 그 스레드는 다른 일을 하지 못한다. 그래서 기다림에 기한을 두고, 보낼 것을 버퍼에 둔 채로 답을 기다리지 않으며, 여러 상대를 함께 맡으려면 스레드를 나눈다. 네트워크를 쓰는 호출은 코드가 옳아도 실패할 수 있다. 연결이 거절되거나 기한이 지나거나 연결이 끊기는 일은 체크 예외인 `IOException`이나 그 하위 클래스의 예외로 드러난다.

---

## 1. 건물의 창구와 두 줄의 관

사무실 건물이 여러 채 있고 건물마다 번지가 있다. 한 건물 안에는 번호가 붙은 창구가 여럿 있다. 다른 건물의 누군가와 일을 하려면 번지와 창구 번호를 둘 다 알아야 한다. 번지만으로는 건물 앞까지만 간다.

어떤 창구에는 접수 담당이 앉아 손님을 기다린다. 다른 건물의 직원이 그 번지와 창구 번호로 연결을 청하면, 두 창구 사이에 관이 두 줄 놓인다. 한 줄은 가는 관이고 한 줄은 오는 관이다. 접수 담당은 그 관 한 쌍을 직원 한 사람에게 맡기고 다음 손님을 기다린다. 접수 담당은 관으로 아무것도 주고받지 않는다.

```text
┌─────── 건물, 창구, 한 쌍의 관 ───────┐
│ 가 건물 7번 창구    나 건물 80번 창구│
│   넣는다 ▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶ 꺼낸다   │
│   꺼낸다 ◀◀◀◀◀◀◀◀◀◀◀◀◀◀◀◀◀◀ 넣는다   │
└──────────────────────────────────────┘
```

손님이 여럿이면 관도 여러 쌍이다. 이 관들은 모두 같은 번지의 같은 창구 번호에 닿아 있다. 그래도 섞이지 않는다. 관 한 쌍은 이쪽 끝의 번지와 창구 번호, 건너편 끝의 번지와 창구 번호로 구별되고, 손님마다 건너편 끝이 다르기 때문이다.

관에는 0부터 255까지의 수 가운데 하나가 적힌 카드만 들어간다. 카드는 넣은 차례대로 나온다. 그런데 몇 장씩 묶여서 나오는지는 정해져 있지 않다. 보내는 쪽이 두 번에 나누어 넣은 카드가 한꺼번에 나올 수도 있고, 한 번에 넣은 카드가 두 번에 나뉘어 나올 수도 있다. 어디까지가 용건 하나인지는 카드에 적혀 있지 않다. 그래서 두 창구는 일을 시작하기 전에 약속을 정한다. "10이 적힌 카드가 나오면 용건 하나가 끝난 것이다"라고 정할 수도 있고, "용건의 첫 카드 넉 장에 뒤따르는 카드의 장수를 적는다"라고 정할 수도 있다. 글자를 어느 부호표로 카드에 적는지도 이 약속에 들어간다.

건너편은 보이지 않는다. 관 앞에서 카드를 기다리는 직원은 상대가 카드를 적고 있는지, 자리를 비웠는지 알 수 없다. 카드가 올 때까지 관 앞에 서 있을 뿐이고, 서 있는 동안에는 다른 손님의 관을 살피지 못한다. 그래서 얼마 동안 기다릴지를 미리 정해 두고, 손님이 여럿이면 직원을 손님마다 한 사람씩 세운다. 상대가 일을 마치고 관을 닫으면 관에서 "더 올 카드가 없다"는 표지가 나온다.

보내려는 카드를 쟁반에 모아 두기만 하고 관에 넣지 않은 채로 답을 기다리면 어떻게 되는가. 상대는 오지 않는 카드를 기다리고, 이쪽은 오지 않는 답을 기다린다. 둘 다 움직이지 않는다.

관을 놓지 않는 방법도 있다. 카드 한 묶음을 봉투에 넣고, 봉투에 받는 곳의 번지와 창구 번호를 적어 보낸다. 봉투 하나를 용건 하나로 삼는다. 받는 쪽은 봉투를 하나씩 받으므로 어디에서 끊을지를 따로 정하지 않아도 된다. 다만 봉투의 내용을 담을 자리가 모자라면 넘치는 카드는 잃는다. 그리고 봉투는 가는 길에 없어질 수 있고, 보낸 차례와 다르게 닿을 수 있으며, 없어졌다고 알려 준다는 약속이 없다.

사람은 번지 대신 건물의 이름을 쓴다. 이름으로는 관을 놓지 못한다. 이름을 번지로 바꾸어 주는 안내 창구에 먼저 물어 번지를 얻는다.

이 장에서 다루는 것은 이 건물들에 있는 것들이다.

| 건물 | 자바 | 왜 |
|:----|:----|:---|
| 번지 | IP 주소, `InetAddress` | 네트워크에서 호스트를 찾는 번호다 |
| 창구 번호 | 포트 | 한 호스트에 닿은 바이트를 받을 곳을 가린다 |
| 건물의 이름 | 호스트 이름 | 이름은 주소가 아니어서 주소로 바꾼 뒤에 쓴다 |
| 접수 담당 | `ServerSocket` | 연결을 받기만 하고 바이트를 나르지 않는다 |
| 관 한 쌍의 이쪽 끝 | `accept()`가 돌려준 `Socket` | 연결마다 소켓이 따로 있다 |
| 관 두 줄 | 소켓의 입력 스트림과 출력 스트림 | 한 줄은 한쪽으로만 간다 |
| 카드를 주고받는 약속 | 프로토콜 | 관에는 카드만 지나가므로, 카드를 무엇으로 읽고 어디에서 끊고 어떤 차례로 주고받을지를 따로 정한다 |
| 기다릴 시간을 정해 두기 | `setSoTimeout` | 상대가 보낼지를 이쪽에서 알 수 없다 |
| 손님마다 직원 한 사람 | 연결마다 스레드 | 기다리는 직원은 다른 관을 살피지 못한다 |
| 번지를 적은 봉투 | `DatagramPacket` | 연결 없이 한 묶음씩 보낸다 |

끝을 번지와 창구 번호로 나타낸다는 것이 첫째 원리다. 관에는 수 카드만 지나가고 그 카드를 무엇으로 읽을지는 약속이 정한다는 것이 둘째 원리다. 건너편이 보이지 않아, 온 카드가 없으면 기다릴 수 있다는 것이 셋째 원리다.

---

## 2. 주소와 포트: 끝을 나타내는 두 값

### 이 장의 코드가 쓰는 패키지

```java
import java.io.*;
import java.net.*;
import java.net.http.*;
import java.nio.charset.*;
import java.util.*;
import java.util.concurrent.*;
```

이 장의 코드는 위의 여섯 줄을 맨 위에 적은 파일 안에 있다고 본다. 메서드 안에 들어갈 문장만 적은 조각은 조각마다 따로 떨어진 메서드 안에 있고, 그 메서드의 선언에는 `throws Exception`이 적혀 있다고 본다. 네트워크를 쓰는 메서드는 체크 예외인 `IOException`을 던질 수 있고, 다른 스레드의 결과를 기다리는 메서드도 체크 예외를 던질 수 있기 때문이다. 앞에서 선언한 클래스는 뒤의 조각에서도 쓴다.

이 장의 예제는 통신의 두 끝을 한 프로그램 안에 둔다. 두 끝은 서로 다른 호스트에서 도는 서로 다른 프로그램이어도 되고, 그때에도 소켓으로 하는 일은 같다. 한 프로그램에 둔 것은 조각 하나에서 두 끝의 값을 함께 보기 위해서다.

### IP 주소와 InetAddress

**호스트**는 네트워크에 붙어서 다른 호스트와 바이트를 주고받는 기계다. **IP 주소**는 네트워크에서 호스트를 찾는 데 쓰는 번호다. 주소는 호스트가 네트워크에 붙은 자리마다 주어지므로 한 호스트가 주소를 여럿 가질 수 있다. IP 주소에는 길이가 다른 두 가지가 있다. IPv4 주소는 4바이트이고 IPv6 주소는 16바이트다. IPv4 주소는 바이트 넷을 저마다 10진수로 적고 점으로 이어서 `192.0.2.10`처럼 적는다.

`InetAddress` 객체 하나가 IP 주소 하나를 나타낸다.

```java
InetAddress ip =
    InetAddress.getByName("192.0.2.10");
byte[] raw = ip.getAddress();
// raw.length는 4
// raw[0]은 -64
int first = raw[0] & 0xFF;
// first는 192
String text = ip.getHostAddress();
// text는 "192.0.2.10"
```

`getAddress()`는 주소의 바이트를 높은 자리부터 담은 배열을 돌려준다. `byte`가 나타내는 값은 -128부터 127까지여서, 192를 이루는 비트 여덟 개는 `byte`로는 -64다. `& 0xFF`를 하면 0부터 255까지의 `int` 값이 된다. `getHostAddress()`는 주소를 사람이 읽는 표기로 적은 문자열을 돌려준다.

`getByName`에 주소를 적은 문자열을 넘기면, 형식이 맞는지만 검사하고 객체를 만든다. 네트워크를 쓰지 않는다. 형식이 맞는다는 것은 그 주소를 쓰는 호스트가 있다는 뜻이 아니다.

IPv6 주소는 16진수 네 자리씩 여덟 묶음을 `:`으로 이어 적는다. 묶음마다 앞쪽의 0은 빼고 적을 수 있다. 0만 든 묶음 하나나 그런 묶음이 이어진 자리는 `::`으로 줄여 적을 수 있고, `::`은 한 주소에 한 번만 쓴다.

```java
InetAddress six = InetAddress
    .getByName("2001:db8::1");
// six.getAddress().length는 16
```

IPv4 주소를 나타내는 객체는 `InetAddress`의 하위 클래스인 `Inet4Address`의 객체이고, IPv6 주소를 나타내는 객체는 `Inet6Address`의 객체다.

### 자기 자신을 가리키는 주소

**루프백 주소**는 호스트가 자기 자신을 가리키는 주소다. 루프백 주소로 보낸 것은 다른 호스트로 나가지 않고 같은 호스트 안에서 처리된다. IPv4에서는 `127.0.0.1`을 비롯해 `127`로 시작하는 주소들이, IPv6에서는 `::1`이 루프백 주소다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
// lo.isLoopbackAddress()는 true
```

`getLoopbackAddress()`가 돌려주는 것이 IPv4의 루프백 주소인지 IPv6의 루프백 주소인지는 정해져 있지 않다. 이 장의 예제는 두 끝을 한 호스트에 두므로 이 주소를 쓴다.

### 이름과 주소

사람은 주소 대신 `example.com` 같은 **호스트 이름**을 쓴다. 이름은 주소가 아니다. 소켓은 주소로 연결하므로, 이름은 연결하기 전에 주소로 바뀌어야 한다. 이름을 주소로 바꾸는 일을 이름 풀이라 한다. 이름과 주소의 짝을 여러 서버가 나누어 맡아 알려 주는 체계가 **DNS**다. 첫째 원리에서 말한 대로 이름은 주소로 바뀐 뒤에 쓰인다.

```java
InetAddress byName =
    InetAddress.getByName("localhost");
InetAddress byText =
    InetAddress.getByName("192.0.2.10");
```

두 줄은 같은 메서드를 부르지만 하는 일이 다르다.

| 넘긴 문자열 | `getByName`이 하는 일 | 왜 |
|:----|:----|:---|
| 주소를 적은 문자열 | 형식을 검사하고 객체를 만든다 | 문자열이 이미 주소다 |
| 호스트 이름 | 이름을 주소로 바꾼다. 바꾸지 못하면 `UnknownHostException`을 던진다 | 이름 풀이는 네트워크 건너편의 서버에 묻는 일이 될 수 있다. 그래서 기다릴 수 있고 실패할 수 있다 |

`localhost`는 루프백 주소를 가리키는 데 쓰는 이름이다. 이름 하나에 주소가 여럿 딸려 있을 수 있고, `InetAddress.getAllByName`은 그 주소들을 배열로 돌려준다. `UnknownHostException`은 `IOException`의 하위 클래스다.

### 주소의 네트워크 부분

IPv4 주소 32비트는 앞쪽의 네트워크 부분과 뒤쪽의 호스트 부분으로 나뉜다. 네트워크 부분은 호스트가 속한 네트워크를 가리키고, 호스트 부분은 그 네트워크 안에서 호스트를 가린다. 어디까지가 네트워크 부분인지는 주소에 적혀 있지 않고 **서브넷 마스크**가 알려 준다. 서브넷 마스크는 네트워크 부분의 비트가 1이고 호스트 부분의 비트가 0인 32비트 값이다. 주소와 마스크에 비트 연산자 `&`를 쓰면 네트워크 부분만 남는다.

```java
int addr = 0xC0000264; // 192.0.2.100
int mask = 0xFFFFFF00; // 255.255.255.0
int net = addr & mask;
int host = addr & 0xFF;
// host는 100
int other = 0xC000020A; // 192.0.2.10
boolean sameNet =
    (other & mask) == net;
// sameNet은 true
```

이 마스크는 앞의 24비트가 1이다. `addr & mask`는 주소의 앞 24비트만 남기고, 마스크에서 0인 아래 8비트를 남기는 `addr & 0xFF`는 호스트 부분이다. 같은 마스크로 얻은 네트워크 부분이 같으면 두 주소는 그 마스크로 나눈 같은 네트워크에 있다.

### 포트

한 호스트에서 여러 프로그램이 함께 네트워크를 쓴다. 주소는 호스트까지만 가리키므로, 그 호스트에 닿은 바이트를 어느 프로그램에 줄지를 가리는 값이 하나 더 있어야 한다. 프로그램이 네트워크로 바이트를 주고받으려고 운영체제에서 얻는 것이 **소켓**이다. 프로그램은 소켓을 통해 보내고 받는다. 한 호스트에 닿은 바이트를 받을 곳을 가리는 번호가 **포트**다. 소켓에 이쪽 끝의 주소와 포트를 정해 주는 일을 **바인딩**이라 한다. 소켓을 만들 때 정할 수도 있고, 연결을 걸 때 정해질 수도 있다. 운영체제는 닿은 바이트를 받을 소켓을 가릴 때 이 주소와 포트를 쓴다. TCP 연결에서는 건너편 끝의 주소와 포트도 함께 본다(3절). 포트는 16비트 값이어서 0부터 65535까지다. TCP의 포트와 UDP의 포트는 따로 센다. 같은 번호를 TCP 소켓 하나와 UDP 소켓 하나가 함께 쓸 수 있다.

IP 주소와 포트를 `InetSocketAddress` 객체 하나에 담을 수 있다. 첫째 원리에서 말한 통신의 한쪽 끝을 이 객체 하나로 나타낸다.

```java
InetAddress ip =
    InetAddress.getByName("192.0.2.10");
InetSocketAddress end =
    new InetSocketAddress(ip, 80);
// end.getPort()는 80
// end.getAddress().equals(ip)는 true
```

포트로 쓸 수 없는 수를 넘기면 생성자가 `IllegalArgumentException`을 던진다.

포트 번호는 쓰임에 따라 세 범위로 나뉜다.

| 범위 | 이름 | 왜 |
|:----|:----|:---|
| 0부터 1023까지 | 시스템 포트. 잘 알려진 포트라고도 한다 | 여러 서비스의 포트 번호가 이 범위에 정해져 있다. HTTP의 기본 포트는 80이고 HTTPS의 기본 포트는 443이다. 기본 포트를 쓰는 서버에는 클라이언트가 번호를 따로 알아내지 않고 연결한다 |
| 1024부터 49151까지 | 사용자 포트. 등록된 포트라고도 한다 | 서비스마다 쓰는 번호를 등록해 두어 서로 겹치지 않게 한다 |
| 49152부터 65535까지 | 동적 포트 | 등록하지 않는 번호다. 잠깐 쓰고 돌려주는 포트에 쓴다 |

HTTP는 10절에서 다루는 프로토콜이고, HTTPS는 HTTP의 요청과 응답을 암호화한 연결 위에서 주고받는 것이다.

소켓의 이쪽 끝에 주소와 포트를 정해 줄 때 포트로 0을 넘기면, 비어 있는 포트를 골라 달라는 뜻이 된다. 상대에게 연결할 때에는 상대가 기다리는 포트 번호를 넘긴다. 연결을 거는 쪽의 소켓도 이쪽 끝의 포트를 가지는데, 그 번호는 정하지 않으면 운영체제가 골라 준다.

---

## 3. TCP 연결: 기다리는 쪽과 거는 쪽

### 연결과 두 역할

**TCP**는 두 끝 사이에 연결을 맺고 그 연결로 바이트를 양쪽으로 주고받게 하는 프로토콜이다. TCP는 바이트를 보낸 차례대로, 중간이 빠지거나 같은 바이트가 두 번 끼어들지 않게 받는 쪽에 넘긴다. 가는 길에 잃은 것을 다시 보내고 차례를 맞추는 일은 두 호스트의 운영체제가 한다. 연결이 끊기면 보내던 바이트가 다 닿지 않을 수 있다.

연결을 맺을 때에는 두 끝의 역할이 다르다. 포트를 정해 두고 연결을 기다리는 프로그램이 **서버**이고, 그 주소와 포트로 연결을 거는 프로그램이 **클라이언트**다. 연결이 맺어진 뒤에는 두 끝이 하는 일이 같다. 둘 다 읽고 쓴다.

| 역할 | 클래스 | 왜 |
|:----|:----|:---|
| 연결을 기다린다 | `ServerSocket` | 포트를 차지하고 들어오는 연결을 받는다. 바이트를 나르지 않는다 |
| 연결을 건다 | `Socket` | 상대의 주소와 포트로 연결을 맺고, 그 연결의 한쪽 끝이 된다 |
| 받은 연결의 서버 쪽 끝 | `accept()`가 돌려준 `Socket` | 연결마다 끝이 둘이므로 서버 쪽에도 연결마다 소켓이 하나씩 있다 |

### 연결을 맺는다

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (ServerSocket server =
         new ServerSocket(0, 0, lo);
     Socket a = new Socket(
         lo, server.getLocalPort());
     Socket b = server.accept()) {
  int port = server.getLocalPort();
  a.getOutputStream().write(72);
  int got = b.getInputStream().read();
  // got은 72
}
```

| 호출 | 하는 일 | 왜 |
|:----|:----|:---|
| `new ServerSocket(0, 0, lo)` | 주소 `lo`의 비어 있는 포트 하나를 차지하고 연결을 받기 시작한다 | 첫째 인자 0은 포트를 골라 달라는 뜻이다. 둘째 인자는 받아 두고 기다리게 할 연결의 수를 청하는 값이고 0이면 구현이 정한 값을 쓴다. 셋째 인자는 그 주소로 들어오는 연결만 받겠다는 뜻이다. 포트만 넘기는 생성자로 만들면 그 호스트의 모든 주소로 들어오는 연결을 받는다 |
| `server.getLocalPort()` | 차지한 포트 번호를 돌려준다 | 골라 준 번호를 알아야 클라이언트가 그 포트로 연결한다 |
| `new Socket(lo, port)` | 그 주소와 포트로 연결을 맺는다. 맺어지면 돌아온다 | 연결의 클라이언트 쪽 끝이다 |
| `server.accept()` | 맺어진 연결 하나를 꺼내, 그 연결의 서버 쪽 끝인 `Socket`을 돌려준다. 꺼낼 연결이 없으면 올 때까지 기다린다 | `ServerSocket`은 바이트를 나르지 않는다. 바이트는 연결마다 따로 있는 `Socket`으로 오간다 |

연결을 맺는 일은 두 호스트의 운영체제가 한다. 두 호스트는 연결을 청하는 말과 받아들이는 말을 세 번에 걸쳐 주고받아 연결을 맺는다. 서버 프로그램이 `accept()`를 부르기 전에도 연결은 맺어지고, 맺어진 연결은 `accept()`가 꺼내 갈 때까지 운영체제의 대기열에 있다. 위 조각에서 `new Socket(lo, port)`가 `server.accept()`보다 앞에 있어도 돌아오는 것이 이 때문이다.

`ServerSocket`과 `Socket`은 운영체제의 자원을 쥐고 있으므로 다 쓴 뒤에 닫는다. 위 조각은 셋을 try-with-resources에 두었다.

이 뒤에서 `lo`, `server`, `port`, `a`, `b`를 선언하지 않고 쓰는 조각은 위 조각의 `try` 블록 안에 있다고 본다. `port`를 선언한 줄까지는 위와 같고, 그 아래의 문장들 자리에 조각의 문장들이 온다. `a`는 연결을 건 쪽의 소켓이고 `b`는 `accept()`가 돌려준 소켓이다. 조각마다 새로 맺은 연결에서 시작한다.

### 연결을 가리는 네 값

```java
boolean p1 = a.getPort() == port;
// p1은 true
boolean p2 = b.getLocalPort() == port;
// p2는 true
boolean p3 =
    b.getPort() == a.getLocalPort();
// p3는 true
```

`getLocalPort()`는 소켓의 이쪽 끝의 포트를 돌려주고 `getPort()`는 건너편 끝의 포트를 돌려준다. 주소는 `getLocalAddress()`와 `getInetAddress()`가 돌려준다.

| 소켓 | 이쪽 끝의 포트 | 건너편 끝의 포트 | 왜 |
|:----|:----|:----|:---|
| `a` | 운영체제가 골라 준 번호 | `port` | 연결을 걸 때 이쪽 포트를 정하지 않았다 |
| `b` | `port` | `a`의 이쪽 끝의 포트 | `accept()`가 돌려준 소켓은 서버 소켓과 같은 포트를 쓴다 |

`accept()`가 돌려준 소켓은 새 포트를 차지하지 않는다. 아래 조각에서는 클라이언트 둘이 같은 주소 `lo`의 같은 서버 포트로 연결한다. 서버 쪽 소켓 둘의 이쪽 끝이 같다.

```java
try (Socket a2 = new Socket(lo, port);
     Socket b2 = server.accept()) {
  boolean sameLocal = b.getLocalPort()
      == b2.getLocalPort();
  // sameLocal은 true
  boolean sameRemote =
      b.getPort() == b2.getPort();
  // sameRemote는 false
}
```

```text
┌─────── 한 포트에 닿은 두 연결 ───────┐
│ 클라이언트 쪽 끝      서버 쪽 끝     │
│ a  (lo, 50001) ◀──▶ (lo, 9000)  b    │
│ a2 (lo, 50002) ◀──▶ (lo, 9000)  b2   │
└──────────────────────────────────────┘
```

그림의 포트 번호는 예로 든 것이다. 두 연결은 서버 쪽 끝이 같고 클라이언트 쪽 끝이 다르다. 이 예제에서는 클라이언트 쪽의 주소도 같으므로 두 클라이언트의 포트 번호가 다르다. 운영체제는 들어온 바이트를 이쪽 끝의 주소와 포트, 건너편 끝의 주소와 포트를 모두 보고 소켓에 넘기므로 두 연결의 바이트는 섞이지 않는다. 연결 하나가 네 값으로 구별된다는 첫째 원리다.

### 차지된 포트

서버 소켓이 차지한 주소와 포트에 다른 서버 소켓을 만들려고 하면 바인딩이 거절될 수 있다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (ServerSocket first =
         new ServerSocket(0, 0, lo)) {
  int port = first.getLocalPort();
  ServerSocket second =
      new ServerSocket(port, 0, lo);
  // 포트가 쓰이고 있어
  // 바인딩이 거절되면 BindException
}
```

포트가 쓰이고 있어 바인딩이 거절될 때 나는 예외가 `BindException`이다. `BindException`은 `IOException`의 하위 클래스다.

---

## 4. 소켓의 스트림: 두 방향의 바이트

### 스트림 둘

`Socket`의 `getInputStream()`은 읽는 바이트 스트림을, `getOutputStream()`은 쓰는 바이트 스트림을 돌려준다. `a`의 출력 스트림에 쓴 바이트는 `b`의 입력 스트림에서 읽히고, `b`의 출력 스트림에 쓴 바이트는 `a`의 입력 스트림에서 읽힌다.

```text
┌──────── 소켓 둘, 스트림 넷 ────────┐
│ a의 출력 스트림 ▶▶▶ b의 입력 스트림│
│ a의 입력 스트림 ◀◀◀ b의 출력 스트림│
└────────────────────────────────────┘
```

```java
a.getOutputStream().write(72);
int x = b.getInputStream().read();
// x는 72
b.getOutputStream().write(105);
int y = a.getInputStream().read();
// y는 105
```

두 방향은 서로 따로다. 한쪽으로 가는 바이트의 차례는 그 방향 안에서만 지켜지고, 한 끝이 쓰는 동안 다른 끝도 쓸 수 있다.

상대가 `read`를 부르기 전에도 `write`는 돌아올 수 있다. 쓴 바이트는 이쪽 운영체제가 맡아서 보내고, 상대 호스트의 운영체제가 받아 맡아 두었다가 `read`에 넘긴다. 두 운영체제가 맡아 둘 수 있는 양에는 한도가 있어서, 상대가 읽지 않는데 이쪽이 계속 쓰면 자리가 차고 `write`도 자리가 날 때까지 기다린다. `write`가 돌아왔다는 것은 상대가 그 바이트를 읽었다는 뜻이 아니다.

### 스트림을 감싼다

소켓에서 얻은 것은 바이트 스트림이므로, 바이트 스트림을 감싸는 스트림을 그대로 씌울 수 있다. 파일에 닿은 스트림에 씌우던 것과 같은 클래스다.

```java
DataOutputStream out =
    new DataOutputStream(
        a.getOutputStream());
out.writeInt(258);
out.writeUTF("가");
DataInputStream in =
    new DataInputStream(
        b.getInputStream());
int n = in.readInt();
// n은 258
String s = in.readUTF();
// s는 "가"
```

소켓으로 간 것은 바이트다. `258`은 바이트 넷이 되어 갔고, `b` 쪽이 그 넷을 `readInt()`로 읽었기 때문에 258이 되었다. `writeUTF`는 문자열을 UTF-8을 조금 바꾼 규칙으로 바이트로 바꾸고, 그 바이트 수를 앞에 두 바이트로 적는다. `readUTF`는 그 약속대로 읽는다. 쓴 차례와 타입 그대로 읽는다는 것을 양쪽이 미리 알고 있어야 한다. 둘째 원리다.

글자를 주고받을 때에는 문자셋이 그 약속에 들어간다.

```java
Writer out = new OutputStreamWriter(
    a.getOutputStream(),
    StandardCharsets.UTF_8);
out.write("가\n");
out.flush();
BufferedReader in = new BufferedReader(
    new InputStreamReader(
        b.getInputStream(),
        StandardCharsets.UTF_8));
String line = in.readLine();
// line은 "가"
```

| 보내는 것 | 씌우는 스트림 | 왜 |
|:----|:----|:---|
| `int`나 문자열 같은 값 | `DataOutputStream`과 `DataInputStream` | 바이트에는 타입이 적혀 있지 않으므로 쓴 차례와 타입 그대로 읽는다 |
| 글자 | 문자셋을 정해 준 `OutputStreamWriter`와 `InputStreamReader` | 상대는 다른 호스트의 프로그램일 수 있고 그쪽의 기본 문자셋은 이쪽과 다를 수 있다. 문자셋을 약속으로 정해 코드에 적는다 |

`OutputStreamWriter`는 글자를 바꾼 바이트를 안에 모아 둘 수 있다. 위 조각이 `flush()`를 부른 것은 그 바이트를 소켓으로 넘기기 위해서다(5절).

### 끝을 알린다

TCP의 바이트 스트림에는 스트림의 끝을 나타내는 바이트가 따로 없다. 바이트의 값 256가지를 모두 내용으로 쓸 수 있다. `read()`는 읽은 바이트를 0부터 255까지의 `int` 값으로 돌려주고, 스트림이 끝나면 이 범위 밖의 값인 -1을 돌려준다. 소켓에서 스트림의 끝은 상대가 그 방향을 끝냈을 때 온다.

```java
a.getOutputStream().write(7);
a.shutdownOutput();
InputStream in = b.getInputStream();
int x = in.read();
// x는 7
int y = in.read();
// y는 -1
b.getOutputStream().write(9);
int z = a.getInputStream().read();
// z는 9
```

`a.shutdownOutput()`은 `a`에서 `b`로 가는 방향만 끝낸다. `b`는 `a`가 그 전에 소켓에 쓴 바이트를 다 읽은 뒤에 -1을 받는다. 반대 방향은 그대로여서 `b`가 쓴 답을 `a`가 읽는다. 보낼 것은 끝났지만 답은 받아야 할 때 쓴다.

| 호출 | 부른 쪽 | 상대 | 왜 |
|:----|:----|:----|:---|
| `a.shutdownOutput()` | 더 쓰지 못한다. 쓰면 `IOException`이 난다. 읽을 수는 있다 | `a`가 그 전에 쓴 바이트를 다 읽은 뒤 `read()`가 -1을 돌려준다 | 한 방향만 끝낸다. 보낼 것이 끝났음을 알리고 답은 받는다 |
| `a.close()` | 읽지도 쓰지도 못한다 | 연결이 정상으로 닫혔으면 `a`가 그 전에 쓴 바이트를 다 읽은 뒤 `read()`가 -1을 돌려준다 | 연결의 이쪽 끝을 끝내고 운영체제의 자원을 돌려준다 |
| `a.getInputStream().close()` | `a.close()`를 부른 것과 같다 | `a.close()`와 같다 | 소켓에서 얻은 스트림을 닫으면 소켓이 닫힌다. 출력 스트림을 닫아도 같다 |

소켓에서 얻은 두 스트림과 소켓은 따로 닫히지 않는다. 입력 스트림만 닫으려 해도 소켓이 닫히고, 그 뒤에는 쓰지도 못한다.

```java
a.getInputStream().close();
// a.isClosed()는 true
boolean failed = false;
try {
  a.getOutputStream();
} catch (IOException e) {
  failed = true;
}
// failed는 true
```

스트림을 감싼 스트림을 닫아도 같다. 이 절에서 소켓의 스트림에 씌운 스트림들은 닫을 때 안쪽 스트림도 닫기 때문이다. 그래서 이 장의 예제는 try-with-resources에 소켓을 두고, 감싼 스트림은 그 안에서 만들어 쓴다. 감싼 출력 스트림을 닫지 않으므로, 답을 기다리기 전이나 소켓이 닫히기 전에 `flush()`로 버퍼에 남은 바이트를 넘긴다(5절).

연결이 정상으로 끝나지 못할 때도 있다. 운영체제가 연결이 끊긴 것을 알아차리면, 받아 둔 바이트는 버려질 수 있다. 버려지지 않은 바이트까지는 `read()`가 돌려주고, 그 뒤의 `read()`는 -1이 아니라 `IOException`을 던진다. -1은 상대가 그 방향의 끝을 알렸다는 뜻이다. 가는 길의 네트워크가 끊겨도 운영체제가 그것을 알아차리지 못하는 동안에는 `read()`가 계속 기다릴 수 있다. 기다림에 기한을 두는 까닭 가운데 하나다(5절).

---

## 5. 기다림: 상대가 보낼 때까지

### 돌아오지 않는 호출

소켓의 입력 스트림에서 `read()`를 불렀는데 와 있는 바이트가 없으면, `read()`는 바이트가 오거나 스트림이 끝나거나 실패가 드러날 때까지 돌아오지 않는다. 이렇게 호출이 일을 마칠 수 있을 때까지 돌아오지 않고 부른 스레드를 세워 두는 것을 **블로킹**이라 한다. 파일에서 읽을 때에도 `read()`는 블로킹되는 호출이지만, 파일의 바이트는 이미 디스크에 있다. 소켓의 바이트는 상대가 보내야 생긴다. 상대가 언제 보낼지, 보내기는 할지를 이쪽에서는 알 수 없다는 셋째 원리가 여기에서 드러난다.

| 호출 | 기다리는 것 | 왜 |
|:----|:----|:---|
| `server.accept()` | 맺어진 연결 | 클라이언트가 언제 연결할지 서버는 알 수 없다 |
| `in.read()` | 바이트 하나, 스트림의 끝, 실패 가운데 하나 | 상대가 언제 쓸지 알 수 없다 |
| `new Socket(lo, port)` | 연결이 맺어지거나 실패하는 것 | 상대 호스트가 답해야 연결이 맺어진다 |
| `out.write(buf)` | 운영체제가 바이트를 받아 줄 자리 | 상대가 읽지 않으면 맡아 둘 자리가 찬다 |

### 기다림에 기한을 둔다

```java
b.setSoTimeout(200);
int x = b.getInputStream().read();
// 실행하면 SocketTimeoutException
```

`a`는 아무것도 쓰지 않았다. `setSoTimeout(200)`을 부르지 않았다면 이 `read()`는 돌아오지 않는다. `setSoTimeout`은 그 소켓의 입력 스트림에서 `read`를 한 번 불렀을 때 기다리는 시간에 기한을 둔다. 단위는 밀리초다. 기한이 지나도록 읽을 것이 없으면 `read()`가 `SocketTimeoutException`을 던진다. 0을 넘기면 기한이 없다는 뜻이고, 따로 정하지 않은 소켓도 기한이 없다. 기다림에 둔 이런 기한을 타임아웃이라고도 한다. `readLine()`처럼 안에서 `read`를 여러 번 부르는 메서드는 한 줄을 다 받는 데 이 기한보다 긴 시간이 걸릴 수 있다.

읽는 기한이 지났다는 것은 그 시간 안에 읽을 바이트를 얻지 못했다는 뜻이다. 기한이 지난 것만으로 소켓이 닫히지는 않는다. 같은 소켓에서 다시 읽을 수 있다.

```java
b.setSoTimeout(200);
InputStream in = b.getInputStream();
boolean late = false;
try {
  in.read();
} catch (SocketTimeoutException e) {
  late = true;
}
// late는 true
a.getOutputStream().write(7);
int x = in.read();
// x는 7
```

기한이 지난 뒤에 다시 기다릴지, 연결을 닫을지는 프로그램이 정한다. `ServerSocket`에도 `setSoTimeout`이 있고, 그 기한은 `accept()`가 기다리는 시간에 걸린다.

### 버퍼에 둔 채로 기다리면

버퍼가 있는 스트림에 쓴 것은 버퍼에 남아 있을 수 있고, 버퍼에 남은 것은 상대에게 가지 않았다. 파일에 쓸 때에는 닫을 때 버퍼가 비워지므로 닫기만 하면 되었다. 소켓에서는 닫기 전에 상대의 답을 기다리는 일이 있다.

```java
BufferedWriter out = new BufferedWriter(
    new OutputStreamWriter(
        a.getOutputStream(),
        StandardCharsets.UTF_8));
out.write("가\n");
out.flush();
BufferedReader in = new BufferedReader(
    new InputStreamReader(
        b.getInputStream(),
        StandardCharsets.UTF_8));
String line = in.readLine();
// line은 "가"
```

이 조각에서 `out.flush()`를 빼면 `b`가 그 줄을 받는다는 약속이 없다. 줄이 `a` 쪽의 버퍼에 남아 있으면 `b`의 `readLine()`은 오지 않는 줄을 기다리고, 이 조각은 거기에서 멈춘다. 두 끝이 서로 다른 프로그램이라면 이렇게 된다. `a` 쪽 프로그램은 줄을 버퍼에 둔 채 답을 읽으려 하고, `b` 쪽 프로그램은 줄이 오기를 기다린다. 두 끝이 서로를 기다린다.

```text
┌──────── 서로 기다리는 두 끝 ─────────┐
│ a  줄을 버퍼에 쓰고 답을 기다린다    │
│ b  줄이 오기를 기다린다              │
│ 버퍼의 줄은 a가 flush()를 불러야 간다│
└──────────────────────────────────────┘
```

어느 쪽도 예외를 받지 않고, 기한을 두지 않았다면 어느 쪽도 돌아오지 않는다. 그래서 상대의 답을 기다리기 전에 `flush()`를 부른다. `flush()`가 돌아왔다는 것은 바이트를 운영체제에 넘겼다는 뜻이고, 상대가 그것을 읽었다는 뜻은 아니다. 상대가 받았는지를 알아야 하면 받았다는 답을 보내도록 약속에 넣는다.

### 연결에도 기한을 둔다

`new Socket(lo, port)`는 연결이 맺어지거나 실패할 때까지 기다린다. 상대 호스트가 아무 답도 하지 않으면 운영체제가 정한 시간만큼 기다린다. 연결하지 않은 소켓을 먼저 만들고 `connect`에 기한을 넘기면 기다리는 시간을 프로그램이 정한다.

```java
try (Socket s = new Socket()) {
  // s.isConnected()는 false
  s.connect(
      new InetSocketAddress(lo, port),
      3000);
  // s.isConnected()는 true
}
```

연결이 맺어지기를 기다리다가 기한이 지나면 `connect`가 `SocketTimeoutException`을 던진다. 상대가 그 전에 연결을 거절하면 기한까지 기다리지 않고 거절을 알리는 예외가 난다.

### 실패는 예외로 온다

네트워크를 쓰는 호출은 코드가 옳아도 실패할 수 있다. 상대 프로그램이 떠 있지 않거나, 가는 길이 끊겼거나, 이름을 풀어 줄 서버가 답하지 않을 수 있다. 이런 실패는 체크 예외인 `IOException`이나 그 하위 클래스의 예외로 온다.

| 예외 | 나는 때 | 왜 |
|:----|:----|:---|
| `UnknownHostException` | 호스트 이름을 주소로 바꾸지 못했다 | 이름은 주소로 바뀐 뒤에야 쓰인다 |
| `ConnectException` | 연결을 거는 일이 실패했다. 그 주소와 포트에서 기다리는 소켓이 없어 상대 호스트가 거절한 때가 그렇다 | 연결은 기다리는 쪽이 있어야 맺어진다 |
| `BindException` | 바인딩이 거절되었다. 그 포트를 다른 소켓이 쓰고 있는 때가 그렇다 | 이쪽 끝의 주소와 포트는 받을 소켓을 가리는 데 쓰이므로, 쓰이고 있는 것을 또 달라는 청은 거절될 수 있다 |
| `SocketTimeoutException` | 연결하거나 읽거나 `accept()`하는 호출이 정해 둔 기한을 넘겼다 | 상대가 움직일지를 알 수 없어 기한을 둔다 |
| `SocketException` | 소켓을 만들거나 쓰는 데 실패했다. 닫힌 소켓을 쓰려 한 때, 끊긴 연결에 쓰려 한 때가 그렇다 | 위의 `ConnectException`과 `BindException`이 이 클래스의 하위 클래스다 |

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
int port;
try (ServerSocket server =
         new ServerSocket(0, 0, lo)) {
  port = server.getLocalPort();
}
Socket s = new Socket(lo, port);
// 기다리는 소켓이 없어
// 연결이 거절되면 ConnectException
```

서버 소켓을 닫았으므로, 그 포트를 다른 소켓이 차지하지 않았다면 그 포트에서 기다리는 소켓이 없다. 연결을 걸었을 때 상대 호스트의 운영체제가 거절하면 `new Socket`이 `ConnectException`을 던진다.

---

## 6. 메시지의 경계: 어디에서 끊는가

### 쓴 묶음은 지켜지지 않는다

TCP 연결로 가는 것은 바이트의 흐름이다. 보내는 쪽이 `write`를 몇 번에 나누어 불렀는지는 받는 쪽에 전해지지 않는다.

```java
OutputStream out = a.getOutputStream();
out.write(new byte[] {1, 2});
out.write(new byte[] {3, 4});
InputStream in = b.getInputStream();
byte[] buf = new byte[8];
int count = in.read(buf);
// 읽은 수는 1부터 4까지 가운데 하나다
```

`read(buf)`는 바이트를 하나 이상 읽으면 배열을 다 채우지 않고도 돌아온다. 두 번에 나누어 쓴 넷이 한 번에 읽힐 수도 있고, 앞의 둘만 읽힐 수도 있고, 하나만 읽힐 수도 있다. 지켜지는 것은 차례뿐이다. 먼저 쓴 바이트가 먼저 읽힌다.

정한 수만큼 읽으려면 그만큼 올 때까지 읽는 메서드를 쓴다.

```java
OutputStream out = a.getOutputStream();
out.write(new byte[] {1, 2});
out.write(new byte[] {3, 4});
InputStream in = b.getInputStream();
byte[] four = in.readNBytes(4);
// four는 [1, 2, 3, 4]
```

`readNBytes(4)`는 바이트 넷을 다 읽거나 스트림이 끝날 때까지 기다린다. 스트림이 먼저 끝나면 그때까지 읽은 것만 담은 더 짧은 배열을 돌려준다.

{{< callout type="warning" >}}
**`read` 한 번이 메시지 하나가 아니다.** 보내는 쪽이 메시지 하나를 `write` 한 번으로 썼어도, 받는 쪽의 `read(buf)` 한 번이 그 메시지를 통째로 돌려준다는 약속이 없다. 메시지의 앞부분만 올 수도 있고 다음 메시지의 앞부분이 붙어서 올 수도 있다. 메시지가 어디에서 끝나는지를 양쪽이 약속으로 정하고, 받는 쪽은 그 약속대로 끝이 나올 때까지 읽는다.
{{< /callout >}}

어디까지가 메시지 하나인지는 바이트에 적혀 있지 않으므로 약속으로 정한다. 둘째 원리다. 한 방향으로 메시지를 하나만 보낸다면 스트림의 끝을 메시지의 끝으로 삼을 수 있고, 4절의 `shutdownOutput()`이 그 끝을 알린다. 여기에서는 연결 하나로 메시지를 여럿 주고받을 때 쓰는 방법 두 가지를 살펴본다.

| 약속 | 받는 쪽이 하는 일 | 왜 |
|:----|:----|:---|
| 정해 둔 바이트가 나오면 메시지가 끝난다 | 그 바이트가 나올 때까지 읽는다 | 내용에 그 바이트가 나오지 않는 메시지에 쓴다. 글자로 된 줄이 그렇다 |
| 메시지 앞에 길이를 적는다 | 길이를 먼저 읽고 그만큼 읽는다 | 내용에 어떤 바이트가 들어 있어도 된다 |

### 줄 끝에서 끊는다

글자로 된 메시지는 줄 하나를 메시지 하나로 삼을 수 있다. 약속은 셋이다. 글자는 UTF-8로 적는다. 메시지 하나는 한 줄이다. 줄은 `\n`으로 끝낸다. 이 약속을 클래스 하나에 담는다.

```java
class Lines {
  private final BufferedReader in;
  private final BufferedWriter out;

  Lines(Socket socket)
      throws IOException {
    in = new BufferedReader(
        new InputStreamReader(
            socket.getInputStream(),
            StandardCharsets.UTF_8));
    out = new BufferedWriter(
        new OutputStreamWriter(
            socket.getOutputStream(),
            StandardCharsets.UTF_8));
  }

  void send(String line)
      throws IOException {
    out.write(line);
    out.write('\n');
    out.flush();
  }

  String receive() throws IOException {
    return in.readLine();
  }
}
```

`send`는 줄을 쓰고 줄 끝 문자를 쓴 뒤 `flush()`를 부른다. 메시지를 보낸 쪽은 답을 기다릴 것이므로 메시지마다 버퍼를 비운다(5절). 줄 끝 문자를 `newLine()`으로 쓰지 않고 `'\n'`으로 적은 것은, `newLine()`이 쓰는 문자가 실행 환경에 따라 다르기 때문이다. 약속에 들어가는 것은 어느 환경에서 실행해도 같아야 한다. `receive`는 한 줄을 읽어 줄 끝 문자를 뺀 문자열을 돌려준다. `readLine()`은 `\n`과 `\r`, 그리고 `\r\n`에서 줄을 끊는다. 줄 끝 문자 없이 스트림이 끝나도 읽은 글자가 있으면 그 글자들을 돌려주고, 읽은 글자가 하나도 없이 스트림이 끝나면 `null`을 돌려준다.

양쪽이 같은 클래스를 쓰면 양쪽이 같은 약속을 쓰는 것이다.

```java
Lines ca = new Lines(a);
Lines cb = new Lines(b);
ca.send("안녕");
ca.send("가나");
String m1 = cb.receive();
// m1은 "안녕"
String m2 = cb.receive();
// m2는 "가나"
a.shutdownOutput();
String m3 = cb.receive();
// m3는 null
```

두 줄이 `b`에 어떻게 나뉘어 닿았든 `receive`는 줄 끝 문자를 찾아 한 줄씩 끊어 돌려준다. `Lines`는 소켓을 닫지 않는다. 소켓은 그것을 만든 쪽이 try-with-resources로 닫는다.

이 약속으로는 `\n`이나 `\r`이 들어 있는 메시지를 보내지 못한다. 메시지 안의 그 문자에서 받는 쪽이 메시지를 끊기 때문이다.

### 길이를 먼저 보낸다

내용에 어떤 바이트가 들어 있어도 되게 하려면 메시지 앞에 길이를 적는다. 약속은 이렇다. 먼저 본문의 바이트 수를 `int` 하나로 적고, 이어서 본문을 적는다.

```java
byte[] body = "안녕\n가나"
    .getBytes(StandardCharsets.UTF_8);
DataOutputStream out =
    new DataOutputStream(
        a.getOutputStream());
out.writeInt(body.length);
out.write(body);

DataInputStream in =
    new DataInputStream(
        b.getInputStream());
int len = in.readInt();
// len은 13
if (len < 0 || len > 1024) {
  throw new IOException();
}
byte[] got = new byte[len];
in.readFully(got);
String text = new String(
    got, StandardCharsets.UTF_8);
// text.equals("안녕\n가나")는 true
```

`readFully(got)`는 배열을 다 채울 때까지 읽는다. 다 채우기 전에 스트림이 끝나면 `EOFException`을 던진다. 본문에 줄 끝 문자가 들어 있어도 받는 쪽은 길이만큼 읽으므로 메시지가 끊기지 않는다. 길이는 상대가 보낸 값이다. 받는 쪽은 그 값이 0 이상이고 받기로 정해 둔 크기의 한도를 넘지 않는지 확인한 뒤에 배열을 만든다. 이 조각은 한도를 1024로 두었다. TCP가 바이트를 차례대로 빠짐없이 넘겨주어도, 그 바이트가 약속에 맞는지는 받는 프로그램이 확인한다.

---

## 7. 여러 클라이언트: 연결마다 스레드

### 한 번에 한 연결만 맡는 서버

받은 줄을 그대로 돌려주는 서버를 만든다. 연결 하나를 맡는 일을 메서드 하나에 적는다.

```java
class Echo {
  static void serve(Socket socket) {
    try (Socket s = socket) {
      Lines c = new Lines(s);
      String line = c.receive();
      while (line != null) {
        c.send(line);
        line = c.receive();
      }
    } catch (IOException e) {
      // 이 연결의 실패는
      // 이 연결을 끝내는 데서 그친다
    }
  }
}
```

`serve`는 상대가 끝을 알릴 때까지 줄을 받아 돌려준 뒤 소켓을 닫는다. 연결 하나에서 난 `IOException`은 그 연결을 끝낼 뿐이고 메서드 밖으로 나가지 않는다.

서버는 `accept()`를 되풀이해 부른다. 아래 클래스는 받은 연결을 그 자리에서 맡는다.

```java
class OneByOne implements Runnable {
  private final ServerSocket server;

  OneByOne(ServerSocket server) {
    this.server = server;
  }

  @Override
  public void run() {
    try {
      while (true) {
        Socket s = server.accept();
        Echo.serve(s);
      }
    } catch (IOException e) {
      // server가 닫히면 accept()가
      // 예외를 던져 반복이 끝난다
    }
  }
}
```

`accept()`에서 기다리는 스레드는 다른 스레드가 그 서버 소켓을 닫으면 `SocketException`을 받는다. 이 장의 예제는 서버 소켓을 닫아서 `accept()`를 되풀이하는 스레드를 끝낸다. 서버 소켓을 닫아도 이미 받은 연결은 닫히지 않는다. 그 연결을 맡은 `serve`는 클라이언트가 연결을 닫을 때 끝난다.

클라이언트 둘이 차례로 묻는 메서드를 하나 둔다.

```java
class Two {
  static String[] ask(
      InetAddress host, int port)
      throws IOException {
    try (Socket s1 =
             new Socket(host, port)) {
      Lines c1 = new Lines(s1);
      c1.send("가");
      String r1 = c1.receive();
      try (Socket s2 =
               new Socket(host, port)) {
        s2.setSoTimeout(500);
        Lines c2 = new Lines(s2);
        c2.send("나");
        String r2 = c2.receive();
        return new String[] {r1, r2};
      }
    }
  }
}
```

첫째 클라이언트가 한 줄을 보내 답을 받고, 연결을 닫지 않은 채로 있다. 그 연결이 열려 있는 동안 둘째 클라이언트가 연결해 한 줄을 보내고 답을 기다린다. 둘째 클라이언트는 기한을 두었다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (ServerSocket server =
         new ServerSocket(0, 0, lo)) {
  new Thread(new OneByOne(server))
      .start();
  String[] r = Two.ask(
      lo, server.getLocalPort());
  // 실행하면 SocketTimeoutException
}
```

둘째 클라이언트는 답을 받지 못한다. 서버의 스레드는 첫째 연결의 `serve` 안에서 다음 줄을 기다리고 있다. 첫째 클라이언트가 연결을 닫지 않았으므로 그 `receive()`는 돌아오지 않고, 그 스레드는 `accept()`로 돌아가지 못한다. 둘째 클라이언트의 연결은 맺어져 대기열에 있지만, 그 연결을 꺼내 줄을 읽을 스레드가 없다.

```text
┌───── 스레드 하나가 맡은 두 연결 ─────┐
│ 서버의 스레드                        │
│   serve(첫째 연결)                   │
│     receive()   다음 줄을 기다린다   │
│ 둘째 연결       대기열에서 기다린다  │
└──────────────────────────────────────┘
```

읽을 것이 없으면 읽는 호출이 기다릴 수 있고, 기다리는 동안 그 스레드는 다른 일을 하지 못한다는 셋째 원리에서 나오는 일이다.

### 연결마다 스레드

기다리는 호출이 세워 두는 것은 그 호출을 부른 스레드 하나다. 연결마다 스레드를 따로 주면, 한 연결에서 기다리는 동안 다른 연결의 일이 이어진다.

```java
class PerThread implements Runnable {
  private final ServerSocket server;

  PerThread(ServerSocket server) {
    this.server = server;
  }

  @Override
  public void run() {
    try {
      while (true) {
        Socket s = server.accept();
        Runnable job =
            () -> Echo.serve(s);
        new Thread(job).start();
      }
    } catch (IOException e) {
      // server가 닫히면 accept()가
      // 예외를 던져 반복이 끝난다
    }
  }
}
```

`OneByOne`과 다른 곳은 `Echo.serve(s)`를 새 스레드에 맡긴 것뿐이다. `accept()`를 부르는 스레드는 연결을 받아 새 스레드에 넘기고 곧 다음 `accept()`로 돌아간다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (ServerSocket server =
         new ServerSocket(0, 0, lo)) {
  new Thread(new PerThread(server))
      .start();
  String[] r = Two.ask(
      lo, server.getLocalPort());
  // r[0]은 "가"
  // r[1]은 "나"
}
```

첫째 연결을 맡은 스레드가 다음 줄을 기다리는 동안에도, 둘째 연결을 맡은 스레드가 둘째 클라이언트의 줄을 읽어 돌려줄 수 있다. 값 주석은 둘째 클라이언트가 읽는 기한을 넘기기 전에 답을 받았을 때의 값이다. 이 구조를 연결마다 스레드를 두는 구조라 한다. 연결을 맡는 코드는 한 연결만 생각하고 위에서 아래로 적으면 된다.

### 스레드를 얻는 곳

연결마다 스레드를 두면 스레드의 수가 연결의 수를 따라 늘어난다. `new Thread`로 만드는 스레드를 플랫폼 스레드라 한다. 플랫폼 스레드를 운영체제의 스레드에 하나씩 대응시킨 구현에서는 연결마다 운영체제의 스레드 하나와 그 스레드의 호출 스택이 든다. 그래서 플랫폼 스레드는 한정된 자원이다. 그리고 이 절의 서버에서 연결을 맡은 스레드는 상대가 다음 줄을 보낼 때까지 `read()`에서 기다리기만 한다.

`ExecutorService`는 맡은 작업을 스레드에서 실행해 주는 객체이고, 스레드 풀이 그 가운데 하나다. 이 절에서는 `ExecutorService` 객체를 실행기라 적는다. 스레드를 `new Thread`로 직접 만들지 않고 실행기에 작업을 맡기면, 스레드를 어디에서 얻을지를 서버의 코드와 따로 정할 수 있다.

```java
class Pooled implements Runnable {
  private final ServerSocket server;
  private final ExecutorService exec;

  Pooled(ServerSocket server,
      ExecutorService exec) {
    this.server = server;
    this.exec = exec;
  }

  @Override
  public void run() {
    try {
      while (true) {
        Socket s = server.accept();
        Runnable job =
            () -> Echo.serve(s);
        exec.submit(job);
      }
    } catch (IOException e) {
      // server가 닫히면 accept()가
      // 예외를 던져 반복이 끝난다
    }
  }
}
```

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
ExecutorService exec =
    Executors.newFixedThreadPool(2);
try (ServerSocket server =
         new ServerSocket(0, 0, lo)) {
  new Thread(new Pooled(server, exec))
      .start();
  String[] r = Two.ask(
      lo, server.getLocalPort());
  // r[0]은 "가"
  // r[1]은 "나"
} finally {
  exec.shutdown();
}
```

두 클라이언트가 모두 답을 받았을 때에는 두 작업이 이미 실행기에 맡겨져 있다. 그 뒤에 서버 소켓을 닫고 `shutdown()`을 부른다. 값 주석은 앞 조각과 같은 조건의 값이다.

`newFixedThreadPool(2)`가 만든 풀은 스레드를 둘까지만 둔다. 스레드의 수에 상한이 생기는 대신, 풀의 스레드가 모두 연결을 맡고 있으면 다음 연결의 작업은 스레드가 날 때까지 기다린다. 풀의 크기가 1이면 둘째 클라이언트는 `OneByOne`에서처럼 답을 받지 못한다. 기다리는 자리는 다르다. `OneByOne`에서는 서버가 둘째 연결을 꺼내지 못하고, 여기에서는 꺼낸 연결을 맡을 작업이 풀의 스레드가 나기를 기다린다.

자바에는 운영체제의 스레드에 하나씩 대응하지 않는 스레드도 있다. **가상 스레드**는 실행 차례를 운영체제가 아니라 자바 런타임이 정하는 스레드다. 가상 스레드는 적은 자원으로 만들 수 있고, 시간의 많은 부분을 입출력을 기다리며 보내는 작업에 맞는다. 자바 런타임은 적은 수의 플랫폼 스레드 위에서 가상 스레드들을 번갈아 실행하고, 한 가상 스레드가 입출력을 기다리는 동안 그 플랫폼 스레드가 다른 가상 스레드를 실행할 수 있다.

```java
ExecutorService exec = Executors
    .newVirtualThreadPerTaskExecutor();
Future<Boolean> f = exec.submit(
    () -> Thread.currentThread()
        .isVirtual());
// f.get()은 true
exec.shutdown();
```

`newVirtualThreadPerTaskExecutor()`가 돌려준 실행기는 맡은 작업마다 가상 스레드를 하나 새로 만들어 실행한다. 이 실행기를 `Pooled`에 넘기면 연결마다 가상 스레드가 하나씩 생긴다. `Echo.serve`는 그대로다. 가상 스레드는 데몬 스레드다.

| 스레드를 얻는 곳 | 스레드의 수 | 왜 |
|:----|:----|:---|
| `new Thread(job)` | 연결마다 플랫폼 스레드 하나 | 기다리는 연결마다 플랫폼 스레드가 하나씩 서 있다 |
| `newFixedThreadPool(n)` | 플랫폼 스레드 `n`개까지 | 수에 상한을 둔다. 스레드가 모두 연결을 맡고 있으면 다음 연결은 기다린다 |
| `newVirtualThreadPerTaskExecutor()` | 연결마다 가상 스레드 하나 | 기다리는 가상 스레드는 플랫폼 스레드를 붙잡아 두지 않을 수 있다 |

---

## 8. UDP: 한 덩이씩 보낸다

### 연결 없이 보낸다

**UDP**는 연결을 맺지 않고 바이트 한 덩이를 상대의 주소와 포트로 보내는 프로토콜이다. 그 한 덩이를 **데이터그램**이라 한다. UDP 소켓은 `DatagramSocket`이고, 보내거나 받을 데이터그램 하나를 `DatagramPacket`에 담는다. 이 절의 UDP 소켓은 상대를 하나로 정해 두지 않고, 보낼 때마다 바이트 배열과 함께 받는 쪽의 주소와 포트를 `DatagramPacket`에 적는다. 끝을 주소와 포트로 나타낸다는 첫째 원리는 그대로이고, 그 끝을 연결할 때 한 번 정하는 대신 데이터그램마다 적는다. UDP의 포트는 TCP의 포트와 따로 센다. 같은 번호를 TCP 소켓과 UDP 소켓이 함께 쓸 수 있다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (DatagramSocket to =
         new DatagramSocket(0, lo);
     DatagramSocket from =
         new DatagramSocket(0, lo)) {
  byte[] data = "가"
      .getBytes(StandardCharsets.UTF_8);
  from.send(new DatagramPacket(
      data, data.length,
      lo, to.getLocalPort()));

  to.setSoTimeout(1000);
  byte[] buf = new byte[16];
  DatagramPacket p = new DatagramPacket(
      buf, buf.length);
  to.receive(p);
  int n = p.getLength();
  // n은 3
  String s = new String(buf, 0, n,
      StandardCharsets.UTF_8);
  // s는 "가"
  boolean fromPort = p.getPort()
      == from.getLocalPort();
  // fromPort는 true
}
```

이 조각의 값 주석은 데이터그램이 닿았을 때의 값이다. UDP는 닿는다는 약속을 하지 않는다. 닿지 않으면 `receive`는 기한까지 기다리다가 `SocketTimeoutException`을 던진다.

| 호출 | 하는 일 | 왜 |
|:----|:----|:---|
| `new DatagramSocket(0, lo)` | 주소 `lo`의 비어 있는 포트 하나를 차지한 UDP 소켓을 만든다 | 받는 쪽도 보내는 쪽도 같은 클래스다. 연결이 없으므로 연결을 받는 클래스가 따로 없다 |
| `from.send(packet)` | 데이터그램 하나를 그 패킷에 적힌 주소와 포트로 보낸다 | 이 예제에서는 받는 곳을 패킷마다 적는다 |
| `to.receive(p)` | 데이터그램 하나가 올 때까지 기다렸다가 `p`의 배열에 담는다 | 누가 언제 보낼지 알 수 없다. 블로킹되는 호출이다 |
| `p.getLength()` | 받은 바이트의 수 | 배열이 받은 것보다 길 수 있다 |
| `p.getAddress()`, `p.getPort()` | 보낸 쪽의 주소와 포트 | 연결이 없으므로 답할 곳을 받은 패킷에서 얻는다 |

`to`는 받은 패킷에 든 주소와 포트로 답을 보낼 수 있다. `DatagramSocket` 하나는 여러 상대가 보낸 데이터그램을 받는다. 상대마다 소켓이 따로 생기지 않는다.

### 데이터그램의 경계

데이터그램은 보낸 한 덩이가 받는 한 덩이다. `send` 두 번으로 보낸 것이 `receive` 한 번에 붙어서 오지 않는다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (DatagramSocket to =
         new DatagramSocket(0, lo);
     DatagramSocket from =
         new DatagramSocket(0, lo)) {
  int port = to.getLocalPort();
  byte[] ab = {97, 98};
  byte[] cd = {99, 100};
  from.send(new DatagramPacket(
      ab, ab.length, lo, port));
  from.send(new DatagramPacket(
      cd, cd.length, lo, port));

  to.setSoTimeout(1000);
  byte[] buf = new byte[16];
  DatagramPacket p = new DatagramPacket(
      buf, buf.length);
  to.receive(p);
  // p.getLength()는 2
}
```

받은 것이 둘 가운데 어느 것이든 길이는 2다. 6절에서 TCP로 같은 일을 했을 때에는 읽은 수가 정해져 있지 않았다. UDP는 데이터그램의 경계를 지킨다. 데이터그램 하나를 메시지 하나로 삼으면 메시지를 어디에서 끊을지를 따로 정하지 않아도 된다.

받을 `DatagramPacket`에 정해 둔 길이보다 데이터그램이 길면 넘치는 부분은 버려진다. 아래 조각은 배열의 길이를 그대로 받을 길이로 정했다.

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
try (DatagramSocket to =
         new DatagramSocket(0, lo);
     DatagramSocket from =
         new DatagramSocket(0, lo)) {
  byte[] five = {1, 2, 3, 4, 5};
  from.send(new DatagramPacket(
      five, five.length,
      lo, to.getLocalPort()));

  to.setSoTimeout(1000);
  byte[] small = new byte[2];
  DatagramPacket p = new DatagramPacket(
      small, small.length);
  to.receive(p);
  // p.getLength()는 2
}
```

뒤의 바이트 셋은 다음 `receive`에서 나오지 않는다. 받는 쪽은 받을 데이터그램의 가장 큰 크기를 약속으로 알고 있어야 하고, 그만한 길이를 마련한다.

### UDP가 약속하지 않는 것

UDP는 데이터그램이 닿는다는 것도, 보낸 차례대로 닿는다는 것도, 한 번만 닿는다는 것도 약속하지 않는다. 닿지 않았다는 것을 보낸 쪽에 알려 준다는 약속도 없다. 받는 소켓이 없는 포트로 보낸 `send`가 예외를 던진다는 약속도 없다. 상대가 받았는지를 알려면 답을 보내도록 약속을 정한다. 상대가 언제 답할지, 답하기는 할지를 이쪽에서는 알 수 없으므로 답을 기다리는 `receive`에 기한을 둔다. 셋째 원리다.

| | TCP | UDP | 왜 |
|:----|:----|:----|:---|
| 연결 | 먼저 맺는다 | 없다 | 차례를 맞추고 잃은 것을 다시 보내려면 두 끝이 서로의 상태를 기억해야 한다 |
| 전달의 약속 | 받는 쪽에 바이트를 차례대로, 중간이 빠지거나 겹치지 않게 넘긴다 | 닿는 것도, 차례도, 한 번만 닿는 것도 약속하지 않는다 | TCP는 받았다는 답을 주고받고 잃은 것을 다시 보낸다. UDP는 그 일을 하지 않는다 |
| 주고받는 단위 | 경계가 없는 바이트의 흐름 | 경계가 있는 데이터그램 | TCP는 쓴 묶음을 지키지 않고, UDP는 보낸 한 덩이를 한 덩이로 준다 |
| 치르는 값 | 연결을 맺는 왕복, 받았다는 답, 다시 보내기 | 그 일들을 하지 않는다 | 약속한 만큼 주고받는 것이 늘어난다 |
| 자바 클래스 | `ServerSocket`, `Socket` | `DatagramSocket`, `DatagramPacket` | 연결이 있으면 연결을 받는 클래스가 따로 있고, 없으면 덩이를 담는 클래스가 있다 |

빠지면 안 되는 데이터에는 TCP가 맞다. 파일의 바이트가 하나라도 빠지면 파일이 달라진다. 늦게 닿은 것이 쓸모없는 데이터에는 UDP가 맞을 수 있다. 다시 보낸 것이 닿을 때에는 이미 다음 것이 필요하기 때문이다.

---

## 9. URI: 자원을 가리키는 표기

### URI의 부분

**URI**는 자원을 가리키는 식별자를 정해진 문법으로 적은 문자열이다. 어느 호스트의 어느 포트에 연결해 무엇을 달라고 할지를 문자열 하나에 적을 수 있다. URI가 모두 호스트와 포트를 가지는 것은 아니다. 이 절에서는 `http`나 `https`로 시작하는 URI를 본다.

```text
┌───────────── URI의 부분 ─────────────┐
│ https://example.com:8080/docs?k=v#top│
├──────────────────────────────────────┤
│ 스킴    https        어떤 방법으로   │
│ 호스트  example.com  어느 호스트의   │
│ 포트    8080         어느 포트에서   │
│ 경로    /docs        무엇을          │
│ 쿼리    k=v          어떤 조건으로   │
│ 조각    top          그 안의 어디를  │
└──────────────────────────────────────┘
```

`java.net.URI`는 이 문자열을 문법대로 나누어 부분마다 돌려준다.

```java
URI u = URI.create(
    "https://example.com:8080"
    + "/docs?k=v#top");
// u.getScheme()은 "https"
// u.getHost()는 "example.com"
// u.getPort()는 8080
// u.getPath()는 "/docs"
// u.getQuery()는 "k=v"
// u.getFragment()는 "top"
```

| 부분 | 뜻 | 왜 |
|:----|:----|:---|
| 스킴 | 식별자의 종류. `http`와 `https`에서는 자원에 닿을 때 쓰는 프로토콜을 가리킨다 | 같은 호스트에도 프로토콜에 따라 닿는 방법이 다르다 |
| 호스트 | 호스트 이름이나 IP 주소 | 연결할 끝의 주소가 여기에서 나온다 |
| 포트 | 연결할 포트 | 호스트와 함께 연결할 끝을 정한다 |
| 경로, 쿼리 | 그 서버에서 달라고 할 자원과 조건 | 연결한 뒤에 서버에 보내는 내용이다 |
| 조각 | 자원 안의 한 부분 | 자원을 받은 쪽에서 쓴다. 서버에 보내는 요청에는 넣지 않는다 |

이 URI에도 통신의 한쪽 끝을 나타내는 호스트와 포트가 들어 있다. 첫째 원리다. 호스트가 이름이면 연결하기 전에 주소로 바뀐다.

포트는 적지 않을 수 있다.

```java
URI plain =
    URI.create("https://example.com/");
// plain.getPort()는 -1
```

`URI`는 적힌 것을 나누어 돌려줄 뿐이어서, 포트가 적혀 있지 않으면 `getPort()`가 -1을 돌려준다. 포트를 적지 않았을 때 어느 포트로 연결할지는 스킴이 가리키는 프로토콜이 정한다. `http`는 80이고 `https`는 443이다. `URI` 객체를 만드는 일은 문자열을 나누는 일이고 네트워크를 쓰지 않는다.

### 쓸 수 없는 문자

URI의 문법은 각 부분에 쓸 수 있는 문자를 정해 두었다. 빈칸은 쓸 수 없는 문자다.

```java
URI bad = URI.create(
    "http://example.com/a b");
// 실행하면 IllegalArgumentException
```

경로나 쿼리에 빈칸처럼 그대로 쓸 수 없는 문자를 넣으려면, 그 문자를 바이트로 바꾼 뒤 바이트마다 `%`와 16진수 두 자리로 적는다. 경로와 쿼리를 따로 받는 `URI`의 생성자는 경로에 든 빈칸을 이렇게 바꾸어 `%20`으로 적는다.

```java
URI made = new URI(
    "http", "example.com",
    "/a b", "q=가", null);
// made.getRawPath()는 "/a%20b"
// made.getPath()는 "/a b"
String ascii = made.toASCIIString();
// ascii.contains("가")는 false
URI back = URI.create(ascii);
// back.getQuery()는 "q=가"
```

빈칸은 바이트 하나이고 그 값은 16진수로 20이다. `getRawPath()`는 URI에 적힌 그대로를 돌려주고 `getPath()`는 `%`로 적은 것을 문자로 되돌려 돌려준다. 자바의 `URI` 객체에는 `가` 같은 글자가 그대로 들어 있을 수 있다. `toASCIIString()`은 그런 글자를 UTF-8 바이트로 바꾸고 바이트마다 `%`와 16진수 두 자리로 적은 문자열을 돌려준다. `가`는 UTF-8로 바이트 셋이고 16진수로 EA, B0, 80이어서 `%EA%B0%80`으로 적힌다. 그 문자열로 다시 만든 `URI`의 `getQuery()`는 `%`로 적힌 바이트를 UTF-8로 읽어 `가`로 되돌린다. 글자를 어느 문자셋의 바이트로 바꾸는지가 여기에서도 약속에 들어간다. 둘째 원리다.

### URI와 URL

**URL**은 자원이 있는 위치를 적어서 자원을 가리키는 URI다. 어느 호스트의 어느 경로에 있는지를 적은 `http://example.com/docs`가 URL이다. 자바에는 `URI` 클래스와 `URL` 클래스가 따로 있다.

| 클래스 | 하는 일 | 왜 |
|:----|:----|:---|
| `URI` | 문자열을 문법대로 나누고, 나눈 부분끼리 견준다 | 네트워크를 쓰지 않으므로 견주거나 컬렉션에 담는 데 쓴다 |
| `URL` | 그 위치의 자원에 닿는 연결을 열 수 있다 | `equals`가 두 호스트 이름을 주소로 바꾸어 견줄 수 있다. 블로킹되는 호출이고 결과가 이름 풀이에 달려 있다 |

`URI` 객체가 나타내는 위치를 `URL`로 나타낼 수 있으면 `toURL()`로 `URL` 객체를 얻는다.

---

## 10. HTTP: 소켓 위의 약속

### 요청과 응답

**HTTP**는 클라이언트가 요청을 보내고 서버가 응답을 돌려주는 프로토콜이다. 이 절에서 다루는 HTTP/1.1은 TCP 연결 위에서 요청과 응답의 첫 줄과 헤더를 글자로 된 줄로 적는다. 빈 줄이 헤더의 끝을 알리고, 본문이 있으면 그 뒤에 본문의 바이트가 온다. 클라이언트가 보내는 요청은 이런 모양이다.

```text
GET /hi HTTP/1.1
Host: 127.0.0.1:9000
(빈 줄)
```

첫 줄에는 메서드와 달라고 할 자원과 프로토콜의 버전을 적는다. `GET`은 자원을 달라는 메서드다. 다음 줄부터는 요청에 딸린 정보를 `이름: 값` 모양으로 한 줄에 하나씩 적는다. 이 정보를 헤더라 한다. `Host` 헤더는 클라이언트가 어느 호스트와 포트의 자원을 달라고 하는지를 서버에 알린다. 한 주소에서 여러 호스트 이름의 요청을 받는 서버가 있기 때문이다. 빈 줄이 헤더의 끝을 알린다. URI의 조각은 요청에 넣지 않는다. 서버가 돌려주는 응답은 이런 모양이다.

```text
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 6
Connection: close
(빈 줄)
안녕
```

첫 줄에는 버전과 **상태 코드**가 있고, 그 뒤에 `OK`처럼 상태 코드를 풀어 적은 말이 올 수 있다. 상태 코드는 요청이 어떻게 처리되었는지를 알리는 세 자리 수다. 200은 요청이 성공했다는 뜻이고 404는 그 자원을 찾지 못했다는 뜻이다. 헤더와 빈 줄이 이어지고, 그 뒤에 본문이 온다.

이 응답의 모양은 6절에서 본 두 가지 약속으로 되어 있다. 본문의 길이를 알리는 방법은 HTTP에 더 있고, 이 응답은 `Content-Length`를 쓴다.

| 약속 | 정하는 것 | 왜 |
|:----|:----|:---|
| 줄은 `\r\n`으로 끝난다 | 첫 줄과 헤더 한 줄의 끝 | 정해 둔 바이트에서 끊는 약속이다. 첫 줄과 헤더는 줄 끝 문자가 들어가지 않는 글자다 |
| 빈 줄 | 헤더의 끝 | 헤더가 몇 줄인지 받는 쪽이 미리 알 수 없다 |
| `Content-Length` | 이 응답의 본문의 바이트 수 | 길이를 먼저 보내는 약속이다. 본문에는 어떤 바이트가 들어 있어도 된다 |
| `Content-Type`의 `charset` | 본문의 글자를 적은 문자셋 | 바이트만 보아서는 문자셋을 알 수 없다 |

### 응답을 손으로 적는 서버

HTTP가 소켓으로 오가는 바이트에 대한 약속이라는 것은, 그 바이트를 손으로 적어 보면 드러난다. 아래 메서드는 연결 하나를 받아 요청을 읽고 응답을 적는다.

```java
class Hello {
  static String answer(
      ServerSocket server)
      throws IOException {
    Charset ascii =
        StandardCharsets.US_ASCII;
    try (Socket s = server.accept()) {
      BufferedReader in =
          new BufferedReader(
              new InputStreamReader(
                  s.getInputStream(),
                  ascii));
      String first = in.readLine();
      String line = first;
      while (line != null
          && !line.isEmpty()) {
        line = in.readLine();
      }
      if (line == null) {
        throw new EOFException();
      }

      byte[] body = "안녕".getBytes(
          StandardCharsets.UTF_8);
      String head =
          "HTTP/1.1 200 OK\r\n"
          + "Content-Type: text/plain;"
          + " charset=utf-8\r\n"
          + "Content-Length: "
          + body.length + "\r\n"
          + "Connection: close\r\n"
          + "\r\n";
      OutputStream out =
          s.getOutputStream();
      out.write(head.getBytes(ascii));
      out.write(body);
      return first;
    }
  }
}
```

`answer`는 요청의 첫 줄을 읽어 두고, 빈 줄이 나올 때까지 헤더를 읽어 넘긴다. 빈 줄이 나오기 전에 스트림이 끝나면 요청이 다 오지 않은 것이므로 `EOFException`을 던진다. 그 뒤에 응답의 첫 줄과 헤더와 빈 줄을 적고, 본문의 바이트를 적는다. `Content-Length`에 적는 수는 글자의 수가 아니라 바이트의 수다. `안녕`은 글자 둘이고 UTF-8로 6바이트다. `Connection: close`는 응답을 보낸 뒤에 서버가 연결을 닫는다고 알리는 헤더이고, `answer`는 try-with-resources로 소켓을 닫는다. 돌려주는 값은 요청의 첫 줄이다.

이 서버는 HTTP가 정한 것 가운데 이 예제에 필요한 것만 한다. 어떤 요청에도 같은 응답을 적고, 본문이 있는 요청은 다루지 않는다.

### HttpClient

요청을 적고 응답을 읽는 일을 클라이언트 쪽에서도 소켓으로 직접 할 수 있다. 표준 라이브러리의 `HttpClient`가 그 일을 대신한다.

| 클래스 | 나타내는 것 | 왜 |
|:----|:----|:---|
| `HttpClient` | 요청을 보내는 쪽. 연결을 맺고 요청을 적고 응답을 읽는다 | 소켓과 스트림으로 하던 일을 맡는다 |
| `HttpRequest` | 요청 하나. URI와 메서드와 헤더가 들어 있다 | 메서드를 정하지 않으면 `GET`이다 |
| `HttpResponse<T>` | 응답 하나. 상태 코드와 헤더와 본문이 들어 있다 | `T`는 본문을 담은 타입이다 |
| `HttpResponse.BodyHandlers.ofString()` | 본문을 문자열로 읽으라는 지시 | `Content-Type` 헤더에 적힌 문자셋으로 읽는다. 문자셋이 적혀 있지 않거나 그 문자셋을 지원하지 않으면 UTF-8로 읽는다 |

```java
InetAddress lo =
    InetAddress.getLoopbackAddress();
ExecutorService pool =
    Executors.newFixedThreadPool(1);
try (ServerSocket server =
         new ServerSocket(0, 0, lo);
     HttpClient client =
         HttpClient.newBuilder()
             .proxy(HttpClient
                 .Builder.NO_PROXY)
             .version(HttpClient
                 .Version.HTTP_1_1)
             .build()) {
  Future<String> first = pool.submit(
      () -> Hello.answer(server));
  URI uri = new URI(
      "http", null,
      lo.getHostAddress(),
      server.getLocalPort(),
      "/hi", null, null);
  HttpRequest request = HttpRequest
      .newBuilder(uri).build();
  HttpResponse<String> response =
      client.send(request,
          HttpResponse.BodyHandlers
              .ofString());
  // response.statusCode()는 200
  // response.body()는 "안녕"
  // first.get()은 "GET /hi HTTP/1.1"
} finally {
  pool.shutdown();
}
```

`HttpClient`는 요청을 대신 전해 주는 중간 서버인 프록시를 거칠 수도 있고, HTTP의 다른 버전으로 주고받을 수도 있다. 이 조각은 `proxy`와 `version`으로, 서버에 직접 연결해 HTTP/1.1로 주고받도록 정했다. `new URI`의 일곱 인자는 차례대로 스킴, 사용자 정보, 호스트, 포트, 경로, 쿼리, 조각이고, 쓰지 않는 자리에는 `null`을 넘겼다. 호스트가 IPv6 주소이면 이 생성자가 대괄호로 감싸 적는다.

`client.send`는 응답을 기다리는 블로킹 호출이다. 이 조각에서는 `ofString()`을 썼으므로 응답의 본문을 다 받아 문자열로 만든 뒤에 돌아온다. `first.get()`은 서버 쪽 스레드에서 실행한 `Hello.answer`가 돌려준 값, 곧 `HttpClient`가 보낸 요청의 첫 줄이다. `HttpClient`가 보낸 것도 소켓으로 간 글자 줄이었다.

상태 코드가 실패를 뜻해도 `send`는 예외를 던지지 않는다. 응답을 받는 일은 성공했기 때문이다. `send`가 던지는 `IOException`은 연결하거나 주고받는 일이 실패했다는 뜻이다. 요청이 뜻대로 처리되었는지는 `statusCode()`를 보아야 안다.

### 요청 하나를 따라간다

위 조각에서 일어나는 일을 차례대로 따라간다.

```text
┌────── 요청 하나가 오가는 차례 ───────┐
│ 클라이언트                서버       │
│         ◀── 연결을 맺는다 ──▶        │
│ GET /hi HTTP/1.1  ▶▶▶                │
│ 헤더, 빈 줄       ▶▶▶                │
│              ◀◀◀  HTTP/1.1 200 OK    │
│              ◀◀◀  헤더, 빈 줄        │
│              ◀◀◀  본문 6바이트       │
└──────────────────────────────────────┘
```

| 차례 | 일어나는 일 | 왜 |
|:----|:----|:---|
| 1 | `new ServerSocket(0, 0, lo)`가 주소와 포트를 차지한다 | 서버 쪽 끝을 주소와 포트로 나타낸다. 첫째 원리 |
| 2 | `Hello.answer`를 풀에 맡긴다. 이 작업은 `accept()`로 연결 하나를 받는다 | 받을 연결이 없으면 `accept()`는 기다린다. 셋째 원리 |
| 3 | `client.send`가 URI의 호스트와 포트로 TCP 연결을 맺는다 | 연결할 끝이 URI에 적혀 있다. 첫째 원리 |
| 4 | 클라이언트가 요청의 첫 줄과 헤더와 빈 줄을 바이트로 보낸다 | 소켓으로 가는 것은 바이트다. 둘째 원리 |
| 5 | 서버가 빈 줄이 나올 때까지 줄을 읽는다 | 줄 끝과 빈 줄이 요청의 첫 줄과 헤더를 끊는 약속이다. 이 요청에는 본문이 없다. 둘째 원리 |
| 6 | 서버가 첫 줄과 헤더와 빈 줄, 본문 6바이트를 적고 연결을 닫는다 | 본문의 길이와 문자셋을 헤더에 적어 보낸다. 둘째 원리 |
| 7 | 클라이언트가 `Content-Length`만큼 본문을 읽어 UTF-8로 문자열을 만든다 | 적은 약속대로 읽어야 `안녕`이 된다. 둘째 원리 |
| 8 | `client.send`가 `HttpResponse`를 돌려준다 | 본문까지 다 받은 뒤에, 기다리던 호출이 돌아온다. 셋째 원리 |

서버가 연결을 열어 둔 채 응답을 보내지 않으면 `send`는 계속 기다릴 수 있다. `HttpRequest`를 만들 때 `timeout`으로 기한을 정해 두면, 응답을 기다리다가 기한이 지났을 때 `send`가 `HttpTimeoutException`을 던진다. 이 기한이 응답의 본문을 끝까지 받는 시간까지 재는 것은 아니다. `HttpTimeoutException`도 `IOException`의 하위 클래스다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| IP 주소 | 네트워크에서 호스트를 찾는 번호. `InetAddress`가 나타낸다 | IPv4는 4바이트, IPv6는 16바이트다 |
| 호스트 이름 | 주소가 아니다. 연결하기 전에 주소로 바뀐다 | 이름 풀이는 기다릴 수 있고 `UnknownHostException`으로 실패할 수 있다 |
| 포트 | 한 호스트에 닿은 바이트를 받을 곳을 가리는 16비트 번호 | 한 호스트에서 여러 프로그램이 네트워크를 쓴다 |
| 통신의 한쪽 끝 | 주소와 포트. `InetSocketAddress` | 주소는 호스트까지만 가리킨다 |
| `ServerSocket` | 포트를 차지하고 연결을 받는다 | 바이트를 나르지 않는다. 바이트는 `accept()`가 돌려준 소켓으로 오간다 |
| `accept()` | 맺어진 연결의 서버 쪽 끝인 `Socket`을 돌려준다 | 연결마다 소켓이 따로 있고 서버 소켓의 포트를 함께 쓴다 |
| TCP 연결 하나 | 양 끝의 주소와 포트, 네 값으로 구별된다 | 서버 쪽 끝이 같아도 클라이언트 쪽 끝이 다르면 다른 연결이다 |
| TCP 소켓의 스트림 | 입력 스트림 하나와 출력 스트림 하나 | 이쪽의 출력이 상대의 입력이다. 두 방향은 따로다 |
| 문자셋 | 코드에 정해 적는다 | 상대의 기본 문자셋은 이쪽과 다를 수 있다 |
| `shutdownOutput()` | 한 방향만 끝낸다. 상대의 `read()`가 -1을 받는다 | 보낼 것이 끝났음을 알리고 답은 받는다 |
| 소켓의 스트림 닫기 | 소켓이 닫힌다 | 스트림과 소켓은 따로 닫히지 않는다 |
| 블로킹 | 받을 연결이나 읽을 바이트가 없으면 `accept()`와 `read()`는 기다릴 수 있다 | 상대가 언제 보낼지 이쪽에서 알 수 없다 |
| `setSoTimeout` | 소켓의 종류에 따라 `read`, `accept`, `receive` 한 번이 기다리는 시간에 기한을 둔다. 넘으면 `SocketTimeoutException` | 기한이 지난 것만으로 소켓이 닫히지는 않는다 |
| `flush()` | 답을 기다리기 전에 부른다 | 버퍼에 남은 것은 상대에게 가지 않았다 |
| 네트워크의 실패 | `IOException`이나 그 하위 클래스의 예외로 온다 | 코드가 옳아도 상대와 네트워크의 사정으로 실패할 수 있다 |
| 메시지의 경계 | TCP에는 없다. 줄 끝이나 길이로 약속한다 | `read` 한 번이 메시지 하나가 아니다 |
| 연결마다 스레드 | 연결 하나를 스레드 하나가 맡는다 | 기다리는 호출은 그 스레드만 세워 둔다 |
| 가상 스레드 | 자바 런타임이 실행 차례를 정하는 스레드 | 기다리는 시간이 긴 작업에 맞는다 |
| UDP | 연결 없이 데이터그램을 하나씩 보낸다 | 경계는 지켜지고, 닿는다는 약속과 차례의 약속은 없다 |
| URI | `http`로 시작하는 URI는 스킴, 호스트, 포트, 경로, 쿼리, 조각으로 나뉜다 | `URI`는 문자열을 나눌 뿐 네트워크를 쓰지 않는다 |
| HTTP | 요청과 응답을 주고받는 약속. 줄과 빈 줄로 헤더를 끊고, 이 장의 예제는 `Content-Length`로 본문의 길이를 알린다 | 소켓으로 오가는 것은 바이트다 |
| `HttpClient` | 요청을 적고 응답을 읽는 일을 맡는다 | 실패한 상태 코드는 예외가 아니다 |

{{< callout type="info" >}}
**용어 정리**
- **호스트**: 네트워크에 붙어 다른 호스트와 바이트를 주고받는 기계
- **IP 주소**: 네트워크에서 호스트를 찾는 번호. IPv4는 4바이트, IPv6는 16바이트
- **루프백 주소**: 호스트가 자기 자신을 가리키는 주소
- **호스트 이름**: 사람이 주소 대신 쓰는 이름. 주소로 바꾼 뒤에 쓴다
- **이름 풀이**: 호스트 이름을 IP 주소로 바꾸는 일
- **DNS**: 이름과 주소의 짝을 여러 서버가 나누어 맡아 알려 주는 체계
- **서브넷 마스크**: IPv4 주소에서 네트워크 부분의 비트를 1로 적은 32비트 값
- **포트**: 한 호스트에 닿은 바이트를 받을 곳을 가리는 16비트 번호
- **소켓**: 프로그램이 네트워크로 바이트를 주고받으려고 운영체제에서 얻는 것
- **바인딩**: 소켓에 이쪽 끝의 주소와 포트를 정해 주는 일
- **프로토콜**: 통신하는 양쪽이 무엇을 어떤 모양과 차례로 주고받을지 정한 약속
- **TCP**: 연결을 맺고, 그 연결로 바이트를 보낸 차례대로 빠짐없이 받는 쪽에 넘기는 프로토콜
- **서버 / 클라이언트**: 포트를 정해 두고 연결을 기다리는 프로그램 / 그 주소와 포트로 연결을 거는 프로그램
- **블로킹**: 호출이 일을 마칠 수 있을 때까지 돌아오지 않고 부른 스레드를 세워 두는 것
- **기한(타임아웃)**: 기다리는 호출에 둔 시간의 한도. 소켓의 호출에서 넘으면 `SocketTimeoutException`이, `HttpClient`의 요청에서 넘으면 `HttpTimeoutException`이 난다
- **메시지의 경계**: 메시지 하나가 끝나는 자리. TCP에서는 약속으로 정한다
- **연결마다 스레드**: 받은 연결 하나를 스레드 하나에 맡기는 서버의 구조
- **플랫폼 스레드 / 가상 스레드**: `new Thread`로 만드는 스레드. 운영체제의 스레드에 하나씩 대응시켜 구현할 수 있다 / 자바 런타임이 실행 차례를 정하는 스레드
- **UDP**: 연결 없이 데이터그램을 상대의 주소와 포트로 보내는 프로토콜
- **데이터그램**: UDP로 보내는 바이트 한 덩이. 경계가 지켜진다
- **URI / URL**: 자원을 가리키는 식별자를 정해진 문법으로 적은 문자열 / 그 가운데 자원이 있는 위치를 적은 것
- **HTTP**: 클라이언트가 요청을 보내고 서버가 응답을 돌려주는 프로토콜
- **헤더**: HTTP의 요청이나 응답에 딸린 정보를 `이름: 값` 모양으로 적은 줄
- **상태 코드**: 요청이 어떻게 처리되었는지를 알리는 응답의 세 자리 수
{{< /callout >}}
