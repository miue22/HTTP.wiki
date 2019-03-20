# HTTP : 웹의 기초
2019.03.14 ~ 2019.03.21

## HTTP 개관

HTTP는 클라이언트의 요청과 서버의 응답으로 이루어지는 데이터 전송 프로토콜의 일종이다.

### Request

|HTTP Request<br><br>Get /test/hi-there.txt HTTP/1.0|
|--|
|Accept: text/*<br>Accept-Language: en, fr|



위와 같이 _시작줄_ 과 _헤더_ 로 나뉘어진다.

* 시작줄
  * HTTP Method
  * URI(URL, URN)
  * Protocol/Version
  * etc..
* 헤더
  * Accept : MIME 타입
  * Accept-Language : 응답시 수용가능한 언어
  * etc...

### Response

|HTTP Response<br><br>HTTP/1.0 200 OK|
|--|
|Content-type : text/plain<br>Content-length : 19|

위와 같이 _시작줄_ 과 _헤더_ 로 나뉘어진다.
