---
title: "Chapter 16. 네트워킹 (Networking)"
date: 2026-02-15
weight: 16
---

네트워크 프로그래밍은 다른 기계에 있는 프로그램과 바이트를 주고받는 일이다. 자바에서 그 통로인 TCP 소켓은 입출력 스트림에 **상대방이 붙은 것**이라, 스트림을 닫아야 하고 `read()`가 블로킹이며 바이트와 문자 사이에 인코딩이 있고 쓰기 버퍼는 비워야 내보내진다는 입출력의 규칙이 그대로 적용된다. 다만 파일과 달리 상대가 언제 보낼지, 보내기는 할지 모르므로 규칙을 어긴 대가가 더 크다. 규칙은 세 원리에서 나온다. 첫째, **이름, 주소, 포트, 자원은 다른 층이다.** DNS가 이름을 주소로 바꾸고, 주소가 호스트를, 포트가 그 안의 통신 끝점을, URL의 나머지가 자원을 가리킨다. 둘째, **소켓은 스트림에 상대가 붙은 것이다.** 셋째, **TCP와 UDP의 차이는 연결, 순서, 신뢰의 유무이고, 자바의 API가 그 차이를 그대로 드러낸다.**

---

## 1. 이름, 주소, 포트, 자원

### 1.1 네 개의 층

```text
이름  www.example.com  DNS가 번역
주소  192.0.2.10       호스트를 찾는다
포트  443              끝점을 고른다
자원  /path/page       URL의 나머지
```

네트워크 프로그램은 대개 클라이언트와 서버로 나뉜다. 서버는 서비스를 제공하는 쪽, 클라이언트는 요청해서 쓰는 쪽이라는 역할의 구분이고, 전용 서버 없이 참여자 각자가 두 역할을 함께 맡는 구조는 P2P(peer-to-peer)라 한다. 클라이언트가 요청을 보내려면 서버가 어느 호스트인지(주소), 그 호스트의 어느 통신 끝점인지(포트), 그 서버에게서 무엇을 원하는지(자원)를 적어야 하고, 사람은 주소 대신 이름을 쓰므로 이름을 주소로 바꾸는 층(DNS)이 하나 더 있다. 위 그림의 이름과 주소는 문서에 쓰라고 떼어 둔 예시용 값이다. 자바의 `java.net`에서는 `InetAddress`가 IP 주소를(이름을 풀어 얻기도 한다), `InetSocketAddress`가 주소와 포트의 쌍을, `URI`와 `URL`이 자원의 위치를 나타내고, 포트 자체는 `int` 하나다. 첫째 원리다.

### 1.2 IP 주소와 InetAddress

```java
InetAddress lo =
    InetAddress.getByName("localhost");
// 보통 127.0.0.1. Inet4Address
lo.isLoopbackAddress();   // true
InetAddress.getByName("::1");
// 0:0:0:0:0:0:0:1. Inet6Address
InetAddress.getLocalHost();
// 이 호스트의 이름과 IP

InetAddress[] all = InetAddress
    .getAllByName("www.google.com");
// 여러 개일 수 있다
InetAddress.getByName("none.invalid");
// UnknownHostException. 메시지는
// 운영체제마다 다르다
```

IP 주소는 네트워크에서 호스트의 통신 지점(네트워크 인터페이스)을 가리키는 번호다. IPv4는 4바이트(32비트)를 `192.168.10.100`처럼 한 바이트씩 0~255의 십진수로 적고, 주소가 모자라 나온 IPv6는 16바이트를 `::1`처럼 16진수로 적는다. `127.0.0.1`과 `::1`은 자기 자신을 가리키는 루프백 주소다. IPv4에서는 `127.`로 시작하는 주소 전체가 루프백이다.

```java
// 192.168.10.100과 /24 마스크
int addr = 0xC0A80A64;
int mask = 0xFFFFFF00; // 255.255.255.0
int net  = addr & mask;  // 192.168.10.0
int host = addr & ~mask; // 100
```

IPv4 주소는 앞쪽의 네트워크 주소와 뒤쪽의 호스트 주소로 나뉘고, 어디까지가 네트워크인지는 서브넷 마스크가 정한다. 마스크는 네트워크 부분이 1, 호스트 부분이 0인 비트열이라 주소와 비트 단위 `&`를 하면 네트워크 주소만 남는다. 두 주소에 같은 마스크를 적용한 결과가 같으면 그 마스크를 기준으로 같은 네트워크다. 위의 `/24` 마스크는 앞 24비트가 네트워크이므로 호스트에는 8비트, 256개의 번호가 남고, 호스트 부분이 모두 0인 주소(네트워크 자신)와 모두 1인 주소(브로드캐스트)를 빼면 254대를 둘 수 있다. 네트워크 부분이 길수록 한 네트워크에 둘 수 있는 호스트는 줄어든다.

```java
InetAddress ip = InetAddress
    .getByName("192.168.10.100");
// IP 문자열이면 조회 없이 만든다
ip.getHostAddress();
// "192.168.10.100"
ip.getAddress();
// {-64, -88, 10, 100}. byte는 부호가
// 있어 192가 -64로 보인다
ip.getHostName();
// 역방향 조회. 못 찾으면 IP 문자열
```

`InetAddress`가 IP 주소 하나를 나타내고, IPv4면 `Inet4Address`, IPv6면 `Inet6Address`다. `getByName()`에 이름을 주면 이 한 줄이 **네트워크를 탈 수 있다.** JVM은 조회 결과를 잠시 캐시해 두고(성공은 `networkaddress.cache.ttl`, 실패는 `networkaddress.cache.negative.ttl` 보안 속성이 기간을 정한다), 캐시에 없으면 기본 설정에서는 운영체제의 이름 해석기에 맡긴다. 해석기는 설정에 따라 hosts 파일이나 자기 캐시에서 답을 찾고, 없으면 DNS 서버에 묻고 응답을 기다린다. 풀지 못하면 `UnknownHostException`이다. 반대로 IP 문자열을 주거나 `getByAddress(byte[])`로 만들면 조회 없이 객체만 생긴다. 그렇게 만든 주소에 `getHostName()`을 부르면 이번에는 주소에서 이름을 찾는 역방향 조회가 일어나므로, IP만 필요하면 `getHostAddress()`를 쓴다. `getLocalHost()`는 이 호스트의 이름을 풀어 얻은 주소라 외부에서 보이는 주소라는 보장은 없다. `www.google.com`처럼 큰 서비스는 주소가 여럿이고, `getAllByName()`은 해석기가 돌려준 주소들을 배열로 준다.

