
# 주간 음주량 레포트 가져오기

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|token | String | 토큰 | O |

## Response Data
|name | type | description |
|:---:|:---:|:--:|
|day|Int|오늘 dayCount|
|bottle|Int|병|
|glass|Int|잔|
|dayCount|Int|dayCount|


## Sample


**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "이번주 음주량 가져오기 성공",
    "data": {
        "day": 1,
        "bottle": 1,
        "glass": 2,
        "records": [
            {
                "month": 11,
                "day": 23,
                "bottle": 0,
                "glass": 1,
                "dayCount": 1
            },
            {
                "month": 11,
                "day": 22,
                "bottle": 1,
                "glass": 1,
                "dayCount": 2
            }
        ]
    }
}
```