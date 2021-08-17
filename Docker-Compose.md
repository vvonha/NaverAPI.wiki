**`Docker Desktop - Setting - Experimental Features - Use Docker Compose V2`**
<img src="https://i0.wp.com/www.docker.com/blog/wp-content/uploads/2021/06/Screen-Shot-2021-06-29-at-2.17.03-PM.png" width="720" >  
**`Check Versions`**  
![docker_compose_version](https://user-images.githubusercontent.com/64326977/129655182-7a8cdd14-43fc-4829-b336-dbd25da6a954.PNG)  
**`Images`**  
![image](https://user-images.githubusercontent.com/64326977/129665918-4020d53c-88bf-4f78-93b1-dcb6bba3361e.png)  
**`Yaml file`**  
![image](https://user-images.githubusercontent.com/64326977/129666484-350ff15d-9612-4526-a84b-ad078fbfb89f.png)  
```python:docker-compose.yml
# docker-compose.yml
version: '3.4'

services:
        apiserver:
                image: apiserver:flask
                ports:
                        - "80:80"
                        # OR
                        # - target: 80       # Container Port
                        #   published: 80    # Public Host OS Port
                        #   protocol: tcp    # Protocol
        ubuntu20.04:
                image: ubuntu20.04:nginx
                ports:
                        - "443:443"
        # indent = 8
```
**`command`**  
`docker compose up`  
![image](https://user-images.githubusercontent.com/64326977/129666703-dbe21d83-3b0a-436d-89df-f19b9cd6a0c2.png)  
`docker compose down`  
![image](https://user-images.githubusercontent.com/64326977/129666801-645a1867-8c58-439e-aadd-a1534181d884.png)  