## PLUS 상세 정보 조회

> 선필 19.12.24

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|   GET   |  /claus/plus/detail    | PLUS 상세 정보 조회     |

#### 요청 헤더

```
Content-Type: application/json

```

#### 응답 바디

**성공**

```json
{
    "status": 200,
    "success": true,
    "message": "PLUS 상세 정보 조회 성공",
    "data": {

             "PLUS_IDX" : 1,
             "PLUS_IMG" : "www.aws.s3/23232/2222",
             "PLUS_TITLE" : "쇼핑이랑 커피를 같이하는 여기는!!",
             "PLUS_COMMENT" : "가끔 정말 위험한 단어들이 있다고 생각해요. 예를 들면 치킨이나 화장품, 여행, 쇼핑, 카페... 
언제나 나를 행복하게 만들어주는 이것들!!
이 중에서도 쇼핑과 카페가 더해졌다고 하니,, 혹시 여기는 나를 위한 공간이 아닐까?! " ,

             "PLUS_EDITOR_IMG" : "www.aws.s3/222/22",
             "PLUS_EDITOR_NAME": "빌리버",
             "PLUS_EDITOR_COMMENT" : "유니크한 공간을 찾아가 
                                     우리만의 특별한 장소로 기억하도록",
              "PLUS_CAFE_LIST" :[
 
              {
              "PLUS_CAFE_IDX" : 1,
              "PLUS_CAFE_COMMENT" : "그러니까 여기는.. 책도 팔고 화장품도 팔고 가구도 팔고 조명도 팔고 연필,노트 그리고 커피까지!? 
소규모 가구 브랜드로 시작했던 마켐엠이 복합문화공간 마켓엠 FLASK로  변신했다. ",
              "PLUS_CAFE_IMG_LIST " :[
                {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               ]
      
              },

              {
              "PLUS_CAFE_IDX" : 1,
              "PLUS_CAFE_COMMENT" : "그러니까 여기는.. 책도 팔고 화장품도 팔고 가구도 팔고 조명도 팔고 연필,노트 그리고 커피까지!? 
소규모 가구 브랜드로 시작했던 마켐엠이 복합문화공간 마켓엠 FLASK로  변신했다. ",
              "PLUS_CAFE_IMG_LIST " :[
                {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               ]
      
              },
              {
              "PLUS_CAFE_IDX" : 1,
              "PLUS_CAFE_COMMENT" : "그러니까 여기는.. 책도 팔고 화장품도 팔고 가구도 팔고 조명도 팔고 연필,노트 그리고 커피까지!? 
소규모 가구 브랜드로 시작했던 마켐엠이 복합문화공간 마켓엠 FLASK로  변신했다. ",
              "PLUS_CAFE_IMG_LIST " :[
                {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               {
                 "PLUS_CAFE_IMG_URI" : "www.aws.s3/123/2322"
                },
               ]
      
              }
           ]





            }
}
```

**실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "PLUS 상세 정보 조회 실패",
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