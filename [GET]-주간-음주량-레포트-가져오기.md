
# 주간 음주량 레포트 가져오기 (/records/week)

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|jwt| String | 토큰 | O |

## Response Data
|name | type | description |
|:---:|:---:|:--:|
|day|Int|오늘 dayCount|
|bottle|Int|병|
|glass|Int|잔|
|dayCount|Int|dayCount|
|goalBottle|Int|이번주 목표 음주량 (병)|


## Sample


**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "이번주 음주량 가져오기 성공",
    "data": {
        "goalBottle": 27,
        "day": 2,
        "bottle": 2,
        "glass": 0,
        "records": [
            {
                "month": 11,
                "day": 21,
                "bottle": 1,
                "glass": 0,
                "dayCount": 1
            },
            {
                "month": 11,
                "day": 22,
                "bottle": 1,
                "glass": 0,
                "dayCount": 2
            }
        ]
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