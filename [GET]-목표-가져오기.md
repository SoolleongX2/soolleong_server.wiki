
# 목표 가져오기(/goals)
## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|jwt | String | 토큰 | O |


## Response
|name | type | description |
|:---:|:---:|:--:|
|data|Object|바디 데이터 담는 객체

## data
|name | type | description |
|:---:|:---:|:--:|
|bottle|Int|목표 병수

## Sample


**Request**
```
```


**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "목표 가져오기 성공",
    "data": {
        "bottle": 27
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

**Fail : 내부 서버 오류**
```javascript
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류."
}
```