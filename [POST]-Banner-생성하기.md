## [POST] 배너 생성하기 (영훈)
> 영훈 - `Issue #178`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    |  | 배너 생성 |

### 요청 헤더
```json
Content-Type: multipartform-data
token: token
```
### 요청 쿼리 (또는 파라미터, 바디) ... 바디와 파라미터 쿼리 구분을 해줘야해요!
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| bannerTitle | 배너 제목 | String | not-null |
| bannerBadgeName | 배너 뱃지 이름 | string | NON-NULL |
| banerBadgeColor | 배너 뱃지 컬러 (#123413)  | String | NON-NULL | 
| bannerDescription | 배너 설명 | String | NON-NULL |
| groupIdx | 그룹 인덱스 | Int | NON-NULL |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |

미정

#### 성공
```json

```
#### 실패
* 입력값에 Null Value
```json
{
    "status": 400,
    "message": "입력 값에 null이 존재합니다."
}
```
* 서버 내부 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------
