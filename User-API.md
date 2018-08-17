# User API(Json Protocol)

## 토큰 발급 api
### Request
- end point : GET /v1/issue/token

### Response
#### success
- Http status code : 200
- body

| key | value | type | info |
|-----|-------|------|------|
| code | 200 | int | 응답코드 |
| msg | OK | String | 응답메시지 |
| result | result 값 참조 | json object | 결과 값 |

- result
```json
{
  "result": {
    "token": "9172ahsfag3718dhfua38",
    "created_at": "2018-08-07T21:13:00"
  }
}
```
#### fail
- Http status code : 500
- body

| key | value | type | info |
|-----|-------|------|------|
| code | 500 | int | 응답코드 |
| msg | Internal Server Error | String | 응답메시지 |

## 유저정보 업데이트 api
### Request
- end point : PUT /v1/user/update
- Header

| key | value | type | info | essential |
|-----|-------|------|------|-----------|
| Access-Token | 200 | int | 응답코드 |  |
| msg | OK | String | 응답메시지 |  |

| result | result 값 참조 | json object | 결과 값 |
### Response
#### success
- Http status code : 200
- body

| key | value | type | info |
|-----|-------|------|------|
| code | 200 | int | 응답코드 |
| msg | OK | String | 응답메시지 |
| result | result 값 참조 | json object | 결과 값 |

- result
```json
{
  "result": {
    "token": "9172ahsfag3718dhfua38",
    "created_at": "2018-08-07T21:13:00"
  }
}
```
#### fail
- Http status code : 500
- body

| key | value | type | info |
|-----|-------|------|------|
| code | 500 | int | 응답코드 |
| msg | Internal Server Error | String | 응답메시지 |

