## [GET] 장소 조회하기 - 특정 장소 조회 (준엽)
> 준엽 - `ISSUE #24`

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /places/:placeIdx | 특정 장소 조회 |


### 요청 헤더
```json
Content-Type: application/json
token: token
```

### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| placeIdx | 검색할 장소의 index | String | params |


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
| subway | 지하철 정보 | Object |  |
| tag | 태그 정보 | Object | 키워드, 장소정보 포함 |
| user | 작성자 정보 | Object |  |

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "장소 조회 성공",
    "data": {
        "placeIdx": 2,
        "placeName": "place2 name",
        "placeAddress": "place2 address",
        "placeRoadAddress": "place2 road address",
        "placeMapX": 1,
        "placeMapY": 1,
        "placeCreatedAt": 1593713473,
        "placeUpdatedAt": 1593713473,
        "placeReview": "place2 review!!",
        "category": {
            "categoryIdx": 3,
            "categoryName": "카페"
        },
        "groupIdx": 1,
        "placeViews": 1,
        "tag": [],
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
        ],
        "user": {
            "userIdx": 2,
            "userName": "김동관",
            "email": "sunilair@naver.com",
            "profileURL": ""
        }
    }
}
```
#### 실패
* 해당 index의 장소 없음
``` json
{
	"status": 400,
	"success": false,
	"message": "장소 없음"
}
```
* 서버 내부 에러
```json
{
    "status": 600,
    "message": "데이터베이스 에러"
}
```