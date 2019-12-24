## 

> 

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|   GET    |   /claus/plus   |  홈화면 PLUS 리스트 조회 성공    |

#### 요청 헤더

```
Content-Type: application/json


```

#### 응답 바디

**PLUS 리스트 조회 성공시**

```json
{
    "status": 200,
    "success": true,
    "message": "PLUS 리스트 조회 성공",
    "data":[
             {
                "PLUS_IDX" : 1,
                "PLUS_IMG" : "www.aws.s3/123232/232",
                "PLUS_TITLE" : "카페는 사진 찍으러 가는거 아니었나요?",
                "PLUS_SUMMARY" :"요즘따라 셀카가 마음에 들지 않던 이유 
                 그거 다.. 조명때문에요 이리오세요:)",
                "PLUS_EDITOR" : "세은"  
             },
             {
                "PLUS_IDX" : 2,
                "PLUS_IMG" : "www.aws.s3/123232/232",
                "PLUS_TITLE" : "카페는 사진 찍으러 가는거 아니었나요?",
                "PLUS_SUMMARY" :"요즘따라 셀카가 마음에 들지 않던 이유 
                 그거 다.. 조명때문에요 이리오세요:)",
                "PLUS_EDITOR" : "세은"    
             },
             {
                "PLUS_IDX" : 3,
                "PLUS_IMG" : "www.aws.s3/123232/232",
                "PLUS_TITLE" : "카페는 사진 찍으러 가는거 아니었나요?",
                "PLUS_SUMMARY" :"요즘따라 셀카가 마음에 들지 않던 이유 
                 그거 다.. 조명때문에요 이리오세요:)",
                "PLUS_EDITOR" : "세은"    
             }
            ]
}
```

** 실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "PLUS 리스트 조회 실패",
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