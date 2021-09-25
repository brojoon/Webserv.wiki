# CGI 란 (Common Gateway Interface)
웹서버 에서 동적인 페이지를 보여 주기 위해 임의의 프로그램을 실행하는데 이프로그램 사이에
정보를 주고받는 규약을 의미한다.

# CGI 프로그램에서 데이터를 받는 방법
사용자가
태그로 만들어진 입력 양식 문서를 통해 필요한 내용을 입력하고 데이터 보내기 버튼을 누르면 해당 내용이 CGI 프로그램에 전달된다. 그런데 이때 주의할 것은 사용자가 입력한 내용이 그대로 전달되는 것이 아니라, 특정한 방식으로 암호화되어 전달된다는 것이다. 대표적인 암호 방식은 스페이스를 '+' 기호로 바꾸고 'LF+CR'와 같은 것은 '%'에 16진수의 아스키코드를 붙여서 바꾸는 것이다. 아래 예시처럼!
◐ How are you → How+are+you

또한 입력 양식을 통해 들어온 각 값들은 "변수=값" 이라는 형식으로 CGI에게 전달되며, 2개 이상의 양식이 있을 경우에는 "&" 기호로 각 값들을 연결하게 된다. 예를 들어 다음과 같은 암호화 방법을 사용하고 있다.

◐ name=brojoon&sex=male&job=programer

GET으로 보내는 경우: QUERY_STRING이라는 환경 변수를 통해 사용자가 입력한 데이터를 보내게 된다.
POST로 보내는 경우: 표준입력을 통해 사용자가 입력한 데이터를 보낸다.
환경변수에 저장할 수 있는 문자열의 크기가 한정되기 때문에 POST 방식이 권장된다.

# CGI 환경변수
* #### `AUTH_TYPE`
인증 타입.
만약 client가 액세스에 인증이 필요한 경우, Request Authorization header 필드의 auth-scheme 토큰을 바탕으로 값을 셋팅해야한다.
ex) BASIC, DIGEST
* #### `CONTENT_LENGTH`
request body의 길이. decimal number of octets로 나타낸다. 만약 request body가 없으면 NULL 값으로 셋팅한다.
request message-body가 있을 때만 셋팅 되어야하며, transfer-coding이나 content-coding을 제거한 후의 값으로 셋팅되어야한다.
길이를 모르면 -1로 셋팅된다.
* #### `CONTENT_TYPE`
Request 받은 request body의 mime.type을 셋팅한다.
만약 Request에 CONTENT_TYPE 헤더가 존재한다면, 무조건 이 환경변수를 셋팅해야한다. 그러나 CONTENT_TYPE 헤더가 존재하지 않는다면, 올바른 콘텐츠 타입을 추론하거나 이 환경변수를 생략해버려야한다.
* #### `GATEWAY_INTERFACE`
서버의 CGI 타입과 개정레벨을 나타낸다.
형식: CGI/revision
* #### `PATH_INFO`
클라이언트에 의해 전달되는 추가 PATH 정보. 이 환경변수를 이용하여 스크립트를 부를 수 있다.
* #### `PATH_TRANSLATED`
PATH_INFO에 나타난 가상 경로(path)를 실제의 물리적인 경로로 바꾼 값.
* #### `QUERY_STRING`
GET 방식에서 URL의 뒤에 나오는 정보를 저장하거나 폼입력 정보를 저장한다. (POST 방식은 제외)
* #### `REMOTE_ADDR`
클라이언트의 IP 주소
* #### `REMOTE_IDENT`
클라이언트의 호스트 이름
* #### `REMOTE_USER`
서버가 사용자 인증을 지원하고, 스크립트가 그 확인을 요청한다면, 이것이 확인된 사용자 이름이 된다.
* #### `REQUEST_METHOD`
리퀘스트 메소드 GET, POST, PUT
* #### `REQUEST_URI`
◐ http://localhost:20000/cgi-bin/ping.sh?var1=value1&var2=with%20percent%20encoding \n
쿼리스트링 까지 전부포함
* #### `SCRIPT_NAME`
◐ http://localhost:20000/cgi-bin/ping.sh?var1=value1&var2=with%20percent%20encoding \n
여기서 /cgi-bin/ping.sh이부분 (실제 스크립트 위치)
* #### `SERVER_NAME`
서버의 호스트 이름과 DNS alias 혹은 IP address
* #### `SERVER_PORT`
클라이언트 요청을 보내는 포트 번호.
* #### `SERVER_PROTOCOL`
클라이언트 요청이 사용하는 프로토콜. 보통 HTTP 1.0 혹은 HTTP 1.1
* #### `SERVER_SOFTWARE`
웹서버의 이름과 버전을 나타낸다.
형식: 이름/버전


# 단점
매 요청마다 프로세스를 만들어야 하기 떄문에 비용이 크다
CGI를 대체하는 대부분의 기술들은 이단점을 해결하기 위해서 나옴
대표적으로 Nginx에서는 CGI를 개량한 fastCGI를 사용하는데
요청 처리후 프로세스가 종료 되지않고 계속 처리하게 한다
오늘날 웹 어플리케이션은 대부분 어플리케이션 서버를 사용하는 방식을 채택했다고 한다

# 어플리케이션 와 CGI의 방식차이
CGI는 웹서버가 직접 요청에 대한 프로그램을 호출하고 처리하며 클라이언트로 응답을 하는반면
어플리케이션 서버방식은 별도의 어플리케이션 서버에서 프로그램을 호출하여 처리한 결과를 다시 
웹서버로 전달 그후 웹서버가 클라이언트에 응답하는 방식이다

# 어플리케이션 서버를 사용하는 이유
기존 CGI는 요청마다 프로세스를 생성 하는반면 WAS는 요청마다
새로운 스레드를 생성하거나 스레드풀에서 스레드를 가져와서 요청을 처리한다
또한 웹서버와 작업을 나누기 때문에 부담을 줄일수있다.
