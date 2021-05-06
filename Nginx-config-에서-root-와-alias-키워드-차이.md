https://ohgyun.com/556


============================================================================


root: location 으로 넘어온 부분을 root로 설정한 경로에 추가한다.
alias: location 에 매칭된 부분을 제거하고, alias 로 설정한 경로에서 찾는다.

  location /static/ {
    root /var/www/app/static;
    autoindex off;
  }

/var/www/app/static/static 경로에서 찾는다.

  location /static/ {
    alias /var/www/app/static/;
    autoindex off;
  }

/var/www/app/static/ 에서 찾는다.