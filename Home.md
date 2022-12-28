# Nice to check this [valuable reference](https://www.enterpriseintegrationpatterns.com/patterns/messaging/toc.html) upon need according to use cases on hand.

***

## Description:

Messaging POC (producer/consumer) using different message brokers: [ActiveMQ](https://activemq.apache.org/), [RabbitMQ](https://www.rabbitmq.com/) and [Kafka](https://kafka.apache.org/)

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)

Just check this [`controller`](https://github.com/muhamed-hassan/messaging-poc/blob/master/src/main/java/com/task/interfaces/rest/controllers/EventController.java) to build the request-url along with corresponding [`http-verbs`](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) as `http://localhost:8080/events/[VAR]`. Replace `VAR` as endpoints definitions.

