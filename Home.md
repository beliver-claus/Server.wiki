# CLAUS API 정리



## 홈



| 기능                  | CRUD | URI                    |
| --------------------- | ---- | ---------------------- |
| [홈화면 검색 기능](https://github.com/beliver-claus/Server/wiki/%ED%99%88%ED%99%94%EB%A9%B4-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5)      | GET  | /claus/search?keyword= |
| [인기 카페 리스트 조회](https://github.com/beliver-claus/Server/wiki/%EC%9D%B8%EA%B8%B0-%EC%B9%B4%ED%8E%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | GET  | /claus/cafe/popular    |
| [PLUS 리스트 조회](https://github.com/beliver-claus/Server/wiki/PLUS-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)      | GET  | /claus/plus            |
| [Editor 리스트 조회](https://github.com/beliver-claus/Server/wiki/Editor-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)    | GET  | /claus/plus/editor     |
| [hotplace 리스트 조회](https://github.com/beliver-claus/Server/wiki/hotplace-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)  | GET  | /claus/hotplace        |



## 검색

| 기능               | CRUD | URI                    |
| ------------------ | ---- | ---------------------- |
| [검색화면 검색 기능](https://github.com/beliver-claus/Server/wiki/%ED%99%88%ED%99%94%EB%A9%B4-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5) | GET  | /claus/search?keyword= |
|[북마크 수정](https://github.com/beliver-claus/Server/wiki/%EB%B6%81%EB%A7%88%ED%81%AC-%EC%88%98%EC%A0%95-%EA%B8%B0%EB%8A%A5)     |  PUT        | /claus/cafe/bookmark?cafeId=        |




## 카페 상세보기



| 기능                  | CRUD | URI                        |
| --------------------- | ---- | -------------------------- |
| [CAFE 상세 정보](https://github.com/beliver-claus/Server/wiki/%EC%B9%B4%ED%8E%98-%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)        | GET  | /claus/cafe/info?cafeId=   |
| [CAFE 리뷰 리스트 조회](https://github.com/beliver-claus/Server/wiki/%EC%B9%B4%ED%8E%98-%EB%A6%AC%EB%B7%B0-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | GET  | /claus/cafe/review?cafeId= & count =  |
| [주변 CAFE LIST](https://github.com/beliver-claus/Server/wiki/%EC%A3%BC%EB%B3%80-%EC%B9%B4%ED%8E%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)        | GET  | /claus/cafe/near?cafeId=   |
|[북마크 수정](https://github.com/beliver-claus/Server/wiki/%EB%B6%81%EB%A7%88%ED%81%AC-%EC%88%98%EC%A0%95-%EA%B8%B0%EB%8A%A5)     |  PUT        | /claus/cafe/bookmark?cafeId=        |


## 리뷰

| 기능                 | CRUD | URI                           |
| -------------------- | ---- | ----------------------------- |
| [인기리뷰 리스트 조회](https://github.com/beliver-claus/Server/wiki/%EC%9D%B8%EA%B8%B0-%EB%A6%AC%EB%B7%B0-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | GET  | /claus/review/popular         |
| [최신리뷰 리스트 조회](https://github.com/beliver-claus/Server/wiki/%EC%B5%9C%EC%8B%A0-%EB%A6%AC%EB%B7%B0-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | GET  | /claus/review/recent          |
| [리뷰 상세 조회](https://github.com/beliver-claus/Server/wiki/%EB%A6%AC%EB%B7%B0-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)       | GET  | /claus/review/info?reviewId=? |
| [리뷰 작성](https://github.com/beliver-claus/Server/wiki/%EB%A6%AC%EB%B7%B0-%EB%93%B1%EB%A1%9D)            | POST | /claus/review                 |
| [리뷰 수정](https://github.com/beliver-claus/Server/wiki/%EB%A6%AC%EB%B7%B0-%EC%88%98%EC%A0%95)            | PUT  | /claus/review                 |
| [리뷰 신고](https://github.com/beliver-claus/Server/wiki/%EB%A6%AC%EB%B7%B0-%EC%8B%A0%EA%B3%A0)            | POST | /claus/review/report          |






## 위치

| 기능                   | CRUD | URI                                           |
| ---------------------- | ---- | --------------------------------------------- |
| 위치로  주변 카페 검색 | GET  | /claus/location/search?logitude= & latitude = |



## FOR YOU
|     기능             |   CRUD        |    URI   |
|---------------------|---------------|----------|
|  [FOR YOU 필터링 적용 카페 리스트 조회](https://github.com/beliver-claus/Server/wiki/FOR-YOU-%ED%95%84%ED%84%B0%EB%A7%81-%EC%A0%81%EC%9A%A9-%EC%B9%B4%ED%8E%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)   |  GET             |   /claus/foryou?keyword= &keyword= & keyword= & keyword=      |



## 스토어  ==> 결제 모듈 사용시정의 할 수 있어 따로 문서화 안함 

| 기능                                      | CRUD | URI                                 |
| ----------------------------------------- | ---- | ----------------------------------- |
| 카테고리별 카페에서 판매 항목 리스트 조회 | GET  | /claus/store?cafeId= & categoryId = |
| 판매 항목 상세 조회                       | GET  | /claus/store?itemId =               |
| 구매하기                                  | POST | /claus/store                        |
|                                           |      |                                     |



## 마이페이지

| 기능                          | CRUD | URI  |
| ----------------------------- | ---- | ---- |
| [내 정보 조회](https://github.com/beliver-claus/Server/wiki/%EB%82%B4-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)                 | GET  |   /claus/my/info    |
| [내가 쓴 리뷰 조회](https://github.com/beliver-claus/Server/wiki/%EB%82%B4%EA%B0%80-%EC%93%B4-%EB%A6%AC%EB%B7%B0-%EC%A1%B0%ED%9A%8C)            | GET  |  /claus/my/review    |
| [플러스 COLLECTION 리스트 조회](https://github.com/beliver-claus/Server/wiki/%ED%94%8C%EB%9F%AC%EC%8A%A4-COLLECTION-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | GET  |  /claus/my/plus    |
| [CAFE COLLECTION 리스트 조회](https://github.com/beliver-claus/Server/wiki/CAFE-COLLECTION-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) | GET  |/claus/my/cafe      |
| [현재 스탬프 현황 조회](https://github.com/beliver-claus/Server/wiki/%ED%98%84%EC%9E%AC-%EC%8A%A4%ED%83%AC%ED%94%84-%ED%98%84%ED%99%A9-%EC%A1%B0%ED%9A%8C)         | GET  | /claus/my/stamp      |
| [스탬프 적립 내역 조회](https://github.com/beliver-claus/Server/wiki/%EC%8A%A4%ED%83%AC%ED%94%84-%EC%A0%81%EB%A6%BD-%EB%82%B4%EC%97%AD-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)         | GET  | /claus/my/stamp/detail   |
| [쿠폰 내역 조회](https://github.com/beliver-claus/Server/wiki/%EC%BF%A0%ED%8F%B0-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C)               | GET  |/claus/my/coupon      |

## 플러스

| 기능                          | CRUD | URI  |
| ----------------------------- | ---- | ---- |
| [PLUS 상세 정보 조회](https://github.com/beliver-claus/Server/wiki/PLUS-%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)              | GET   |   /claus/plus/detail   |





