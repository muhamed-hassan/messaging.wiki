# Steps:

* Run DB using [`those configs`](https://github.com/muhamed-hassan/messaging/tree/master/db)
  - [Connection configuration](https://github.com/muhamed-hassan/messaging/blob/master/src/main/resources/application.properties): 
    - ![image](https://user-images.githubusercontent.com/17825804/230855427-79d4ab06-1a84-4ad3-bdd7-2e64f0da8d5e.png)

* Run Message-Broker [`those configs`](https://github.com/muhamed-hassan/messaging/tree/master/message-broker)
  - [Connection configuration](https://github.com/muhamed-hassan/messaging/blob/master/src/main/resources/application.properties):
    - ![image](https://user-images.githubusercontent.com/17825804/230855718-5f523109-7589-4b91-ba81-78e0fd1c82bf.png)
  - [Functionality configuration](https://github.com/muhamed-hassan/messaging/blob/master/src/main/java/com/poc/infrastructure/configs/messaging/JmsConfig.java)
    - Queues 
    - Message producers 
    - Message consumers

* Run the below to able to get the app up and running:
  - ```
    cd <projectRootDirectory>
    mvn clean package
    java -jar target\<appName>-1.0.jar 
    ```