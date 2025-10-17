# 🧠 Kafka Beginner Guide (Spring Boot + Local Kafka Setup) 
## 1️⃣ Tools / Software You Need
- ☕ Java JDK → Required for Spring Boot
- 🧩 Maven → For building Spring Boot projects
- 🚀 Spring Boot → Your project framework
- 💬 Apache Kafka → Messaging system 
- 🦓 Zookeeper → (Needed for older Kafka versions) 
- 💻 IDE → IntelliJ IDEA / VS Code 
- Optional:, - 🧪 Postman → To test APIs
- 🐳 Docker → Only if you want to run Kafka inside Docker (not needed for local Kafka)

## 2️⃣ Installing and Placing Tools on D Drive
_You can place everything on D: drive (optional). Just ensure environment variables are properly configured._ 
### ☕ Java JDK
`Download JDK 17 (or 21)` 

```bash 
Install to: D:\Java\jdk-17
JAVA_HOME=D:\Java\jdk-17 
PATH=%JAVA_HOME%\bin;%PATH%
``` 
### ⚙️ Maven 
`Download Maven ZIP from Apache Maven`

```bash 
Extract to: D:\Maven\apache-maven-3.9.3 
MAVEN_HOME=D:\Maven\apache-maven-3.9.3 
PATH=%MAVEN_HOME%\bin;%PATH%
```

### 💻 IntelliJ IDEA 
`Install in: D:\IDEA (Optional — can stay in C drive too)`

### 💬 Kafka

[Download Kafka 3.4.0](https://kafka.apache.org/downloads) (includes Zookeeper)

```bash 
Extract to: D:\kafka\kafka_2.13-3.4.0
KAFKA_HOME=D:\kafka\kafka_2.13-3.4.0 
PATH=%KAFKA_HOME%\bin\windows;%PATH%
``` 

## 3️⃣ Kafka + Zookeeper Setup 
_Since you’re a beginner, use Kafka 3.4.0 with Zookeeper for simplicity._

### 🦓 Step 1: Start Zookeeper
``` 
cd D:\kafka\kafka_2.13-3.4.0 .\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
```

### 💬 Step 2: Start Kafka Broker

``` 
cd D:\kafka\kafka_2.13-3.4.0 .\bin\windows\kafka-server-start.bat .\config\server.properties
```

### 📦 Step 3: Test Kafka Setup
_Create a topic_

```
.\bin\windows\kafka-topics.bat --create --topic test-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
``` 

_List all topics_

```bash 
.\bin\windows\kafka-topics.bat --list --bootstrap-server localhost:9092
``` 

## 4️⃣ Minimal Spring Boot + Kafka Project
_Goal → Send a message from Producer (orderservice) to Consumer (notificationservice)_, 

### 🏗️ Step 1 — Producer Project (orderservice)

#### 🧾 pom.xml
```xml 
<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.kafka</groupId>
			<artifactId>spring-kafka</artifactId>
		</dependency>
</dependencies>
```

#### ⚙️ application.properties

```properties 
spring.application.name=orderservice
server.port=8081

spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
```

#### 🧠 Producer Class

```java 
package com.example.orderservice.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class OrderProducer {

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    private static final String TOPIC = "test-topic";

    public void sendOrder(String order) {
        kafkaTemplate.send(TOPIC, order);
        System.out.println("Sent order: " + order);
    }
}
```

#### 🌐 Controller

```java 
package com.example.orderservice.controller;

import com.example.orderservice.service.OrderProducer;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/orders")
public class OrderController {

    @Autowired
    private OrderProducer producer;

    @PostMapping
    public String placeOrder(@RequestBody String order) {
       
       producer.sendOrder(order);

       return "Order sent!";
    }
}
``` 

### 🏗️ Step 2 — Consumer Project (notificationservice)

#### ⚙️ application.properties

```properties 
spring.application.name=notificationservice
server.port=8082

spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.consumer.group-id=notification-group
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer

```

#### 🧠 Consumer Listener

```java 
package com.example.notificationservice;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
public class OrderListener {

    @KafkaListener(topics = "test-topic", groupId = "notification-group")
    public void listen(String message) {
        System.out.println("Received order: " + message);
    }
} 
```

### 🧪 Step 3 
— Test the Flow

✅ Start Zookeeper<br/> 
✅ Start Kafka broker<br/>
✅ Run notificationservice (Consumer)— it waits for messages<br/>
✅ Run orderservice (Producer) <br/>

— send POST request using Postman:

```bash 
POST: http://localhost:8081/orders
Body: "Order#1"
```

#### 🧾 Expected Output

``` Received order: Order#1 ```<br/>

✅ **Congratulations! You’ve successfully set up a Spring Boot + Kafka + Zookeeper project on your local system 🎉**
