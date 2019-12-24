## CAFE COLLECTION 리스트 조회

> 선필 19.12.24

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|    GET   | /claus/my/cafe      | 찜한 카페 목록    |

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
    "message": "CAFE COLLECTION 리스트 조회 성공",
    "data": [
             {
              "CAFE_IDX" : 1,
              "CAFE_NAME" : "최가커피",
              "CAFE_IMG" : "www.aws.s3/12323/232",
              "CAFE_ADDRESS" : "서울시 광진구"
             },
             {
              "CAFE_IDX" : 1,
              "CAFE_NAME" : "최가커피",
              "CAFE_IMG" : "www.aws.s3/12323/232",
              "CAFE_ADDRESS" : "서울시 광진구"
             },
             {
              "CAFE_IDX" : 1,
              "CAFE_NAME" : "최가커피",
              "CAFE_IMG" : "www.aws.s3/12323/232",
              "CAFE_ADDRESS" : "서울시 광진구"
             },
             ]
}
```

**실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "CAFE COLLECTION 리스트 조회 실패",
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