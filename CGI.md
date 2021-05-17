# CGI의 개념
- https://qaos.com/sections.php?op=viewarticle&artid=194
- https://datatracker.ietf.org/doc/html/rfc3875 (RFC 3875)
- http://sharkynara.egloos.com/1113920
- https://www.tutorialspoint.com/cplusplus/cpp_web_programming.htm

# 핵심 단어 / 개념
- 대화형 웹 서비스
- Server Side
- Query_string, 환경 변수

# GET / POST
- GET : 환경 변수 ( QUERY_STRING ( 변수=값&변수=값&변수=값... ) ... )
- POST : STDIN

# CGI 구동 시 필요한 HTTP Header
- Content-type
  - 리턴할 파일의 형식. MIME string
- Expire
  - 데이터의 파기 날짜. 브라우저가 사용할 페이지 새로 고침 시기. GMT 의 DATE 형식
- Location
  - 요청 URL 대신 반환할 URL, 이 파일을 사용하여 요청을 모든 파일로 Redirection 가능 ( 이해하기 위해 상의 필요 )
- Last-modified
  - Resource의 마지막 수정 날짜. Date 형식
- Content-length
  - 반환할 데이터의 바이트 길이. 브라우저가 파일 다운로드 시 사용
- Set-Cookie
  - 문자열로 넘길 Cookie 설정

# CGI 환경 변수
- CONTENT_TYPE
  - 클라이언트의 Request 시의 요청한 데이터 형식
- CONTENT_LENGTH
  - POST 에서의 쿼리 길이
- HTTP_COOKIE
  - 키&밸류 형식의 쿠키 반환
- HTTP_USER_AGENT
  - Request의 User-Agent에 더하여 추가적인 Agent
- PATH_INFO
  - CGI Script의 경로
- QUERY_STRING
  - GET 요청 시의 URL-Encoded 정보
- REMOTE_ADDR
  - Request 요청 시의 주소. Authentication, Logging 등에서 유용함
- REMOTE_HOST
  - Request의 Host Name. 없을 시 REMOTE_ADDR로 응용 가능
- REQUEST_METHOD
  - Request 작성 시의 Method. GET, POST ...
- SCRIPT_FILENAME
  - CGI Script의 절대 경로
- SCRIPT_NAME
  - CGI Script 이름
- SERVER_NAME
  - Server의 hostname 또는 IP 주소
- SERVER_SOFTWARE
  - 서버를 구동하는 Software 이름

# 개인적인 생각 ( 추후 정리 하겠습니다. )
- 정적에서 동적으로 나아가기 위해 사용 된다고 먼저 생각하고 진행하면 될 것 같습니다.
- Request 를 통해 환경 변수, QUERY_STRING 와 함께 cgi 호출 -> cgi 리턴 값을 통해 Response 작성 후 보내기
- CGI 리턴값을 통해 Content-Type이 넘어오게 된다. 이걸 사용하면 될 것 같다.
- chunked 처리 후 완전한 형태로 호출 해야 함
- 현재 미완성 Response 필드 중 대부분은 CGI 결과를 이용해 작성이 가능할 것 같습니다.
- 특히 인증 관련 부분을 CGI를 통해 검증 -> 결과 를 도출해내야 할 것 같습니다.
- Cookie는 구현 사항으로써는 없어도 될 듯 하긴 합니다.