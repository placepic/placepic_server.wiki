
## [GET] 마이페이지 유저 정보조회 (동관)
> 동관 - `Issue #76`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /auth/myInfo/:groupIdx | 마이페이지 유저 정보 조회  |

### 해당 뷰
![그룹 인증 대기 유저 조회](https://user-images.githubusercontent.com/61861809/87466509-52ade480-c651-11ea-8cca-5f54b1155b17.PNG)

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
{baseURL}/auth/myInfo/3
```

### Status 구분
| 인덱스  | 설명   |
| ----- | ------ | 
| 0 | 관리자 |
| 1 | 일반유저 |
| 2 | 승인대기중 |

#### 성공 
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "마이페이지 유저 불러오기 성공",
  "data": [
        {
            "userName": "최영훈",
            "part": "sopt",
            "userImage": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png",
            "state": 1,
            "postCount": 2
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
------

