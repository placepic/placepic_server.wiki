## [PUT] 프로필 수정(동관SP3)
> 동관 

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| PUT | /auth/groups/admin/edit/:groupIdx | 그룹신청 승인 |

### 요청 헤더
```json
Content-Type: multipart/form-data;
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMsIm5hbWUiOiLstZzsmIHtm4giLCJpYXQiOjE1OTM2OTkxODMsImV4cCI6MTU5NjI5MTE4MywiaXNzIjoicGxhY2VwaWMifQ.rmFbeBfviyEzbMlMM4b3bMMiRcNDDbiX8bQtwL_cuN0
```

### 요청 예시
```
{baseURL}/auth/myInfo/edit/1
```


### 요청 파라미터
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| groupIdx | 그룹 고유 번호 | INT | |

### 요청 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| userIdx | 유저 고유 번호 | INT |  |
| profileImageUrl | 이미지 파일 | 프로필 사진(file) (JPG, JPEG, PNG)  |  |
| part | 파트 | String |  |

#### 성공   
* statuscode 200
```json
{
    "status": 200,
    "success": true,
    "message": "프로필사진, 소속 변경 완료"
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
* NULL_VALUE 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```