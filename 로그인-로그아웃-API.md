# 로그인 API

**1. URL** : `POST /auth/login`  
**2. 헤더** : `Content-Type: application/json`  
**3. 요청 Body**  
  ```json
  { "email": "string", "password": "string" }
```

**[응답]**
 - 성공 (200)
 ```json
 { "message": "success", "accessToken": "token" }
```
 - 실패 (400, 401 등)

```json
{ "message": "오류 메시지" }
```

- 비고: Refresh Token은 httpOnly 쿠키로 발급, Access Token 15분 유효


# 로그아웃 API

**1. URL** : `POST /auth/logout`  
**2. 헤더** : 없음  
**3. 요청 Body** : 없음

**[응답]**  
- 성공 (200) 
```json
{ "message": "로그아웃 되었습니다." }
```

- 비고: 클라이언트에 저장된 refreshToken 쿠키를 삭제하여 로그아웃 처리


# 리프레시 토큰 갱신 API

**1. URL** : `POST /auth/refresh`  
**2. 헤더** : 없음  
**3. 요청 Body** : 없음  
※ 요청 시 HttpOnly 쿠키에 저장된 refreshToken 자동 포함됨

**[응답]**  
- 성공 (200) 
```json
{ "accessToken": "새로운_access_token" }
```

- 실패 (401)
```json
{ "message": "Refresh token이 없습니다." }
```

```json
{ "message": "Refresh token이 유효하지 않습니다." }
```

- 비고: refreshToken 유효 시 새로운 accessToken 발급  
       refreshToken은 HttpOnly 쿠키에 저장되어 클라이언트에서 직접 접근 불가
