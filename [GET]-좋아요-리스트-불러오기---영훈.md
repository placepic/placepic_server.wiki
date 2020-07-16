> 영훈 - `Issue #96`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /places/like/:placeIdx | 특정 place 좋아요한사람들 리스트 보기|


|이름|뷰 이미지|
|---|---|

### 요청파라미터
| name | 데이터타입            | 
| ------ | -------------------- |  
|placeIdx | NUMBER | 



### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### likeList Object Array 응답바디

| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|userName|String|좋아요 한사람 이름|
|profileImageUrl|STRING|이사람 프사|
|likeCreatedAt|NUMBER|좋아요 누른 시간(유닉스시간)|
|part|STRING| 파트|



#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "좋아요 리스트 불러오기 성공",
    "data": [
        {
            "userName": "최영훈",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png",
            "likeCreatedAt": 1594669894,
            "part": "SOPT"
        },
        {
            "userName": "김동관",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594829797877.jpg",
            "likeCreatedAt": 1594671830,
            "part": "서버"
        }
    ]
}
```

#### 실패 


* 서버 내부 에러 header statusCode : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
------

