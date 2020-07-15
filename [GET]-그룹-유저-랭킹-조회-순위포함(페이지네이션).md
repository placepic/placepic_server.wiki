
## [GET] 그룹 유저 랭킹 조회 순위포함(페이지네이션 추가) (동관)
> 동관 - `Issue #77`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/groups/userlist/:groupIdx | 그룹 유저 랭킹 조회  |

### 해당 뷰
![그룹 유저 랭킹 조회](https://user-images.githubusercontent.com/61861809/87419196-0ab99e00-c60e-11ea-89d0-191636a39fc5.PNG)


### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 파라미터,쿼리
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| groupIdx | 그룹 고유번호 | INTEGER | NON-NULL |
|  page     |   고유 페이지 번호 | INTEGER        | NON-NULL   |

### 요청 예시
```
{baseURL}/auth/groups/userlist/1?page=1
{baseURL}/auth/groups/userlist/1?page=2
```

#### 성공 (PAGE = 1)
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "내 그룹 랭킹 불러오기 성공",
    "data": {
        "userCnt": 11,
        "userList": [
            {
                "userName": "최영훈",
                "profileImageUrl": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png",
                "part": "SOPT",
                "postCount": 5,
                "rank": 1
            },
            {
                "userName": "김동관",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594797939758.png",
                "part": "서버",
                "postCount": 3,
                "rank": 2
            },
            {
                "userName": "김다혜",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594797939758.png",
                "part": "안드로이드",
                "postCount": 0,
                "rank": "-"
            }
        ]
    }
}
```

#### 성공 (PAGE = 2)....
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "내 그룹 랭킹 불러오기 성공",
    "data": {
        "userCnt": 11,
        "userList": [
            {
                "userName": "박진수",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594797939758.png",
                "part": "안드로이드",
                "postCount": 0,
                "rank": "-"
            },
            {
                "userName": "배민주",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594797939758.png",
                "part": "디자이너",
                "postCount": 0,
                "rank": "-"
            },
            {
                "userName": "유희수",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594797939758.png",
                "part": "TI",
                "postCount": 0,
                "rank": "-"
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

****