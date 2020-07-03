## [POST] 회원가입 (동관)

> 동관 - `Issue #13`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/signup | 회원가입  |

### 요청 헤더

```json

```

### 요청 쿼리

| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| query | 검색어 | String | NON-NULL |

### 응답 바디

| key       | 설명     | 타입   | 비고 |
| --------- | -------- | ------ | ---- |
| email     | 이메일   | String |      |
| password  | 비밀번호 | String |      |
| userName  | 이름     | String |      |
| userBirth | 생일     | String |      |
| gender    | 성별     | Int    |      |
|           |          |        |      |
|           |          |        |      |
|           |          |        |      |
|           |          |        |      |

#### 성공

```json
{
    "message":"회원가입 성공",
    "data":[
        {
            "email":"ehdrhks0568@gmail.com",
            "password": "1234",
            "userName":"김동관",
            "userBirth":"1995-01-21",
            "gender": 1
        }
    ]
}
```

#### 실패

* 이미 등록된 아이디

```json
{
    "message": "이미 사용중인 아이디입니다."
   
}
```

------