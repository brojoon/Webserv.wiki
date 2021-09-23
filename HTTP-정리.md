# HTTP 란
* 웹 서버와 클라이언트 간의 통신을 하기 위한 통신 규약
* TCP/IP를 이용하는 응용 프로토콜 한 지점에서 다른 지점(서버와 클라이언트)으로 요청과 응답을 전송
* 비연결성

# HTTP 버전별 특징
* HTTP 1.0 요청 때마다 TCP세션 연결을 해야함 3-way handshake 커넥션 유지 X
* HTTP 1.1 한번의 TCP 세션으로 여러번 요청 가능 (커넥션 유지) 가상 호스트와 파이프 라이닝 지원
* HTTP 2.0 Plain Text가 아닌 바이너리 포멧으로 인코딩 된 Message, Frame사용 헤더압축 멀티플렉싱 Server Push
* HTTP 3.0