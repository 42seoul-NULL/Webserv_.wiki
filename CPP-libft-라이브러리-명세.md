c로 작성된 libft에서 일부 함수를 없애고, 필요한 함수만 C++ 환경에서 사용하기 편하도록 포팅하였습니다.

----- Part1 함수입니다(시스템 라이브러리 재구현) -----

1. mem- 함수: ft_memset, ft_bzero를 제외하고 삭제하였습니다.
void				*ft_memset(void *s, int c, size_t n);
void				ft_bzero(void *s, size_t n);

2. str- 함수: std::string의 메서드를 사용하도록 모두 삭제하였습니다.

3. is- 함수: c libft와 동일합니다.

4. int ft_atoi(const std::string& str);
    - const std::string&를 매개변수로 받습니다.
    - 내부 로직은 c libft와 동일합니다.
    - long_max에 대한 0, -1 리턴 처리는 제외하였습니다.

5. memory allocation 함수: calloc, strdup는 삭제하였습니다.



----- 이하 Part2 함수입니다 -----

6. ft_substr, ft_strjoin: std::string의 메서드를 사용하도록 삭제하였습니다.

7. bool ft_split(const std::string &target, const std::string& sep, std::vector<std::string> &saver);
    - const std::string& target: split할 문자열입니다.
    - const std::string& sep: 구분자입니다.
    - std::vector<std::string> &saver: split한 문자열들이 담길 vector입니다. 외부의 vector의 레퍼런스로 받아 메모리 복사를 줄이도록 작성되었습니다.

8. ft_strtrim: std::string에 대한 trim이 필요한 경우 재구현하도록 삭제하였습니다.

9. std::string ft_itoa(int n);
    - libft와 동일하나, std::string을 리턴합니다.

10. std::string ft_strmapi(const std::string& s, char (*f)(unsigned int, char));
    - std::string s를 받아, f가 적용된 새로운 std::string을 리턴합니다. s와는 다른 새로운 인스턴스입니다.

11. ft_putchar_fd, ft_putnbr_fd: c libft와 동일합니다.

12. void ft_putstr_fd(const std::string &str, int fd);
    - 출력할 std::string을 첫 매개변수로 사용합니다. 

13. void ft_putendl_fd(const std::string &str, int fd);
    - ft_putstr_fd와 사용은 동일합니다. string 출력 후 개행을 출력합니다.

14. int ft_nbr_length(int n);
    - 새로 추가되었습니다. int 정수의 10진 숫자 형태의 자릿수를 리턴합니다.

15. int get_next_line(int fd, std::string &line);
    - 외부의 std::string 참조자 line을 받아 이를 변경하는 get_next_line입니다.