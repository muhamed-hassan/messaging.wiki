## Description:

Messaging POC (producer/consumer) using different messaging systems: Kafka, RabbitMQ and ActiveMQ


***

## Used tools and technologies:

Tech Stack: Java 11 and Spring-Boot 2.x.

Tools: Any Java IDE, Maven, Kafka, RabbitMQ, ActiveMQ, MongoDB and Docker.


***

## How to run:

`mvn clean package`

`docker network create -d bridge messaging-poc-network`

after packaging the service and creating the docker network that will contain the containers of app, db and the broker, you need to choose which broker should be available to your service according to a spring-boot profile.

`docker-compose -f docker-compose-activemq.yml -f docker-compose-db-and-app.yml --env-file ./message-brokers/activemq/.env.activemq up`

OR

`docker-compose -f docker-compose-kafka.yml -f docker-compose-db-and-app.yml --env-file ./message-brokers/kafka/.env.kafka up`

OR

`docker-compose -f docker-compose-rabbitmq.yml -f docker-compose-db-and-app.yml --env-file ./message-brokers/rabbitmq/.env.rabbitmq up`

***

event service will be available on `localhost:8080`

***

# Architecture:
![](https://github.com/muhamed-hassan/messaging-poc/blob/master/docs/activemq.png)

![](https://github.com/muhamed-hassan/messaging-poc/blob/master/docs/kafka.png)

![](https://github.com/muhamed-hassan/messaging-poc/blob/master/docs/rabbitmq.png)