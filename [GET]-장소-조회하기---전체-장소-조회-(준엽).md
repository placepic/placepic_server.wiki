## [GET] 장소 조회하기 - 전체 장소 조회 (준엽)
> 준엽 - `ISSUE #24`

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /places | 전체 장소 조회 |

### 해당 뷰 없음

### 요청 예시
```
{baseURL}/places
```

### 요청 헤더
```json
Content-Type: application/json
token: token
```

### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| sort | 정렬 기준 설정 (default: 최신순) | String | query / asc or desc |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| placeIdx | 장소 index | Number |  |
| placeName | 장소 이름 | String |  |
| placeAddress | 장소 주소 | String |  |
| placeRoadAddress | 장소 도로명주소 | String |  |
| placeMapX | 장소 x좌표 | Number |  |
| placeMapY | 장소 y좌표 | Number |  |
| placeCreatedAt | 장소 등록 시간 | Number | Unix 시간 |
| placeUpdatedAt | 장소 업데이트 시간 | Number | Unix 시간 |
| userIdx | 작성자 index | Number |  |
| placeReview | 장소 리뷰 | String |  |
| categoryIdx | 장소 카테고리의 index | Number |  |
| groupIdx | 장소 그룹의 index | Number |  |
| placeViews | 장소 검색 횟수 | Number |  |

#### 성공
```json
{
	"status":200,
	"message":"장소 조회 성공",
	"data": [
		{
			"placeIdx": 2,
			"placeName": "place2 name",
			"placeAddress": "place2 address",
			"placeRoadAddress": "place2 road address",
			"placeMapX": 1,
			"placeMapY": 1,
			"placeCreatedAt": 1593713473,
			"placeUpdatedAt": 1593713473,
			"userIdx": 2,
			"placeReview": "place2 review!!",
			"categoryIdx": 3,
			"groupIdx": 1,
			"placeViews": 1
		},
		{
			"placeIdx": 306222550331,
			"placeName": "옥정",
			"placeAddress": "서울특별시 마포구 신수동 93-21",
			"placeRoadAddress": "서울특별시 마포구 신수로 106",
			"placeMapX": 306222,
			"placeMapY": 550331,
			"placeCreatedAt": 1593710000,
			"placeUpdatedAt": 1593710000,
			"userIdx": 2,
			"placeReview": "jmt",
			"categoryIdx": 1,
			"groupIdx": 1,
			"placeViews": 0
		},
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