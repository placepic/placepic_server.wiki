
## [GET] 그룹 인증 대기 유저 불러오기 (동관)
> 동관 - `Issue #20`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/groups/myInfo/:groupIdx | 그룹 인증 대기 유저 불러오기  |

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


#### 성공 
* statusCode : 200
```json
{   
    "statusCode": 200,
    "success": true,
    "message": "내 그룹 대기유저 불러오기 성공",
    "data": {
        "waitUserList": [
            {
                "userIdx": 3,
                "groupUserIdx": 7,
                "groupIdx": 3,
                "state": 2,
                "part": "server",
                "phoneNumber": "010-2222-2222",
                "email": "test",
                "password": "308b6272c99301f127f31f7d2bbe2b2f1cbac57c5bb601f6750c580679530c08",
                "salt": "32dcbc198a7c8c05b7a7eebdf16f3f6dc75bc75846bbc8e1d0ef53f8668ececf",
                "profileImageUrl": null,
                "userName": "최영훈",
                "gender": 0,
                "profileThumbNailImageUrl": null,
                "userCreatedAt": "0000-00-00 00:00:00",
                "userBirth": "19950327"
            },
            {
                "userIdx": 5,
                "groupUserIdx": 11,
                "groupIdx": 3,
                "state": 2,
                "part": "python",
                "phoneNumber": "010-1111-1111",
                "email": "test2",
                "password": "e2;3jaejf3jesafksdl;f",
                "salt": "3ij;2i4j3rklafdasfafewifj",
                "profileImageUrl": null,
                "userName": "이한나",
                "gender": 1,
                "profileThumbNailImageUrl": null,
                "userCreatedAt": "0000-00-00 00:00:00",
                "userBirth": "1992.12.12"
            },
            {
                "userIdx": 6,
                "groupUserIdx": 12,
                "groupIdx": 3,
                "state": 2,
                "part": "frontEnd",
                "phoneNumber": "010-2222-2222",
                "email": "test3",
                "password": "dfef234324iaj;iojefiejaf;jfdskfasf",
                "salt": "111211213232ieji",
                "profileImageUrl": "",
                "userName": "유희수",
                "gender": 1,
                "profileThumbNailImageUrl": null,
                "userCreatedAt": "0000-10-00 00:00:00",
                "userBirth": "1997.11.11"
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

