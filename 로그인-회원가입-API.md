### 회원가입
**REQUEST**
```http
POST /api/user/signup
```
 - 프론트에서 accesstoken과함께 요청  

**RESPONSE**
```http
201 Created
```
 - 회원가입 성공  
 - betree 유저 생성, 로그인용 jwt token 반환
 
```http
401
```
 - 회원가입 실패
 - token 문제, 등등

```http
409
```
 - 이미 존재하는 회원

### 로그인


### 회원정보 수정

### TODO
수정을 회원정보 수정으로 한번에할지, 각각 따로 api가 필요할지?
- 랜덤메시지 리마인드
- 나무숲 비활성화
- 친구에게만 물받기