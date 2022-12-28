`cd messaging-poc`

`./mvnw clean package`

`docker network create -d bridge messaging-poc-network`

After packaging the service and creating the docker network that will contain the containers of app, db and the broker, you need to choose which broker should be available to your REST-API-SERVICE according to the active spring-boot profile.


***


>**-- To use [`ActiveMQ`](https://en.wikipedia.org/wiki/Apache_ActiveMQ):**

`docker-compose -f docker-compose-activemq.yml -f docker-compose-db-and-app.yml --env-file ./message-brokers/activemq/.env.activemq up`

>**-- To use [`RabbitMQ`](https://en.wikipedia.org/wiki/RabbitMQ):**

`docker-compose -f docker-compose-rabbitmq.yml -f docker-compose-db-and-app.yml --env-file ./message-brokers/rabbitmq/.env.rabbitmq up`

>**-- To use [`Kafka`](https://en.wikipedia.org/wiki/Apache_Kafka):**

`docker-compose -f docker-compose-kafka.yml -f docker-compose-db-and-app.yml --env-file ./message-brokers/kafka/.env.kafka up`