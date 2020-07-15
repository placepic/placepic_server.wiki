> 영훈 - `Issue #94`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| DELETE    | /places/:placeIdx | place 게시글 삭제|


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
|placeIdx|NUMBER | 게시글 삭제 하고싶은 번호 | 




#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "장소 삭제"
}
```

#### 실패 

* 삭제하려는 게시글이 나의 게시글이 아닐때 (권한 없을때)
```
{
    "status": 400,
    "success": false,
     "message": "장소 삭제 불가"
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