### 1.3 포트: 주소 안의 끝점

| 범위 | 이름 | 예 | 왜 |
|:-----|:-----|:---|:---|
| 0 ~ 1023 | 잘 알려진 포트 | HTTP 80, HTTPS 443, SSH 22, DNS 53 | 누구나 아는 번호여야 클라이언트가 따로 묻지 않고 찾아온다 |
| 1024 ~ 49151 | 등록된 포트 | MySQL 3306, PostgreSQL 5432, Redis 6379 | 널리 쓰이는 서비스가 서로 겹치지 않게 IANA에 등록해 둔 번호 |
| 49152 ~ 65535 | 동적 포트 | 클라이언트가 임시로 받는 번호 | 클라이언트는 찾아올 상대가 없어 아무 번호나 되고, 연결이 끝나면 돌려준다 |

한 호스트에서 여러 프로그램이 동시에 네트워크를 쓰므로 주소만으로는 부족하다. 포트는 한 호스트 안에서 통신 끝점(소켓)을 구분하는 16비트 번호이고 0~65535다. 서버는 정해진 포트에서 기다리고(그래야 클라이언트가 찾아온다), 로컬 포트를 지정하지 않은 클라이언트에게는 연결할 때 운영체제가 임시 포트를 하나 골라 준다. 0번은 예약된 번호라 서비스에 쓰지 않고, 자바에서 포트 0으로 바인딩하면 빈 포트를 골라 달라는 뜻이 된다(2.2절). 표의 구분은 IANA의 것이고, 실제로 임시 포트를 고르는 범위는 운영체제가 정한다. Windows는 표의 동적 범위를 쓰지만 리눅스의 기본값은 32768~60999다. 낮은 번호에 서버를 띄우는 권한도 운영체제의 정책이다. 리눅스는 기본으로 1024 미만의 포트에 관리자 권한을 요구하는데, 일반 프로그램이 잘 알려진 서비스의 자리를 먼저 차지하지 못하게 하려는 것이다. Windows에는 이런 제한이 없다. 직접 만든 서버는 보통 1024 이상에서 쓰이지 않는 번호를 고른다. TCP와 UDP는 별개의 번호 공간이라 같은 번호에 TCP 서버와 UDP 서버가 함께 있을 수 있다.

### 1.4 URL과 URI

```text
https://example.com:8080/api?t=json#r
 스킴   https        어떤 프로토콜로
 호스트 example.com  어느 기계에서
 포트   8080         어느 끝점에게
 경로   /api         무엇을
 쿼리   t=json       어떤 조건으로
 조각   r            그 안의 어디
```

```java
String s = "https://example.com:8080"
         + "/api?t=json#r";
URI uri = URI.create(s);
uri.getScheme();    // https
uri.getHost();      // example.com
uri.getPort();      // 8080. 없으면 -1
uri.getPath();      // /api
uri.getQuery();     // t=json
uri.getFragment();  // r

URI.create("https://example.com/")
   .toURL().getDefaultPort();   // 443
new URI("http", "example.com", "/a b",
        "q=한글", null).toASCIIString();
// http://example.com/a%20b
//   ?q=%ED%95%9C%EA%B8%80
URI.create("http://example.com/a b");
// IllegalArgumentException:
//   Illegal character in path
```

URL은 자원의 위치를 한 줄로 적는 표기이고, 위 여섯 조각으로 나뉜다. 포트를 생략하면 스킴의 기본 포트(`http`는 80, `https`는 443)로 연결하는데, `getPort()`는 적힌 값만 돌려주므로 -1이고 기본값은 `getDefaultPort()`가 알려 준다. URI는 자원을 가리키는 식별자 전반을 말하고, URL은 그중 위치로 가리키는 것이다. 자바에는 `URL`과 `URI` 두 클래스가 있는데, 새 코드는 **`URI`로 만들고 필요할 때만 `toURL()`로 바꾼다.** `URL`의 생성자는 Java 20부터 deprecated(사용 자제 권고)다. 이유가 둘 있다.

첫째, `URL`의 생성자는 문자열을 느슨하게 검사한다. `new URL("http://example.com/a b")`는 공백이 든 채로 만들어지지만, `URI.create()`는 문법에 맞지 않는 문자를 거부한다. 경로나 쿼리를 따로 갖고 있다면 여러 인자를 받는 `URI` 생성자가 조각마다 허용되지 않는 문자를 `%20`처럼 바꿔 넣고, 한글 같은 비ASCII 문자는 `toASCIIString()`이 UTF-8 바이트로 바꿔 적는다. 둘째, `URL.equals()`는 프로토콜, 포트, 경로 등과 함께 호스트를 비교하는데, 기본 구현은 호스트 이름을 **풀어 나온 IP가 같은지** 본다(풀 수 없으면 이름끼리 비교한다). `hashCode()`도 처음 계산할 때 호스트를 푼다. `localhost`가 `127.0.0.1`로 풀리는 환경이면 `new URL("http://localhost/")`와 `new URL("http://127.0.0.1/")`는 `equals()`로 `true`이고, 같은 비교를 `URI`로 하면 `false`다. 값 비교로 끝나야 할 `equals()`가 블로킹되는 이름 조회를 하고, 그 결과가 DNS 응답에 따라 달라지며, IP 하나에 여러 사이트를 두는 가상 호스팅에서는 다른 사이트를 같다고 판단한다. 그래서 `URL`은 `HashMap`의 키나 `HashSet`의 원소로 쓰지 않는다. `URL`이 남아 있는 것은 `openConnection()`처럼 그것을 받는 API 때문이다(5절).

