> 영훈 - `Issue #6`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /subway/ | 모든 지하철 정보 |

|설명|뷰 이미지|
|--|--|
| 지하철 조회하기 |![subway](https://github.com/placepic/placepic_server/blob/master/public/images/issue6.png)|

### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```


#### 성공 
* Header statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "지하철 조회 성공",
    "data": [
        {
            "subwayName": "금정역",
            "subwayLine": [
                4,
                1
            ]
        },
        {
            "subwayName": "신대방역",
            "subwayLine": [
                2
            ]
        },
        {
            "subwayName": "용마산역",
            "subwayLine": [
                7
            ]
        },
        {
            "subwayName": "강변역",
            "subwayLine": [
                2
            ]
        },
               .
               .
               .             
               .
               .
        {
            "subwayName": "삼양역",
            "subwayLine": [
                21
            ]
        },
        {
            "subwayName": "가좌역",
            "subwayLine": [
                14
            ]
        }
    ]
}

```
#### 실패 


* 서버 내부 에러  Header statusCode : 500
```json
{
    "success": false,
    "message": "서버 내부 에러"
}
```
------
