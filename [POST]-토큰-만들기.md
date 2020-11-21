
# 토큰 만들기

## Request Header 
|name | type | description | required |
|:---:|:---:|:---|:---:|
|token | String | 토큰 | O |

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|alcoholType | Int | 주종, 소주(1), 맥주(2) | O |
|alcoholCount | Int | 별점, 0-4 까지의 정수 | O |

## Response
|name | type | description |
|:---:|:---:|:--:|
|success|Boolean|성공여부|
|message|String|메세지|

## Sample


**Request**
```
```


**Success**

```javascript
{
    "success": true
}
```