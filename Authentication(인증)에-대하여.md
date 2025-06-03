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
    - ex. Set-Cookie: sessionId=abc123; Path=/; Domain=example.com;  
  - 클라이언트 -> 서버 : 자동으로 쿠키 포함하여 서버에 전송  
    - 단, 요청 URL이 Domain, Path 조건 만족하면  
  - 서버 -> 클라이언트 : 필요 시, 쿠키 값 업데이트해서 보내주기도 함   
  <사용 예시>  
  - 로그인 시 ID, PW 저장하기 or 자동 입력

- Session  
  - 서버 측에서 관리하며 로그인한 사용자를 식별하기 위한 기술  
  - 사용자가 로그인하면 서버 측에 인증 정보(ID, PW)와 session ID 저장  
![image](https://github.com/user-attachments/assets/3cce772a-5506-42dc-ac31-af9ac18dadca)

  <동작 방식>  
  - 클라이언트 -> 서버 : 로그인 성공시, 서버에서 session ID 생성하여 서버 측 DB에 저장  
  - 서버 -> 클라이언트 : Session ID 전달하며 클라이언트는 쿠키 사용해서 저장    
  - 클라이언트 -> 서버 : 요청시 Session ID가 함께 전달되며 서버 측에서 유저 정보와 맞는지 확인  
  <사용 예시>  
  - 로그아웃하기 전까지 로그인 유지  
  <특징>  
  - 보안 Good(정보는 모두 서버에)     
  - 별도 DB에 저장하기 때문에 사용자가 늘어나면 서버에 부하  

### Token  
- 서버에 부하가 생기는 세션 방식을 보완하기 위함  
- 로그인 시 서버가 암호화된 토큰을 발급하고 이를 클라이언트가 저장하여 요청마다 포함하여 보냄  
- JWT(JSON Web Token)이 널리 사용됨(JSON 형태)    

<JWT 구조>  
- "편지"라고 생각하기  
![image](https://github.com/user-attachments/assets/f8a1b55a-9d1e-4918-9eba-e1b6cda56372)
- 구조 : header.payload.signature로 구성  
- signature(서명)  
  - 서버 측에서 secret key를 가지고 있음  
  - 서버에서는 payload와 secret key를 사용하여 signature(서명) 만듦  
  - 클라이언트에서 보낸 JWT에서 아래 둘 비교하여 진위 판별    
    - JWT의 signature  
    - JWT의 payload와 서버측의 secret key로 만든 서명     


<특징>  
- Stateless : 서버가 상태 저장하지 않음  
- 보안 취약 : 토큰 탈취 시 위험  
  - 만료 시간 및 서명으로 위변조조 방지  


 