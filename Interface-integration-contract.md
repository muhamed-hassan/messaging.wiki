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
...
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