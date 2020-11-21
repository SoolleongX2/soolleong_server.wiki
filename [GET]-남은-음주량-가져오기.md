
# 남은 음주량 가져오기

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|token | String | 토큰 | O |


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