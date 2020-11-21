
# 목표 설정하기(/goals)


## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|alcoholType | Int | 주종, 소주(1), 맥주(2) | O |
|bottle | Int | 별점, 0-4 까지의 정수 | O |

## Response
|name | type | description |
|:---:|:---:|:--:|
|success|Boolean|성공여부|
|message|String|메세지|
|data|Object|데이터

## Sample


**Request**
```javscript
{
    "alcoholType": 1,
    "bottle": 27
}
```


**Success**

```javascript
{
    
    "status": 200,
    "success": true,
    "message": "목표 생성 성공",
    "data": {
        "goal": {
            "id": 3,
            "UserId": 1,
            "alcoholType": 1,
            "alcoholCount": 189,
            "updatedAt": "2020-11-21T18:16:27.198Z",
            "createdAt": "2020-11-21T18:16:27.198Z"
        }
   
}
```