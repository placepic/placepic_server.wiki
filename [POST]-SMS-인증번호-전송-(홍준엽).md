## [POST] SMS 인증번호 전송 (준엽)

> - 준엽
>
> | 메소드 | 경로         | 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/certificate | SMS 인증번호 전송 |

### 해당 뷰
-

### 요청 예시
```
{baseURL}/auth/certificate
```

### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| phoneNumber | 전화번호 | String |      |

#### 성공
* header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "메시지 발송 성공",
    "data": {
        "statusCode": "202",
        "statusName": "success",
        "requestId": "55a6f00c5772472d90bde5d6cd875ecc",
        "requestTime": "2020-09-10T18:57:02.313"
    }
}
```

#### 실패

* NO_PhoneNumber 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

* NULL_VALUE 

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------