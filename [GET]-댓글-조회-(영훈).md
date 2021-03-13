## [GET] 댓글 조회

> - `Issue #184`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST | /places/:placeIdx/group/:groupIdx/comment| 해당 게시글에 댓글 보기 |

## 수정사항
1. 엔드포인트 수정
2. ```groupIdx```를 body가 아닌 parameter에서 받습니다.

### 해당 뷰


### 요청 헤더

```json
Content-Type: application/json
token: token
```

### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| placeIdx | 게시글 인덱스 | INT | params |
| groupIdx | 그룹 인덱스 | INT |  |

### ~~요청 바디~~
| ~~key~~   | ~~설명~~   | ~~타입~~   | ~~비고~~     |
| ----- | ------ | ------ | ------ |
| ~~groupIdx~~ | ~~그룹 인덱스~~ | ~~INT~~ |  |


#### 성공
### 요청 예시
```
{basaeUrl}/places/:placeIdx/comment
```

#### 성공(그룹 인증 대기 리스트)
header statusCode: 200

### 응답 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| userIdx | 댓글쓴 유저 인덱스 | INT |  |
| postCount | 이사람이 쓴 글 갯수 | INT |  |
| profileImageUrl | 프사 | STRING |  |
| userName | 이름 | STRING |  |

| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| commentIdx | 댓글 인덱스 | INT |  |
| content | 댓글 내용 | STRING |  |
| createdAt | 댓글 생성 시간 | INT |  |
| updatedAt | 댓글 수정 시간 | STRING |  |
| subComments | 대댓글 | [comment] |  |

```json
{
    "status": 200,
    "success": true,
    "message": "댓글 가져오기 성공",
    "data": [
        {
            "user": {
                "userIdx": 188,
                "postCount": 16,
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                "userName": "최영훈"
            },
            "comment": {
                "commentIdx": 1,
                "content": "댓글 테스트다",
                "createdAt": 1614862457,
                "updatedAt": 1614862457,
                "subComments": [
                    {
                        "user": {
                            "userIdx": 188,
                            "postCount": 16,
                            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                            "userName": "최영훈"
                        },
                        "comment": {
                            "commentIdx": 4,
                            "content": "대댓글 테스트다",
                            "createdAt": 1614869072,
                            "updatedAt": 1614869072
                        }
                    },
                    {
                        "user": {
                            "userIdx": 188,
                            "postCount": 16,
                            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                            "userName": "최영훈"
                        },
                        "comment": {
                            "commentIdx": 5,
                            "content": "대댓글 테스트다",
                            "createdAt": 1614869077,
                            "updatedAt": 1614869077
                        }
                    },
                    {
                        "user": {
                            "userIdx": 188,
                            "postCount": 16,
                            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                            "userName": "최영훈"
                        },
                        "comment": {
                            "commentIdx": 6,
                            "content": "대댓글 테스트다",
                            "createdAt": 1614869122,
                            "updatedAt": 1614869122
                        }
                    },
                    {
                        "user": {
                            "userIdx": 188,
                            "postCount": 16,
                            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                            "userName": "최영훈"
                        },
                        "comment": {
                            "commentIdx": 7,
                            "content": "대댓글 테스트다",
                            "createdAt": 1614952648,
                            "updatedAt": 1614952648
                        }
                    }
                ]
            }
        },
        {
            "user": {
                "userIdx": 188,
                "postCount": 16,
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                "userName": "최영훈"
            },
            "comment": {
                "commentIdx": 2,
                "content": "댓글 테스트다",
                "createdAt": 1614868982,
                "updatedAt": 1614868982,
                "subComments": [
                    {
                        "user": {
                            "userIdx": 188,
                            "postCount": 16,
                            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                            "userName": "최영훈"
                        },
                        "comment": {
                            "commentIdx": 8,
                            "content": "대댓글 테스트다",
                            "createdAt": 1615036333,
                            "updatedAt": 1615036333
                        }
                    }
                ]
            }
        },
        {
            "user": {
                "userIdx": 188,
                "postCount": 16,
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1604347672598.jpg",
                "userName": "최영훈"
            },
            "comment": {
                "commentIdx": 3,
                "content": "댓글 테스트다",
                "createdAt": 1614868983,
                "updatedAt": 1614868983,
                "subComments": []
            }
        }
    ]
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