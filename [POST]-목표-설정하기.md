
# 목표 설정하기(/goals)


## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|jwt | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|alcoholType | Int | 주종, 소주(1), 맥주(2) | O |
|bottle | Int | 목표 병 수  | O |

## Response
|name | type | description |
|:---:|:---:|:--:|
|alcoholType | Int | 주종, 소주(1), 맥주(2) | O |
|alcoholCount|Int|목표 잔 수 |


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
            "alcoholType": 1,
            "alcoholCount": 189
        }
   
}
```