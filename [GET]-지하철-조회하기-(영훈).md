## [GET] 모든 지하철 조회하기 (영훈)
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
            "subwayName": "금정",
            "subwayLine": [
                4,
                1
            ]
        },
        {
            "subwayName": "신대방",
            "subwayLine": [
                2
            ]
        },
        {
            "subwayName": "용마산",
            "subwayLine": [
                7
            ]
        },
        {
            "subwayName": "강변",
            "subwayLine": [
                2
            ]
        },
        {
            "subwayName": "잠실나루",
            "subwayLine": [
                2
            ]
        },
        {
            "subwayName": "잠실",
            "subwayLine": [
                2,
                8
            ]
        },
        {
            "subwayName": "잠실새내",
            "subwayLine": [
                2
            ]
        },
           .
           .
           .
           .
        {
            "subwayName": "종각",
            "subwayLine": [
                1
            ]
        },
        {
            "subwayName": "화계",
            "subwayLine": [
                21
            ]
        },
        {
            "subwayName": "삼양",
            "subwayLine": [
                21
            ]
        },
        {
            "subwayName": "가좌",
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
