## [GET] 최애장소 조회하기 - 그룹별 장소 조회 (준엽)
> 준엽 - `ISSUE #24`

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /places/group/:groupIdx | 전체 장소 조회 |
| GET | /places/group/:groupIdx?sort=desc&categoryIdx=1&tagIdx=1,3&subwayIdx=1,4,5 | 전체 장소 조회, 필터링 |


### 요청 헤더
```json
Content-Type: application/json
token: token
```

### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| groupIdx | 검색할 그룹의 index | String | params |
| sort | 정렬 기준 설정 (default: 최신순/ 값: asc, desc)  | String | query |
| categoryIdx | 카테고리 index별 필터링 | String |query / 1개 값 |
| tagIdx | 태그 index별 필터링 / 키워드, 장소 정보를 같이 사용 | String | query / ‘,’로 구분 / or 연산 |
| subwayIdx | subway index별 필터링 | String | query / ‘,’로 구분 / and 연산 |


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
| placeReview | 장소 리뷰 | String |  |
| category | 장소 카테고리 객체 | Object |  |
| categoryIdx | 장소 카테고리의 index | Number |  |
| categoryName | 장소 카테고리의 이름 | Number |  |
| groupIdx | 장소 그룹의 index | Number |  |
| placeViews | 장소 검색 횟수 | Number |  |
| tag | 장소 태그 객체 | Object |  |
| tagIdx | 장소 태그 index | Number |  |
| tagName | 장소 태그 이름 | String |  |
| tagIsBasic | 키워드 flag | Number | 0 or 1 |
| subway | 장소 지하철 객체 | Object |  |
| subwayIdx | 장소 지하철 index | Number |  |
| subwayLine | 장소 지하철 호선 number | Number |  |
| subwayName | 장소 지하철 이름 | String | |
| user | 작성자 정보 | Object |  |
| userIdx | 작성자 index | Number |  |
| userName | 작성자 이름 | String |  |
| email | 작성자 이메일 | String | 이메일이 없으면 '' |
| profileUrl | 작성자 프로필 url | String | 프로필이 없으면 '' |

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
			"category": {
				"categoryIdx": 3,
				"categoryName": "카페"
			},
			"groupIdx": 1,
			"placeViews": 1,
			"tag": [
				{
					"tagIdx": 1,
					"tagName": "와이파이빵빵한",
					"tagIsBasic": 0,
					"categoryIdx": 3
				},
				{
					"tagIdx": 2,
					"tagName": "콘센트많은",
					"tagIsBasic": 0,
					"categoryIdx": 3
				}
			],
			"subway": [
				{
					"subwayIdx": 1,
					"subwayLine": 4,
					"subwayName": "금정"
				},
				{
					"subwayIdx": 2,
					"subwayLine": 2,
					"subwayName": "신대방"
				},
				{
					"subwayIdx": 3,
					"subwayLine": 7,
					"subwayName": "용마산"
				}
			]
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