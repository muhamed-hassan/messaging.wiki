# Steps:

1. Run DB using [`those configs`](https://github.com/muhamed-hassan/messaging-poc/tree/master/db)
2. Run Message-Broker [`those configs`](https://github.com/muhamed-hassan/messaging-poc/tree/master/message-broker)
3. Run analytics-api using IDE via [**`main()`**](https://github.com/muhamed-hassan/messaging-poc/blob/master/src/main/java/com/poc/Launcher.java)

***

> **Test prepare-cash-out-report endpoint example:** `curl --verbose --data '{ "year": "2023" }' --header "Content-Type: application/json" --request POST http://localhost:8080/v1/analytics/cash-out-report`

> **Test get-cash-out-report endpoint example:** `curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/v1/analytics/cash-out-report/2023`