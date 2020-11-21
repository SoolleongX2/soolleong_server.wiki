
# 오늘 음주량 기록하기

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|token | String | 토큰 | O |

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