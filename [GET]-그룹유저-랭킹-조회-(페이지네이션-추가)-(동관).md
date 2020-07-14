
## [GET] 그룹 유저 랭킹 조회(페이지네이션 추가) (동관)
> 동관 - `Issue #77`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/groups/userlist/:groupIdx | 그룹 유저 랭킹 조회  |

### 해당 뷰
![그룹 유저 랭킹 조회](https://user-images.githubusercontent.com/61861809/87419017-b2829c00-c60d-11ea-8879-12f434f6ae43.PNG)


### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 쿼리 (또는 파라미터, 바디)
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
                "userIdx": 3,
                "userName": "최영훈",
                "profileImageUrl": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png",
                "postCount": 8
            },
            {
                "userIdx": 79,
                "userName": "이정연",
                "profileImageUrl": null,
                "postCount": 5
            },
            {
                "userIdx": 90,
                "userName": "김동관",
                "profileImageUrl": null,
                "postCount": 1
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
                "userIdx": 80,
                "userName": "유희수",
                "profileImageUrl": null,
                "postCount": 1
            },
            {
                "userIdx": 77,
                "userName": "김다혜",
                "profileImageUrl": null,
                "postCount": 0
            },
            {
                "userIdx": 83,
                "userName": "박진수",
                "profileImageUrl": null,
                "postCount": 0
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