---

## 2. 소켓: 스트림에 상대가 붙은 것

### 2.1 TCP와 UDP

| | TCP | UDP | 왜 |
|:--|:----|:----|:---|
| 연결 | 먼저 맺는다 | 없다 | 순서와 재전송을 추적하려면 양쪽에 상태가 있어야 한다 |
| 순서와 신뢰 | 보장. 잃으면 다시 보낸다 | 없다. 잃거나 뒤바뀌거나 중복될 수 있다 | 확인 응답과 재전송이 그 보장의 값이다 |
| 단위 | 경계 없는 바이트 스트림 | 경계 있는 데이터그램 | TCP는 바이트를 제 사정에 맞게 쪼개고 합쳐 보내고, UDP는 보낸 덩어리 하나가 그대로 한 단위다 |
| 비용 | 연결 수립과 확인 응답 | 거의 없다 | 약속한 만큼 왕복이 늘어난다 |
| 자바 클래스 | `Socket`, `ServerSocket` | `DatagramSocket`, `DatagramPacket` | 연결이 있으면 받는 클래스가 따로 필요하고, 없으면 봉투만 있으면 된다 |
| 쓰임 | 웹(HTTP/1.1, HTTP/2), 메일, 파일 전송, DB | DNS 조회, 실시간 음성과 영상, 게임, QUIC | 빠지면 안 되는 데이터 / 늦은 조각은 버려도 되는 데이터 |

전송 계층에는 두 프로토콜이 있고 둘 다 필요하다. TCP는 데이터가 보낸 순서대로 빠짐없이 전달된다고 약속하는 대신, 연결을 맺고 받았다는 응답을 주고받고 잃은 것을 다시 보내는 비용을 치른다. 연결이 끊기면 그 약속도 끝나는데, 상대가 응답 없이 사라지면 한동안 알아채지 못할 수도 있다. UDP는 그 약속을 하지 않는 대신 연결을 맺는 왕복이 없고, 앞의 조각을 잃었다고 뒤의 조각이 기다리는 일도 없다. 영상 통화에서 0.1초 전의 조각을 다시 받는 것은 의미가 없으므로 UDP가 맞고, 파일은 한 바이트라도 빠지면 안 되므로 TCP가 맞다. 자바는 이 차이를 클래스로 드러낸다. 셋째 원리다. TCP는 연결이 있으니 **연결을 받는 클래스**(`ServerSocket`)가 따로 있고 데이터는 스트림으로 흐른다. UDP는 연결이 없으니 소켓 하나로 보내고 받으며 데이터는 봉투(`DatagramPacket`) 단위다.

```text
클라이언트            서버
   │── SYN ─────────▶│  1. 연결 요청
   │◀── SYN+ACK ─────│  2. 수락
   │── ACK ─────────▶│  3. 확인
   │═══ 데이터 ═════▶│
```

TCP의 연결은 세 번의 패킷 교환(3-way handshake)으로 맺어진다. 클라이언트는 SYN+ACK을 받고 마지막 ACK을 보내면 연결됐다고 보므로, `new Socket(host, port)`는 이름 조회를 빼고도 손실이 없을 때 네트워크 왕복 한 번을 기다린 뒤에 돌아오고 그 뒤에야 데이터를 보낼 수 있다. UDP는 이 왕복 없이 첫 데이터그램부터 보낸다. 이 교환은 양쪽 운영체제가 처리하므로, 서버 프로그램이 `accept()`를 부르기 전에도 대기열에 자리가 있으면 연결이 맺어져 쌓인다(2.2절).

### 2.2 연결 과정

```text
서버                     클라이언트
ServerSocket(port)  바인딩
accept() 대기 ◀── new Socket(host,port)
새 Socket 반환 ═══▶ 양방향 스트림
```

```text
┌───────────┐        ┌───────────┐
│ Socket A  │        │ Socket B  │
│ OutStream │──────▶ │ InStream  │
│ InStream  │ ◀──────│ OutStream │
└───────────┘        └───────────┘
```

서버는 `ServerSocket`으로 포트를 차지하고(바인딩) `accept()`에서 기다린다. 클라이언트가 `new Socket(host, port)`로 연결하면, 운영체제가 맺어 둔 연결을 `accept()`가 하나 꺼내 **그 클라이언트 전용의 새 `Socket`**으로 돌려준다. `accept()`가 늦게 불려도 대기열(backlog)에 자리가 있으면 연결은 미리 맺어져 쌓여 있다가 차례로 나오고, 대기열의 최대 길이는 `ServerSocket(port, backlog)`의 둘째 인자로 운영체제에 요청한다. 돌려받은 소켓의 입력 스트림은 상대의 출력 스트림과, 출력 스트림은 상대의 입력 스트림과 이어진다. 둘째 원리다. `ServerSocket` 자체는 데이터를 나르지 않는다. 문을 열어 주는 역할만 하고 다시 `accept()`로 돌아가 다음 손님을 기다린다.

기본 설정에서 같은 주소와 포트에서 기다리는 `ServerSocket`은 하나뿐이다. 둘이면 들어온 연결을 누구에게 줄지 정할 수 없으므로, 이미 쓰이는 포트에 `ServerSocket`을 또 만들면 `BindException`이다. 반면 `accept()`가 돌려준 소켓들은 모두 서버의 포트를 함께 쓴다. 클라이언트 둘이 붙으면 서버의 두 소켓은 `getLocalPort()`가 모두 서버의 포트이고, 상대의 주소와 포트(`getInetAddress()`, `getPort()`)로 구별된다. TCP 연결은 양쪽의 주소와 포트, 네 값의 조합으로 구별되기 때문이다. 포트를 0으로 주면 운영체제가 빈 포트를 골라 주고, 고른 번호는 `getLocalPort()`로 읽는다.

### 2.3 에코 서버와 클라이언트

