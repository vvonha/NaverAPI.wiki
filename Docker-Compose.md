**`Docker Compose?`**  
> 다중 컨테이너 도커 애플리케이션을 정의하고 동작하게 해주는 툴이다.  
> YAML 파일로 작성되어지며 작성된 yaml 파일을 읽어 들여  
> 모든 서비스에 대한 생성 및 시작을 하나의 명령어로 실행할 수 있다.

**`Docker Desktop - Setting - Experimental Features - Use Docker Compose V2`**
> <img src="https://i0.wp.com/www.docker.com/blog/wp-content/uploads/2021/06/Screen-Shot-2021-06-29-at-2.17.03-PM.png" width="720" >  
**`Check Versions`**  
> ![docker_compose_version](https://user-images.githubusercontent.com/64326977/129655182-7a8cdd14-43fc-4829-b336-dbd25da6a954.PNG)  

**`Images`**  
> ![image](https://user-images.githubusercontent.com/64326977/129665918-4020d53c-88bf-4f78-93b1-dcb6bba3361e.png)  

**`Yaml file`**  
> ![image](https://user-images.githubusercontent.com/64326977/129666484-350ff15d-9612-4526-a84b-ad078fbfb89f.png)  
> ```python:docker-compose.yml
> # docker-compose.yml
> version: '3.4'
> 
> services:
>         apiserver:
>                 image: apiserver:flask
>                 ports:
>                         - "80:80"
>                         # OR
>                         # - target: 80       # Container Port
>                         #   published: 80    # Public Host OS Port
>                         #   protocol: tcp    # Protocol
>         ubuntu20.04:
>                 image: ubuntu20.04:nginx
>                 ports:
>                         - "443:443"
>         # indent = 8
> ```

**`Command`**  
> `docker compose up`  
> ![image](https://user-images.githubusercontent.com/64326977/129666703-dbe21d83-3b0a-436d-89df-f19b9cd6a0c2.png)  
> `docker compose down`  
> ![image](https://user-images.githubusercontent.com/64326977/129666801-645a1867-8c58-439e-aadd-a1534181d884.png)  

**`References`**  
> [도커 컴포즈가 무엇이고 어떻게 실행하는 것일까](https://sudarlife.tistory.com/entry/docker-compose-%EB%8F%84%EC%BB%A4-%EC%BB%B4%ED%8F%AC%EC%A6%88%EA%B0%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B2%83%EC%9D%BC%EA%B9%8C)