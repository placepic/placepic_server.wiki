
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
    "data": [
        {
            "userIdx": 77,
            "placeIdx": 241,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "홍곱창 동덕여대점",
            "placeReview": "여기 안먹어봤음 동덕여대생 아니다.",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598710108527.jpg",
            "placeCreatedAt": 1598710108,
            "subway": [
                "월곡역"
            ],
            "tag": [
                "밥술다되는"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 77,
            "placeIdx": 240,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "427월곡닭갈비",
            "placeReview": "사진으로 설명이 다 됐다고 본다. 비주얼 죽이지 ? 볶음밥 시키면 사장님이 인원수대로 계란 후라이 해주셔. 최고야.",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598665072977.jpg",
            "placeCreatedAt": 1598665073,
            "subway": [
                "상월곡역"
            ],
            "tag": [
                "가성비있는",
                "단체석있는",
                "화장실이쾌적한",
                "남녀분리화장실",
                "내부화장실",
                "브레이크타임"
            ],
            "likeCnt": 4
        },
        {
            "userIdx": 81,
            "placeIdx": 235,
            "groupIdx": 1,
            "userName": "배민주",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87662455-2e5f1e80-c79d-11ea-8a8f-6a61b0d493ca.jpg",
            "placeName": "신닭발닭날개",
            "placeReview": "인생 닭발집. 불냄새가 나는 무뼈양념닭발이 너무 맛있습니다.. 날치알 주먹밥과 함께라면 한끼식사도 뚝딱 ~~ 소주가 술술 ~~~ 갈릭소스에 찍어먹으면 그렇게 맛있을수가 없습니다",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598630169845.jpg",
            "placeCreatedAt": 1598630170,
            "subway": [
                "노원역"
            ],
            "tag": [
                "웨이팅이있는",
                "밥술다되는"
            ],
            "likeCnt": 4
        },
        {
            "userIdx": 77,
            "placeIdx": 231,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "금돼지식당",
            "placeReview": "방탄소년단이 좋아하는 식당이래서 가기 싫었는데 내가 또 삼겹살 킬러라서 안갈 수가 없었어. 그래서 갔지. 갔는데, 진짜 ,, 맛있더라,, 나 앞에서 다른거 너무 길게 써서 지쳐서 더 못쓰겠지만 여기 웨이팅은 좀 사악해도 먹을 가치가 있다고 봐. 다들 가자",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598575770354.jpg",
            "placeCreatedAt": 1598575770,
            "subway": [
                "약수역"
            ],
            "tag": [
                "화장실이쾌적한",
                "웨이팅이있는",
                "밥술다되는",
                "내부화장실",
                "브레이크타임"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 77,
            "placeIdx": 230,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "진성한우곱창",
            "placeReview": "가락시장은 회를 먹기 위해 간다 ? 아니, 난 진성한우곱창을 먹기 위해서 가. 여긴 진짜 그냥 미쳤어. 내가 살면서 먹어본 곱창 대창 중에 이 집을 이길 집은 없었고 내가 좀 한다는 방이동 별미곱창, 왕십리 제일곱창 다 가봤는데 진짜 진성한우에 쨉도 안돼. 나랑 정민이랑 여기 가면 아 배부르니까 조금만 먹고 나오자 하고 들어가서 모둠 3인분에 일인일국수 먹고 아 너무 맛있어서 주문을 더 안할 수가 없어서 라고 말하면서 나오는 집이야. 양이 적어서 그런거 아니냐고 ? 아니 노노 절대 아니야. 이 가격에 이 맛은 진짜 그냥 미쳤다고 봐. 내 지인들한테 여기 추천하고 욕 먹어본적 단 한 번 도 없 어. 아니 그냥 내가 추천한 데 중엔 맛없는 데가 없어 그러니까 믿고 먹자 ㅎㅎ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598575460726.jpg",
            "placeCreatedAt": 1598575461,
            "subway": [
                "가락시장역"
            ],
            "tag": [
                "가성비있는",
                "웨이팅이있는",
                "밥술다되는"
            ],
            "likeCnt": 2
        }
    ]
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