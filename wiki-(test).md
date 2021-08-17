Flask with Docker, uwsgi
wsgi를 사용한 Flask

wsgi는 CGI(Common Gateway Interface)의 일종으로, web이 이제 막 걸음마 단계를 시작했을 적에 CGI는 수많은 언어에서 문제 없이 작동한다는 이유로(애초에 CGI 외에 다른 선택권이 없기도 했다) 기하급수적으로 사용량이 증가했다. 하지만 CGI는 너무 느리고 제한사항도 많았을 뿐더러, python app에서는 CGI, mod_python, Fast CGI 등등 만을 사용했다. wsgi는 이와중에 프레임워크의 웹서버로, route web에서는 표준 인터페이스로 개발되었다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fuxk0k%2FbtqE7BgG9HC%2FkSX7Qoexogy2H5WB40YKn0%2Fimg.png)

엔드포인트(End-Point)인 유저 혹은 요청의 주체가 서버에 Request를 보내면, 처리 후 응답해 주는 프로세스이다.
그 중 가운데에 있는 서버는 물리적 서버의 개념도 있지만, 소프트웨어적인 서버로도 생각 할 수 있다.

https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FmfLwF%2FbtqE7Bnt0Gm%2FKgxPiess78FAfa4oPkXkh0%2Fimg.png

Flask가 적용되는 대부분의 서버들은 위와 같은 형태로 구성이 되어있다.