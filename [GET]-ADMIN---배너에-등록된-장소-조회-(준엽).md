## [GET] ADMIN - 배너에 등록된 장소 조회 (준엽)

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /admin/banners/:bannerIdx | 배너에 등록된 장소 가져오기 |

### 요청 헤더
```json
token: token (admin 토큰은 따로 문의해주세여)
```
### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| bannerIdx | 검색할 배너 인덱스 | String |  |


### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |


### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |
| banner | 배너 정보 | Object |  |
| places | 배너에 등록된 장소 배열 | Array |  |



#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "배너 리스트 조회 성공.",
    "data": {
        "banner": {
            "bannerTitle": "공모전",
            "bannerBadgeName": "술집 공모전",
            "bannerDescription": "우리가 픽한 최애 술집",
            "bannerBadgeColor": "#5BC9A1",
            "bannerCreatedAt": 15912351,
            "bannerImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/banner_cafe.png"
        },
        "places": [
            {
                "placeIdx": 282,
                "placeName": "이삼옥",
                "likeCnt": 5,
                "subwayName": [
                    "부평역"
                ],
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/1602175895126.jpg"
            }
        ]
    }
}
```
#### 실패
* 서버 내부 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
