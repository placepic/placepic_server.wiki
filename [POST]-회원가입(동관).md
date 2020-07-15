## [POST] 회원가입 (동관)

> 동관 - `Issue #13`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/signup | 회원가입  |

### 해당 뷰
![회원가입 뷰](https://github.com/placepic/placepic_server/blob/master/public/images/signupView.PNG)


### 요청 예시
```
{baseURL}/auth/signup
```


### 요청 바디

| key       | 설명     | 타입   | 비고 |
| --------- | -------- | ------ | ---- |
| email     | 이메일   | String |      |
| password  | 비밀번호 | String |      |
| userName  | 이름     | String |      |
| userBirth | 생일     | String |      |
| gender    | 성별     | Int    |      |


#### 성공
###gender는 0 - 남성  1 - 여성  2 - 없음 입니다~~~
 | gender | 구분 |
 | ------ | ------ |
 | 남성   |   0  |  
 | 여성   |  1 | 
 | 없음   |  2   | 
```json
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공"
}
```

#### 실패

* 이미 등록된 아이디

```json
{
    "status": 400,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```
* 필요한 값이 없을때
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```
* 서버

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------