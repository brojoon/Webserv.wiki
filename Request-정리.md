# Request 에 대한 내생각
Request는 클라이언트가 서버에 요청하기 위해 보내는 양식이다
클라이언트는 서버에 정해진 양식대로 요청을 보내야 올바른 응답을 받을수있다
HTTP 통신은 항상 클라이언트로 부터 시작되며 서버는 Request를 받아야만 응답을 보낼수있다

아래는 Request 한 예시
```command
POST /upload HTTP/1.1[CRLF]
Host: brojoon[CRLF]
Content-type: text/plain[CRLF]
Content-length: 500[CRLF]
[CRLF]
body....[CRLF]
