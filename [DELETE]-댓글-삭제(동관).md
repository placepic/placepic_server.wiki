## [DELETE] 댓글 삭제

> - `Issue #`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | DELETE | /places/:placeIdx/comment/:commentIdx | 댓글 삭제하기 |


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


### 요청 바디 (대댓글일때만 !!)
* **대댓글이 아닌 일반댓글일땐 parentIdx값이 없으니까 body에 넣으시면 안됩니다 ~**

| key      | 설명     | 타입   | 비고 |
| -------- | -------- | ------ | ---- |
|parentIdx | 대댓글 부모 인덱스| INT | body |

#### 성공
* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "댓글 삭제 성공"
}
```
### 요청 예시
```
{basaeUrl}/places/:placeIdx/comment/:commentIdx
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

* 권한 없는 유저가 삭제 할 경우

```json
{
    "status": 400,
    "success": false,
    "message": "댓글 삭제 실패"
}
```

------