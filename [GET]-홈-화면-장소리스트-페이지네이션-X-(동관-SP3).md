
## [GET] 홈 화면 장소리스트(친생픽)페이지네이션 X (동관SP3)
> 동관

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| GET    | /places/home/:groupIdx | 홈 화면 장소리스트  |


### 요청 헤더
```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 파라미터,쿼리
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| groupIdx | 그룹 고유번호 | INTEGER | NON-NULL |

### 요청 예시
```
{baseURL}/places/home/1
{baseURL}/places/home/2
```

#### 성공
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
        },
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
        },
        {
            "userIdx": 79,
            "placeIdx": 187,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "홍대 조폭 떡볶이",
            "placeReview": "이름은 조폭인데 맛은 깡패에요",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595057472288.jpg",
            "placeCreatedAt": 1595057472,
            "subway": [
                "홍대입구역"
            ],
            "tag": [
                "밥술다되는",
                "남녀분리화장실"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 79,
            "placeIdx": 173,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "24시 와구아구찜",
            "placeReview": "여기 24시간 진짜 가성비 갑 밥술집이에요,,,너무싸서 술이 술술 들어가는데 오늘 발표끝나고 각자 팀원들과 밥먹고 술한잔 하러 가시죠~~~~!!!\n\n26기 솝트 여러분 드디어 앱잼을 마지막으로 26기활동이 마무리 됐습니다. 의미깊었던 경험이었고 모두들 값진 결과물을 얻어가셨으면 좋겠습니다. 수고하셨습니다!! ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595028174837.jpg",
            "placeCreatedAt": 1595028176,
            "subway": [
                "선릉역"
            ],
            "tag": [
                "가성비있는",
                "밥술다되는",
                "24시간",
                "남녀분리화장실",
                "내부화장실"
            ],
            "likeCnt": 5
        },
        {
            "userIdx": 77,
            "placeIdx": 172,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "칠백식당삼성직영점",
            "placeReview": "여기 진짜 꼭 드셔보세요 육사시미가 정말 맛있고 밑반찬도 다 직접 만드신다고 해요 밥이 땡기신다면 곤드레밥이랑 된장찌개를 드셔보세요!!!! 장아찌국수도 존맛탱!",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595024713952.jpg",
            "placeCreatedAt": 1595024714,
            "subway": [
                "삼성중앙역",
                "선정릉역"
            ],
            "tag": [
                "단체석있는",
                "밥술다되는",
                "남녀분리화장실",
                "예약가능한"
            ],
            "likeCnt": 4
        },
        {
            "userIdx": 89,
            "placeIdx": 171,
            "groupIdx": 1,
            "userName": "홍준엽",
            "part": "서버",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87677251-835a5f00-c7b4-11ea-9d09-64a4d51feebf.jpg",
            "placeName": "아일랜드이너프 파티룸 선릉점",
            "placeReview": "안녕하세여 플피기여러분 분위기 깡패..장소 바로 여깁니다.. 지난해 이곳에서 저는 광란의 파티를 즐겼었는데 여러분과 한번더 오고싶어서 올려욯ㅎ 가고싶은사람 좋아요~~ 누르기~~",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595022653652.jpg",
            "placeCreatedAt": 1595022654,
            "subway": [
                "선정릉역",
                "선릉역"
            ],
            "tag": [
                "와이파이빵빵한",
                "화장실이쾌적한",
                "공간이넓은",
                "콘센트많은",
                "식기가많은",
                "화장실2개이상",
                "남녀분리화장실",
                "테라스",
                "냉난방잘되는",
                "냉장고"
            ],
            "likeCnt": 6
        },
        {
            "userIdx": 80,
            "placeIdx": 170,
            "groupIdx": 1,
            "userName": "유희수",
            "part": "TI",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87662448-2dc68800-c79d-11ea-9f57-46ba2b6598c1.jpg",
            "placeName": "선릉루프탑파티룸 코지테라스",
            "placeReview": "주택가에 위치하고 있지만 선릉역과 가까운곳입니다.",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595022224161.jpg",
            "placeCreatedAt": 1595022224,
            "subway": [
                "선릉역",
                "선정릉역"
            ],
            "tag": [
                "와이파이빵빵한",
                "화장실이쾌적한",
                "화장실2개이상",
                "24시간",
                "내부화장실",
                "루프탑",
                "업무용테이블"
            ],
            "likeCnt": 4
        },
        {
            "userIdx": 89,
            "placeIdx": 168,
            "groupIdx": 1,
            "userName": "홍준엽",
            "part": "서버",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87677251-835a5f00-c7b4-11ea-9d09-64a4d51feebf.jpg",
            "placeName": "윤씨밀방",
            "placeReview": "존맛탱 jmt",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595017768022.jpg",
            "placeCreatedAt": 1595017768,
            "subway": [
                "상수역"
            ],
            "tag": [
                "웨이팅이있는",
                "내부화장실",
                "브레이크타임"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 77,
            "placeIdx": 165,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "웨일펍",
            "placeReview": "바로바로 여기는 플피기들 팀빌딩 당일 술을 먹었던 장소입니다 맥주와 다양한 칵테일이 있는데욥 우리 플피기 진수가 칵테일에 관심이 많아서 저희한테 칵테일을 추천해줬어룡 ㅎㅎ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595016639435.jpg",
            "placeCreatedAt": 1595016639,
            "subway": [
                "상수역"
            ],
            "tag": [
                "서비스가좋은",
                "간단한1차",
                "낮술가능한"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 90,
            "placeIdx": 164,
            "groupIdx": 1,
            "userName": "디케이1",
            "part": "26기서버파트",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598197051974.jpg",
            "placeName": "닭꼬얌",
            "placeReview": "닭꼬얌,,,,저는 여기 6번 가봤습니다,, 여기까지만 하겠습니다",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595016361187.jpg",
            "placeCreatedAt": 1595016361,
            "subway": [
                "상수역"
            ],
            "tag": [
                "가성비있는",
                "단체석있는",
                "화장실이쾌적한",
                "밥술다되는",
                "내부화장실",
                "브레이크타임",
                "예약가능한"
            ],
            "likeCnt": 7
        },
        {
            "userIdx": 86,
            "placeIdx": 163,
            "groupIdx": 1,
            "userName": "이유진",
            "part": "iOS",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87682854-4e053f80-c7bb-11ea-8080-852f5a19c60a.jpg",
            "placeName": "라멘트럭",
            "placeReview": "안녕하세요 솝트여러분 플피기 최강 귀요미 이유진입니다 ~~~ 저는 어제 라멘트럭을 다녀왔는데요 친구들과 갔다왔는데 정말 가성비갑이고 점심시간이나 저녁시간에 가게된다면 약간의 웨이팅이 있을 수 있지만 조금만 기다리신다면 환상의 국물맛을 느끼실 수 있습니다 굳이 이 시국에 일본을 가실필요없고 홍대 라멘트럭을 방문하신다면 일본에서 느낄 수 있는 라멘맛을 그대로 느끼실 수 있습니당❤",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595016037935.jpg",
            "placeCreatedAt": 1595016038,
            "subway": [
                "홍대입구역",
                "상수역"
            ],
            "tag": [
                "가성비있는",
                "해장하기좋은",
                "웨이팅이있는",
                "브레이크타임"
            ],
            "likeCnt": 6
        },
        {
            "userIdx": 81,
            "placeIdx": 162,
            "groupIdx": 1,
            "userName": "배민주",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87662455-2e5f1e80-c79d-11ea-8a8f-6a61b0d493ca.jpg",
            "placeName": "건달포차",
            "placeReview": "여기는 바로바로 젊은피가 들끓는 솝트인들이 원하는 24시간 술집 건달포차입니다 저희 플피기 팀원 김동관씨가 가보고 가성비 좋은 술집이라고 자랑을 하고 다닙니다 솝트여러분들도 홍대에서 술을 마시게 된다면 존맛탱 가성비 갑 건달포차 한번 가보시는건 어떨까용 ㅎㅎ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595015747913.jpg",
            "placeCreatedAt": 1595015748,
            "subway": [
                "홍대입구역"
            ],
            "tag": [
                "서비스가좋은",
                "간단한1차",
                "낮술가능한",
                "술게임가능한",
                "24시간",
                "흡연실"
            ],
            "likeCnt": 2
        },
        {
            "userIdx": 81,
            "placeIdx": 161,
            "groupIdx": 1,
            "userName": "배민주",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87662455-2e5f1e80-c79d-11ea-8a8f-6a61b0d493ca.jpg",
            "placeName": "교수곱창 3호점",
            "placeReview": "홍대 교수곱창 유명하죠~~~~솝트여러분들은 알고계신가요????? 여기는 소곱창이 유명하지만 돼지곱창을 먹어도 존맛탱♡ 다먹구 볶음밥까지 먹으면 환상의 조합!!!",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595015467763.jpg",
            "placeCreatedAt": 1595015467,
            "subway": [
                "홍대입구역"
            ],
            "tag": [
                "화장실이쾌적한",
                "밥술다되는",
                "남녀분리화장실",
                "내부화장실",
                "예약가능한"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 80,
            "placeIdx": 160,
            "groupIdx": 1,
            "userName": "유희수",
            "part": "TI",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87662448-2dc68800-c79d-11ea-9f57-46ba2b6598c1.jpg",
            "placeName": "홍마떡 홍대본점",
            "placeReview": "홍마떡 플피기 팀원들과 맛집이래서 다녀왔는데 정말 맛있고 특히 마늘향이 솔솔나서 둘이먹어도 하나 죽어도 모를정도였습니다..! 솝트여러분께 강추드립니다\n",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595014598537.jpg",
            "placeCreatedAt": 1595014598,
            "subway": [
                "홍대입구역",
                "합정역"
            ],
            "tag": [
                "가성비있는",
                "웨이팅이있는",
                "남녀분리화장실"
            ],
            "likeCnt": 5
        },
        {
            "userIdx": 84,
            "placeIdx": 156,
            "groupIdx": 1,
            "userName": "이수정",
            "part": "안드로이드",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87657729-2e0f5500-c796-11ea-843f-8e165bda85ba.jpg",
            "placeName": "르하임스터디카페 신림대학동점",
            "placeReview": "공부하기.최고",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1595000954008.JPG",
            "placeCreatedAt": 1595000954,
            "subway": [
                "서울대입구역",
                "신림역"
            ],
            "tag": [
                "와이파이빵빵한",
                "화장실이쾌적한",
                "의자가편안한",
                "테이블이넓은",
                "콘센트많은",
                "공부하기좋은",
                "회의하기좋은",
                "오래있기좋은",
                "혼자공부할때",
                "24시간",
                "남녀분리화장실",
                "내부화장실",
                "대형테이블"
            ],
            "likeCnt": 5
        },
        {
            "userIdx": 82,
            "placeIdx": 153,
            "groupIdx": 1,
            "userName": "이한나",
            "part": "디자이너",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87666432-96b0fe80-c7a3-11ea-9778-f4c8096906a7.png",
            "placeName": "오꼬뎅",
            "placeReview": "안냐세요 ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594997066667.jpg",
            "placeCreatedAt": 1594997072,
            "subway": [
                "선릉역",
                "선정릉역"
            ],
            "tag": [
                "해장하기좋은",
                "단체석있는",
                "화장실이쾌적한",
                "밥술다되는",
                "예약가능한"
            ],
            "likeCnt": 5
        },
        {
            "userIdx": 78,
            "placeIdx": 151,
            "groupIdx": 1,
            "userName": "김한솔",
            "part": "TI",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87677021-41311d80-c7b4-11ea-8fd5-baea4dfd9714.jpg",
            "placeName": "뽕나무쟁이 선릉본점",
            "placeReview": "수요미식회에도 나온 맛집입니다 ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594996749922.png",
            "placeCreatedAt": 1594996755,
            "subway": [
                "선정릉역",
                "선릉역"
            ],
            "tag": [
                "가성비있는",
                "단체석있는",
                "화장실이쾌적한",
                "밥술다되는",
                "남녀분리화장실",
                "내부화장실"
            ],
            "likeCnt": 2
        },
        {
            "userIdx": 78,
            "placeIdx": 150,
            "groupIdx": 1,
            "userName": "김한솔",
            "part": "TI",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87677021-41311d80-c7b4-11ea-8fd5-baea4dfd9714.jpg",
            "placeName": "미송돼지",
            "placeReview": "돼지 특수부위 전문점입니다... 여기가 천국입니다❤",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594996315607.jpg",
            "placeCreatedAt": 1594996316,
            "subway": [
                "선정릉역",
                "선릉역"
            ],
            "tag": [
                "단체석있는",
                "밥술다되는",
                "예약가능한"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 78,
            "placeIdx": 148,
            "groupIdx": 1,
            "userName": "김한솔",
            "part": "TI",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87677021-41311d80-c7b4-11ea-8fd5-baea4dfd9714.jpg",
            "placeName": "자연갈비 선정릉점",
            "placeReview": "4가지 메뉴가 가지각색으로 맛있었음! 무한리필치고 퀄리티가 좋아용!",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594995288032.jpg",
            "placeCreatedAt": 1594995288,
            "subway": [
                "선정릉역"
            ],
            "tag": [
                "단체석있는",
                "화장실이쾌적한",
                "밥술다되는",
                "남녀분리화장실",
                "내부화장실",
                "예약가능한"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 77,
            "placeIdx": 147,
            "groupIdx": 1,
            "userName": "김다혜",
            "part": "안드로이드",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594830364211.jpg",
            "placeName": "풍동장군집 풍동본점",
            "placeReview": "진짜 여기 개 존 맛 탱\n",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594995048585.JPG",
            "placeCreatedAt": 1594995048,
            "subway": [
                "백마역"
            ],
            "tag": [
                "가성비있는",
                "단체석있는",
                "밥술다되는",
                "남녀분리화장실",
                "내부화장실"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 84,
            "placeIdx": 116,
            "groupIdx": 1,
            "userName": "이수정",
            "part": "안드로이드",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87657729-2e0f5500-c796-11ea-843f-8e165bda85ba.jpg",
            "placeName": "시나브로역곡점",
            "placeReview": "존맛 대존맛",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594914232265.jpg",
            "placeCreatedAt": 1594914232,
            "subway": [
                "역곡역"
            ],
            "tag": [
                "가성비있는",
                "서비스가좋은",
                "간단한1차",
                "단체석있는",
                "남녀분리화장실",
                "내부화장실",
                "흡연실"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 84,
            "placeIdx": 114,
            "groupIdx": 1,
            "userName": "이수정",
            "part": "안드로이드",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87657729-2e0f5500-c796-11ea-843f-8e165bda85ba.jpg",
            "placeName": "스타벅스 시청점",
            "placeReview": "배고프다,,,\n",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594907788648.jpg",
            "placeCreatedAt": 1594907789,
            "subway": [
                "홍대입구역"
            ],
            "tag": [
                "화장실이쾌적한",
                "24시간",
                "남녀분리화장실"
            ],
            "likeCnt": 4
        },
        {
            "userIdx": 90,
            "placeIdx": 64,
            "groupIdx": 1,
            "userName": "디케이1",
            "part": "26기서버파트",
            "profileImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1598197051974.jpg",
            "placeName": "오레노라멘 본점",
            "placeReview": "밥말아드세요 ㄹㅇ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594544550022.png",
            "placeCreatedAt": 1594544551,
            "subway": [
                "합정역"
            ],
            "tag": [
                "가성비있는",
                "해장하기좋은",
                "단체석있는"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 79,
            "placeIdx": 63,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "닭한마리 공릉본점",
            "placeReview": "닭한마리 체인점 여러 곳을 가봤지만 제 개인적인 소견으로는 공릉점이 최고입니다. 노련한 가위질로 썰려지는 닭들.. 시간이 지날수록 깊은 맛을 더해가는 국물... 이모님이 친절하게 소스 제조법도 알려주세요. 그럼 기본으로 나오는 야채들과 함께 섞어 닭고기에 얹어먹으면 이곳은 천국? 양은 적어보이지만 다 먹고 칼국수까지 먹으면 배부르더라구요. (칼국수 ,, 안 드실 거 아니죠?) 정말 소맥이 술술 들어가는 진한 맛입니다. (여기는 닭한마리 다른 지점과는 달리 죽 옵션이 따로 없어서 원하시면 공기밥을 시킨 후 남은 국물에 직접 해드시면 된다는 꿀팁을 알려드립니다!) 그리고 모든 테이블이 좌식이니 참고하세요!",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594543227287.png",
            "placeCreatedAt": 1594543229,
            "subway": [
                "태릉입구역"
            ],
            "tag": [
                "단체석있는",
                "밥술다되는",
                "내부화장실"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 79,
            "placeIdx": 62,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "박명주브라더",
            "placeReview": "코로나 따위 무시하는 항상 웨이팅 있는 찐 맛집입니다. 관악 사는 친구들한테 샤로수길 간다고 하면 무족권 “박명주브라더”추천 합니다. 이태리식 치킨스튜이고 국물이,,진쨔 대박입니다.. 국물 만 포장해서 내일 아침에 밥 비벼 먹을뻔 했숩니다..\nAㅏ..사장님 성함이 박명주인 걸까요…?\n\n하도 많이 가서 명주 브라더님과 내적 형제를 맺었어요\n\n암튼 국물이 진짜 끝내줍니다 국물프로듀서님덜 달려 달려~!\n\n물론 저같은 국물프로듀서님덜이 많아 항상 웨이팅 있담니다ㅜ\n\n국물만 포장해서 아침마다 밥말아 먹고싶오요\n\n이태리놈들.. 항상 이런거 먹는다니 부러워졌슴다",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594415322599.jpeg",
            "placeCreatedAt": 1594415325,
            "subway": [
                "서울대입구역"
            ],
            "tag": [
                "웨이팅이있는",
                "가성비있는",
                "남녀분리화장실"
            ],
            "likeCnt": 1
        },
        {
            "userIdx": 79,
            "placeIdx": 61,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "루비떡볶이",
            "placeReview": "압구정 로데오에 위치한 루비떡볶이! 알만한 사람들은 다 안다는 강남 떡볶이 맛집입니다. 일명 \"새우깡 떡볶이\"로 유명하죠. 작은 새우튀김 부스러기가 떡볶이 위에 뿌려져 있어 감칠맛을 더해줍니다. 그런데 맵찔이인 제가 먹기엔 어 리를 빗 매콤했습니다. 그럴땐 대표 메뉴 중 하나인 소세지김밥을 먹어주면 환상조합! 단점을 꼽자면 분식에 투자하기엔 약간 비싼 가격과 그닥 접근성이 좋지 못한 위치랄까요?",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594414932345.jpeg",
            "placeCreatedAt": 1594414943,
            "subway": [
                "압구정로데오역"
            ],
            "tag": [
                "웨이팅이있는",
                "가성비있는",
                "남녀분리화장실",
                "내부화장실",
                "브레이크타임"
            ],
            "likeCnt": 2
        },
        {
            "userIdx": 79,
            "placeIdx": 60,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "덕자네방앗간",
            "placeReview": "(강남역과 신논현역 사이라지만 신논현역이 훨씬 가깝습니다!) 떡볶이 덕후들은 모르면 간첩이라는 곳이지만 굉장히 작은데다 구석에 숨어있어서 찾기가 어렵습니다. 신논현역 교보문고 쪽으로 나오시면 가까워요. 가게가 매우 좁고 테이블이 다닥다닥 붙어있어서 혼자 빠르게 먹고 나오기 적합합니다. 사람이 늘 많지만 회전율이 좋아요. 뚱뚱하고 쫄깃한 가래떡, 이게 뭐지? 싶지만 정말 독특한 조합으로 자꾸 먹게되는 감자샐러드, 그리고 중독적인 소스... 필자는 강경 밀떡파 이지만 여기에서만은 쌀떡 최고를 외칩니다. 참고로 포장시에는 감자샐러드가 제공되지 않습니다! ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594414498901.jpeg",
            "placeCreatedAt": 1594414499,
            "subway": [
                "신논현역",
                "강남역"
            ],
            "tag": [
                "웨이팅이있는",
                "남녀분리화장실"
            ],
            "likeCnt": 3
        },
        {
            "userIdx": 79,
            "placeIdx": 59,
            "groupIdx": 1,
            "userName": "이정연",
            "part": "PM",
            "profileImageUrl": "https://user-images.githubusercontent.com/61861809/87837361-3c608c80-c8ce-11ea-82bb-c800fe3459c2.jpg",
            "placeName": "투썸플레이스 신논현역",
            "placeReview": "신논현역 3번 출구 쪽에 있는 카페입니다!! 복층 구조이고 2층이 아주 넓고 다양한 테마의 공간이 있어서 공부하기도 좋고, 회의하기에도 좋을 것 같아요!\n근데 와이파이가 잘 안되는 단점이 ㅠㅠㅠ",
            "placeImageUrl": "https://sopt26.s3.ap-northeast-2.amazonaws.com/1594413065408.png",
            "placeCreatedAt": 1594413067,
            "subway": [
                "신논현역"
            ],
            "tag": [
                "공부하기좋은",
                "회의하기좋은",
                "복층",
                "내부화장실"
            ],
            "likeCnt": 3
        }
    ]
}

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