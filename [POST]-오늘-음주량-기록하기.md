
# 오늘 음주량 기록하기

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|jwt | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|bottle | Int | 마신 병 | O |
|glass | Int | 마신 잔 | O |

## Response
|name | type | description |
|:---:|:---:|:--:|
|success|Boolean|성공여부|
|message|String|메세지|

## Sample


**Request**
```
{
    "bottle":1,
    "glass":1
}
```


**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "오늘의 음주량 기록 완료",
    "data": {
        "id": 5,
        "day": 1,
        "alcoholCount": 8,
        "GoalId": 6,
        "updatedAt": "2020-11-21T17:02:44.313Z",
        "createdAt": "2020-11-21T17:02:44.313Z"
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