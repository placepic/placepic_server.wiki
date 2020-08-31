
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
| groupIdx | 그룹 고유번호 | INTEGER | NON-NULL |

### 요청 예시
```
{baseURL}/auth/myInfo/places/1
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
                "placeIdx": 64,
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594544550022.png",
                "placeName": "오레노라멘 본점",
                "likeCnt": 1,
                "subwayName": "합정역"
            },
            {
                "placeIdx": 164,
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595016361187.jpg",
                "placeName": "닭꼬얌",
                "likeCnt": 6,
                "subwayName": "상수역"
            }
        ],
        "placeCount": 2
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

