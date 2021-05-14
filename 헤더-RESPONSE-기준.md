| 헤더              | 상황                     | 필수 | 비고                                                         |
| ----------------- | ------------------------ | ---- | ------------------------------------------------------------ |
| Host              |                          | O    | 필드가 없거나, 두 개 이상 들어오면 400(Bad Request) 상태 코드가 전송 |
| Date              |                          | X    | GMT 안지키면 그냥 안들어 온거로 칩시다                       |
| Accept-charset    |                          | X    | 헤더가 들어오면, 컨텐츠 협상을 진행하고, `Content-Type` 응답 헤더를 통해 선택된 캐릭터셋을 클라이언트에게 알려준다. 컨텐츠 협상은 서버마다 다르다(표준x) |
| User-Agent        |                          | X    | 쓸일 없을듯                                                  |
| Transfer-Encoding | body가 있을 때           | X    |                                                              |
| Accept-Language   |                          | X    |                                                              |
| Referer           | 링크를 통해 접근했을 때, | O    |                                                              |
| Authorization     |                          |      |                                                              |
| Content-Type      | body가 있을 때           |      |                                                              |
| Content-Length    |                          |      |                                                              |

