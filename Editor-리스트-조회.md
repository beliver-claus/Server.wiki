## 홈화면 Editor 리스트 조회

> 선필 19.12.24

| 메소드 | 경로 | 설명 |
| ------ | ---- | ---- |
|     GET   |  /claus/plus/editor    |  홈화면 Editor 리스트 조회 |

#### 요청 헤더

```
Content-Type: application/json

```

#### 응답 바디

**Editor 리스트 조회 성공시**

```json
{
    "status": 200,
    "success": true,
    "message": "Editor 리스트 조회 성공",
    "data":  [
             {
                "PLUS_EDITOR_IDX" : 1,
                "PLUS_EDITOR_IMG" : "www.aws.s3/1232/2132",
                "PLUS_EDITOR_NAME" : "빌리버",
                "PLUS_EDITOR_COMMENT" : "안녕하세요"
              },
              {
                "PLUS_EDITOR_IDX" : 2,
                "PLUS_EDITOR_IMG" : "www.aws.s3/1232/2132",
                "PLUS_EDITOR_NAME" : "빌리버",
                "PLUS_EDITOR_COMMENT" : "안녕하세요"
              },   
              {
                "PLUS_EDITOR_IDX" : 3,
                "PLUS_EDITOR_IMG" : "www.aws.s3/1232/2132",
                "PLUS_EDITOR_NAME" : "빌리버",
                "PLUS_EDITOR_COMMENT" : "안녕하세요"
              },             
             ]
}
```

** 실패**

```json
{
    "status" : 404,
    "success": false,
    "message" : "Editor 리스트 조회 실패",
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