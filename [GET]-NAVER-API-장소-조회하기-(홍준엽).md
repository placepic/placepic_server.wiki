## [GET] NAVER API 장소 조회하기 (홍준엽)
> 준엽 - `ISSUE #29`

<img src="https://github.com/placepic/placepic_server/blob/master/public/images/sigin_1.png" width="20" />
![check email image](https://github.com/placepic/placepic_server/blob/master/public/images/sigin_1.png =20x20)

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| GET | /search/place/:groupIdx?query=김밥천 | Naver API를 이용한 장소 검색 |

### 요청 예시
```
{baseURL}/search/place/1?query=김밥천
```
### 요청 헤더
```json
Content-Type: application/json
token: token
```

### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| groupIdx | 검색하는 그룹의 index | String | params |
| query | 검색 키워드 | String | query |



### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| placeId | 장소 id | Number | placeMapX + placeMapY |
| title | 장소 이름 | String |  |
| address | 장소 주소 | String |  |
| roadAddress | 장소 도로명주소 | String |  |
| mapx | 장소 x좌표 | Number |  |
| mapy | 장소 y좌표 | Number |  |
| link | 홈페이지 주소 | String |  |
| mobileNaverMapLink | 네이버 지도 검색 URL | String |  |
| alreadyIn | 이미 저장되어있는 장소인지 | Boolean |  |

#### 성공
```json
{
	"status": 200,
	"success": true,
	"message": "네이버 맵 장소 조회 성공",
	"data": [
		{
			"placeId": "445419356306",
			"title": "나드리김밥천내리점",
			"address": "대구광역시 달성군 화원읍 천내리 36-7",
			"roadAddress": "대구광역시 달성군 화원읍 화원로 11",
			"mapx": "445419",
			"mapy": "356306",
			"link": "http://www.nadrifs.co.kr/",
			"mobileNaverMapLink": "https://m.map.naver.com/search2/search.nhn?query=%EB%82%98%EB%93%9C%EB%A6%AC%EA%B9%80%EB%B0%A5%EC%B2%9C%EB%82%B4%EB%A6%AC%EC%A0%90&sm=hty&style=v5#/map/1",
			"alreadyIn": true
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