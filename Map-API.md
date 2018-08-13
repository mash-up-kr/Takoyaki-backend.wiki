# Map API(Json Protocol)

## Map에 가까운 트럭을 출력하는 api
### Request

- endpoint: GET /v1/map/truck

- Headers 

| Key          | Value                  |
| ------------ | ---------------------- |
| access_token | "dfasf23zcasdfwfeasdf" |

- Body

| key | value | type | info | 
|:-------:|:-------:|:-------:|:-------:|
|   longitude    |   38.62808560066454    |   double   |  위도 |
| latitude | 126.21003491241743 | double | 경도 |
 
### Response
---
#### success
- Http status code: 200
- body

| key | value | type | info | 
|:-------:|:-------:|:-------:|:-------:|
|   code    |   200   | int | 응답코드 |
| msg | OK | String | 응답메시지
| result | result값 참조 | json object | 결과값

## result
```json
{
  "code":"200",
  "msg":"ok",
  "result": { 
    {
    "truck_name": "도농",
    "region": "서울",
    "description": "언제 오시는지는 모르겠지만 트럭이 두대 정도 번갈아가며 오는 것 같습니다",
    "type": "takoyaki"
    },

    {
    "truck_name": "원주 CGV앞 빨간트럭 아저씨",
    "region": "서울",
    "description": "버스타고 가다가도 내려서 사먹습니다.",
    "type": "takoyaki"
    },
    
    {
    "truck_name": "성신여대 타코야키",
    "region": "서울",
    "description": "암마 거의 매일 있는듯!",
    "type": "takoyaki"
    }
}
}
```


#### fail
- Http status code : 500
- body

| key | value | type | info |
|:-----:|:-------:|:------:|:------:|
| code | 500 | int | 응답코드 |
| msg | Internal Server Error | String | 응답메시지 |

