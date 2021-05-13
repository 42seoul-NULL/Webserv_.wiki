# HTTP 메세지 요청/응답 FLOW

## 요청/응답 STATUS

1. NOT_CONNECTED
   - `read()` 가 시작되면 다음스탭으로
2. HEADER_RECEVING
   - 이번 READ에 `<CR><LF><CR><LF> `문자열이 들어왔을 때 다음 스탭.
3. HEADER_RECEVED
   - 헤더 파싱이 완료되면 다음 단계로 이동
   - `Content-length` 또는 `Transfer-encoding: chunked` 헤더 에 따라 `BODY RECEIVE모드`를 결정
4. HEADER_PARSED
   - Case#1의 경우 6단계로, Case#1/2의 경우 5단계로
5. BODY_RECEVING
   - [Case#2/3](###Case#2, 헤더에 Content-length 가 있다. ) 에 맞는 메소드로 BODY Receiving
6. RECEIVE_FINISH
7. (업데이트 예정)



## BODY SIZE 판단 기준 헤더

```http
Content-length: <size>
Transfer-encoding: chunked
```

> - 두 헤더는 동시에 사용될 수 없다.
> - 두 헤더는 요청/응답 메세지 모두에서 사용될 수 있다.

### Case#1, 헤더에 Content-length 필드가 없다. 

- 판단 : 본문이 없다.

### Case#2, 헤더에 Content-length 가 있다. 

- 판단 : value 값이 본문의 raw data의 총 byte size이다.

### Case#3, 헤더에 Transfer-encoding : chunked 가 있다. 

- 판단 : body section 데이터가 아래와 같이 잘려서, 들어온다.

- 각 청크(잘린 바디 구간)의 첫 줄은 항상 16진수로 표현된 byte수와 CRLF 형태이다.

- 청크 첫 줄의 byte 수에 청크 끝에 붙는 CRLF는 포함되지 않는다.

- 마지막 청크는 항상 0 + CRLF 형태 이다.

  ```http
  [Start Line]
  ...
  Transfer-encoding: chunked<CR><LF>
  [헤더]<CR><LF>
  <CR><LF>
  ```

  ```http
  27<CR><LF> // 16진수 27 => 39글자
  We hold these truths to be self-evident<CR><LF> // 마지막 <CR><LF>는 39글자에 포함X
  ```

  ```http
  26<CR><LF>
  , that all men are created equal, that<CR><LF> 
  ```

  ```http
  0<CR><LF> // 마지막 청크
  ```

### ~~Case#4, Content-length 와 Transfer-encoding: chunked 두 헤더가 모두 들어왔다.~~

- 판단 : Error : 400번(Bad request) status code return
- 사실상 고려할 수도,필요도 없는 케이스?

