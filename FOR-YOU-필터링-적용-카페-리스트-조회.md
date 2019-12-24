## FOR YOU 필터링 적용 카페 리스트 조회

> 선필 19.12.24

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|    GET   |  	/claus/foryou?keyword= &keyword= & keyword= & keyword=    | 최대 4개로 필터링 하여 카페 조회  |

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
    "message": "FOR YOU 필터링 적용 카페 리스트 조회 성공",
    "data": [
            {
             "CAFE_IDX" :1 ,
             "CAFE_NAME" : "알프스",
             "CAFE_ADDRESS" : "마포구 연남동",
             "CAFE_IMG_LIST" : [
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
             ],
            "CAFE_TAG_LIST" : [
              {
                "TAG_NAME" : "한옥",
                "TAG_IMG"  : "www.aws.s3/22/2222"
              },
              {
                "TAG_NAME" : "플라워",
                "TAG_IMG"  : "www.aws.s3/22/2222"
              },
             ]
            },
            {
             "CAFE_IDX" :1 ,
             "CAFE_NAME" : "알프스",
             "CAFE_ADDRESS" : "마포구 연남동",
             "CAFE_IMG_LIST" : [
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
             ],
            "CAFE_TAG_LIST" : [
              {
                "TAG_NAME" : "한옥",
                "TAG_IMG"  : "www.aws.s3/22/2222"
              },
              {
                "TAG_NAME" : "플라워",
                "TAG_IMG"  : "www.aws.s3/22/2222"
              },
             ]
            },

            {
             "CAFE_IDX" :1 ,
             "CAFE_NAME" : "알프스",
             "CAFE_ADDRESS" : "마포구 연남동",
             "CAFE_IMG_LIST" : [
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
              {
               "CAFE_IMG_URI" : "wwww.aws.s3/2323/23232"
              },
             ],
            "CAFE_TAG_LIST" : [
              {
                "TAG_NAME" : "한옥",
                "TAG_IMG"  : "www.aws.s3/22/2222"
              },
              {
                "TAG_NAME" : "플라워",
                "TAG_IMG"  : "www.aws.s3/22/2222"
              },
             ]
            },
            ]
}
```

**실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "FOR YOU 필터링 적용 카페 리스트 조회 실패",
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