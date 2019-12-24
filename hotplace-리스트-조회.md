## 홈화면 hotplace 리스트 조회

> 선필 19.12.24

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|   GET  | /claus/hotplace |  홈화면 hotplace 리스트 조회   |

#### 요청 헤더

```
Content-Type: application/json,

```

#### 응답 바디

**hotplace 리스트 조회 성공시**

```json
{
    "status": 200,
    "success": true,
    "message": "hotplace 리스트 조회 성공",
    "data": [
             {
              "HOT_PLACE_IDX" : 1,
              "HOT_PLACE_IMG" :  "www.aws.s3/123213/232",
              "HOT_PLACE_NAME" : "연남동"
             },             
             {
              "HOT_PLACE_IDX" : 2,
              "HOT_PLACE_IMG" :  "www.aws.s3/123213/232",
              "HOT_PLACE_NAME" : "이태원"
             },             {
              "HOT_PLACE_IDX" : 3,
              "HOT_PLACE_IMG" :  "www.aws.s3/123213/232",
              "HOT_PLACE_NAME" : "가로수길"
             }
            ]
}
```

** 실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "hotplace 리스트 조회 실패",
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