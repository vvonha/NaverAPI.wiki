1. Docker Container를 활용하여 web, was 서버를 구축하고 도커 네트워크 기능을 통해 서로 연결
2. local PC에서 브라우저를 통해 검색어 입력 후 트렌드, 워드 클라우드 생성

## 1. Web Server와 WAS의 차이
![](https://gmlwjd9405.github.io/images/web/webserver-vs-was1.png)

### 1) Web Server
* Web Server의 개념
> * 소프트웨어와 하드웨어로 구분된다.
> 1. 하드웨어<br>
> &emsp; - Web 서버가 설치되어 있는 컴퓨터
> 2. 소프트웨어<br>
> &emsp; - 웹 브라우저 클라이언트로부터 HTTP 요청을 받아 정적인 컨텐츠(.html .jpeg .css 등)를 제공하는 컴퓨터 프로그램

* Web Server의 기능
> * HTTP 프로토콜을 기반으로 하여 클라이언트(웹 브라우저 또는 웹 크롤러)의 요청을 서비스 하는 기능을 담당한다.
> * 요청에 따라 아래의 두 가지 기능 중 적절하게 선택하여 수행한다.
> 1. 기능 1<br>
> &emsp; - 정적인 컨텐츠 제공<br>
> &emsp; - WAS를 거치지 않고 바로 자원을 제공한다.
> 2. 기능 2<br>
> &emsp; - 동적인 컨텐츠 제공을 위한 요청 전달<br>
> &emsp; - 클라이언트의 요청(Request)을 WAS에 보내고, WAS가 처리한 결과를 클라이언트에게 전달(응답, Response)한다.<br>
> &emsp; - 클라이언트는 일반적으로 웹 브라우저를 의미한다.

* Web Server의 예
> * Ex) Apache Server, Nginx, IIS(Windows 전용 Web 서버) 등

***

### 2) WAS(Web Application Server)
* WAS의 개념
> * DB 조회나 다양한 로직 처리를 요구하는 동적인 컨텐츠를 제공하기 위해 만들어진 Application Server
> * HTTP를 통해 컴퓨터나 장치에 애플리케이션을 수행해주는 미들웨어(소프트웨어 엔진)이다.
> * “웹 컨테이너(Web Container)” 혹은 “서블릿 컨테이너(Servlet Container)”라고도 불린다.<br>
> &emsp; - Container란 JSP, Servlet을 실행시킬 수 있는 소프트웨어를 말한다.<br>
> &emsp; - 즉, WAS는 JSP, Servlet 구동 환경을 제공한다.

* WAS의 역할
> * WAS = Web Server + Web Container
> * Web Server 기능들을 구조적으로 분리하여 처리하고자하는 목적으로 제시되었다.<br>
> &emsp; - 분산 트랜잭션, 보안, 메시징, 쓰레드 처리 등의 기능을 처리하는 분산 환경에서 사용된다.<br>
> &emsp; - 주로 DB 서버와 같이 수행된다.
> * 현재는 WAS가 가지고 있는 Web Server도 정적인 컨텐츠를 처리하는 데 있어서 성능상 큰 차이가 없다.

* WAS의 주요 기능
> * 프로그램 실행 환경과 DB 접속 기능 제공
> * 여러 개의 트랜잭션(논리적인 작업 단위) 관리 기능
> * 업무를 처리하는 비즈니스 로직 수행

* WAS의 예
> * Ex) Tomcat, JBoss, Jeus, Web Sphere 등

***

### 3) Web Service Architecture
![image](https://user-images.githubusercontent.com/52514883/129668374-1bbd7cb9-ee5f-43ae-8eb6-351071488ffb.png)
* 다양한 구조를 가질 수 있다.
> * Client -> Web Server -> DB
> * Client -> WAS -> DB
> * Client -> Web Server -> WAS -> DB

* 3번 구조의 동작과정
> 1. Web Server는 웹 브라우저 클라이언트로부터 HTTP 요청을 받는다.
> 2. Web Server는 클라이언트의 요청(Request)을 WAS에 보낸다.
> 3. WAS는 관련된 Servlet을 메모리에 올린다.
> 4. WAS는 web.xml을 참조하여 해당 Servlet에 대한 Thread를 생성한다. (Thread Pool 이용)
> 5. HttpServletRequest와 HttpServletResponse 객체를 생성하여 Servlet에 전달한다.<br>
> &emsp; 5-1. Thread는 Servlet의 service() 메서드를 호출한다.<br>
> &emsp; 5-2. service() 메서드는 요청에 맞게 doGet() 또는 doPost() 메서드를 호출한다.<br>
> &emsp; - protected doGet(HttpServletRequest request, HttpServletResponse response)
> 6. doGet() 또는 doPost() 메서드는 인자에 맞게 생성된 적절한 동적 페이지를 Response 객체에 담아 WAS에 전달한다.
> 7. WAS는 Response 객체를 HttpResponse 형태로 바꾸어 Web Server에 전달한다.
> 8. 생성된 Thread를 종료하고, HttpServletRequest와 HttpServletResponse 객체를 제거한다.

***

## 2. Flask vs Flask + Nginx
### 1) Flask는 혼자 작동되는데 왜 다른 서버르 써야할까?
![image](https://user-images.githubusercontent.com/52514883/129668867-269e9a88-9e64-441e-97ea-25230f87b10a.png)
<p>디버깅 모드를 해제하고 Flask 앱을 실행시키면 위와 같은 문구가 뜬다.(구 버전의 경우, 안뜰 수도 있음) </p>
<p>WARNING 문구는 지금 현재 가동되고 있는 서버를 운영 환경으로 사용하지 말라는 뜻으로, 플라스크에서 쉽게 디버깅을 할 수 있도록  테스트 서버를 제공해줬을 뿐, 이걸 실제 환경에서 사용하지는 말라는 뜻이다.</p>
<p>이걸 해결하기 위해  보통 Python에서 사용되는 웹 프레임워크들은 WSGI를 사용하여 웹 어플리케이션을 구축하고 거기에 Nginx나 Apache같은 웹 서버를 통해 서비스를 배포하게 된다. </p>

### 2) Flask를 서버로 사용할 수 있는 방법
1) Flask를 단독 웹서버를 사용하는 법. 
2) 기존 웹서버 (apapache, nginx)에 Flask 서버를 추가하는 방법. 

<p>작동방식을 간단히 정리하면 이와같다.</p>
<p>1)번의 경우 : [요청] -> 웹서버(flask) -> 프로그램 실행 -> 결과리턴</p>
<p>2)번의 경우 : [요청] -> 웹서버 (Nginx) -> 어플리케이션 서버(flask) -> 프로그램 실행 -> 결과리턴 (역순)</p>

<p>두 방식의 차이는 Flask를 단독으로 사용 하느냐, 기존 웹서버의 어플리케이션 서버로 연결해서 사용하느냐의 차이이다.</p>

<p>[참고] https://gmlwjd9405.github.io/2018/10/27/webserver-vs-was.html</p>
<p>[참고] https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=shino1025&logNo=221364012478</p>
<p>[참고] https://art-it.tistory.com/13</p>