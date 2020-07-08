> 영훈 - `Issue #17`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /category/ | 모든 카테고리 불러오기 |

|이름|뷰 이미지|
|--|--|
|category|![category](https://github.com/placepic/placepic_server/blob/master/public/images/issue17.png)|

### 카테고리 정보
| 카테고리 인덱스(Key) | 카테고리 이름(Value)                 |
| ------ | -------------------- | 
|  1   | 맛집 | 
|  2  | 술집| 
|  3  |카페 | 
|  4  | 스터디| 
|  5  |공간 | 



### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```


#### 성공 
* header statusCode : 200
```json
{
    "success": true,
    "message": "카테고리 불러오기 성공",
    "data": [
        {
            "categoryIdx": 1,
            "categoryName": "맛집"
        },
        {
            "categoryIdx": 2,
            "categoryName": "술집"
        },
        {
            "categoryIdx": 3,
            "categoryName": "카페"
        },
        {
            "categoryIdx": 4,
            "categoryName": "스터디"
        },
        {
            "categoryIdx": 5,
            "categoryName": "공간"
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