소켓에서 꺼낸 바이트 스트림에 문자셋 다리(`InputStreamReader`, `OutputStreamWriter`)와 버퍼를 씌우는 일은 서버와 클라이언트가 같으니 작은 메서드 둘로 뺀다. 서버와 클라이언트는 따로 실행하는 두 프로그램이고 둘 다 이 메서드를 쓴다. 이 장의 `UTF_8`은 `StandardCharsets.UTF_8`을 `import static`한 것이다.

```java
static BufferedReader reader(Socket s)
        throws IOException {
    return new BufferedReader(
        new InputStreamReader(
            s.getInputStream(), UTF_8));
}
static PrintWriter writer(Socket s)
        throws IOException {
    return new PrintWriter(
        new OutputStreamWriter(
            s.getOutputStream(), UTF_8),
        true);   // autoflush
}
```

```java
// 서버. accept()는 연결이 올 때까지,
// readLine()은 줄이 올 때까지 기다린다
try (ServerSocket server =
        new ServerSocket(9000);
     Socket socket = server.accept()) {
    BufferedReader in = reader(socket);
    PrintWriter out = writer(socket);
    String line = in.readLine();
    System.out.println(line);   // 안녕
    if (line != null) {
        out.println("echo:" + line);
    }
    String bye = in.readLine();
    System.out.println(bye);
    // 상대가 닫으면 null
}
```

```java
// 클라이언트. 서버를 먼저 띄운다
try (Socket socket =
        new Socket("localhost", 9000)) {
    PrintWriter out = writer(socket);
    BufferedReader in = reader(socket);
    out.println("안녕");
    System.out.println(in.readLine());
    // echo:안녕
}
```

소켓에서 꺼낸 것은 평범한 `InputStream`과 `OutputStream`이다. 그 위에 문자셋을 붙인 다리를 놓고, 줄 단위로 읽으려고 `BufferedReader`를 씌우는 것까지 파일과 같다. 소켓과 그 스트림은 한 몸이라, 소켓을 닫으면 스트림이 닫히고 **스트림 하나를 닫아도 소켓이 닫힌다.** 그래서 `try`에는 소켓만 두면 되고, 다 읽었다고 입력 스트림만 닫으면 쓰기까지 끊긴다. 보낼 것이 끝났다는 신호만 주고 응답은 계속 받으려면 출력을 `flush()`한 뒤 `shutdownOutput()`으로 한 방향만 닫는다. 상대가 누구인지는 `socket.getInetAddress()`와 `getPort()`가 알려 준다.

상대가 연결을 정상적으로 닫거나 `shutdownOutput()`하면, 이쪽은 이미 도착한 데이터를 다 읽은 뒤 `read()`에서 `-1`, `readLine()`에서 `null`을 받는다. 줄바꿈 없이 끝난 마지막 줄은 먼저 문자열로 받고, 그다음 호출이 `null`이다. 파일의 끝과 같은 신호다. 상대가 연결을 강제로 끊으면(RST) 읽기가 `SocketException: Connection reset` 같은 예외로 끝난다. 서버를 띄우지 않은 채 클라이언트를 실행하면 `ConnectException`이다.

### 2.4 버퍼, 인코딩, 타임아웃

```java
// 2.3절 클라이언트의 out을 이렇게
// 만들고 "안녕"을 보내면
OutputStream os =
    socket.getOutputStream();
PrintWriter out =
    new PrintWriter(os, false, UTF_8);
// autoflush 없이
out.println("안녕");
// 짧은 줄은 버퍼에 남아 가지 않는다.
// 서버는 readLine()에서, 클라이언트는
// 응답을 기다리며 둘 다 멈춘다.
// 서버가 setSoTimeout(500)을 걸었다면
// SocketTimeoutException:
//   Read timed out
```

```java
try (Socket s = new Socket()) {
    // 아직 연결하지 않은 소켓
    s.connect(new InetSocketAddress(
        "localhost", 9000), 3000);
    // 연결 시도에 3초 기한
    s.setSoTimeout(5000);
    // 이후 read()가 5초를 넘겨도 예외
}
```

첫째, **버퍼는 비워야 내보내진다.** 쓰기 버퍼는 가득 차야 저절로 비워지므로, 짧은 출력은 `flush()`하거나 닫기 전까지 버퍼에 머문다. 파일이라면 닫을 때 한꺼번에 기록되고 끝나지만, 소켓에서는 상대가 그 데이터를 기다리고 있다. 보낸 쪽도 응답을 기다리면 양쪽이 서로를 기다리며 멈춘다. `PrintWriter`의 자동 flush를 켜거나(2.3절의 `true`) 보낼 때마다 `flush()`를 부른다. 자동 flush는 `println()`, `printf()`, `format()`에서만 일어난다. `flush()`는 데이터를 운영체제에 넘기는 것까지이고 상대가 받았다는 확인은 아니다. 받았는지 알아야 하면 상대가 응답하는 약속을 둔다. 또 `PrintWriter`는 쓰다가 난 `IOException`을 던지지 않고 삼키므로, 쓰기가 실패했는지 알려면 `checkError()`를 확인한다.

둘째, **인코딩을 명시한다.** 파일은 대개 한 호스트 안에서 적고 읽지만 소켓의 상대는 다른 운영체제, 다른 언어로 만든 프로그램일 수 있다. 셋째, **기다림에 기한을 둔다.** 디스크 파일의 `read()`는 곧 돌아오지만 소켓의 `read()`는 상대가 보내지 않으면 돌아오지 않는다. `setSoTimeout()`은 읽기에(`ServerSocket`에 걸면 `accept()`에), `connect(addr, timeout)`은 연결에 기한을 두고, 넘으면 `SocketTimeoutException`이다. 읽기 기한이 지나도 소켓은 그대로 살아 있어, 다시 읽을지 닫을지는 부른 쪽이 정한다. 연결 기한은 `connect()` 호출에만 걸리고, 그 앞에서 주소를 만들며 하는 이름 조회는 포함하지 않는다. 기한을 주지 않으면 자바는 따로 기한을 두지 않으므로, 응답 없는 상대에게는 운영체제가 연결 시도를 포기할 때까지 기다린다.

