Welcome to the Webserv wiki!

## [Subject]
### Mandatory
<img src="https://user-images.githubusercontent.com/81025416/177487823-e6fb46c4-54e1-4abb-b812-75a238d6dece.png">

## [Requirement]
* 프로그램은 configuration 파일을 인수로 사용해야 함
* 클라이언트와 서버 간의 모든 I/O 작업은 kqueue()만 사용해야 함
* polling은 읽기 및 쓰기를 동시에 확인해야 하며 