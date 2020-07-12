## [GET] 장소 조회하기 - 전체 장소 조회 (준엽)
> 준엽 - `ISSUE #24`

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /places | 전체 장소 조회 |

### 해당 뷰 없음

### 요청 예시
```
{baseURL}/places
```

### 요청 헤더
```json
Content-Type: application/json
token: token
```

### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| sort | 정렬 기준 설정 (default: 최신순) | String | query / asc or desc |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| count | 결과 갯수 | Number |  |
| result | 결과 데이터 | Array | |
| placeIdx | 장소 index | Number |  |
| placeName | 장소 이름 | String |  |
| placeAddress | 장소 주소 | String |  |
| placeRoadAddress | 장소 도로명주소 | String |  |
| placeMapX | 장소 x좌표 | Number |  |
| placeMapY | 장소 y좌표 | Number |  |
| placeCreatedAt | 장소 등록 시간 | Number | Unix 시간 |
| placeUpdatedAt | 장소 업데이트 시간 | Number | Unix 시간 |
| userIdx | 작성자 index | Number |  |
| placeReview | 장소 리뷰 | String |  |
| categoryIdx | 장소 카테고리의 index | Number |  |
| groupIdx | 장소 그룹의 index | Number |  |
| placeViews | 장소 검색 횟수 | Number |  |

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "장소 조회 성공",
    "data": {
        "result": [
            {
                "placeIdx": 64,
                "placeName": "오레노라멘 본점",
                "placeAddress": "서울특별시 마포구 합정동 361-1",
                "placeRoadAddress": "서울특별시 마포구 독막로6길 14",
                "placeMapX": 304527,
                "placeMapY": 550029,
                "placeCreatedAt": 1594544551,
                "placeUpdatedAt": 1594544551,
                "userIdx": 90,
                "placeReview": "밥말아드세요 ㄹㅇ",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 63,
                "placeName": "닭한마리 공릉본점",
                "placeAddress": "서울특별시 노원구 공릉동 577-10",
                "placeRoadAddress": "서울특별시 노원구 동일로 1020",
                "placeMapX": 318516,
                "placeMapY": 558068,
                "placeCreatedAt": 1594543229,
                "placeUpdatedAt": 1594543229,
                "userIdx": 79,
                "placeReview": "닭한마리 체인점 여러 곳을 가봤지만 제 개인적인 소견으로는 공릉점이 최고입니다. 노련한 가위질로 썰려지는 닭들.. 시간이 지날수록 깊은 맛을 더해가는 국물... 이모님이 친절하게 소스 제조법도 알려주세요. 그럼 기본으로 나오는 야채들과 함께 섞어 닭고기에 얹어먹으면 이곳은 천국? 양은 적어보이지만 다 먹고 칼국수까지 먹으면 배부르더라구요. (칼국수 ,, 안 드실 거 아니죠?) 정말 소맥이 술술 들어가는 진한 맛입니다. (여기는 닭한마리 다른 지점과는 달리 죽 옵션이 따로 없어서 원하시면 공기밥을 시킨 후 남은 국물에 직접 해드시면 된다는 꿀팁을 알려드립니다!) 그리고 모든 테이블이 좌식이니 참고하세요!",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 62,
                "placeName": "박명주브라더",
                "placeAddress": "서울특별시 관악구 봉천동 1620-22",
                "placeRoadAddress": "서울특별시 관악구 관악로14길 89",
                "placeMapX": 307987,
                "placeMapY": 542296,
                "placeCreatedAt": 1594415325,
                "placeUpdatedAt": 1594415325,
                "userIdx": 79,
                "placeReview": "코로나 따위 무시하는 항상 웨이팅 있는 찐 맛집입니다. 관악 사는 친구들한테 샤로수길 간다고 하면 무족권 “박명주브라더”추천 합니다. 이태리식 치킨스튜이고 국물이,,진쨔 대박입니다.. 국물 만 포장해서 내일 아침에 밥 비벼 먹을뻔 했숩니다..\nAㅏ..사장님 성함이 박명주인 걸까요…?\n\n하도 많이 가서 명주 브라더님과 내적 형제를 맺었어요\n\n암튼 국물이 진짜 끝내줍니다 국물프로듀서님덜 달려 달려~!\n\n물론 저같은 국물프로듀서님덜이 많아 항상 웨이팅 있담니다ㅜ\n\n국물만 포장해서 아침마다 밥말아 먹고싶오요\n\n이태리놈들.. 항상 이런거 먹는다니 부러워졌슴다",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 61,
                "placeName": "루비떡볶이",
                "placeAddress": "서울특별시 강남구 신사동 653-2 1층",
                "placeRoadAddress": "서울특별시 강남구 선릉로 153길 21 1층 ",
                "placeMapX": 315135,
                "placeMapY": 547376,
                "placeCreatedAt": 1594414943,
                "placeUpdatedAt": 1594414943,
                "userIdx": 79,
                "placeReview": "압구정 로데오에 위치한 루비떡볶이! 알만한 사람들은 다 안다는 강남 떡볶이 맛집입니다. 일명 \"새우깡 떡볶이\"로 유명하죠. 작은 새우튀김 부스러기가 떡볶이 위에 뿌려져 있어 감칠맛을 더해줍니다. 그런데 맵찔이인 제가 먹기엔 어 리를 빗 매콤했습니다. 그럴땐 대표 메뉴 중 하나인 소세지김밥을 먹어주면 환상조합! 단점을 꼽자면 분식에 투자하기엔 약간 비싼 가격과 그닥 접근성이 좋지 못한 위치랄까요?",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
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
                "userIdx": 79,
                "placeReview": "(강남역과 신논현역 사이라지만 신논현역이 훨씬 가깝습니다!) 떡볶이 덕후들은 모르면 간첩이라는 곳이지만 굉장히 작은데다 구석에 숨어있어서 찾기가 어렵습니다. 신논현역 교보문고 쪽으로 나오시면 가까워요. 가게가 매우 좁고 테이블이 다닥다닥 붙어있어서 혼자 빠르게 먹고 나오기 적합합니다. 사람이 늘 많지만 회전율이 좋아요. 뚱뚱하고 쫄깃한 가래떡, 이게 뭐지? 싶지만 정말 독특한 조합으로 자꾸 먹게되는 감자샐러드, 그리고 중독적인 소스... 필자는 강경 밀떡파 이지만 여기에서만은 쌀떡 최고를 외칩니다. 참고로 포장시에는 감자샐러드가 제공되지 않습니다! ",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 59,
                "placeName": "투썸플레이스 신논현역",
                "placeAddress": "서울특별시 강남구 논현동 200-7",
                "placeRoadAddress": "서울특별시 강남구 강남대로 476 urbanhive",
                "placeMapX": 313978,
                "placeMapY": 545192,
                "placeCreatedAt": 1594413067,
                "placeUpdatedAt": 1594413067,
                "userIdx": 79,
                "placeReview": "신논현역 3번 출구 쪽에 있는 카페입니다!! 복층 구조이고 2층이 아주 넓고 다양한 테마의 공간이 있어서 공부하기도 좋고, 회의하기에도 좋을 것 같아요!\n근데 와이파이가 잘 안되는 단점이 ㅠㅠㅠ",
                "categoryIdx": 3,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 58,
                "placeName": "알프키친",
                "placeAddress": "서울특별시 용산구 한남동 1-131",
                "placeRoadAddress": "서울특별시 용산구 독서당로34길 16",
                "placeMapX": 312919,
                "placeMapY": 548962,
                "placeCreatedAt": 1594411408,
                "placeUpdatedAt": 1594411408,
                "userIdx": 3,
                "placeReview": "예약필수 핫플레이스! 웨이팅 1시간은 기본인 한남동의 분위기 좋은 맛집입니다. 레스토랑.. 이라기엔 작아요. 단체석도 있습니다! 3인 기준 메뉴 2개가 적당한 양입니다. 양을 생각하면 절대 비싼 가격이 아니에요!  왜 인기가 많은지 알 수 있을만큼 음식이 진짜진짜 맛있습니다. 좋은 재료로 정성껏 조리하는 느낌을 받을 수 있어요. (그래서 그런지 주문 후 시간이 조금 오래 걸립니다) 필자는 주로 생일이나 기념일 같이 의미있는 날에 방문합니다. 좋은 날을 행복하게 보낼 수 있게 해주는 그런 멋진 곳이에요~",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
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
                "userIdx": 3,
                "placeReview": "뭔가 한적하면서도 깔끔한 인테리어,, 그러면서두 노출 콘크리트까지 완전 인스타 재질 카페. 근데 의자는 벨루,,(등 받침X) 큰 테이블에는 콘센트가 있는데 다른 곳은 초큼 부족했어요. 화장실은 남녀 분리되있구 널찍하구 깔끔했어요~",
                "categoryIdx": 3,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 38,
                "placeName": "최미삼 순대국 능동점",
                "placeAddress": "경기도 화성시 능동 460-23",
                "placeRoadAddress": "경기도 화성시 동탄지성로 187",
                "placeMapX": 316331,
                "placeMapY": 512587,
                "placeCreatedAt": 1594406823,
                "placeUpdatedAt": 1594406823,
                "userIdx": 3,
                "placeReview": "동탄 최미삼 순대국,,,, 무조건 먹어주세요 ㅠㅠ 특히 내장국밥이 진짜 진국입니다 ... 체고다.... 미쳤다.... 우와 .....",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 37,
                "placeName": "유진아 생일축하해",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546812,
                "placeUpdatedAt": 1594392175,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 36,
                "placeName": "플레이스pic 와줘서 고마워",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546811,
                "placeUpdatedAt": 1594392145,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 5,
                "placeViews": 0
            },
            {
                "placeIdx": 35,
                "placeName": "너랑 함께할 수 있어서",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546810,
                "placeUpdatedAt": 1594392110,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 4,
                "placeViews": 0
            },
            {
                "placeIdx": 34,
                "placeName": "너무너무 행복해",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546809,
                "placeUpdatedAt": 1594392013,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 3,
                "placeViews": 0
            },
            {
                "placeIdx": 33,
                "placeName": "함께한 시간동안",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546808,
                "placeUpdatedAt": 1594391973,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 3,
                "placeViews": 0
            },
            {
                "placeIdx": 32,
                "placeName": "정말 즐거웠어",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546807,
                "placeUpdatedAt": 1594391910,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 31,
                "placeName": "남은 일주일 잘 마무리 하고",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546806,
                "placeUpdatedAt": 1594391884,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 30,
                "placeName": "평생 우리랑 함께해줘.",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546805,
                "placeUpdatedAt": 1594391690,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            },
            {
                "placeIdx": 29,
                "placeName": "- 플피기들이 -",
                "placeAddress": "제주특별자치도 서귀포시 서귀동 254-6",
                "placeRoadAddress": "제주특별자치도 서귀포시 동문동로 2",
                "placeMapX": 123,
                "placeMapY": 123,
                "placeCreatedAt": 868546804,
                "placeUpdatedAt": 1594391659,
                "userIdx": 3,
                "placeReview": "테스트테스트",
                "categoryIdx": 1,
                "groupIdx": 1,
                "placeViews": 0
            }
        ],
        "count": 18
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