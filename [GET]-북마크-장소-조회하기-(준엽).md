## [GET] 북마크 장소 조회하기 (준엽)
> 준엽 - `ISSUE #144`
### 해당 페이지 없음

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | places/bookmark/group/:groupIdx | 그룹 내 북마크 한 장소 조회 (최신순) |
| GET | places/bookmark/group/:groupIdx?sort=asc | 그룹 내 북마크 한 장소 조회 (sorting 기준 변경) |


### 요청 예시
```
{baseURL}/places/bookmark/group/1
{baseURL}/places/bookmark/group/1?sort=asc
{baseURL}/places/bookmark/group/1?sort=desc
```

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


### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| count | 결과 갯수 | Number |  |
| result | 결과 데이터 | Array ||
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
| subway | 장소 지하철 객체 배열 | Array |  |
| subwayIdx | 장소 지하철 index | Number |  |
| subwayName | 장소 지하철 이름 | String | |
| subwayLine | 장소 지하철 호선 배열 | Number[] |  |
| user | 작성자 정보 | Object |  |
| userIdx | 작성자 index | Number |  |
| userName | 작성자 이름 | String |  |
| email | 작성자 이메일 | String | 이메일이 없으면 '' |
| profileUrl | 작성자 프로필 url | String | 프로필이 없으면 '' |
| imageUrl | 장소의 imageUrl들 | String[] | 0번 인덱스가 썸네일 이미지 |
| likeCount | 좋아요 갯수 | Number |  |

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "장소 조회 성공",
    "data": {
        "result": [
            {
                "placeIdx": 125,
                "placeName": "아라리오",
                "placeAddress": "경기도 부천시 심곡동 392-1 1층",
                "placeRoadAddress": "경기도 부천시 심곡동 392-1 1층",
                "placeMapX": 292259,
                "placeMapY": 543309,
                "placeCreatedAt": 1594930134,
                "placeUpdatedAt": 1594930134,
                "placeReview": "가성비 정말 갑이고 막걸리도 3처넌이라 남녀노소 누구나 올수있는 술집입니다.",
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
                        "tagIdx": 6,
                        "tagName": "밥술다되는",
                        "tagIsBasic": 0,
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
                "subway": [
                    {
                        "subwayIdx": 425,
                        "subwayName": "부천역",
                        "subwayLine": [
                            1
                        ]
                    }
                ],
                "user": {
                    "userIdx": 90,
                    "userName": "김동관",
                    "email": "placepic16@google.com",
                    "profileURL": ""
                },
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594930134292.jpg"
                ]
            },
            {
                "placeIdx": 60,
                "placeName": "덕자네방앗간",
                "placeAddress": "서울특별시 서초구 서초동 1303-10",
                "placeRoadAddress": "서울특별시 서초구 사평대로56길 7",
                "placeMapX": 313865,
                "placeMapY": 545015,
                "placeCreatedAt": 1594414499,
                "placeUpdatedAt": 1594414499,
                "placeReview": "(강남역과 신논현역 사이라지만 신논현역이 훨씬 가깝습니다!) 떡볶이 덕후들은 모르면 간첩이라는 곳이지만 굉장히 작은데다 구석에 숨어있어서 찾기가 어렵습니다. 신논현역 교보문고 쪽으로 나오시면 가까워요. 가게가 매우 좁고 테이블이 다닥다닥 붙어있어서 혼자 빠르게 먹고 나오기 적합합니다. 사람이 늘 많지만 회전율이 좋아요. 뚱뚱하고 쫄깃한 가래떡, 이게 뭐지? 싶지만 정말 독특한 조합으로 자꾸 먹게되는 감자샐러드, 그리고 중독적인 소스... 필자는 강경 밀떡파 이지만 여기에서만은 쌀떡 최고를 외칩니다. 참고로 포장시에는 감자샐러드가 제공되지 않습니다! ",
                "category": {
                    "categoryIdx": 1,
                    "categoryName": "맛집"
                },
                "groupIdx": 1,
                "placeViews": 0,
                "tag": [
                    {
                        "tagIdx": 5,
                        "tagName": "웨이팅이있는",
                        "tagIsBasic": 0,
                        "categoryIdx": 1
                    },
                    {
                        "tagIdx": 8,
                        "tagName": "남녀분리화장실",
                        "tagIsBasic": 1,
                        "categoryIdx": 1
                    }
                ],
                "subway": [
                    {
                        "subwayIdx": 566,
                        "subwayName": "신논현역",
                        "subwayLine": [
                            9
                        ]
                    },
                    {
                        "subwayIdx": 13,
                        "subwayName": "강남역",
                        "subwayLine": [
                            2,
                            13
                        ]
                    }
                ],
                "user": {
                    "userIdx": 79,
                    "userName": "이정연",
                    "email": "placepic2@google.com",
                    "profileURL": ""
                },
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594414498901.jpeg"
                ],
                likeCount: 2
            }
        ],
        "count": 2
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