| 예외 | 언제 | 메시지 예 | 왜 |
|:-----|:-----|:----------|:---|
| `ConnectException` | 연결이 거절됐다 | Connection refused | 그 포트에서 듣는 소켓이 없으면 상대 운영체제가 거절(RST)로 답한다. 방화벽이 패킷을 버리면 거절 대신 시간 초과가 된다 |
| `SocketTimeoutException` | 연결이나 읽기가 기한을 넘겼다 | Connect timed out, Read timed out | 상대는 안 보낼 수도 있어 기한을 둔다. 읽기 기한 뒤에도 소켓은 유효하다 |
| `BindException` | 로컬 주소와 포트를 차지하지 못했다 | Address already in use | 기본 설정에서 한 주소와 포트에서 듣는 소켓은 하나뿐이다. 이 호스트에 없는 주소를 주어도 난다 |
| `UnknownHostException` | 이름을 주소로 못 바꿨다 | 호스트 이름이 들어 있다 | 그 이름이 없거나 이름 해석기가 DNS에 닿지 못했다 |
| `SocketException` | 통신 중 연결이 끊겼다 | Connection reset | 상대가 강제로 끊은 연결에 읽거나 쓴 것이다 |

메시지는 예일 뿐이고 운영체제와 호출 경로에 따라 뒤에 붙는 말이 다르다. JDK 21의 Windows에서는 `Connection refused: connect`, `Address already in use: bind`처럼 동작 이름이 붙고, 기한을 준 `connect()`의 거절은 `Connection refused: getsockopt`로 나온다. 리눅스에서 끊긴 연결에 쓰면 `Broken pipe`가 나오기도 한다. 다섯 예외는 모두 `IOException`의 자손인 검사 예외다. `ConnectException`과 `BindException`은 `SocketException` 아래, `SocketTimeoutException`은 `InterruptedIOException` 아래에 있다. 네트워크 실패는 프로그램의 잘못이 아니라 **환경에서 오는, 예상해야 하는 실패**이기 때문이다. 네트워크 코드에 `throws IOException`이 늘 붙어 있는 이유다.

### 2.5 TCP에는 메시지 경계가 없다

```java
// out은 보내는 쪽 소켓의 OutputStream,
// in은 받는 쪽 소켓의 InputStream
out.write("ab".getBytes(UTF_8));
out.flush();
out.write("cd".getBytes(UTF_8));
out.flush();

byte[] buf = new byte[1024];
int n = in.read(buf);
// 4("abcd")일 수도, 더 적을 수도 있다
```

TCP는 바이트의 흐름이지 메시지의 나열이 아니다. 보내는 쪽이 두 번 `write()`해도 받는 쪽의 `read()` 한 번에 합쳐서 오거나, 반대로 한 번 보낸 것이 여러 번에 나뉘어 올 수 있다. `read(buf)`는 한 바이트라도 읽을 수 있으면 버퍼를 다 채우지 않고 돌아오기 때문이다. 어디까지가 한 메시지인지는 **응용 프로그램이 정해야 한다.** 줄바꿈으로 나누는 것(`readLine()`), 길이를 먼저 보내는 것(`DataOutputStream.writeInt()`로 길이를 보내고 본문을 보내면, 받는 쪽은 `readInt()`로 길이를 읽은 뒤 `readFully()`로 그만큼 채운다), 헤더에 길이를 적는 것(HTTP/1.1의 `Content-Length`)이 전부 그 약속이다. 시험할 때는 잘 되다가 가끔 메시지가 붙거나 잘려서 오는 버그는 대개 이 약속이 없거나 받는 쪽이 그것을 지키지 않아서 생긴다.

---

## 3. 여러 클라이언트: 연결마다 스레드

### 3.1 왜 스레드인가

```text
C1 ─┐
C2 ─┼─▶ accept() ─▶ 연결마다 스레드
C3 ─┘              (또는 가상 스레드)
```

```java
static void handle(Socket s) {
    try (s) {
        BufferedReader in = reader(s);
        PrintWriter out = writer(s);
        String line;
        while ((line = in.readLine())
                != null) {
            out.println("echo:" + line);
        }
    } catch (IOException e) {
        // 이 연결만 끝나고 서버는 계속
    }
}
```

```java
try (ServerSocket server =
        new ServerSocket(9000)) {
    while (true) {
        Socket socket = server.accept();
        new Thread(() -> handle(socket))
            .start();
        // 이 연결은 이 스레드가 맡는다
    }
}
```

2.3절의 서버는 연결 하나를 받고 끝난다. `accept()`를 반복문에 넣어도 한 번에 한 클라이언트만 상대한다. 첫 클라이언트의 `readLine()`에서 스레드가 멈춰 있는 동안 다음 `accept()`가 불리지 않기 때문이다. 두 번째 클라이언트의 연결 자체는 대기열에 자리가 있으면 운영체제가 맺어 넣어 두지만, 서버가 꺼내 갈 때까지 아무 응답도 받지 못한다. 블로킹은 스레드 하나를 세우는 것이고, 그렇다면 클라이언트마다 스레드를 하나씩 주면 된다. 연결 하나를 맡는 `handle()`은 2.3절 서버의 본문을 상대가 닫을 때까지 반복하도록 고친 것으로, 소켓을 직접 닫고 읽기와 닫기에서 난 `IOException`을 그 안에서 처리해 서버 전체가 멈추지 않게 한다. `accept()`가 돌려준 소켓을 새 스레드에 넘기고 `main` 스레드는 곧바로 다음 `accept()`로 돌아간다. 이 구조를 연결당 스레드(thread-per-connection)라 하고, 오랫동안 서버의 기본 모양이었다.

한계는 스레드의 값이다. 플랫폼 스레드는 운영체제 스레드 하나와 같아서, 만들 때 운영체제 호출이 들고 스택으로 보통 1MB의 주소 공간을 예약한다. 실제 메모리는 쓰는 만큼만 차지하지만, 접속이 수만 개가 되면 스레드 수가 운영체제의 한도와 문맥 전환 비용에 걸린다. 그런데 그 스레드의 대부분은 `read()`에서 자고 있을 뿐이다. 그래서 세 갈래의 해법이 나왔다.

