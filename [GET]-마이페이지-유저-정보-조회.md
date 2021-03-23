
## [GET] 마이페이지 유저 정보조회 (동관)
> 동관 - `Issue #76`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/myInfo/:groupIdx | 마이페이지 유저 정보 조회  |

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
{baseURL}/auth/myInfo/17
```

### Status 구분
| 인덱스  | 설명   |
| ----- | ------ | 
| 0 | 관리자 |
| 1 | 멤버 |

#### 성공 
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "프로필 조회 성공",
    "data": {
        "userName": "김동관",
        "part": "27기 웹파트",
        "groupName": "sopt",
        "userImage": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1615827106589.jpg",
        "state": 1,
        "postCount": 3,
        "bookMarkCnt": 0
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

