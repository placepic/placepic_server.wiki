
## [GET] 카테고리 조회하기 (영훈)
> 영훈 - `Issue #32`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /tag/:categoryIdx | 해당 카테고리 키워드 태그 조회하기  |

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

### 요청 파라미터
| categoryIdx | 해당 카테고리의 기본정보 태그               |
| ------ | -------------------- | 
|  1   | 맛집 | 
|  2  | 술집| 

#### 성공 
* statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "태그 읽어오기 성공",
    "data": [
        {
            "tagIdx": 6,
            "tagName": "가성비있는",
            "tagIsBasic": 0,
            "categoryIdx": 1
        },
        {
            "tagIdx": 7,
            "tagName": "해장하기좋은",
            "tagIsBasic": 0,
            "categoryIdx": 1
        },
        {
            "tagIdx": 8,
            "tagName": "단체석있는",
            "tagIsBasic": 0,
            "categoryIdx": 1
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
------

