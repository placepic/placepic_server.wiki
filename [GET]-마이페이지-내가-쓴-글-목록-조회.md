
## [GET] 마이페이지 내가 쓴 글 목록 조회 (동관)
> 동관 - `Issue #93`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/myInfo/places/:groupIdx | 마이페이지 내가 쓴 글 목록 조회  |


### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| groupIdx | 그룹 고유번호 | INTEGER | 그룹번호 : 17번 쓰세요~ |

### 요청 예시
```
{baseURL}/auth/myInfo/places/17
```


#### 성공 
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "플레이스 조회 성공",
    "data": {
        "UserPlace": [
            {
                "placeIdx": 249,
                "placeName": "롸카두들내쉬빌핫치킨",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600771352799.jpg",
                "likeCnt": 1,
                "subwayName": [
                    "용산역"
                ]
            },
            {
                "placeIdx": 250,
                "placeName": "최미삼순대",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600926748291.png",
                "likeCnt": 1,
                "subwayName": [
                    "건대입구역",
                    "구의역"
                ]
            },
            {
                "placeIdx": 252,
                "placeName": "선릉 루프",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600930068012.jpeg",
                "likeCnt": 1,
                "subwayName": [
                    "종각역",
                    "공덕역"
                ]
            },
            {
                "placeIdx": 254,
                "placeName": "된장예술과술",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1601218431020.jpg",
                "likeCnt": 1,
                "subwayName": [
                    "아차산역"
                ]
            },
            {
                "placeIdx": 255,
                "placeName": "오약국",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1601264326313.jpg",
                "likeCnt": 0,
                "subwayName": [
                    "양재시민의숲역"
                ]
            },
            {
                "placeIdx": 256,
                "placeName": "된장예술과술",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1601264359926.jpg",
                "likeCnt": 0,
                "subwayName": [
                    "오리역"
                ]
            }
        ],
        "placeCount": 6
    }
}
```
#### 실패 


* 서버 내부 에러 statusCode : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
------

