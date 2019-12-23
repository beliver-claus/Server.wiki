## 

> 

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

#### 요청 헤더

```
Content-Type: application/json,
token : 토큰 값

```

#### 응답 바디

**검색 키워드 리스트 조회 성공시**

```json
{
    "status": 200,
    "success": true,
    "message": " ",
    "data":
}
```

** 실패**

```json
{
    "status" : 404,
    "message" : " ",
    "data" : null
}
```

**DB 에러**

```json
{
    "status" : 600,
    "message" : "데이터베이스 에러",
    "data" : null
}
```

**INTERNAL SERVER ERROR**

```json
{
    "status" : 500,
    "message" : "서버 내부 에러",
    "data" : null
}
```