### 3.2 풀, NIO, 가상 스레드

```java
// 3.1절 반복문의 new Thread 대신
ExecutorService pool =
    Executors.newFixedThreadPool(200);
while (true) {
    Socket socket = server.accept();
    pool.execute(() -> handle(socket));
}
```

첫째는 스레드 풀이다. 위 블록과 아래 블록의 `server`와 `handle()`은 3.1절의 것이다. 스레드 수에 상한을 두면 운영체제 자원은 지킬 수 있지만, 스레드가 모두 연결을 붙잡고 있으면 그다음 연결은 처리되지 못하고 큐에서 기다린다. `newFixedThreadPool()`의 큐는 크기 제한이 없어 기다리는 소켓이 끝없이 쌓일 수 있으므로, 대기까지 제한하려면 큐의 용량과 넘칠 때 소켓을 닫는 정책을 따로 정한다. 둘째는 Java 1.4의 NIO다. `Selector` 하나가 수천 개의 채널을 감시하다가 읽기, 쓰기, 연결 수락 같은 **준비가 된 것만** 골라 알려 주므로 스레드 수가 접속 수와 분리된다. 대신 코드가 "다음 줄을 읽는다"가 아니라 "준비되면 불러 달라"는 이벤트 방식이 되어 훨씬 어렵고, 보통은 그것을 감싼 Netty 같은 프레임워크를 쓴다. 스프링 WebFlux와 gRPC의 자바 구현도 기본으로 Netty 위에서 돈다.

```java
// Java 21. 연결마다 가상 스레드
ExecutorService vexec = Executors
    .newVirtualThreadPerTaskExecutor();
while (true) {
    Socket socket = server.accept();
    vexec.submit(() -> handle(socket));
}
```

셋째가 Java 21의 가상 스레드다. 가상 스레드는 JVM이 관리하는 가벼운 스레드라 만드는 비용이 작고, 소켓 `read()`처럼 기다리는 동안에는 자신을 실어 나르던 운영체제 스레드(캐리어)에서 내려온다. 캐리어의 기본 개수는 JVM이 보는 프로세서 수이므로 연결마다 가상 스레드를 하나씩 만들어도 운영체제 스레드 수는 연결 수를 따라 늘지 않고, `read()`에서 자는 연결은 운영체제 스레드를 차지하지 않는다. NIO가 코드를 이벤트 방식으로 뒤집어서 얻던 것을 **코드는 그대로 둔 채** 얻는 셈이다. `handle()`은 3.1절 그대로이고, 스레드를 어디서 얻느냐만 바뀐다. 예외도 있다. Java 21에서는 `synchronized` 블록 안에서 기다리면 캐리어에서 내려오지 못하고(고정, pinning), 파일 입출력처럼 캐리어를 붙잡는 일부 호출은 그동안 캐리어를 잠시 하나 더 만들어 메운다.

---

## 4. UDP: 봉투를 보낸다

```text
DatagramPacket
┌────────────────────┐
│ 상대의 주소 + 포트 │
│ 데이터 byte[]      │
└────────────────────┘
```

받는 쪽과 보내는 쪽은 따로 실행하는 두 프로그램이고, 받는 쪽을 먼저 띄운다.

```java
// 받는 쪽
try (DatagramSocket socket =
        new DatagramSocket(9000)) {
    byte[] buf = new byte[1024];
    DatagramPacket packet =
        new DatagramPacket(
            buf, buf.length);
    socket.receive(packet);   // 블로킹
    int len = packet.getLength();
    String msg =
        new String(buf, 0, len, UTF_8);
    System.out.println(packet.getPort()
        + " " + msg);
    // 보낸 쪽의 포트와 Hello UDP
}
```

```java
// 보내는 쪽
try (DatagramSocket socket =
        new DatagramSocket()) {
    byte[] data =
        "Hello UDP".getBytes(UTF_8);
    InetAddress to = InetAddress
        .getByName("localhost");
    socket.send(new DatagramPacket(
        data, data.length, to, 9000));
}
```

UDP에는 연결이 없다. 봉투에 주소와 포트를 적어 보내면 끝이고, 상대를 정해 두지 않은 소켓은 하나로 누가 보낸 것이든 받는다. `DatagramSocket`에도 `connect()`가 있지만 주고받을 상대를 한 곳으로 제한할 뿐 핸드셰이크는 없다. 실제 IP 헤더와 UDP 헤더는 운영체제가 붙이고, `DatagramPacket`은 보낼 때는 받을 곳의, 받은 뒤에는 보낸 곳의 주소와 포트를 담는다(`getAddress()`, `getPort()`). 그래서 `ServerSocket`도 `accept()`도 스트림도 없다. TCP와 정반대인 성질이 셋 있다.

**경계가 있다.** 2바이트짜리를 두 번 보내면, 도착하는 것은 보낸 단위 그대로 2바이트짜리 데이터그램이다. **잘릴 수 있다.** 2,000바이트를 보내고 1,024바이트 버퍼로 받으면 `getLength()`가 1,024이고 나머지는 조용히 버려진다. IPv4에서 데이터그램 하나에 담을 수 있는 데이터는 최대 65,507바이트(IP 패킷의 최대 65,535바이트에서 옵션 없는 IP 헤더 20바이트와 UDP 헤더 8바이트를 뺀 값)이고, 넘기면 `send()`가 예외를 던진다. 그보다 훨씬 작아도 경로의 최대 전송 단위(MTU, 이더넷은 보통 1,500바이트)를 넘으면 IPv4에서는 조각나서 가는데, 조각 하나만 잃어도 데이터그램 전체가 버려지므로 큰 데이터그램일수록 잃기 쉽다. 조각내기를 막아 둔 패킷이면 아예 버려진다. **잃거나 뒤바뀐다.** 도착 보장이 없으므로 응답이 없으면 `receive()`가 영원히 기다리고, `setSoTimeout()`으로 기한을 두면 `SocketTimeoutException`이다.

