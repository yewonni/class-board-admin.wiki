# 알림 목록 조회 API

**1. URL** : `GET /api/notifications`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 쿼리 파라미터 (선택)**:
- `page` (number): 페이지 번호 (기본값 1)
- `limit` (number): 한 페이지당 항목 수 (기본값 20)
- `category` (string): 카테고리 필터 ("공지", "강의" 등)
- `isNew` (boolean): 새 알림 여부 필터 (`true` 또는 `false`)

**[응답]**
- 성공 (200):
```json
{
  "data": [
    {
      "id": 1,
      "message": "새로운 강의가 등록되었습니다.",
      "category": "강의",
      "date": "2025-07-28T14:00:00.000Z",
      "isNew": true
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalCount": 42
  }
}
```

- 실패 (400)
```json
{ "message": "유효하지 않은 category 값입니다." }
```

- 실패 (500)
```json
{ "message": "알림 목록 조회 중 오류가 발생했습니다." }
```

- 비고: 카테고리는 Category Enum 값 사용

# 알림 읽음 상태 변경 API

**1. URL** : `PATCH /api/notifications/{id}/read`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 경로 파라미터**: `id (number): 알림 ID`      
**4. 요청 body** : 
```json
{ "isNew": false }
```

**[응답]**
- 성공 (200):
```json
{
  "data": {
    "id": 1,
    "message": "새로운 강의가 등록되었습니다.",
    "category": "강의",
    "date": "2025-07-28T14:00:00.000Z",
    "isNew": false
  }
}
```

- 실패 (400)
```json
{ "message": "isNew 필드는 boolean 이어야 합니다." }
```

- 실패 (500)
```json
{ "message": "알림 읽음 상태 변경 중 오류가 발생했습니다." }
```

- 비고: isNew 필드는 true → false로 변경 시 읽음 처리됨

