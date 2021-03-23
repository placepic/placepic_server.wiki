
## [GET] 다른유저의 프로필 보기(SP3)

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/groups/:groupIdx/userInfo/:userIdx| 다른유저의 프로필 보기 |



### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| userIdx | 유저 고유번호 | INTEGER | 유저번호 ex) 영훈 : 188, 민주 : 199  |
| groupIdx | 그룹 고유번호 | INTEGER | 그룹번호 : 17번 쓰세요~ |

### 요청 예시
```
{baseURL}/auth/groups/17/userInfo/199
```


#### 성공 
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "다른유저의 프로필을 불러오는데 성공",
    "data": {
        "UserInfo": {
            "userName": "배민주",
            "part": "27기 디자인파트",
            "userImage": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1602670044978.jpg",
            "state": 1,
            "postCount": 3
        },
        "UserPlace": [
            {
                "placeIdx": 342,
                "placeName": "동경야시장 강남점",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1605694712074.jpg",
                "likeCnt": 1,
                "subwayName": [
                    "강남역"
                ]
            },
            {
                "placeIdx": 344,
                "placeName": "할리스커피 별내카페거리점",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1606101556099.jpg",
                "likeCnt": 2,
                "subwayName": [
                    "화랑대역",
                    "합정역",
                    "당고개역"
                ]
            },
            {
                "placeIdx": 345,
                "placeName": "대동집 강남역점",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1606101656271.jpg",
                "likeCnt": 2,
                "subwayName": [
                    "강남역"
                ]
            }
        ]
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

