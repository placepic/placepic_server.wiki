> 영훈 - `Issue #91`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| DELETE    | /places/likes/:placeIdx | 좋아요 취소 |


|이름|뷰 이미지|
|---|---|






### 요청 헤더
```json
Content-Type: multipart/form-data;
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 파라미터
| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|placeIdx|NUMBER | 좋아요 취소하고싶은 번호 | 




#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "좋아요 삭제 성공"
}

```

#### 실패 

* placeIdx값이 유효하지 않을때
```
{
    "status": 400,
    "success": false,
     "message": "장소 없음"
}
```

*  이미 좋아요 되어있을때 header statusCode : 400
```json
{
    "status": 400,
    "success": false,
    "message": "이미 좋아요가 되어있습니다."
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

