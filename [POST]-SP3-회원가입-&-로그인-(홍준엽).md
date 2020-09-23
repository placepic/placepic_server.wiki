## [POST] SP3 회원가입 & 로그인 (홍준엽)

> - 준엽
>
> | 메소드 | 경로         | 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/test/signin | SP3 회원가입 & 로그인 (phoneNumber 이용) |

### 해당 뷰
-

### 요청 예시
```
{baseURL}/auth/sp3/signin
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| phoneNumber | 전화번호 | String |      |
| certificationNumber | 인증번호 | String |  |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| accessToken | access token | String |  |


#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjE4MSwiaWF0IjoxNTk5NzMyMzgzLCJleHAiOjE2MDIzMjQzODMsImlzcyI6InBsYWNlcGljIn0.kdtkHbDxstP18NkNLpdsI4siLskcihrw5GWBLa3RhEc"
    }
}
```

#### 실패
* NO_USER (Do not exist phoneNumber)

```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```

* MISS_MATCH_CN

```json
{
    "status": 400,
    "success": false,
    "message": "인증번호가 맞지 않습니다."
}
```

* 내부 서버 에러
```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
------