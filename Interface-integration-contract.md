### **[`AnalyticsController::prepareReportRequest()`](https://github.com/muhamed-hassan/messaging-poc/blob/master/src/main/java/com/poc/interfaces/rest/controllers/AnalyticsControllerImpl.java)**

- Controller: `AnalyticsController`
- POST  `/v1/analytics/cash-out-report`
- Request:
  - Body: CashOutReportRequest `{year: int32}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - HttpStatus: 202

> **Endpoint request example:** 

```
curl --verbose --data '{ "year": "2023" }' --header "Content-Type: application/json" --request POST http://localhost:8080/v1/analytics/cash-out-report
```

> **Endpoint response example:**

```
> POST /v1/analytics/cash-out-report HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 18
>

< HTTP/1.1 202 Accepted
< Server: Apache-Coyote/1.1
< Content-Length: 0
< Date: Sat, 07 Jan 2023 12:13:13 GMT
```

***

### **[`AnalyticsController::getCashOutReport()`](https://github.com/muhamed-hassan/messaging-poc/blob/master/src/main/java/com/poc/interfaces/rest/controllers/AnalyticsControllerImpl.java)**

- Controller: `AnalyticsController`
- GET  `/v1/analytics/cash-out-report/{year[int32]}`
- Request:
  - Body: NONE
- Response:
  - Body: CashOutReport `{summation: float, monthlySpendings: List<MonthlySpending>}`
  - HttpStatus: 200

> **Endpoint request example:** 

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/analytics/cash-out-report/2023
```

> **Endpoint response example:**

```
...
```