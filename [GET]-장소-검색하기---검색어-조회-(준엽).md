## [GET] 장소 검색하기 - 검색어 조회 (준엽)
> 준엽 - `ISSUE #24`

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /places/search/group/:groupIdx?query | 검색어 장소 조회 |

### 해당 뷰 없음

### 요청 예시
```
{baseURL}/places/search/group/1?query=시래기
```
### 요청 헤더
```json
Content-Type: application/json
token: token
```

### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| query | 검색어 | String | query / placeName을 검색 / query가 없으면 에러 |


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
| imageUrl | 장소의 imageUrl들 | String[] | 0번 인덱스가 썸네일 이미지 |

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "장소 조회 성공",
    "data": [
        {
            "placeIdx": 306286550517,
            "placeName": "순남시래기 서강대점",
            "placeAddress": "서울특별시 마포구 신수동 81-136",
            "placeRoadAddress": "서울특별시 마포구 백범로 28 제2서강빌",
            "placeMapX": 306286,
            "placeMapY": 550517,
            "placeCreatedAt": 1594044454,
            "placeUpdatedAt": 1594044454,
            "placeReview": "아니 난 여기 오늘 못감 ",
            "category": {
                "categoryIdx": 1,
                "categoryName": "맛집"
            },
            "groupIdx": 1,
            "placeViews": 0,
            "tag": [
                {
                    "tagIdx": 1,
                    "tagName": "가성비있는",
                    "tagIsBasic": 0,
                    "categoryIdx": 1
                },
                {
                    "tagIdx": 2,
                    "tagName": "해장하기좋은",
                    "tagIsBasic": 0,
                    "categoryIdx": 1
                },
                {
                    "tagIdx": 3,
                    "tagName": "단체석있는",
                    "tagIsBasic": 0,
                    "categoryIdx": 1
                },
                {
                    "tagIdx": 7,
                    "tagName": "24시간",
                    "tagIsBasic": 1,
                    "categoryIdx": 1
                },
                {
                    "tagIdx": 8,
                    "tagName": "남녀분리화장실",
                    "tagIsBasic": 1,
                    "categoryIdx": 1
                },
                {
                    "tagIdx": 9,
                    "tagName": "내부화장실",
                    "tagIsBasic": 1,
                    "categoryIdx": 1
                }
            ],
            "subway": [],
            "user": {
                "userIdx": 3,
                "userName": "최영훈",
                "email": "test",
                "profileURL": ""
            },
            "imageUrl": [
                "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594044445998.png",
                "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594044446010.jpeg"
            ]
        }
    ]
}
```
#### 실패
* BAD_REQUEST - query 누락
``` json
{
    "status": 400,
    "success": false
}
```

* 서버 내부 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```