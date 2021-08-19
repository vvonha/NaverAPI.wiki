# 구성

![esfsefes](https://user-images.githubusercontent.com/64204025/130034654-e00974fd-3736-4140-a5c9-5ec60dd0ea07.PNG)





# WSGI : web과 was간 proxy 서버 역할  
1.	세션, 쿠키, 라우팅, 등 수행 	
       * 호출된 url에 대한 라우팅 기능
       * 하나의 프로세스에서 다중 어플리케이션 동작하도록 처리
2.	WSGI 서버는 많은 요청을 동시에 처리할 수 있도록 설계.
3.	Nginx에서 들어오는 요청을 Application과 호환되도록 번역
4.	App의 WSGI 응답을 적절한 http 응답으로 변환
5.	보안 약점: ex) DOS에 취약 ( Nginx 에서 차단 가능)

 *  Nginx 보안 설정 종류
    - SSL 지원    
    - HTTP Method 제한 설정 
    - 웹 서버 버전 노출 제한
    - 서버 에러메시지 설정

***

-------------------------------------------------
왜 Web server가 직접 Application으로 연결하지 않고 WSGI를 거치는가
1. 유연성
- 개발자는 웹서버를 바꿔도 웹 어플리케이션의 코드를 수정할 필요가 없다.
- WSGI를 중간에 바꾸더라도 상관이 없다(Green Unicorn -> uWSGI)
- 즉, 사용자가 상황에 맞는 스택으로 쉽게 쉽게 바꿀 수 있다.

2. 확장성
- 웹서버는 수많은 건의 request가 들어오면 wsgi 서버를 통해 요청을 분산시킵니다					
