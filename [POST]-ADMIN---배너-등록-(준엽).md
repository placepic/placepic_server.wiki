## [POST] ADMIN - 배너 등록 (준엽)

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /admin/banners | 배너 등록 |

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
| bannerTitle | 배너 이름 | String |  |
| bannerBadgeName | 뱃지 이름 | String | NOT NULL |
| bannerBadgeColor | 뱃지 색상 | String | NOT NULL |
| bannerDescription | 배너 설명 | String |  |
| bannerImageUrl | 배너 이미지 url | String |  |
| groupIdx | 배너가 속한 그룹 인덱스 | Number | NOT NULL |



### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |


#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "배너 등록 완료"
}
```
#### 실패
* 요청 데이터 없음
```json
{
    "status": 400,
    "message": "필요한 값이 없습니다"
}
```
* 서버 내부 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
