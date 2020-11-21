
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
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MiwiaWF0IjoxNjA1OTg0NjA5LCJleHAiOjE2MDYwMDk4MDksImlzcyI6InNvb2xsZXVuZyJ9.2IzPiBdsZ5pmLriSO2vrCn2g43UsSo2pEkofQqw7X5s",
        "uuid": "hyeon"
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