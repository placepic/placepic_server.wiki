> 영훈 - `Issue #90`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /places/likes | place like 작성하기 |


|이름|뷰 이미지|
|---|---|






### 요청 헤더
```json
Content-Type: multipart/form-data;
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 바디
| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|  image   | file(JPG, JPEG, PNG) | 이미지 파일 (array 10개까지 )
|placeIdx|NUMBER | 좋아요 하고싶은 번호 | 




#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "좋아요 성공"
}

```

#### 실패 

* placeIdx값이 유효하지 않을때
```
{
    "status": 400,
    "success": false,
     "message": "유효하지 않는 placeIdx 입니다."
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

