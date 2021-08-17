* Nginx의 default.conf 수정

> <p>upstream flask_uwsgi {</p>
> <p>    server flask:5000;    // flask는 Flask container 명</p>
> <p>}</p>
> <p>server {</p>
> <p>    listen 80;</p>
> <p>    server_name localhost;</p>
> <p>    location / {</p>
> <p>      include uwsgi_params;</p>
> <p>      uwsgi_pass flask_uwsgi;    // localhost 요청 시 Flask 컨테이너로 proxy pass</p>
> <p>    }</p>
> <p>}

