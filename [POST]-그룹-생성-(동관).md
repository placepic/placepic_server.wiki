## [POST] 그룹생성 (동관)

>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/groups |  그룹 생성  |

### 요청 헤더

```json
Content-Type: multipart/form-data;
```
### 요청 바디

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
| groupImage   | 그룹 이미지   | STRING |      |
| groupName   | 그룹 이름  | STRING |      |
| groupCode  | 그룹 코드   | STRING |      |

### 요청 예시
```
{baseUrl}/auth/groups
```
#### 성공

* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "그룹 추가 성공"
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