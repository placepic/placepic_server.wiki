## [GET] 그룹 리스트 조회 (동관)

> - 동관`Issue #18`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/groups | 그룹 리스트 조회    |

### 요청 헤더

```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```
### 요청 쿼리
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| userIdx | 고유 유저 id값 | INT | NON-NULL |

#### 성공

* header statusCode: 200

```json
{
    "success": true,
    "message": "그룹 리스트 불러오기 성공",
    "data": {
        "statusWait": [
            {
                "countUser": 3
            }
        ],
        "groupIdx": [
            {
                "groupIdx": 1,
                "groupInfo": [
                    {
                        "groupName": "group1 Name",
                        "groupImage": "group1 image url"
                    }
                ],
                "Usercnt": [
                    {
                        "countUser": 2
                    }
                ],
                "Postcnt": [
                    {
                        "countPlace": 3
                    }
                ]
            },
            {
                "groupIdx": 2,
                "groupInfo": [
                    {
                        "groupName": "group2Name",
                        "groupImage": "group2 image url"
                    }
                ],
                "Usercnt": [
                    {
                        "countUser": 0
                    }
                ],
                "Postcnt": [
                    {
                        "countPlace": 0
                    }
                ]
            },
            {
                "groupIdx": 3,
                "groupInfo": [
                    {
                        "groupName": "group3Name",
                        "groupImage": "group3 image url"
                    }
                ],
                "Usercnt": [
                    {
                        "countUser": 0
                    }
                ],
                "Postcnt": [
                    {
                        "countPlace": 0
                    }
                ]
            },
            {
                "groupIdx": 2,
                "groupInfo": [
                    {
                        "groupName": "group2Name",
                        "groupImage": "group2 image url"
                    }
                ],
                "Usercnt": [
                    {
                        "countUser": 0
                    }
                ],
                "Postcnt": [
                    {
                        "countPlace": 0
                    }
                ]
            }
        ]
    }
}
```

#### 실패

* 서버 내부 에러 header statusCode: 500

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------