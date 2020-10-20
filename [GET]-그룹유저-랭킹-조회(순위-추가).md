
## [GET] 그룹 유저 랭킹 조회 (동관)
> 동관 - `Issue #77`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/groups/userlist/:groupIdx | 그룹 유저 랭킹 조회  |

### 해당 뷰
![그룹 인증 대기 유저 조회](https://user-images.githubusercontent.com/61861809/87419196-0ab99e00-c60e-11ea-89d0-191636a39fc5.PNG)


### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 쿼리 (또는 파라미터, 바디)
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| groupIdx | 그룹 고유번호 | INTEGER | NON-NULL |

### 요청 예시
```
{baseURL}/auth/groups/userlist/1
```

#### 성공 
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "내 그룹 랭킹 불러오기 성공",
    "data": {
        "userCnt": 17,
        "userList": [
            {
                "userIdx": 188,
                "userName": "최영훈",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602154704548.jpg",
                "part": "인스타팀 짱",
                "postCount": 8,
                "rank": 1
            },
            {
                "userIdx": 197,
                "userName": "유희수",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602176050717.jpg",
                "part": "유통무",
                "postCount": 5,
                "rank": 2
            },
            {
                "userIdx": 201,
                "userName": "김동관",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602235689803.jpg",
                "part": "27기 디자인",
                "postCount": 2,
                "rank": 3
            },
            {
                "userIdx": 204,
                "userName": "수정이에요",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1603167981946.jpg",
                "part": "야호셔ㅏ",
                "postCount": 2,
                "rank": 3
            },
            {
                "userIdx": 198,
                "userName": "이유진",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1603005266116.jpg",
                "part": "27기 iOSㅓㅓㅏ",
                "postCount": 2,
                "rank": 3
            },
            {
                "userIdx": 202,
                "userName": "조희연",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602561953986.jpg",
                "part": "28기 디자인파트",
                "postCount": 2,
                "rank": 3
            },
            {
                "userIdx": 200,
                "userName": "이수정",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602961854227.jpg",
                "part": "27기 안드로이드ZZ2",
                "postCount": 1,
                "rank": 7
            },
            {
                "userIdx": 195,
                "userName": "가짜계정입니다",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/placepic_default_user.png",
                "part": "TestTest",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 193,
                "userName": "김다혜",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602242122122.jpg",
                "part": "27기 안드로이드파트",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 190,
                "userName": "박진수",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602300717957.jpg",
                "part": "SOPT 27기 안드로이드 파트",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 199,
                "userName": "배민주",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602670044978.jpg",
                "part": "27기 디자인파트",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 203,
                "userName": "이수진",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/placepic_default_user.png",
                "part": "27기 서버파트",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 189,
                "userName": "이승호",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602677385125.jpg",
                "part": "와아아아아아아",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 208,
                "userName": "이정연",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/placepic_default_user.png",
                "part": "플픽",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 192,
                "userName": "이정연",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/placepic_default_user.png",
                "part": "SOPT 27기 웹파트",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 209,
                "userName": "혁",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/placepic_default_user.png",
                "part": "27기 디자인파트 YB",
                "postCount": 0,
                "rank": -1
            },
            {
                "userIdx": 205,
                "userName": "홍준엽",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/placepic_default_user.png",
                "part": "27기 웹파트",
                "postCount": 0,
                "rank": -1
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

