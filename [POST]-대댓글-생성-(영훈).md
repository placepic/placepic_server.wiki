## [GET] 그룹 리스트 조회

> - `Issue #170`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST | /places/:placeIdx/comment | 해당 게시글에 댓글 달기 (댓글달기와 같은 엔드포인트) |


### 해당 뷰


### 요청 헤더

```json
Content-Type: application/json
token: token
```

### 요청 파라미터
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| placeIdx | 게시글 인덱스 | INT | params |

### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| content | 댓글 내용 | STRING |  |
| parentIdx | 대댓글 내용 | INT |  |


#### 성공
### 요청 예시
```
{basaeUrl}/places/:placeIdx/comment
```

#### 성공(그룹 인증 대기 리스트)
header statusCode: 200


```json
{
    "status": 200,
    "success": true,
    "message": "댓글 생성 완료."
}
```


#### 실패

* 서버 내부 에러 header statusCode: 500

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------