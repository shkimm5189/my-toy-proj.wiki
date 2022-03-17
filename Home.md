# 중고 장터 웹 만들기 
## 0227
1. 로그인 기능
- 회원가입, 비밀 번호 찾기, Open API (구글, 카톡 연동)
2. 거래 기능
- { 상품 등록, 수정, 삭제, 검색(정렬) }

개발 패턴 - Spring MVC
네트워크 (기본) Http/https protocol  
MSA Native
Cloud / On-Premise Server
```
             Web Application Server  
Web Server - Web Application Server  - DB Server
             Web Application Server
```


TO-DO
---
3. 실시간 채팅 (멀티 스레딩)  
- 
4. 지역 설정 (브릿지) 웹 고유의 기능은 x

---
# Tool - FullStack

IDE : Intellij

Framework : Spring Boot(Version), JAVA(version), JS(React)-> BootStrap

DB : MySQL(8.0)  

Server : Linux 

Container : Docker, K8s

Deploy : jenkins

안다는 말은 남한테 설명 / 아무것도 안보고

Jin : JAVA 빌드 과정  
Liam : MVC, OOP
Down : SOLID (객체 지향 설계 5원칙)


---
리눅스
```
1. WSL -> Ubuntu 20.0.4
   MySQL 5.7 CLI

2. 시나리오 정하기 
> 1. 판매자가 물건을 등록
> 2. 구매자가 (1에서)등록된 물건 구매하는 방법 (결제는 Offline)

```

DB 논리 구현 끝나면 물리적 구현하고
-> 화면 기획서 
-> 개발 (화면 토대로 어떤 API가필요한지) ->.war (WAS)  
-> container(docker image) 
-> httpd(container) - WAS(container) - DB(container)  - ex) AWS (공용으로 접근할수있는) k8s 




-----
상품거래 방식 : 경매 - 최고가 선정 - 직거래
시나리오
1. 판매자 : 상품 정보 등록(최저 가격, 입찰 단위 금액 선정장터 웹 만들기 
## 0227
1. 로그인 기능
- 회원가입, 비밀 번호 찾기, Open API (구글, 카톡 연동)
2. 거래 기능
- { 상품 등록, 수정, 삭제, 검색(정렬) }

개발 패턴 - Spring MVC
네트워크 (기본) Http/https protocol  
MSA Native
Cloud / On-Premise Server
```
             Web Application Server  
Web Server - Web Application Server  - DB Server
             Web Application Server
```


TO-DO
---
3. 실시간 채팅 (멀티 스레딩)  
- 
4. 지역 설정 (브릿지) 웹 고유의 기능은 x

---
# Tool - FullStack

IDE : Intellij

Framework : Spring Boot(Version), JAVA(version), JS(React)-> BootStrap

DB : MySQL(8.0)  

Server : Linux 

Container : Docker, K8s

Deploy : jenkins

안다는 말은 남한테 설명 / 아무것도 안보고

Jin : JAVA 빌드 과정  
Liam : MVC, OOP
Down : SOLID (객체 지향 설계 5원칙)


---
리눅스
```
1. WSL -> Ubuntu 20.0.4
   MySQL 5.7 CLI

2. 시나리오 정하기 
> 1. 판매자가 물건을 등록
> 2. 구매자가 (1에서)등록된 물건 구매하는 방법 (결제는 Offline)

```

DB 논리 구현 끝나면 물리적 구현하고
-> 화면 기획서 
-> 개발 (화면 토대로 어떤 API가필요한지) ->.war (WAS)  
-> container(docker image) 
-> httpd(container) - WAS(container) - DB(container)  - ex) AWS (공용으로 접근할수있는) k8s 




---
### 0317
상품거래 방식 : 경매 - 최고가 선정 - 직거래
시나리오
1. 판매자 : 상품 정보 등록(시작 금액, 입찰단위, 경매기간(옵션), 판매 금액) 
2. 구매자들 : 금액 입력
3. 판매자 : 최고가에 거래
              (경매기간 O - 종료날짜에 최고가 알림
               경매기간 X - 판매자가 정한 일정 금액이상이 되면 알림)  알림 - 팝업/카카오톡 연동해 메세지 전송..?
           거래위치, 시간 정하기
4. 거래 완료 후 판매자는 거래 완료 표시


상품등록(모바일- ex:토스 시험접수)




