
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
  {
    "status": 200,
    "success": true,
    "message": "내 그룹 랭킹 불러오기 성공",
    "data": {
        "userCnt": 11,
        "userList": [
            {
                "userIdx": 90,
                "userName": "김동관",
                "profileImageUrl": null,
                "part": "서버",
                "postCount": 3,
                "rank": 1
            },
            {
                "userIdx": 3,
                "userName": "최영훈",
                "profileImageUrl": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png",
                "part": "SOPT",
                "postCount": 2,
                "rank": 2
            },
            {
                "userIdx": 77,
                "userName": "김다혜",
                "profileImageUrl": null,
                "part": "안드로이드",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 83,
                "userName": "박진수",
                "profileImageUrl": null,
                "part": "안드로이드",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 81,
                "userName": "배민주",
                "profileImageUrl": null,
                "part": "디자이너",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 80,
                "userName": "유희수",
                "profileImageUrl": null,
                "part": "TI",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 91,
                "userName": "윤혁",
                "profileImageUrl": null,
                "part": "안드",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 84,
                "userName": "이수정",
                "profileImageUrl": null,
                "part": "안드로이드",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 85,
                "userName": "이승호",
                "profileImageUrl": null,
                "part": "iOS",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 79,
                "userName": "이정연",
                "profileImageUrl": "https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2a5a6c71-2cf7-47cf-8a05-c3959dcecbb5/Unt",
                "part": "PM",
                "postCount": 0,
                "rank": 3
            },
            {
                "userIdx": 89,
                "userName": "홍준엽",
                "profileImageUrl": null,
                "part": "서버",
                "postCount": 0,
                "rank": 3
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

