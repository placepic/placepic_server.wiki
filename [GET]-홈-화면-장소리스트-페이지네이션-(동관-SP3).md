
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

### response body
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| isAdmin | 0: 관리자, 1: 일반회원 | INTEGER | NON-NULL |

#### 성공 (PAGE = 1)
* statusCode : 200
```json
{
    "status": 200,
    "success": true,
    "message": "플레이스 조회 성공",
    "data": {
        "isAdmin": 0,
        "places": [
            {
                "userIdx": 188,
                "placeIdx": 401,
                "groupIdx": 17,
                "userName": "최영훈",
                "part": "인스타팀 짱",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1604347672598.jpg",
                "placeName": "연돈",
                "placeReview": "백종원이 오버한게 아님. 고기향 자체가 다르고 빵가루 튀김이 진짜맛있음... 그리고 안물림 ㅎㅎ 사장님보는데 연예인 보는 기분 들어서 신기했엉",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_400/1613728940398.jpg",
                "placeCreatedAt": 1613728940,
                "subway": [],
                "tag": [
                    "가성비좋은",
                    "화장실이쾌적한",
                    "웨이팅이있는",
                    "분위기좋은",
                    "친절한",
                    "시끌벅적한",
                    "인테리어예쁜",
                    "맛으로승부하는",
                    "예약가능한",
                    "주차가능",
                    "브레이크타임",
                    "예약필수"
                ],
                "likeCnt": 3
                "commentCnt": 0
            },
            {
                "userIdx": 193,
                "placeIdx": 397,
                "groupIdx": 17,
                "userName": "김다혜",
                "part": "27기 안드로이드파트",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1602242122122.jpg",
                "placeName": "투썸플레이스 서울시청점",
                "placeReview": "언재ㅜ터져 터져라 터져\n",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_400/1613397414136.jpg",
                "placeCreatedAt": 1613397414,
                "subway": [
                    "신당역"
                ],
                "tag": [
                    "아담한",
                    "혼자있기 좋은",
                    "커피가 맛있는",
                    "대형테이블",
                    "개별룸"
                ],
                "likeCnt": 1
                "commentCnt": 0
            },
            {
                "userIdx": 188,
                "placeIdx": 393,
                "groupIdx": 17,
                "userName": "최영훈",
                "part": "인스타팀 짱",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1604347672598.jpg",
                "placeName": "코코이찌방야 건대스타시티점",
                "placeReview": "진짜 매운맛 먹었는데 너무 매웠어요 ㅠ.ㅠ",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_400/1611726657786.jpg",
                "placeCreatedAt": 1611726658,
                "subway": [
                    "건대입구역"
                ],
                "tag": [
                    "공간이넓은",
                    "푸짐한",
                    "맛으로승부하는",
                    "예약가능한",
                    "주차가능"
                ],
                "likeCnt": 1
                "commentCnt": 0
            },
            {
                "userIdx": 204,
                "placeIdx": 391,
                "groupIdx": 17,
                "userName": "이수정",
                "part": "귀여운수정이에요하하하",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1614493027955.jpg",
                "placeName": "아침을여는세상 을지로지하쇼핑센터3구역점",
                "placeReview": "확인용",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_400/1609778882986.jpg",
                "placeCreatedAt": 1609778883,
                "subway": [
                    "신림역"
                ],
                "tag": [
                    "해장하기좋은",
                    "24시간",
                    "개별룸"
                ],
                "likeCnt": 1
                "commentCnt": 0
            },
            {
                "userIdx": 204,
                "placeIdx": 362,
                "groupIdx": 17,
                "userName": "이수정",
                "part": "귀여운수정이에요하하하",
                "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_200/1614493027955.jpg",
                "placeName": "카카오프렌즈 강남점",
                "placeReview": "죠르디가 계산해줌",
                "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/images/w_400/1607072897274.jpg",
                "placeCreatedAt": 1607072897,
                "subway": [
                    "강남역"
                ],
                "tag": [
                    "공간이넓은",
                    "시끌벅적한"
                ],
                "likeCnt": 5
                "commentCnt": 0
            }
        ],
        "totalPage": 10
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