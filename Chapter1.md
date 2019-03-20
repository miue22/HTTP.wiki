# HTTP : 웹의 기초
2019.03.14 ~ 2019.03.21

## HTTP 개관

HTTP는 클라이언트의 요청과 서버의 응답으로 이루어지는 데이터 전송 프로토콜의 일종이다.

### Request

|HTTP Request<br><br>Get /test/hi-there.txt HTTP/1.0|
|--|
|Accept: text/*<br>Accept-Language: en, fr|
| .... |


위에서부터 순서대로 _시작줄_ 과 _헤더_ , _본문_ 으로 나뉘어진다.

* 시작줄
  * HTTP Method
  * URI(URL, URN)
  * Protocol/Version
  * etc..
* 헤더
  * Referer : 서버의 주소
  * Scheme : 프로토콜
  * Path : 서버에 존재하는 리소스의 경로
  * Cookie : 클라이언트의 쿠키 
  * Accept : MIME 타입
  * Accept-Language : 응답시 수용가능한 언어
  * etc...

### Response

|HTTP Response<br><br>HTTP/1.0 200 OK|
|--|
|Content-type : text/plain<br>Content-length : 19|
|Hi! I'm a message!|


* 시작줄
  * Protocol/Version
  * Status Code / Message
  * etc...
* 헤더
  * Content-type : MIME 타입
  * Content-length : 리소스의 길이
  * etc...
* 본문
  * 요청받은 리소스의 내용
    * 존재하는 MiME 타입의 이진 데이터 혹은 텍스트
    
### HTTP 프로토콜의 특징

HTTP 프로토콜은 네트워크 통신 레벨에 관여하지 않고, 내부적으로 TCP/IP를 사용한다.

* 오류 없는 데이터 전송
* 순서에 맞는 전달
* 조각나지 않는 데이터 스트림

따라서 신뢰성 있는 데이터 전송을 보장할 수 있다. 그렇다면 어떻게 TCP/IP Connection을 맺는 것일까.

1. URL에서 서버의 도메인, 포트 번호를 알아낸다.
2. 서버의 도메인 이름을 DNS를 통해 IP 주소로 변환한다.
3. 포트 번호를 알아내고, 없다면 Default인 80을 사용한다.
4. 클라이언트와 서버가 TCP 커넥션을 맺는다.
5. Request
6. Response
7. 클라이언트는 사용자에게 응답받은 결과를 보여준다.

###웹의 구성요소

#### 프락시

Proxy는 클라이언트와 서버 사이에서 중개자 역할을 한다. 클라이언트의 모든 HTTP 요청을 받아 서버에 전달하는데, 이 과정에서 요청을 수정할 수도 있다.

따라서 주로 필터링 목적으로 사용된다.

#### 캐시

캐시는 프락시 서버의 일종이라고 할 수 있다. 

캐시는 자신을 거쳐가는 문서의 사본을 저장 해 놓고, 같은 요청에 대해서 사용자에게 즉각적으로 제공한다.


#### 게이트 웨이

게이트웨이는 HTTP 트래픽을 다른 프로토콜로 변환하기 위해 사용된다.

예를 들어, HTTP/FTP 게이트웨이는 FTP URI에 대한 HTTP 요청을 받은 뒤, FTP 프로토콜로 변환하여 리소스를 가져온다.

#### 터널

터널은 커넥션을 통해 날 데이터(가공되지 않은, raw data)를 그대로 전달해 주는 HTTP 애플리케이션이다.

따라서 주로 비 HTTP 데이터를 전송하는데 사용된다.

#### 에이전트

사용자를 위해 HTTP 요청을 만들어주는 클라이언트 프로그램이다.

웹 요청을 만드는 애플리케이션은 무엇이든 에이전트라고 할 수 있으며, 스파이더나 웹로봇같은 것들이 해당된다.


## URL과 리소스

