> 영훈 - `Issue #37`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /places | place 작성하기 |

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
Content-Type: multipart/form-data; boundary=<calculated when request is sent>
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 바디
| name | 데이터타입            |
| ------ | -------------------- | 
|  image   | file(JPG, JPEG, PNG) | 
|placeIdx |INTEGER |
|title |STRING |
|address |STRING|
|roadAddress |STRING |
|mapx | |
|mpay | |
| | |
| | |
| | |
| | |
| | |



#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "태그 읽어오기 성공",
    "data": [
        {
            "tagIdx": 9,
            "tagName": "남녀분리화장실",
            "tagIsBasic": 1,
            "categoryIdx": 1
        },
        {
            "tagIdx": 10,
            "tagName": "내부화장실",
            "tagIsBasic": 1,
            "categoryIdx": 1
        },
        {
            "tagIdx": 11,
            "tagName": "핸드폰충전가능",
            "tagIsBasic": 1,
            "categoryIdx": 1
        }
    ]
}
```
> 유용한 키워드 태그와 차별점은 "tagIsBasic"(key)의 value값이 다릅니다.  0이면 키워드태그, 1이면 유용한정보 태그입니다.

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

