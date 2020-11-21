
# 남은 음주량 가져오기(/records)

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|jwt | String | 토큰 | O |


## Response
|name | type | description |
|:---:|:---:|:--:|
|bottle|Int|남은 병|
|glass|Int|남은 잔|
|day|Int|오늘의 dayCount|

## Sample


**Request**
```
```

**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "남은 음주량 가져오기 성공",
    "data": {
        "bottle": 1,
        "glass": 5,
        "day": 1
    }
}
```
**Fail : 유효하지 않은 토큰**
```javascript
{
    "status": 401,
    "success": false,
    "message": "유효하지 않은 토큰값입니다."
}
```

**Fail : 토큰이 없습니다**
```javascript
{
    "status": 400,
    "success": false,
    "message": "토큰 값이 없습니다."
}
```

**Fail : 해당 유저의 이번주 목표가 없습니다**
```javascript
{
    "status": 404,
    "success": false,
    "message": "목표 가져오기 실패"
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