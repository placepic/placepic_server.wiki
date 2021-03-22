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

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "장소 조회 성공",
    "data": {
        "result": [
            {
                "placeIdx": 59,
                "placeName": "투썸플레이스 신논현역",
                "placeAddress": "서울특별시 강남구 논현동 200-7",
                "placeRoadAddress": "서울특별시 강남구 강남대로 476 urbanhive",
                "placeMapX": 313978,
                "placeMapY": 545192,
                "placeCreatedAt": 1594413067,
                "placeUpdatedAt": 1594413067,
                "placeReview": "신논현역 3번 출구 쪽에 있는 카페입니다!! 복층 구조이고 2층이 아주 넓고 다양한 테마의 공간이 있어서 공부하기도 좋고, 회의하기에도 좋을 것 같아요!\n근데 와이파이가 잘 안되는 단점이 ㅠㅠㅠ",
                "category": {
                    "categoryIdx": 3,
                    "categoryName": "카페"
                },
                "groupIdx": 1,
                "placeViews": 0,
                "tag": [
                    {
                        "tagIdx": 29,
                        "tagName": "공부하기좋은",
                        "tagIsBasic": 0,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 30,
                        "tagName": "회의하기좋은",
                        "tagIsBasic": 0,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 34,
                        "tagName": "복층",
                        "tagIsBasic": 1,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 37,
                        "tagName": "내부화장실",
                        "tagIsBasic": 1,
                        "categoryIdx": 3
                    }
                ],
                "subway": [
                    {
                        "subwayIdx": 566,
                        "subwayName": "신논현역",
                        "subwayLine": [
                            9
                        ]
                    }
                ],
                "user": {
                    "userIdx": 79,
                    "userName": "이정연\n\n\n",
                    "email": "placepic2@google.com",
                    "profileURL": ""
                },
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594413065408.png"
                ],
                "likeCnt": 5,
                "commentCnt": 0
            },
            {
                "placeIdx": 57,
                "placeName": "빈플루",
                "placeAddress": "서울특별시 서대문구 북가좌동 278-9",
                "placeRoadAddress": "서울특별시 서대문구 응암로 118 1층 카페",
                "placeMapX": 304269,
                "placeMapY": 553966,
                "placeCreatedAt": 1594410322,
                "placeUpdatedAt": 1594410322,
                "placeReview": "뭔가 한적하면서도 깔끔한 인테리어,, 그러면서두 노출 콘크리트까지 완전 인스타 재질 카페. 근데 의자는 벨루,,(등 받침X) 큰 테이블에는 콘센트가 있는데 다른 곳은 초큼 부족했어요. 화장실은 남녀 분리되있구 널찍하구 깔끔했어요~",
                "category": {
                    "categoryIdx": 3,
                    "categoryName": "카페"
                },
                "groupIdx": 1,
                "placeViews": 0,
                "tag": [
                    {
                        "tagIdx": 29,
                        "tagName": "공부하기좋은",
                        "tagIsBasic": 0,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 26,
                        "tagName": "화장실이쾌적한",
                        "tagIsBasic": 0,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 32,
                        "tagName": "오래있기좋은",
                        "tagIsBasic": 0,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 34,
                        "tagName": "복층",
                        "tagIsBasic": 1,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 35,
                        "tagName": "24시간",
                        "tagIsBasic": 1,
                        "categoryIdx": 3
                    },
                    {
                        "tagIdx": 36,
                        "tagName": "남녀분리화장실",
                        "tagIsBasic": 1,
                        "categoryIdx": 3
                    }
                ],
                "subway": [
                    {
                        "subwayIdx": 160,
                        "subwayName": "증산역",
                        "subwayLine": [
                            6
                        ]
                    },
                    {
                        "subwayIdx": 313,
                        "subwayName": "수색역",
                        "subwayLine": [
                            14
                        ]
                    }
                ],
                "user": {
                    "userIdx": 3,
                    "userName": "최영훈",
                    "email": "placepic3@google.com",
                    "profileURL": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png"
                },
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594410321449.jpeg"
                ],
                "likeCnt": 5,
                "commentCnt": 0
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