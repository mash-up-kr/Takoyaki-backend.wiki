# Map API(Json Protocol)

## Map에 가까운 트럭을 출력하는 api
### Request

- endpoint: GET "/takoyaki/map/trucks/"


| key | value | type | info | 
|:-------:|:-------:|:-------:|:-------:|
|   id    |   2    |   int   |  해당 핀의 트럭의 id |

Response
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
  "result": {
    "truckName": "도농",
    "region": "서울",
    "description": "언제 오시는지는 모르겠지만 트럭이 두대 정도 번갈아가며 오는 것 같습니다",
    "type": "takoyaki"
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

