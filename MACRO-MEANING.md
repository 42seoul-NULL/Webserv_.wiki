[소켓에 대한 설명](https://jjoreg.tistory.com/entry/%EC%97%B4%ED%98%88%EA%B0%95%EC%9D%98-TCPIP)

소켓 프로그래밍을 할 때 `socket()`함수에서는 `PF_INET`으로 ipv4 프로토콜을 표현하고 `struct sockaddr_in` 의 `sin_family`에는 `AF_INET`으로 ipv4를 표현.
사실 둘 다 상수 값 **2**.
다만 형식적으로 
```
AF_INET : 프로토콜 체계를 표현
PF_INET : 주소 체계를 표현
```