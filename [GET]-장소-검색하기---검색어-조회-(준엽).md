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
| count | 결과 갯수 | Number ||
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
    "data": {
        "result": [
            {
                "placeIdx": 38,
                "placeName": "최미삼 순대국 능동점",
                "placeAddress": "경기도 화성시 능동 460-23",
                "placeRoadAddress": "경기도 화성시 동탄지성로 187",
                "placeMapX": 316331,
                "placeMapY": 512587,
                "placeCreatedAt": 1594406823,
                "placeUpdatedAt": 1594406823,
                "placeReview": "동탄 최미삼 순대국,,,, 무조건 먹어주세요 ㅠㅠ 특히 내장국밥이 진짜 진국입니다 ... 체고다.... 미쳤다.... 우와 .....",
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
                        "tagIdx": 6,
                        "tagName": "밥술다되는",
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
                        "subwayIdx": 25,
                        "subwayName": "동대문역사문화공원역",
                        "subwayLine": [
                            2,
                            4,
                            5
                        ]
                    },
                    {
                        "subwayIdx": 4,
                        "subwayName": "강변역",
                        "subwayLine": [
                            2
                        ]
                    },
                    {
                        "subwayIdx": 2,
                        "subwayName": "신대방역",
                        "subwayLine": [
                            2
                        ]
                    },
                    {
                        "subwayIdx": 4,
                        "subwayName": "강변역",
                        "subwayLine": [
                            2
                        ]
                    }
                ],
                "user": {
                    "userIdx": 3,
                    "userName": "최영훈",
                    "email": "placepic3@google.com",
                    "profileURL": ""
                },
                "imageUrl": [
                    "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594406822499.HEIC"
                ]
            }
        ],
        "count": 1
    }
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