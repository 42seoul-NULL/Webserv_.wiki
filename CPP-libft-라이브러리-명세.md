C로 작성된 libft에서 일부 함수를 없애고, 필요한 함수만 C++ 환경에서 사용하기 편하도록 포팅하였습니다.

----- Part1 함수입니다(시스템 라이브러리 재구현) -----

1. `mem-` 함수: `ft_memset`, `ft_bzero`를 제외하고 삭제하였습니다.
    - `void *ft_memset(void *s, int c, size_t n);`
    - `void ft_bzero(void *s, size_t n);`

2. `str-` 함수: `std::string`의 메서드를 사용하도록 모두 삭제하였습니다.

3. `is-` 함수: `c libf`t와 동일합니다.

4. `int ft_atoi(const std::string& str);`
    - `const std::string&`를 매개변수로 받습니다.
    - 내부 로직은 `c libft`와 동일합니다.
    - `long_max`에 대한 0, -1 리턴 처리는 제외하였습니다.

5. memory allocation 함수: `calloc`, `strdup`는 삭제하였습니다.



----- 이하 Part2 함수입니다 -----

6. `ft_substr`, `ft_strjoin`: `std::string`의 메서드를 사용하도록 삭제하였습니다.

7. `bool ft_split(const std::string &target, const std::string& sep, std::vector<std::string> &saver);`
    - `const std::string& target`: split할 문자열입니다.
    - `const std::string& sep`: 구분자입니다.
    - `std::vector<std::string> &saver`: split한 문자열들이 담길 `vector`입니다. 외부의 `vector`를 참조자로 받아 메모리 복사를 줄이도록 작성되었습니다.

8. `ft_strtrim`: `std::string`에 대한 trim이 필요한 경우 재구현하도록 삭제하였습니다.

9. `std::string ft_itoa(int n);`
    - `libft`와 동일하나, `std::string`을 리턴합니다.

10. `std::string ft_strmapi(const std::string& s, char (*f)(unsigned int, char));`
    - `std::string s`를 받아, `f`가 적용된 새로운 `std::string`을 리턴합니다. s와는 다른 새로운 인스턴스를 리턴합니다.

11. `ft_putchar_fd`, `ft_putnbr_fd`: `c libft`와 동일합니다.

12. `void ft_putstr_fd(const std::string &str, int fd);`
    - 출력할 `std::string`을 첫 매개변수로 사용합니다. 

13. `void ft_putendl_fd(const std::string &str, int fd);`
    - `ft_putstr_fd`와 사용은 비슷합니다. `string` 출력 후 개행을 출력합니다.

----- 새로 추가된 함수 -----

14. `int ft_nbr_length(int n);`
    - 새로 추가되었습니다. `int` 정수의 10진 숫자 형태의 자릿수를 리턴합니다.

15. `int get_next_line(int fd, std::string &line);`
    - 외부의 `std::string` 참조자 `line`을 받아 이를 변경하는 `get_next_line`입니다.

16. `void FT_FD_ZERO(fd_set *p);`
    - `FD_ZERO` 매크로함수를 일반 함수로 재구현했습니다. `fd_set`의 모든 `fd`를 0으로 초기화합니다.

17. `void FT_FD_SET(int fd, fd_set *p);`
    - `FD_SET` 매크로함수를 일반 함수로 재구현했습니다. `fd`가 해당되는 `fd_set` 내의 비트를 1로 바꿔줍니다(해당 fd를 설정(set)합니다).

18. `int FT_FD_ISSET(int fd, fd_set *p);`
    - `FD_ISSET` 매크로함수를 일반 함수로 재구현했습니다. `fd`에 해당하는 `fd_set` 비트가 1인지 확인합니다.

19. `void FT_FD_CLR(int fd, fd_set *p);`
    - `FD_CLR` 매크로함수를 일반 함수로 재구현했습니다. `fd`에 해당하는 `fd_set` 비트를 0으로 바꿔줍니다(해당 fd를 해제(clear)합니다).

20. `uint32_t ft_htonl(uint32_t val);`
    - `htonl` 매크로함수를 일반 함수로 재구현했습니다. host 바이트 순서로 된 `long(4byte - 32bits로 통일)` 자료형을 network 바이트 순서로 변환합니다.

21. `uint16_t ft_htons(uint16_t val);`
    - `htons` 매크로함수를 일반 함수로 재구현했습니다. host 바이트 순서로 된 `short(2byte - 16bits)` 자료형을 network 바이트 순서로 변환합니다.

22. `uint32_t ft_ntohl(uint32_t val);`
    - `ntohl` 매크로함수를 일반 함수로 재구현했습니다. network 바이트 순서로 된 `long(4byte - 32bits로 통일)` 자료형을 host 바이트 순서로 변환합니다.

23. `uint16_t ft_ntohs(uint16_t val);`
    - `ntohs` 매크로함수를 일반 함수로 재구현했습니다. network 바이트 순서로 된 `short(2byte - 16bits)` 자료형을 host 바이트 순서로 변환합니다.

24. `unsigned long ft_get_time(void);`
    - ms 단위로 현재 시각을 리턴합니다.

25. `int ft_atoi_hex(const std::string &str);`
    - 16진 문자열을 int형으로 계산하여 반환합니다.

