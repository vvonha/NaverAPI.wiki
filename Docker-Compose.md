`Docker Desktop - Setting - Experimental Features - Use Docker Compose V2`
<img src="https://i0.wp.com/www.docker.com/blog/wp-content/uploads/2021/06/Screen-Shot-2021-06-29-at-2.17.03-PM.png" width="720" >  
`Check Versions`  
![docker_compose_version](https://user-images.githubusercontent.com/64326977/129655182-7a8cdd14-43fc-4829-b336-dbd25da6a954.PNG)  
`yaml`
```yml:docker-compose.yml

version: '3.4'

services:
        apiserver:
                image: apiserver:flask
                ports:
                        - "80:80"
        ubuntu20.04:
                image: ubuntu20.04:nginx
                ports:
                        - "443:443"
        # indent = 8
```

