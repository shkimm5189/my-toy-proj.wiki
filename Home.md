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
## 0317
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



---
### 시나리오

- 로그인 on  - 메인화면(게시판)
- 로그인 off - 회원가입 - 메인화면(게시판) 

**상품 거래 방식**

- 판매자
    - 물건 등록
        - 경매 X
            1. 상품이름(제목)
            2. 사진
            3. 상품 설명
        - 경매 O
            
            +시작 금액, 입찰단위, 경매기간, 판매 금액(옵션)
             * 경매기간이 종료되면 최고가를 부른 구매자에게 판매
            
- 구매자
    - 게시판(전체)
        - 경매 O
            1. 입찰 금액 선택 → 거래성사 O → 채팅
        - 경매 X
            - 채팅



**거래완료 이후**  

거래완료 페이지 - 거래완료된 상품들 보여주기. 



**마이페이지 or 프로필**
- 사용자 : 나, 다른 누군가
  - 프로필 사진(버튼)
  - 닉네임(페이지)
  - 지역 인증(페이지)
  - 거래완료 내역(페이지 or 숫자만)
  - 판매 내역(페이지)
  - 구매 내역(숫자만)
  - 찜한 내역(페이지)

- 사용자 : 나
  - 로그아웃(버튼)

  - 프로필수정(버튼)

  - 회원탈퇴(버튼)



**회원가입**

- 닉네임

- 프로필 사진

- 지역인증(페이지)



**지역인증**

현재 위치 인식

지역은 2개만 인증 가능



**게시판(메인 화면)**

다같이~

-> 시나리오 링크
https://www.notion.so/0318-c0bed5308a0847388199c3d13aab5b4e#5e4c8ad2a0e7486a9d6571a9462edc02