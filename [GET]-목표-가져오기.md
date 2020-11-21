
# 목표 가져오기(/goals)
## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|jwt | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|uuid | String | 기기 고유 식별자 | O |
|alcoholCount | Int | 별점, 0-4 까지의 정수 | O |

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