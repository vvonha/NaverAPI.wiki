### Nginx 프록시 서버 구조
* 외부 요청 ↔︎ 웹 서버 ↔︎  WSGI ↔︎ WAS
![image](https://user-images.githubusercontent.com/52514883/129664325-f7e66e5c-a6ef-46f0-88c2-9aef39e21e4f.png)
> <p>클라이언트와 웹 서버는 80 port로 통신</p>
> <p>웹 서버와 WSGI는 5000 port로 통신</p>
> <p>uWSGI: 정적인 웹 서버(Apache / Nginx)와 python으로 작성된 Web Framework(Flask / Django) 사이의 통신을 도와주는 역할</p>
> <p>WSGI와 WAS는 소켓으로 통신</p>

* 전체 서버 구조(아래 그림에서는 Django 사용)<br>
![image](https://user-images.githubusercontent.com/52514883/129664673-33629d00-4f52-43df-afd0-9acde9699ee2.png)

***
### 프록시 방법: Socket 파일로 통신
![image](https://user-images.githubusercontent.com/52514883/129665478-5ed06227-8ed6-4be1-8c35-70ddec78ea5b.png)
![image](https://user-images.githubusercontent.com/52514883/129665512-fcb1554b-b762-4a2b-b04c-a38aef90c4fa.png)

***

### Nginx의 default.conf 수정
![image](https://user-images.githubusercontent.com/52514883/129663640-070aabd9-466e-47d6-a7ec-70949a038d64.png)

[참고] https://wpgur.tistory.com/76<br>
[참고] https://movefast.tistory.com/105
