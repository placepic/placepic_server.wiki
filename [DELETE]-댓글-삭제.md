## [DELETE] 댓글 삭제

> - `Issue #`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | DELETE | /places/:placeIdx/comment/:commentIdx | 해당 게시글에 댓글 달기 |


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
| commentIdx | 댓글 인덱스 | INT | params |



#### 성공
### 요청 예시
```
{basaeUrl}/places/:placeIdx/comment/:commentIdx
```




#### 성공(그룹 인증 대기 리스트)
header statusCode: 200

response data type
- 성공여부만(boolean)

#### 실패

* 서버 내부 에러 header statusCode: 500

```json

```

------