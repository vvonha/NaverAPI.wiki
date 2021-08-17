
***
# Ubuntu 환경에서 Nginx 설치 

1. Nginx image pull
    * sudo docker pull nginx:latest


2. 이미지 확인
   * sudo docker images


3. 8080:80포트로 nginx 실행
   * docker run -name webserver -d -p 8080:80 nginx:latest
  (호스트의 8080포트와 Nginx 컨테이너 80포트를 연결)


![](http://media.vlpt.us/images/latte_h/post/af0b8834-76ce-4cd4-880b-01bc11fffe5a/image.png)


4. 프로세스 실행중 확인
    * sudo docker ps


   # 명령어 확인
*  --name : 컨테이너 이름 지정
*  -v : local에 있는 파일을 nginx 컨테이너 안의 파일과 mount
*   -d : 백그라운드에서 실행
*   -p : 포트설정( 호스트 포트 : 컨테이너 포트)



----------------------------------------

***

1. 테스트용 index.html 만들기
<html>
<body>
Hello Nginx with Docker!
</body>
</html>