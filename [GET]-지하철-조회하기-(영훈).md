> 영훈 - `Issue #6`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /subway/ | 모든 지하철 정보 |

|설명|뷰 이미지|
|--|--|
| 지하철 조회하기 |![subway](https://github.com/placepic/placepic_server/blob/master/public/images/issue6.png)|

|지하철 라인| 호선 명|
|--------|-------|
|1~9 | 각각의 호선|
|10 | 인천 1호선|
|11 | 인천 2호선|
|12 | 분당선|
|13 | 신분당|
|14 | 경의중앙선|
|15 | 경춘선|
|16 | 공항|
|17 | 의정부|
|18 | 수인선|
|19 | 에버라인|
|20 | 경강선|
|21 | 우이신설|
|22 | 서해선|
|23 | 김포골드|
|24 | 자기부상|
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
            "subwayIdx" : 1,
            "subwayName": "금정역",
            "subwayLine": [
                4,
                1
            ]
        },
        {
            "subwayIdx" : 2,
            "subwayName": "신대방역",
            "subwayLine": [
                2
            ]
        },
        {
            "subwayIdx" : 3,
            "subwayName": "용마산역",
            "subwayLine": [
                7
            ]
        },
        {
            "subwayIdx" : 4,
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
            "subwayIdx" : 734,
            "subwayName": "삼양역",
            "subwayLine": [
                21
            ]
        },
        {
            "subwayIdx" : 735,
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
