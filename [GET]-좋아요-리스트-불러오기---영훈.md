> 영훈 - `Issue #95`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /places/like/:placeIdx | place like 작성하기 |


|이름|뷰 이미지|
|---|---|






### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 파라미터
| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|placeIdx|NUMBER | 좋아요 하고싶은 번호 | 


### 응답 바디
| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|userIdx| NUMBER | 사용자 번호|
|userName|NUMBER | 사용자 이름|
|profileImage|NUMBER|사용자 프사| 


#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "좋아요 리스트 불러오기 성공",
    "data": [
        {
            "userIdx": 3,
            "userName": "최영훈",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png"
        }
    ]
}
```

#### 실패 

* placeIdx값이 유효하지 않을때 
```
{
    "status": 400,
    "success": false,
     "message": "장소 없음."
}
```

* 서버 내부 에러 header statusCode : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```


------

