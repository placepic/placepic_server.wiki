## [GET] 그룹 리스트 조회 (동관)

> - 동관
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET  | /auth/groups | 그룹 리스트 조회    |

### 요청 헤더

```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```
### 요청 쿼리(또는 파라미터)
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| userIdx | 고유 유저 id값 | INT | params |

#### 성공(그룹 인증된 리스트)

### 요청 예시
```
{basaeUrl}/auth/groups (그룹리스트)

```

### **state는 그룹별로 -1 이면 유저가 속하지않은 그룹, 0 or 1이면 속한 그룹입니다.


* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "그룹 리스트 불러오기 성공",
    "data": [
        {
            "groupIdx": 1,
            "state": -1,
            "groupName": "플레이스픽",
            "groupImage": "https://github.com/placepic/placepic_server/raw/master/public/images/logo.png?raw=true",
            "userCount": 30,
            "groupCode": "placepic",
            "postCount": 36
        },
        {
            "groupIdx": 2,
            "state": -1,
            "groupName": "솝트",
            "groupImage": "https://user-images.githubusercontent.com/61861809/87838230-433cce80-c8d1-11ea-9786-e9e9a7476f2a.png",
            "userCount": 6,
            "groupCode": "soptoffcial",
            "postCount": 0
        },
        {
            "groupIdx": 3,
            "state": -1,
            "groupName": "큐링",
            "groupImage": "https://user-images.githubusercontent.com/37949197/86798642-f6c0ea00-c0ab-11ea-92ee-56c7f83518be.png",
            "userCount": 10,
            "groupCode": "qring",
            "postCount": 2
        },
        {
            "groupIdx": 4,
            "state": -1,
            "groupName": "몽글",
            "groupImage": "https://user-images.githubusercontent.com/41534832/86881142-c4090700-c128-11ea-85e1-de398680a3a9.png",
            "userCount": 7,
            "groupCode": "mongle",
            "postCount": 1
        },
        {
            "groupIdx": 5,
            "state": -1,
            "groupName": "유링크",
            "groupImage": "https://user-images.githubusercontent.com/50284754/87790338-6177df80-c87b-11ea-87f7-5dc401ca6598.png",
            "userCount": 8,
            "groupCode": "univlink",
            "postCount": 1
        },
        {
            "groupIdx": 6,
            "state": -1,
            "groupName": "러너스하이",
            "groupImage": "https://avatars2.githubusercontent.com/u/67579926?s=200&v=4",
            "userCount": 10,
            "groupCode": "runnnn",
            "postCount": 0
        },
        {
            "groupIdx": 7,
            "state": -1,
            "groupName": "스톰",
            "groupImage": "https://user-images.githubusercontent.com/55133871/87793832-c41faa00-c880-11ea-96c9-4b85d248149e.png",
            "userCount": 3,
            "groupCode": "storm",
            "postCount": 0
        },
        {
            "groupIdx": 8,
            "state": -1,
            "groupName": "재고창고",
            "groupImage": "https://avatars2.githubusercontent.com/u/67582046?s=200&v=4",
            "userCount": 1,
            "groupCode": "jgcg",
            "postCount": 0
        },
        {
            "groupIdx": 9,
            "state": -1,
            "groupName": "booster",
            "groupImage": "https://avatars3.githubusercontent.com/u/67585212?s=200&v=4",
            "userCount": 2,
            "groupCode": "vroong",
            "postCount": 0
        },
        {
            "groupIdx": 10,
            "state": 1,
            "groupName": "OUNCE",
            "groupImage": "https://avatars2.githubusercontent.com/u/67575745?s=200&v=4",
            "userCount": 2,
            "groupCode": "oneeeee",
            "postCount": 0
        },
        {
            "groupIdx": 11,
            "state": -1,
            "groupName": "튜터닷",
            "groupImage": "https://avatars0.githubusercontent.com/u/67629475?s=200&v=4",
            "userCount": 3,
            "groupCode": "tuterdot",
            "postCount": 0
        },
        {
            "groupIdx": 12,
            "state": -1,
            "groupName": "COZY",
            "groupImage": "https://github.com/OurCozy/cozy-server/raw/dev/sancheckProject/image/cozy.png",
            "userCount": 2,
            "groupCode": "cozys",
            "postCount": 0
        }
    ]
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

------