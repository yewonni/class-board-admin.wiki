# 강의 목록 조회 API

**1. URL** : `GET /api/courses`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 쿼리 파라미터 (선택)** :
- `page` (number): 페이지 번호 (기본값 1)
- `limit` (number): 한 페이지당 항목 수 (기본값 20)
- `status` (string): 강의 상태 (예: "예정", "진행중", "종료" 등)
- `search` (string): 강의명 검색어

**[응답]**
- 성공 (200)
```json
{
  "data": [
    {
      "id": 1,
      "title": "React 완전정복",
      "instructor": "김개발",
      "openDate": "2024-09-01T00:00:00.000Z",
      "status": "OPEN",
      "studentCount": 25
    }
  ],
  "pagination": { "page": 1, "limit": 20, "totalCount": 35 },
  "totalLecturesCount": 60
}
```

- 실패 (500)
```json
{ "message": "강의 목록 조회 중 오류가 발생했습니다." }
```

# 강의 상세 조회 API

**1. URL** : `GET /api/courses/{id}`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 경로 파라미터** : `id (number): 강의 ID` 

**[응답]**
- 성공 (200)
```json
{
  "id": 1,
  "title": "React 완전정복",
  "instructor": "김개발",
  "openDate": "2024-09-01T00:00:00.000Z",
  "status": "OPEN",
  "studentCount": 25,
  "progress": "72%",
  "students": [
    {
      "id": 101,
      "name": "홍길동",
      "email": "hong@example.com"
    }
  ]
}

```

- 실패 (404)
```json
{ "message": "강의를 찾을 수 없습니다." }
```

- 실패 (500)
```json
{ "message": "강의 조회 중 오류가 발생했습니다." }
```

# 강의 상태 변경 API

**1. URL** : `PUT /api/courses/{id}`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 경로 파라미터** : `id (number): 강의 ID`      
**4. 요청 Body** : 
```json
{ "status": "종료" }
```

**[응답]**
- 성공 (200)
```json
{
  "id": 1,
  "title": "React 완전정복",
  "status": "종료",
}

```

- 실패 (400)
```json
{ "message": "유효한 강의 상태를 입력해주세요." }
```

- 실패 (500)
```json
{ "message": "강의 상태 변경 중 오류가 발생했습니다." }
```

- 비고: status는 Enum 값이어야 하며, 유효한 상태 목록은 LectureStatus 기준








