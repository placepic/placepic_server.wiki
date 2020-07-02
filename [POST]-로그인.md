## [POST] 회원가입 (동관)

> - 동관`Issue #13`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/signin | 로그인    |

### 요청 헤더

```json
"accessToken" : String
```



### 응답 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| email    | 이메일   | String |      |
| password | 비밀번호 | String |      |
|          |          |        |      |
|          |          |        |      |
|          |          |        |      |
|          |          |        |      |
|          |          |        |      |
|          |          |        |      |
|          |          |        |      |

#### 성공

```json
{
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

------