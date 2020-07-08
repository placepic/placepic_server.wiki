## [GET] 그룹 리스트 조회 (동관)

> - 동관`Issue #18`
>
> | 메소드 | 경로         | 짧은 설명 |
> | ------ | ------------ | --------- |
> | POST   | /auth/groups | 그룹 리스트 조회    |

### 요청 헤더

```json
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```
### 요청 쿼리(또는 파라미터)
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | ------ |
| userIdx | 고유 유저 id값 | INT | params |
| filter | query값을 경우에 따라 넣어주시면 됩니다 | STRING | (내그룹,승인대기,신청가능)|

#### 성공(그룹 인증된 리스트)
### **query로 wait 또는 apply를 요청하시면 됩니다
### 요청 예시
```
{basaeUrl}/auth/groups (내 그룹목록)
{baseUrl}/auth/groups?filter=wait  (승인대기중 그룹목록)
{baseUrl}/auth/groups?filter=apply (신청가능한 그룹목록)

```

### **state는 INT형으로 0 --> 관리자     1 --> 일반사용자  ////  2 --> 그룹인증대기상태로 구분하시면 됩니다!!**


* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "그룹 리스트 불러오기 성공",
    "data": {
        "myGroupList": [
            {
                "groupIdx": 1,
                "groupUserIdx": 3,
                "userIdx": 3,
                "state": 0,
                "part": "sopt",
                "phoneNumber": "010-9481-0567",
                "groupName": "group1 Name",
                "groupImage": "group1 image url",
                "UserCount": 2,
                "PostCount": 3
            },
            {
                "groupIdx": 4,
                "groupUserIdx": 8,
                "userIdx": 3,
                "state": 0,
                "part": "design",
                "phoneNumber": "010-9481-0567",
                "groupName": "group4Name",
                "groupImage": "group4 image url",
                "UserCount": 1,
                "PostCount": 0
            },
            {
                "groupIdx": 5,
                "groupUserIdx": 9,
                "userIdx": 3,
                "state": 1,
                "part": "android",
                "phoneNumber": "010-9481-0567",
                "groupName": "group5Name",
                "groupImage": "group5 image url",
                "UserCount": 1,
                "PostCount": 0
            }
        ]
    }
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

```
#### 성공(신청가능 그룹 목록 불러오기)

* header statusCode: 200

```json
{
    "status": 200,
    "success": true,
    "message": "그룹 리스트 불러오기 성공",
    "data": {
        "myGroupList": [
            {
                "groupIdx": null,
                "groupName": null,
                "groupImage": null,
                "memberCount": null,
                "placeCount": 0,
                "UserCount": 0,
                "PostCount": 0
            }
        ]
    }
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