연결이 없기에 가능한 일도 있다. 멀티캐스트 그룹 주소로 데이터그램을 보내면 그 그룹에 가입한 수신자 모두가 받는다. 이 일대다 통신은 `MulticastSocket`이 맡는다(`DatagramSocket`의 `joinGroup()`으로도 가입할 수 있다). 신뢰가 필요한데 UDP의 가벼움도 원하면 순서 번호와 재전송을 응용 프로그램이 직접 얹는다. HTTP/3의 바탕인 QUIC이 UDP 위에 스트림별 순서와 손실 복구를 얹어 만든 프로토콜이다.

---

## 5. HTTP 클라이언트: URL 위의 프로토콜

아래 코드는 `localhost:8000`의 `/api`가 200과 UTF-8 텍스트를 돌려준다고 가정하고, `ofString()`은 `HttpResponse.BodyHandlers.ofString`을 `import static`한 것이다.

```java
HttpClient client =
    HttpClient.newHttpClient();
// Java 11. 하나 만들어 재사용한다
URI api = URI.create(
    "http://localhost:8000/api?x=1");
HttpRequest request =
    HttpRequest.newBuilder(api).build();
// 기본은 GET

HttpResponse<String> res =
    client.send(request, ofString());
res.statusCode();   // 200
res.version();      // HTTP_1_1
// 서버가 HTTP/2를 받아들이면 HTTP_2
res.body();         // 본문
res.headers()
   .firstValue("content-type");
// 서버가 보낸 값의 Optional

client.sendAsync(request, ofString())
      .thenApply(HttpResponse::body)
      .thenAccept(System.out::println)
      .join();
// sendAsync()는 CompletableFuture를
// 돌려준다. join()은 끝까지 기다린다
```

HTTP는 요청과 응답을 주고받는 약속이고, HTTP/1.1과 HTTP/2는 TCP 위에서, HTTP/3은 QUIC 위에서 돈다. 클라이언트 쪽에서 소켓으로 직접 HTTP를 말할 수도 있지만, 헤더 파싱, 연결 재사용, TLS까지 손으로 하는 것은 무리다. Java 11의 `HttpClient`가 표준 클라이언트다. 요청은 빌더로 만드는 불변 객체라 여러 번 보낼 수 있고, 동기 `send()`와 비동기 `sendAsync()`가 있으며, 기본으로 HTTP/2를 선호하고 서버나 연결 조건이 맞지 않으면 HTTP/1.1로 주고받는다. 리다이렉트는 기본으로 따라가지 않으므로 필요하면 빌더의 `followRedirects()`로 정책을 정한다. `HttpClient` 인스턴스는 연결 풀을 갖고 있으므로 하나 만들어 재사용하고, Java 21부터는 `AutoCloseable`이라 다 쓰면 `close()`로 닫을 수 있다. 기본 설정의 `HttpClient`는 데몬 스레드로 일하므로, `main`이 먼저 끝나면 비동기 결과를 찍기 전에 프로그램이 끝날 수 있다. 예제의 `join()`은 본문 출력까지 포함한 비동기 체인이 끝날 때까지 기다린다.

```java
// api는 위 블록의 URI
URL url = api.toURL();
var conn = (HttpURLConnection)
    url.openConnection();
try {
    conn.getResponseCode();   // 200
    // 400 이상이면 아래의
    // getInputStream()이 예외다.
    // 오류 본문은 getErrorStream()으로
    var isr = new InputStreamReader(
        conn.getInputStream(), UTF_8);
    try (BufferedReader br =
            new BufferedReader(isr)) {
        br.lines()
          .forEach(System.out::println);
    }
} finally {
    conn.disconnect();
}
```

`HttpURLConnection`은 JDK 1.1부터 있던 방식이다. `URL.openConnection()`은 추상 클래스 `URLConnection` 타입으로 돌려주고, 실제 객체는 프로토콜에 맞는 하위 클래스다. `http`면 `HttpURLConnection`, `https`면 그 하위의 `HttpsURLConnection`, `jar`면 `JarURLConnection`이다. 1.4절의 `URL`을 거쳐야 하고, 형변환과 스트림 처리를 손으로 해야 하며, 응답 코드가 400 이상이면 `getInputStream()`이 예외를 던지므로(404면 `FileNotFoundException`) 오류 응답의 본문은 `getErrorStream()`으로 따로 읽는다(본문이 없으면 `null`). 비동기와 HTTP/2도 없다. 옛 코드를 읽을 때 알아보면 되고 새 코드에는 `HttpClient`다. 시험할 서버가 필요하면 JDK에 든 `com.sun.net.httpserver.HttpServer`로 `/api` 같은 응답을 직접 만들 수 있고, 정적 파일만 내주면 될 때는 Java 18의 `jwebserver` 명령으로 충분하다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 네 개의 층 | 이름, 주소, 포트, 자원 | DNS가 이름을 주소로 바꾸고, 포트가 끝점을, URL의 나머지가 자원을 가리킨다 |
| `getByName()` | 이름을 주면 네트워크를 탈 수 있다 | DNS 조회. 실패는 `UnknownHostException`. IP 문자열은 조회하지 않는다 |
| 서브넷 마스크 | 주소 `&` 마스크 = 네트워크 주소 | 결과가 같으면 같은 네트워크다 |
| 포트 | 호스트 안의 끝점을 가리키는 16비트 번호 | 서버는 고정, 클라이언트는 운영체제가 임시로 준다 |
| `URI`로 만든다 | `URL` 생성자는 Java 20부터 deprecated | 생성자의 검사가 느슨하고 `equals()`가 이름 조회를 한다 |
| TCP와 UDP | 연결, 순서, 신뢰의 유무 | 약속의 대가가 비용. 둘 다 쓸 곳이 있다 |
| `ServerSocket` | 문을 열어 줄 뿐 | 데이터는 `accept()`가 돌려준 `Socket`이 나른다 |
| backlog | `accept()` 전에도 연결은 맺어진다 | 3-way handshake는 운영체제가 처리한다 |
| 소켓의 스트림 | 파일의 스트림과 같다 | 상대의 출력이 나의 입력. 상대가 닫으면 `-1`, `null`. 스트림을 닫으면 소켓도 닫힌다 |
| flush | 안 하면 짧은 출력이 버퍼에 남는다 | 버퍼는 비워야 내보내진다. 받았다는 확인은 아니다 |
| 타임아웃 | `setSoTimeout`, `connect(timeout)` | 상대는 안 보낼 수도 있다 |
| 예외 | 전부 `IOException`의 검사 예외 | 환경의 실패는 예상해야 한다 |
| 경계 없음 | TCP는 바이트의 흐름 | 메시지 구분은 응용이 정한다. `readLine`, 길이, 헤더 |
| 연결마다 스레드 | `accept()` 뒤 새 스레드 | 블로킹은 스레드를 세운다 |
| 가상 스레드 | 연결마다 하나, 코드는 그대로 | 소켓 읽기를 기다리는 동안 캐리어에서 내려온다. Java 21의 `synchronized` 안은 예외 |
| NIO | `Selector`가 준비된 것만 | 스레드 수와 접속 수의 분리. 대신 코드가 뒤집힌다 |
| UDP | 봉투 단위, 경계 있음 | 연결이 없다. 잘림, 유실, 순서는 응용의 몫 |
| `HttpClient` | Java 11 표준 | 불변 요청, 동기와 비동기, HTTP/2. 하나를 재사용 |

