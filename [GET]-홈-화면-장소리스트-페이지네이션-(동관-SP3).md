
## [GET] 홈 화면 장소리스트(친생픽)페이지네이션(동관SP3)
> 동관

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /places/home/page/:groupIdx | 홈 화면 장소리스트  |


### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 파라미터,쿼리
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| groupIdx | 그룹 고유번호 | INTEGER | NON-NULL |
|  page     |   고유 페이지 번호 | INTEGER        | NON-NULL   |

### 요청 예시
```
{baseURL}/places/home/page/1?page=1
{baseURL}/places/home/page/1?page=2
```

#### 성공 (PAGE = 1)
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "플레이스 조회 성공",
    "data": {
        "places": [
            {
                "userIdx": 188,
                "placeIdx": 254,
                "groupIdx": 17,
                "userName": "최영훈",
                "part": "수정마음소속이에요",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600788295094.jpg",
                "placeName": "된장예술과술",
                "placeReview": "아 당연히되죠이제",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1601218431020.jpg",
                "placeCreatedAt": 1601218431,
                "subway": [
                    "아차산역"
                ],
                "tag": [
                    "남녀분리화장실"
                ],
                "likeCnt": 1
            },
            {
                "userIdx": 188,
                "placeIdx": 252,
                "groupIdx": 17,
                "userName": "최영훈",
                "part": "수정마음소속이에요",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600788295094.jpg",
                "placeName": "선릉 루프",
                "placeReview": "선릉 루프탑이다 장소다",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600930068012.jpeg",
                "placeCreatedAt": 1600930068,
                "subway": [
                    "종각역",
                    "공덕역"
                ],
                "tag": [
                    "웨이팅이있는",
                    "해장하기좋은",
                    "브레이크타임",
                    "내부화장실"
                ],
                "likeCnt": 1
            },
            {
                "userIdx": 188,
                "placeIdx": 250,
                "groupIdx": 17,
                "userName": "최영훈",
                "part": "수정마음소속이에요",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600788295094.jpg",
                "placeName": "최미삼순대",
                "placeReview": "최미삼 순대국 개ㅅ맛있따 진",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600926748291.png",
                "placeCreatedAt": 1600926748,
                "subway": [
                    "건대입구역",
                    "구의역"
                ],
                "tag": [
                    "웨이팅이있는",
                    "해장하기좋은",
                    "브레이크타임",
                    "내부화장실"
                ],
                "likeCnt": 1
            },
            {
                "userIdx": 188,
                "placeIdx": 249,
                "groupIdx": 17,
                "userName": "최영훈",
                "part": "수정마음소속이에요",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600788295094.jpg",
                "placeName": "롸카두들내쉬빌핫치킨",
                "placeReview": "롸??롸카 뚜들뚜들 어쩌구 ...\n\n이름 외우기가 어려운..수제버거집 롸카두들내쉬빌핫취킨!\n\n가지각색 스티커 보드로 인테리어부터 힙한 느낌을 줍니당\n\n롯어쩌구 케어쩌구 패스트푸드버거 디폴트 소고기 패티랑 달리\n\n미쿡 내쉬빌 서타일 치킨을 맛볼 수 있어요! \n\n특히 맵기 조절이 가능해서 한쿡인 입맛에 딱입니당\n\n버거 종류 따라 다른 번을 쓴다는 점도 특색있어요!",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1600771352799.jpg",
                "placeCreatedAt": 1600771352,
                "subway": [
                    "용산역"
                ],
                "tag": [
                    "웨이팅이있는",
                    "해장하기좋은",
                    "브레이크타임",
                    "내부화장실"
                ],
                "likeCnt": 1
            }
        ],
        "totalPage": 1
    }
}
```

#### 성공 (PAGE = 2)....
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "플레이스 조회 성공",
    "data": [
        {
            "userIdx": 77,
            "placeIdx": 229,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "잇텐고",
            "placeReview": "나 여기 진짜 진지하게 여러분이 여기는 꼭 한 번 먹어봤으면 좋겠어. 내 인생 라멘집이고 나 면 잘 못먹는데도 여기 가면 한그릇 뚝딱 가능 >___< 그리고 여기서는 다른거 쳐다도 보지말고 일단 처음 갔다 ? 그럼 무조건 바질라멘을 먹어야해 아 다른 것도 맛있어 보이는데 저거 먹을까 ? 아니 안돼. 그냥 무조건 바질라멘을 먹어 여긴 바질라멘을 위해 탄생한 집이니까. 그리고 잇텐고에 가면 토마토 쯔께모노는 가볍게 2개정도는 먹어야 된다고 생각해 화이트 와인과 설탕에 절여진 방울 토마토를 입에 넣는 순간 세상이 달콤해지고 그 뒤로 들어올 바질라멘의 진함을 극대화시켜주거든. 다들 알았지 ? 기억해 잇텐고 하면 바질라멘과 토마토 쯔께모노야.",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598574948190.jpg",
            "placeCreatedAt": 1598574948,
            "subway": [
                "합정역"
            ],
            "tag": [
                "웨이팅이있는",
                "브레이크타임"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 88,
            "placeIdx": 203,
            "groupIdx": 1,
            "userName": "조희연",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87657725-2c459180-c796-11ea-9e37-9178b4b81e61.jpg",
            "placeName": "어니언 성수",
            "placeReview": "짱맛있어요",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598440267915.jpg",
            "placeCreatedAt": 1598440268,
            "subway": [
                "성수역",
                "성수역",
                "성수역"
            ],
            "tag": [
                "가성비있는"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 88,
            "placeIdx": 198,
            "groupIdx": 1,
            "userName": "조희연",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87657725-2c459180-c796-11ea-9e37-9178b4b81e61.jpg",
            "placeName": "비스트로J",
            "placeReview": "명이나물 파스타 처음먹어봤는데 너무 맛있어요 그리고 메뉴 하나 주문할때마다 음료수나 커피 공짜..! 맛도 좋고 손님을 위한 기본서비스가 좋아서 부모님모시고 가고싶은 곳입니다 대신 인기있는 곳이라 자리가 없을 수 있어요.. 내부가 넓은데도 거의 꽉 차있습니다",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598439115382.jpg",
            "placeCreatedAt": 1598439115,
            "subway": [
                "예술회관역",
                "예술회관역",
                "예술회관역",
                "인천터미널역",
                "예술회관역"
            ],
            "tag": [
                "가성비있는",
                "웨이팅이있는"
            ],
            "likeCnt": 2
        },
        {
            "userIdx": 88,
            "placeIdx": 196,
            "groupIdx": 1,
            "userName": "조희연",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87657725-2c459180-c796-11ea-9e37-9178b4b81e61.jpg",
            "placeName": "계절의단락",
            "placeReview": "분위기 있는 브런치카페예요 오픈토스트가 정말 맛있어요 쓰다보니 또 생각나는 맛.. 또 먹고싶다..",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598436802508.jpg",
            "placeCreatedAt": 1598436802,
            "subway": [
                "예술회관역",
                "예술회관역"
            ],
            "tag": [
                "화장실이쾌적한",
                "내부화장실",
                "브레이크타임"
            ],
            "likeCnt": 2
        },
        {
            "userIdx": 78,
            "placeIdx": 195,
            "groupIdx": 1,
            "userName": "김한솔",
            "part": "TI",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87677021-41311d80-c7b4-11ea-8fd5-baea4dfd9714.jpg",
            "placeName": "두찜 인천부평점",
            "placeReview": "ㅎㅎ 로제 먹음 맛나더 ㅎㅎ 배부르당ㅎㅎ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598422551011.jpg",
            "placeCreatedAt": 1598422551,
            "subway": [
                "부평역"
            ],
            "tag": [
                "가성비있는",
                "밥술다되는"
            ],
            "likeCnt": 1
        }
    ]
}
```
#### 실패 


* 서버 내부 에러 statusCode : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```
------

****