
## [GET] 모든 카테고리 조회하기 (영훈)
> 영훈 - `Issue #17`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /category| 모든 카테고리 조회하기  |

### 카테고리 정보
| 카테고리 인덱스(Key) | 카테고리 이름(Value)                 |
| ------ | -------------------- | 
|  1   | 맛집 | 
|  2  | 술집| 
|  3  |카페 | 
|  4  | 스터디| 
|  5  |기타 공간 | 

### 요청 URL 예시
```
{baseUrl}/category
```

### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```


#### 성공 
* statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "카테 고리 불러오기 성공",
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
        },
        {
            "categoryIdx": 6,
            "categoryName": "category1 Name"
        }
    ]
}
```
#### 실패 


* 서버 내부 에러 statusCode : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
