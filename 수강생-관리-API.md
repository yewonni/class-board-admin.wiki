# 수강생 목록 조회 API

**1. URL** : `GET /api/students`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 쿼리 파라미터 (선택)** :
- `page` (number): 페이지 번호 (기본값 1)
- `limit` (number): 한 페이지당 항목 수 (기본값 20)
- `isActive` (boolean): 활성 여부 필터
- `search` (string): 이름 또는 이메일 검색어

**[응답]**
- 성공 (200)  
```json
{
  "data": [
    {
      "id": 1,
      "name": "홍길동",
      "email": "hong@example.com",
      "joinDate": "2024-11-01T00:00:00.000Z",
      "isActive": true,
      "recentLectures": []
    }
  ],
  "pagination": { "page": 1, "limit": 20, "totalCount": 145 },
  "totalStudentsCount": 345
}
```

- 실패 (500)
```json
{ "message": "수강생 목록 조회 중 오류가 발생했습니다." }
```

- 비고: 최근 수강 정보는 포함되지 않음 (목록 단순 정보만 포함)


# 수강생 상세 조회 API

**1. URL** : `GET /api/students/{id}`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 경로 파라미터** : `id (number): 수강생 ID`

**[응답]**
- 성공 (200)  
```json
{
  "id": 1,
  "name": "홍길동",
  "email": "hong@example.com",
  "joinDate": "2024-11-01T00:00:00.000Z",
  "isActive": true,
  "recentLectures": [
    {
      "id": 101,
      "name": "React 입문",
      "startDate": "2024-12-10",
      "progress": "75%"
    }
  ]
}
```

- 실패 (404)
```json
{ "message": "수강생을 찾을 수 없습니다." }
```

- 실패 (500)
```json
{ "message": "수강생 조회 중 오류가 발생했습니다." }
```

- 비고: 최근 3개의 수강 강의 정보 포함


# 수강생 상태 수정 API

**1. URL** : `GET /api/students/{id}`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 경로 파라미터** : `id (number): 수강생 ID`   
**4. 요청 body** :   
```json
{ "isActive": true }
```

**[응답]**
- 성공 (200)  
```json
{
  "id": 1,
  "name": "홍길동",
  "email": "hong@example.com",
  "isActive": true,
}
```

- 실패 (404)
```json
{ "message": "isActive 필드는 boolean이어야 합니다." }

```

- 실패 (500)
```json
{ "message": "수강생 수정 중 오류가 발생했습니다." }

```

- 비고: 최근 3개의 수강 강의 정보 포함

