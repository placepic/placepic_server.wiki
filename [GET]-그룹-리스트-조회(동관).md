## [GET] 그룹 리스트 조회 (동관)

> - 동관`Issue #18`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | GET  | /auth/groups | 그룹 리스트 조회    |
> | GET  | /auth/groups/apply |신청가능 그룹 조회|

### 해당 뷰
![그룹리스트 조회 뷰](https://github.com/placepic/placepic_server/blob/master/public/images/groupListView.PNG)

### 요청 헤더

```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```
### 요청 쿼리(또는 파라미터)
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| userIdx | 고유 유저 id값 | INT | params |
| filter | query값을 경우에 따라 넣어주시면 됩니다 | STRING | (내그룹,승인대기)|

#### 성공(그룹 인증된 리스트)
### **query로 wait를 요청하시면 됩니다.
### 요청 예시
```
{basaeUrl}/auth/groups (내가 속한 그룹목록)
{baseUrl}/auth/groups?filter=wait  (승인대기중 그룹목록)
{baseUrl}/auth/groups/apply (그룹신청 가능 목록)
```

### **state는 INT형으로 0 --> 관리자     1 --> 일반사용자  ////  2 --> 그룹인증대기상태로 구분하시면 됩니다!!**


* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "그룹 리스트 불러오기 성공",
    "data": [
        {
            "groupIdx": 1,
            "groupUserIdx": 3,
            "userIdx": 3,
            "state": 0,
            "part": "솝트관리자",
            "phoneNumber": "010-9481-0567",
            "groupName": "group1 Name",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872667-cf076b80-c117-11ea-9e63-a5ab1b4efbf6.png",
            "userCount": 2,
            "postCount": 3
        },
        {
            "groupIdx": 4,
            "groupUserIdx": 8,
            "userIdx": 3,
            "state": 0,
            "part": "몽글관리자",
            "phoneNumber": "010-9481-0567",
            "groupName": "group4Name",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872757-f3634800-c117-11ea-89bd-b36a74659e87.png",
            "userCount": 1,
            "postCount": 0
        },
        {
            "groupIdx": 3,
            "groupUserIdx": 9,
            "userIdx": 3,
            "state": 1,
            "part": "솝트서버파트",
            "phoneNumber": "010-9481-0567",
            "groupName": "group3Name",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872728-e9414980-c117-11ea-8158-f0024cb7360f.png",
            "userCount": 1,
            "postCount": 0
        }
    ]
}
```
#### 성공(그룹 인증 대기 리스트)

* header statusCode: 200

```json
{   
    "status" : 200,
    "success": true,
    "message": "그룹 리스트 불러오기 성공",
    "data": {
        "myGroupList": [
            {
                "groupIdx": 2,
                "groupUserIdx": 6,
                "userIdx": 3,
                "state": 2,
                "part": "mutsa",
                "phoneNumber": "010-1111-111",
                "groupName": "group2Name",
                "groupImage": "group2 image url",
                "UserCount": 0,
                "PostCount": 0
            },
            {
                "groupIdx": 3,
                "groupUserIdx": 7,
                "userIdx": 3,
                "state": 2,
                "part": "server",
                "phoneNumber": "010-1111-111",
                "groupName": "group3Name",
                "groupImage": "group3 image url",
                "UserCount": 0,
                "PostCount": 0
            },
            {
                "groupIdx": 6,
                "groupUserIdx": 10,
                "userIdx": 3,
                "state": 2,
                "part": "web",
                "phoneNumber": "012-1111-111",
                "groupName": "group6Name",
                "groupImage": "group6 image url",
                "UserCount": 0,
                "PostCount": 0
            }
        ]
    }
}
```

#### 성공(신청가능 그룹 목록 불러오기)

* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "지원 가능한 그룹조회 불러오기 성공",
    "data": [
        {
            "groupIdx": 1,
            "groupUserIdx": 72,
            "state": 0,
            "part": "PM",
            "phoneNumber": "1000000000",
            "groupName": "플레이스픽",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872667-cf076b80-c117-11ea-9e63-a5ab1b4efbf6.png",
            "userCount": 14,
            "postCount": 14
        },
        {
            "groupIdx": 3,
            "groupUserIdx": 87,
            "state": 2,
            "part": "서버",
            "phoneNumber": "010-2222222",
            "groupName": "큐링",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872681-d4fd4c80-c117-11ea-80ae-e08c5db81be6.PNG",
            "userCount": 2,
            "postCount": 2
        },
        {
            "groupIdx": 4,
            "groupUserIdx": 91,
            "state": 2,
            "part": "IOS",
            "phoneNumber": "010-2222222",
            "groupName": "몽글",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872681-d4fd4c80-c117-11ea-80ae-e08c5db81be6.PNG",
            "userCount": 2,
            "postCount": 1
        },
        {
            "groupIdx": 5,
            "groupUserIdx": 92,
            "state": 2,
            "part": "서버",
            "phoneNumber": "010-2222222",
            "groupName": "유링크",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872681-d4fd4c80-c117-11ea-80ae-e08c5db81be6.PNG",
            "userCount": 2,
            "postCount": 1
        },
        {
            "groupIdx": 6,
            "groupUserIdx": 94,
            "state": 0,
            "part": "PM",
            "phoneNumber": "010-2222222",
            "groupName": "러너스하이",
            "groupImage": "https://user-images.githubusercontent.com/61861809/86872681-d4fd4c80-c117-11ea-80ae-e08c5db81be6.PNG",
            "userCount": 1,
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
```

------