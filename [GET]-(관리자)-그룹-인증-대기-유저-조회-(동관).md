
## [GET] 그룹 인증 대기 유저 불러오기 (동관)
> 동관 - `Issue #20`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/groups/admin/:groupIdx | 그룹 인증 대기 유저 불러오기  |

### 해당 뷰
![그룹 인증 대기 유저 조회](https://github.com/placepic/placepic_server/blob/master/public/images/groupWaitListView.PNG)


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
{baseURL}/auth/groups/admin/1
```

#### 성공 
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "내 그룹 대기유저 불러오기 성공",
    "data": [
        {
            "userIdx": 78,
            "userName": "김한솔",
            "part": "TI",
            "userBirth": "1994-10-33",
            "phoneNumber": "1000000000",
            "gender": 0,
            "groupIdx": 1
        },
        {
            "userIdx": 82,
            "userName": "이한나",
            "part": "디자이너",
            "userBirth": "2020-01-01",
            "phoneNumber": "1000000000",
            "gender": 1,
            "groupIdx": 1
        },
        {
            "userIdx": 86,
            "userName": "이유진",
            "part": "iOS",
            "userBirth": "1997-07-11",
            "phoneNumber": "1000000000",
            "gender": 1,
            "groupIdx": 1
        },
        {
            "userIdx": 87,
            "userName": "이수진",
            "part": "iOS",
            "userBirth": "1998-04-27",
            "phoneNumber": "1000000000",
            "gender": 1,
            "groupIdx": 1
        },
        {
            "userIdx": 88,
            "userName": "조희연",
            "part": "디자이너",
            "userBirth": "19990804",
            "phoneNumber": "1000000000",
            "gender": 1,
            "groupIdx": 1
        }
    ]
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

* 해당 그룹이 존재하지 않을 때 statusCode : 400
```json
{
    "status": 400,
    "success": false,
    "message": "해당 그룹이 존재하지 않습니다."
}
```
------

