## [GET] ADMIN - 전체 배너 조회 (준엽)

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /admin/banners | 전체 배너 가져오기 |

### 요청 헤더
```json
token: token (admin 토큰은 따로 문의해주세여)
```
### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |


### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |


### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |
| bannerIdx | 배너 인덱스 | Number |  |
| bannerTitle | 배너 인덱스 | Number |  |
| bannerBadgeName | 배너 뱃지 이름 | String |  |
| bannerBadgeColor | 배너 뱃지 색 | String |  |
| bannerDescription | 배너 설명 | String |  |
| bannerCreatedAt | 배너 생성 시간 | Number |  |
| bannerImageUrl | 배너 image | String |  |
| groupIdx | 배너가 속한 그룹의 인덱스 | Number |  |


#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "배너 리스트 조회 성공.",
    "data": [
        {
            "bannerIdx": 2,
            "bannerTitle": "공모전",
            "bannerBadgeName": "술집 공모전",
            "bannerBadgeColor": "#5BC9A1",
            "bannerDescription": "우리가 픽한 최애 술집",
            "bannerCreatedAt": 15912351,
            "bannerImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/banner_cafe.png",
            "groupIdx": 17
        },
        {
            "bannerIdx": 3,
            "bannerTitle": "공모전",
            "bannerBadgeName": "커피 공모전",
            "bannerBadgeColor": "#5BC9A1",
            "bannerDescription": "최애 커피집은?!",
            "bannerCreatedAt": 15913123,
            "bannerImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/banner_cafe.png",
            "groupIdx": 17
        },
        {
            "bannerIdx": 4,
            "bannerTitle": "공모전",
            "bannerBadgeName": "다해가만든 공모전",
            "bannerBadgeColor": "#76FC49",
            "bannerDescription": "",
            "bannerCreatedAt": 15913130,
            "bannerImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/origin/banner_cafe.png",
            "groupIdx": 17
        }
    ]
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
