# 전체 평균 진행률 조회 API

**1. URL** : `GET /api/dashboard/progress`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 요청 Body** : 없음  

**[응답]**  
- 성공 (200)
```json
{ "averageProgress": 82 }
``` 

- 실패 (500)
```json
{ "message": "진행율 조회 중 오류가 발생했습니다." }
```

# 월별 신규 수강생 수 조회 API

**1. URL** : `GET /api/dashboard/students/monthly`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 요청 Body** : 없음  

**[응답]**  
- 성공 (200)
```json
[
  { "month": "2024-11", "count": 3 },
  { "month": "2024-12", "count": 5 },
]

``` 

- 실패 (500)
```json
{ "message": "월별 수강생 수 조회 중 오류 발생" }
```

# 강의별 평균 진행률 조회 API

**1. URL** : `GET /api/dashboard/progress/course`  
**2. 헤더** : `Authorization: Bearer {accessToken}`  
**3. 요청 Body** : 없음  

**[응답]**  
- 성공 (200)
```json
[
  {
    "lectureId": 1,
    "lectureTitle": "JavaScript 기초",
    "avgProgress": 76
  },
  {
    "lectureId": 2,
    "lectureTitle": "React 심화",
    "avgProgress": 89
  }
]


``` 

- 실패 (500)
```json
{ "message": "강의별 진행률 조회 중 오류가 발생했습니다." }

```