할 일에 따라 고르면 이렇다.

| 할 일 | 도구 | 왜 |
|:------|:-----|:---|
| 신뢰가 필요한 통신 | TCP. `ServerSocket` + `Socket` | 순서와 재전송을 프로토콜이 맡는다 |
| 지연이 중요한 통신 | UDP. `DatagramSocket` + `DatagramPacket` | 늦은 조각은 버리는 편이 낫다 |
| 여러 수신자에게 한 번에 | UDP 멀티캐스트. `MulticastSocket` | 연결이 없어 일대다가 된다 |
| 웹 API 호출 | `HttpClient` | 헤더, 연결 재사용, TLS, HTTP/2 협상을 대신한다 |
| 여러 클라이언트 | 가상 스레드로 연결마다 하나. 극한의 규모는 Netty | 블로킹 코드를 그대로 두고 스레드만 싸게 쓴다 |
| 이름과 주소 | `InetAddress`. 실패는 `UnknownHostException` | 이름을 주면 이 한 줄이 DNS를 탈 수 있다 |
| 자원 위치 | `URI`. 필요할 때만 `toURL()` | `URL`은 생성자의 검사가 느슨하고 `equals()`가 이름 조회를 한다 |

{{< callout type="info" >}}
**용어 정리**
- **클라이언트 / 서버 / P2P**: 서비스를 요청하는 쪽 / 제공하는 쪽 / 참여자 각자가 두 역할을 함께 맡는 구조
- **DNS**: 이름을 IP 주소로 바꿔 주는 분산 시스템. 이름을 준 `getByName()`은 캐시에 없으면 여기에 물어본다
- **`InetAddress`**: IP 주소 하나를 나타내는 클래스. IPv4는 `Inet4Address`, IPv6는 `Inet6Address`
- **서브넷 마스크**: IP 주소에서 네트워크 부분을 1로 표시한 비트열. 주소와 `&`하면 네트워크 주소가 남는다
- **포트**: 호스트 안에서 통신 끝점을 구분하는 16비트 번호. 서버는 고정, 클라이언트는 임시
- **임시 포트**: 클라이언트가 연결할 때 운영체제가 빌려주는 번호. IANA의 동적 범위는 49152~65535이고 실제 범위는 운영체제마다 다르다
- **URI / URL**: 자원을 가리키는 식별자 / 그중 위치로 가리키는 것. 자바에서는 `URI`로 만들고 필요할 때만 `toURL()`
- **소켓**: 통신의 한쪽 끝점. TCP 소켓은 입력이 상대의 출력과, 출력이 상대의 입력과 이어진 양방향 스트림이다
- **`ServerSocket` / `accept()`**: 포트를 차지하고 연결을 기다리는 쪽 / 맺어진 연결을 꺼내 그 상대 전용 `Socket`을 돌려주는 호출
- **3-way handshake**: SYN, SYN+ACK, ACK 세 번의 교환으로 TCP 연결을 맺는 절차. 운영체제가 처리하고, 손실이 없으면 클라이언트의 연결은 왕복 한 번 뒤에 끝난다
- **backlog**: 운영체제가 맺었지만 아직 `accept()`되지 않은 연결의 대기열
- **블로킹**: `accept()`, `read()`, `receive()`가 상대의 행동이 있을 때까지 스레드를 세우는 것
- **autoflush**: `PrintWriter`가 `println()`, `printf()`, `format()`마다 버퍼를 비우는 설정. 없으면 짧은 출력이 버퍼에 남아 상대가 받지 못한다
- **타임아웃**: `setSoTimeout()`과 `connect(addr, timeout)`으로 기다림에 둔 기한. 넘으면 `SocketTimeoutException`
- **메시지 경계**: TCP에는 없고 UDP에는 있다. TCP에서는 줄바꿈, 길이, 헤더로 응용이 정한다
- **연결당 스레드**: `accept()`마다 스레드 하나를 주는 서버 구조. 가상 스레드로 다시 쓸 만해졌다
- **NIO / `Selector`**: 준비된 채널만 골라 처리하는 비블로킹 입출력. 코드가 이벤트 방식으로 뒤집힌다
- **데이터그램**: UDP가 보내는 봉투 하나. 주소와 포트, 데이터가 들어 있고 경계가 유지된다
- **멀티캐스트**: 한 데이터그램을 그룹에 가입한 여러 수신자에게 보내는 UDP 통신. `MulticastSocket`
- **QUIC**: UDP 위에 스트림별 순서와 손실 복구를 직접 얹은 프로토콜. HTTP/3의 바탕
- **`HttpClient`**: Java 11의 표준 HTTP 클라이언트. 불변 요청, 동기와 비동기, HTTP/2
{{< /callout >}}
