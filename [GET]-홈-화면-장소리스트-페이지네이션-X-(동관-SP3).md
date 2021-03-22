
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
{baseURL}/places/home/17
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
            "userIdx": 188,
            "placeIdx": 252,
            "groupIdx": 17,
            "userName": "최영훈",
            "part": "서버파트1",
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
            "commentCnt": 0
        },
        {
            "userIdx": 188,
            "placeIdx": 250,
            "groupIdx": 17,
            "userName": "최영훈",
            "part": "서버파트1",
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
            "likeCnt": 0
            "commentCnt": 0
        },
        {
            "userIdx": 188,
            "placeIdx": 249,
            "groupIdx": 17,
            "userName": "최영훈",
            "part": "서버파트1",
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
            "commentCnt": 0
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