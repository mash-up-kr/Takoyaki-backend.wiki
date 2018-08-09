# 제보하기 API


```java
public enum RegionType {
    SEOUL(1, "seoul");
}
```



## 1. 제보하기( 타코야키 트럭 추가)

## request

- endpoint :  /truck

- method : POST

  

- Headers 

| Key          | Value                  |
| ------------ | ---------------------- |
| accessToken  | "dfasf23zcasdfwfeasdf" |
| Content-Type | "application/json"     |

 

- Body

| Key            | Value                   | Type          | Essential | Info          |
| -------------- | ----------------------- | ------------- | --------- | ------------- |
| truckName      | 타코칸타빌레            | string        | true      | 상호명        |
| menu           | 스탠다드 6알, 치즈 7알  | string        | false     | 메뉴명        |
| price          | 3000원, 3500원          | string        | false     | 가격          |
| expirationDate | 2018-08-09T16:34:24.757 | LocalDateTime | true      | 제보 유효기간 |
| region         | SEOUL                   | enum          | true      | 지역          |
| latitude       | 37.498095               | double        | true      | 위도          |
| longitude      | 127.07610               | double        | true      | 경도          |


요청 메세지 예시
```json
{	
    "truckName":"타코칸타빌레",
    "menu":"스탠다드 6알, 치즈 7알",
    "price":"3000원, 3500원",
    "expirationDate": 2018-08-09T16:34:24.757,
    "region":SEOUL,
    "latitude":37.498095,
    "longitude":127.07610,
    "reportedAt": 2018-08-09T16:34:24.757
}
```





## response

### 성공

status code : 201

| Key            | Value                   | Type          | Essential | Info          |
| -------------- | ----------------------- | ------------- | --------- | ------------- |
| truckName      | 타코칸타빌레            | string        | true      | 상호명        |
| menu           | 스탠다드 6알, 치즈 7알  | string        | false     | 메뉴명        |
| price          | 3000원, 3500원          | string        | false     | 가격          |
| expirationDate | 2019-08-09T16:34:24.757 | LocalDateTime | true      | 제보 유효기간 |
| region         | SEOUL                   | enum          | true      | 지역          |
| latitude       | 37.498095               | double        | true      | 위도          |
| longitude      | 127.07610               | double        | true      | 경도          |
| reportedAt     | 2018-08-09T16:34:24.757 | LocalDateTime | true      | 제보일        |
| truckId        | 33                      | long          | true      | 트럭Id        |

```json
{
    "truck" : {
        "truckId": 33,
        "truckName":"타코칸타빌레", 
	"menu":"스탠다드 6알, 치즈 7알",
    	"price":"3000원, 3500원",
        "expirationDate": 2018-08-09T16:34:24.757,
        "region":SEOUL,
	"latitude":37.498095,
	"longitude" :127.07610,
        "reportedAt": 2018-08-09T16:34:24.757
    }
}
```




### 실패

| Key          | Value                       | Type   | Info        |
| ------------ | --------------------------- | ------ | ----------- |
| errorCode    | 401                         | int    | 상태 코드   |
| errorMessage | 인증되지 않은 사용자입니다. | string | 에러 메시지 |

```json
{
    "errorMessage": "Authentication failed (인증에 실패하였습니다.)",
    "errorCode": "401"
}
```





## 오류 코드

| HTTP 상태 코드(오류 유형)       | 오류 발생 원인                                               |
| ------------------------------- | ------------------------------------------------------------ |
| 400 (요청 변수 확인 )           | 필수 요청 변수가 없거나 요청 변수 이름이 잘못된 경우 ( Bad Request ) |
| 401 (인증 실패)                 | header에 접근 토큰 파라미터(access_token)가 없을 경우 (  Unauthorized ) |
| 404 (API 없음)                  | API 요청 URL이 잘못된 경우 (  Not found )                    |
| 500 (서버 오류)                 | API 호출은 정상적으로 했지만, API 서버 유지 보수나 시스템 오류로 인한 오류가 발생한 경우 (   Internal Server Error ) |
| 503 ( 서비스를 사용할 수 없음 ) | 서버가 꺼져있는 경우                                         |





# 2. 제보하기 사진 추가 API

## 1. request

- endpoint :  /trucks/{truckId}/photos

- method : POST

  

- Headers 

| Key          | Value                 |
| ------------ | --------------------- |
| accessToken  | ""                    |
| Content-Type | "multipart/form-data" |

 

- Body

| Key      | Value | Type    | Essential | Info |
| -------- | ----- | ------- | --------- | ---- |
| photos[] |       | image/* | true      | 사진 |



## 2. response

### 성공 : 201



### 실패

| Key          | Value                       | Type   | Info        |
| ------------ | --------------------------- | ------ | ----------- |
| errorCode    | 401                         | int    | 상태 코드   |
| errorMessage | 인증되지 않은 사용자입니다. | string | 에러 메시지 |

```json
{
    "errorMessage": "Authentication failed (인증에 실패하였습니다.)",
    "errorCode": "401"
}
```





## 오류 코드

| HTTP 상태 코드(오류 유형)       | 오류 발생 원인                                               |
| ------------------------------- | ------------------------------------------------------------ |
| 400 (요청 변수 확인 )           | 필수 요청 변수가 없거나 요청 변수 이름이 잘못된 경우 ( Bad Request ) |
| 401 (인증 실패)                 | header에 접근 토큰 파라미터(access_token)가 없을 경우 (  Unauthorized ) |
| 404 (API 없음)                  | API 요청 URL이 잘못된 경우 (  Not found )                    |
| 500 (서버 오류)                 | API 호출은 정상적으로 했지만, API 서버 유지 보수나 시스템 오류로 인한 오류가 발생한 경우 (   Internal Server Error ) |
| 503 ( 서비스를 사용할 수 없음 ) | 서버가 꺼져있는 경우                                         |
|                                 | 사진이 4개 이상일 때                                         |