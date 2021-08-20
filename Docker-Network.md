**`Docker Network?`**
[가상네트워크의 종류]
![image](https://user-images.githubusercontent.com/52514883/130182624-1de51b48-34fe-40d2-a774-22b54f279b96.png)
- Host-Only: 외부와 단절된 내부 네트워크 구축하는 것으로 구성된 가상머신들끼리만 통신이 가능하다.
- NAT(Network Address Translation): 호스트 PC로부터 IP를 할당 받아 가상머신 프로그램이 자체 DHCP서버를 띄워 내부 네트워크 대역 할당 및 통신을 한다. 호스트 PC를 통해 외부 네트워크와 통신이 가늫하다.
- Bridge: 공유기로부터 IP를 할당 받아, 호스트PC와 동일한 네트워크 대역의 IP를 갖게 된다. 공유기를 통해 외부 네트워크와 통신이 가능하다.

-> 네트워크에서 브릿지란 간단히 말해서 컴퓨터 내부에 있는 가상 스위치 허브라고 보면 된다.

[Docker network drivers]
- Docker networking subsystem은 Network driver 들을 이용해 Container 간 연결을 쉽게할 수 있다. 여러 Network driver들은 기본으로 제공되며 Network driver는 다음과 같은 것들이 있다. 
- Bridge
- Host
- Overlay
- Macvlan
 -None
- Network plugins

[Docker network driver bridge]
- 도커에서의 브릿지는 주로 소프트웨어 브릿지를 의미한다. 
- 이 브릿지는 같은 브릿지에 연결된 컨테이너들끼리의 통신을 할 수 있게 해 주고, 브릿지에 연결되지 않은 컨테이너로부터는 고립시켜주는 역할을 한다.

[참고] https://developerin.tistory.com/18<br>
[참고] https://jangseongwoo.github.io/docker/docker_container_network/
[참고] https://mns010.tistory.com/20