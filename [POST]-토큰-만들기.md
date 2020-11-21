
# 토큰 만들기 (/users/signin)

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|uuid | String | 기기 고유 식별자 | O |


## Response
|name | type | description |
|:---:|:---:|:--:|
|token|String|토큰|
|uuid|String|기기 고유 식별자
|isGoal|Boolean|목표 설정 여부


## Sample


**Request**
```
```


**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "로그인 성공.",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NiwiaWF0IjoxNjA1OTkyNDY5LCJleHAiOjE2MDYwMTc2NjksImlzcyI6InNvb2xsZXVuZyJ9.Z1rhoCSQ35yHx1e0fjrSfKBZ6nI_IwYgPCkPgX36Sks",
        "uuid": "yoeng",
        "isGoal": true
    }
}
```

**Fail : 필요한 값이 없습니다**
```javascript
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

**Fail : 내부 서버 오류**
```javascript
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류."
}
```