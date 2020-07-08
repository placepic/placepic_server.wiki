
> `Issue #13`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/checkemail | 이메일 체크    |

### 요청 예시
```
{baseURL}/auth/checkemail
```

### 요청 바디
```json
{
    "email": "test@gmail.com"
}
```

#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "회원 가입이 가능한 아이디입니다.",
    "data": {
        "email": "sadfasdf"
    }
}
```

#### 실패

* 이미 사용중인 아이디

```json
{
    "status": 400,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```

------