
# 토큰 만들기

## Request Body
|name | type | description | required |
|:---:|:---:|:---|:---:|
|uuid | String | 기기 고유 식별자 | O |
|alcoholCount | Int | 별점, 0-4 까지의 정수 | O |

## Response
|name | type | description |
|:---:|:---:|:--:|
|token|String|토큰|
|user|Object|생성된 유저 정보

### user
|name | type | description |
|:---:|:---:|:--:|
|uuid|String|기기 고유 아이디|


## Sample


**Request**
```
```


**Success**

```javascript
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공.",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MiwiaWF0IjoxNjA1OTgzNzQyLCJleHAiOjE2MDYwMDg5NDIsImlzcyI6InNvb2xsZXVuZyJ9.jN_jMoBWObEYH6t2SUnGser3yUOjCMzlel5QJOfvSc4",
        "user": {
            "uuid": "hyeon"
        }
    }
}
```