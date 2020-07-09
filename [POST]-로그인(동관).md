## [POST] 로그인 (동관)

> - 동관`Issue #13`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/signin | 로그인    |

### 해당 뷰
![로그인 뷰](https://github.com/placepic/placepic_server/blob/master/public/images/signInView.PNG)
### 요청 예시
```
{baseURL}/auth/signin
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| email    | 이메일   | String |      |
| password | 비밀번호 | String |      |


#### 성공
* header statusCode : 200
```json
{   "statusCode" : 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsImlhdCI6MTU5MzYxNTI2MywiZXhwIjoxNTkzNjUxMjYzLCJpc3MiOiJwbGFjZXBpYyJ9.7pwK2cpQShQ26Njk0ZpLyc_Jlc3wkxArbBjl-8YE8E0"
    }
}
```

#### 실패

* NO_USER 

```json
{
    "message": "존재하지 않는 회원입니다."
   
}
```

* NULL_VALUE 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

* MISS_MATCH_PW

```json
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 맞지 않습니다."
}
```
------