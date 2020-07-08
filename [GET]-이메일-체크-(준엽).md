## [GET] 이메일 체크 (준엽)

> `Issue #13`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET   | /auth/checkemail | 이메일 체크    |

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
    "data": {
        "email": "email@gmail.com"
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