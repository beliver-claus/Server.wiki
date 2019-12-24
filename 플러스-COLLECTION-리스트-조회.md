## 플러스 COLLECTION 리스트 조회

> 선필 19.12.24

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|  GET      | claus/my/plus     | 북마크 등록 플러스 콘텐츠 리스트 조회     |

#### 요청 헤더

```
Content-Type: application/json
token : 토큰값
```

#### 응답 바디

**성공**

```json
{
    "status": 200,
    "success": true,
    "message": "플러스 COLLECTION 리스트 조회 성공",
    "data": [
           {
            "PLUS_IMG" :"www.aws.s3/1323/232",
            "PLUS_IDX" :1,
            "PLUS_TITLE" : "제목",
            "PLUS_EDITOR_NAME" : "이름"
            },
           {
            "PLUS_IMG" :"www.aws.s3/1323/232",
            "PLUS_IDX" :2,
            "PLUS_TITLE" : "제목",
            "PLUS_EDITOR_NAME" : "이름"
            },
           {
            "PLUS_IMG" :"www.aws.s3/1323/232",
            "PLUS_IDX" :3,
            "PLUS_TITLE" : "제목",
            "PLUS_EDITOR_NAME" : "이름"
            }
            ]
}
```

**실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "플러스 COLLECTION 리스트 조회 실패",
    "data" : null
}
```

**DB 에러**

```json
{
    "status" : 600,
    "success": false,
    "message" : "데이터베이스 에러",
    "data" : null
}
```

**INTERNAL SERVER ERROR**

```json
{
    "status" : 500,
    "success": false,
    "message" : "서버 내부 에러",
    "data" : null
}
```