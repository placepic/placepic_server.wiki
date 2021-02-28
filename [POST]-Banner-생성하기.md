## [POST] 배너 생성하기 (영훈)
> 영훈 - `Issue #178`

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    |places/group/:groupIdx/banner | 배너 생성 |

### 요청 헤더
```json
Content-Type: multipart/form-data;
token: token
```
### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| groupIdx | 그룹 인덱스 | Int | NON-NULL |


### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| bannerTitle | 배너 제목 | String | not-null |
| bannerBadgeName | 배너 뱃지 이름 | string | NON-NULL |
| banerBadgeColor | 배너 뱃지 컬러 (#123413)  | String | NON-NULL | 
| bannerDescription | 배너 설명 | String | NON-NULL |
| image | 이미지 | file | NON-NULL |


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
