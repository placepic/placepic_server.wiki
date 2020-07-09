## [GET] 장소 조회하기 - 그룹별 장소 조회 (준엽)
> 준엽 - `ISSUE #24`
<img src="https://github.com/placepic/placepic_server/blob/master/public/images/placelist.png" width="300" />
<br/>

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /places/group/:groupIdx | 그룹별 전체 장소 조회 |
| GET | /places/group/:groupIdx?sort=desc&categoryIdx=1&tagIdx=1,3&subwayIdx=1,4,5 | 전체 장소 조회, 필터링(query에 category가 없으면 필터링 무시) |


### 요청 예시
```
{baseURL}/places/group/1?sort=desc&categoryIdx=1&tagIdx=1,3&subwayIdx=1,4,5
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
| subway | 장소 지하철 객체 배열 | Array |  |
| subwayIdx | 장소 지하철 index | Number |  |
| subwayName | 장소 지하철 이름 | String | |
| subwayLine | 장소 지하철 호선 객체 배열 | Array |  |
| subwayLineIdx | 장소 지하철 호선 index | Number |  |
| subwayLineNumber | 장소 지하철 호선 번호 | Number |  |
| subwayLineName | 장소 지하철 호선 이름 | String |  |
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
            "placeCreatedAt": 1594283107,
            "placeUpdatedAt": 1594283107,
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
            "subway": [
                {
                    "subwayIdx": 38,
                    "subwayName": "신촌역",
                    "subwayLine": [
                        {
                            "subwayLineIdx": 57,
                            "subwayLineNumber": 2,
                            "subwayLineName": "2호선"
                        },
                        {
                            "subwayLineIdx": 58,
                            "subwayLineNumber": 14,
                            "subwayLineName": "경의중앙선"
                        }
                    ]
                },
                {
                    "subwayIdx": 37,
                    "subwayName": "홍대입구역",
                    "subwayLine": [
                        {
                            "subwayLineIdx": 54,
                            "subwayLineNumber": 2,
                            "subwayLineName": "2호선"
                        },
                        {
                            "subwayLineIdx": 55,
                            "subwayLineNumber": 14,
                            "subwayLineName": "경의중앙선"
                        },
                        {
                            "subwayLineIdx": 56,
                            "subwayLineNumber": 16,
                            "subwayLineName": "공항철도"
                        }
                    ]
                }
            ],
            "user": {
                "userIdx": 3,
                "userName": "최영훈",
                "email": "test",
                "profileURL": ""
            },
            "imageUrl": [
                "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594283106311.png",
                "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594283106322.jpeg"
            ]
        },
        {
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
                    "subwayName": "금정역",
                    "subwayLine": [
                        {
                            "subwayLineIdx": 1,
                            "subwayLineNumber": 4,
                            "subwayLineName": "4호선"
                        },
                        {
                            "subwayLineIdx": 2,
                            "subwayLineNumber": 1,
                            "subwayLineName": "1호선"
                        }
                    ]
                },
                {
                    "subwayIdx": 2,
                    "subwayName": "신대방역",
                    "subwayLine": [
                        {
                            "subwayLineIdx": 3,
                            "subwayLineNumber": 2,
                            "subwayLineName": "2호선"
                        }
                    ]
                },
                {
                    "subwayIdx": 3,
                    "subwayName": "용마산역",
                    "subwayLine": [
                        {
                            "subwayLineIdx": 4,
                            "subwayLineNumber": 7,
                            "subwayLineName": "7호선"
                        }
                    ]
                }
            ],
            "user": {
                "userIdx": 2,
                "userName": "김동관",
                "email": "sunilair@naver.com",
                "profileURL": ""
            },
            "imageUrl": []
        },
        {
            "placeIdx": 445419356306,
            "placeName": "place1 name",
            "placeAddress": "place1 address",
            "placeRoadAddress": "place1 road address",
            "placeMapX": 445419,
            "placeMapY": 356306,
            "placeCreatedAt": 1593710000,
            "placeUpdatedAt": 1593710000,
            "placeReview": "place1 review!!",
            "category": {
                "categoryIdx": 1,
                "categoryName": "맛집"
            },
            "groupIdx": 1,
            "placeViews": 1,
            "tag": [],
            "subway": [],
            "user": {
                "userIdx": 2,
                "userName": "김동관",
                "email": "sunilair@naver.com",
                "profileURL": ""
            },
            "imageUrl": []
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