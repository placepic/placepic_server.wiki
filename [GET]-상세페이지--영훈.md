> 영훈 - `Issue #96`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /places/:placeIdx | 특정 place 조회하기 |


|이름|뷰 이미지|
|---|---|

### 요청파라미터
| name | 데이터타입            | 
| ------ | -------------------- |  
|placeIdx | NUMBER | 



### 카테고리 정보
| 카테고리 인덱스(Key) | 카테고리 이름(Value)                 |
| ------ | -------------------- | 
|  1   | 맛집 | 
|  2  | 술집| 
|  3  |카페 | 
|  4  | 스터디| 
|  5  |기타공간 | 



### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 응답 바디
| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|categoryIdx | NUMBER | 카테고리 정보|
|placeName| STRING |  place 게시물 이름 |
|placeReview|STRING| 장소 리뷰 |
|placeCreatedAt |NUMBER | 게시물 등록 시간|
|placeRoadAddress|STRING| 도로명 주소|
|isLiked | **~~STRING~~ Boolean**| 내가 좋아요 눌렀는지 ~~(서버에서 보낼땐 string으로 보냄)~~|
|isBookmarked|**~~STRING~~ Boolean**|내가 북마크 눌렀는지 ~~(서버에서 보낼땐 string으로 보냄)~~| 
|likeCount|NUMBER| 좋아요 수|
|bookmarkCount|NUMBER| 북마크 수|
|subway|STRING(Array)| 지하철 역|
|imageUrl|STRING(Array)| 이미지 array|
|keyword|STRING(Array) | 키워드 태그들 (array )|
|placeInfo|STRING(Array) | 기본 정보 태그들 (array)|
|mobileNaverMapLink|STRING| 더 많은 정보 보러가기|

### 업로더  Object 응답바디
| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|userName|STRING|업로더|
|profileImageUrl|STRING|프사 이미지|
|part|STRING|파트|
|postCount|NUMBER|지금까지 작성한 글수|
|deleteBtn|BOOLEAN|내가쓴글이면 true 남이쓴글이면 false|

### likeList Object Array 응답바디

| name | 데이터타입            | 설명 |
| ------ | -------------------- |  ----|
|userName|String|좋아요 한사람 이름|
|profileImageUrl|STRING|이사람 프사|
|likeCreatedAt|NUMBER|좋아요 누른 시간(유닉스시간)|
|part|STRING| 파트|



#### 성공 
* header statusCode : 200 
```json
{
    "status": 200,
    "success": true,
    "message": "플레이스 조회 성공",
    "data": {
        "categoryIdx": 1,
        "placeName": "덕자네방앗간",
        "placeReview": "(강남역과 신논현역 사이라지만 신논현역이 훨씬 가깝습니다!) 떡볶이 덕후들은 모르면 간첩이라는 곳이지만 굉장히 작은데다 구석에 숨어있어서 찾기가 어렵습니다. 신논현역 교보문고 쪽으로 나오시면 가까워요. 가게가 매우 좁고 테이블이 다닥다닥 붙어있어서 혼자 빠르게 먹고 나오기 적합합니다. 사람이 늘 많지만 회전율이 좋아요. 뚱뚱하고 쫄깃한 가래떡, 이게 뭐지? 싶지만 정말 독특한 조합으로 자꾸 먹게되는 감자샐러드, 그리고 중독적인 소스... 필자는 강경 밀떡파 이지만 여기에서만은 쌀떡 최고를 외칩니다. 참고로 포장시에는 감자샐러드가 제공되지 않습니다! ",
        "placeCreatedAt": 1594414499,
        "placeRoadAddress": "서울특별시 용산구 독서당로34길 16",
        "isLiked": true,
        "isBookmarked": false,
        "likeCount": 1,
        "bookmarkCount": 0,
        "subway": [
            "신논현역",
            "강남역"
        ],
        "imageUrl": [
            "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594414498901.jpeg"
        ],
        "keyword": [
            "웨이팅이있는"
        ],
        "placeInfo": [
            "남녀분리화장실"
        ],
        "uploader": {
            "userName": "이정연",
            "profileImageUrl": null,
            "part": "PM",
            "postCount": 8,
            "deleteBtn": false
        },
        "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594797939758.png",
        "likeList": [
            {
                "userName": "최영훈",
                "profileImageUrl": "https://user-images.githubusercontent.com/61861809/86873001-6b317280-c118-11ea-941c-731a60d322dd.png",
                "likeCreatedAt": 1594669894,
                "part": "sopt"
            },
            {
                "userName": "김동관",
                "profileImageUrl": null,
                "likeCreatedAt": 1594671830,
                "part": "서버"
            }
        ]
    }
}
```

#### 실패 


* 서버 내부 에러 header statusCode : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
------

