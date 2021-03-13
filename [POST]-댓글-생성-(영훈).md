## [POST] 댓글 생성

> - `Issue #170`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST | /places/:placeIdx/group/:groupIdx/comment | 해당 게시글에 댓글 달기 |

# 수정사항
1. endpoint 수정
2. [400 에러 추가](#실패) 
3. groupIdx를 파라미터로 받게 되었어요!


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
| groupIdx | 그룹 인덱스 | INT | params |

### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| content | 댓글 내용 | STRING |  |


#### 성공
### 요청 예시
```
{basaeUrl}/places/:placeIdx/group/:groupIdx/comment 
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
* 권한이 없는 유저

```json
{
    "status": 400,
    "success": false,
    "message": "해당 그룹에 댓글을 달 수 없는 유저 입니다."
}
```

* 서버 내부 에러 header statusCode: 500

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------