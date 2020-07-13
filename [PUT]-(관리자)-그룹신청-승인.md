## [PUT] 그룹신청 - 그룹신청 승인하기 (동관)
> 동관 - `ISSUE #21`

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
| PUT | /auth/groups/admin/edit/:groupIdx | 그룹신청 승인 |

### 해당 뷰
![그룹신청 승인](https://github.com/placepic/placepic_server/blob/master/public/images/groupAllowView.PNG)


### 요청 예시
```
{baseURL}/auth/groups/admin/edit/5
```


### 요청 쿼리 (또는 파라미터, 바디)
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| groupIdx | 그룹 고유 번호 | INT | |

### 요청 바디
| key                        | 설명                        | 타입    | 비고          |
| :---: | :---: | :---: | :---: |
| userIdx | 유저 고유 번호 | INT |  |

#### 성공   
* statuscode 200
```json
{   "statusCode" : 200,
    "success": true,
    "message": "내 그룹 대기유저 승인 성공"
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