# Authentication(인증)  

## 1. Authentication(인증) vs Authorization(인가)  

### 인증  
: 본인이 누구인지 확인(로그인)  
ex. 웹사이트 로그인 
### 인가  
: (인증된 사용자나 시스템이) 특정 리소스에 권한이 있는지 확인(등급 권한)  
즉, 인증 이후의 프로세스  
ex. 웹사이트 로그인해서 특정 웹 페이지 접근  

## 2. 웹 인증 종류  

### Cookie와 Session  
로그인 인증을 위해 쿠키와 세션 함께 사용  

- Cookie  
  - 클라이언트의 "브라우저"에 저장되는 데이터  
  - 사용자의 인증 정보나 session ID 저장  
![image](https://github.com/user-attachments/assets/66b353cb-b21f-4171-9f99-928fc9bbdca1)
![image](https://github.com/user-attachments/assets/0a2b01d6-9dcf-4747-8b9c-a26af74c1002)  
  <동작 방식>  
  - 클라이언트 -> 서버 : 요청 
  - 서버 -> 클라이언트 : 서버가 쿠키 생성해서 응답 
  - 클라이언트 -> 서버 : 쿠키와 함께 서버에 전송  

  <사용 예시>  
  - 로그인 시 ID, PW 저장하기 or 자동 입력

- Session  
  - 서버측에서 관리하며 로그인한 사용자를 식별하기 위한 기술  
  - 사용자가 로그인하면 서버측에 인증정보(ID, PW)와 session ID 저장  
  - 사용 예시) 로그아웃하기 전까지 로그인 유지  
  - 특징  
    - 보안 Good(정보는 모두 서버에)     
    - 별도 DB에 저장하기 때문에 사용자가 늘어나면 서버에 부하  

### Token  


 