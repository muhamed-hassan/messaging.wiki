- Controller: `AnalyticsController`
- POST  `/v1/analytics/cash-out-report`
- Request:
  - Body: CashOutReportRequest `{year: int32}`
  - Request Headers:
    - Content-Type: `application/json`
- Response:
  - Body: NONE
  - HttpStatus: 202

`AnalyticsController::prepareReportRequest()`

***

- Controller: `AnalyticsController`
- GET  `/v1/analytics/cash-out-report/{year[int32]}`
- Request:
  - Body: NONE
- Response:
  - Body: CashOutReport `{summation: float, monthlySpendings: List<MonthlySpending>}`
  - HttpStatus: 200

`AnalyticsController::getCashOutReport()`