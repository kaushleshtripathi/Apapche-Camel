## 1. Core Concepts and Architecture
```java
Every Camel route is composed of key architectural blocks managed inside the CamelContext:
•	Endpoint: Connectors represented by URIs (`from(...)`, `to(...)`) acting as sources or targets.
•	Exchange: The container holding the message payload, headers, properties, and exceptions during transit.
•	Processor: Custom Java components or beans that manipulate or evaluate the message body.
```
```java
Java DSL
@Component
public class OrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:start")
            .log("Received order: ${body}")
            .to("direct:processOrder");
    }
}

XML DSL
<route id="orderRoute">
    <from uri="direct:start"/>
    <log message="Received order: ${body}"/>
    <to uri="direct:processOrder"/>
</route>
```

2.1 Endpoint
An endpoint is represented by a URI.

Examples:
from("direct:start")
from("file:C:/input")
from("timer:myTimer?period=5000")
from("jms:queue:orders")
from("rest:post:orders")
to("log:output")
to("direct:process")

Important distinction:
- from() creates a consumer endpoint. It receives messages.
- to() creates a producer endpoint. It sends messages.

2.2 Exchange
An Exchange is Camel's container for the message and its processing information.
It contains:
- Message body
- Headers
- Exchange properties
- Exception information
- Message pattern

Example:
from("direct:start")
    .setHeader("orderId", constant(101))
    .setBody(constant("Order Created"))
    .log("Body: ${body}")
    .log("Order ID: ${header.orderId}");

Output:
Body: Order Created
Order ID: 101

```java
2.3 Processor
A processor is a piece of code that processes an Exchange.
@Component("orderProcessor")
public class OrderProcessor implements Processor {
    @Override
    public void process(Exchange exchange) {
        String body = exchange.getMessage()
                              .getBody(String.class);
        exchange.getMessage()
                .setBody(body.toUpperCase());
    }
}
```

Calling it from a route:
from("direct:start")
    .process("orderProcessor")
    .to("log:output");


You can also use a Spring service bean:
from("direct:start")
    .bean(orderService, "processOrder")
    .to("log:output");



## ---------------------------------

# Complete Guide to Apache Camel Routes – From Beginner to Advanced

Apache Camel is an open-source integration framework used to connect different applications, databases, messaging systems, REST APIs, and enterprise services by implementing **Enterprise Integration Patterns (EIPs)**. A **Route** defines the message pipeline—how messages flow from a source endpoint, through processing and transformation steps, to a destination endpoint.

This guide covers Apache Camel routes step by step using:
* **Apache Camel 4.x** & **Spring Boot**
* **XML DSL** and **Java DSL**
* **ActiveMQ Artemis**, **Apache Kafka**, **PostgreSQL**, and **REST APIs**
* Real-world microservice patterns and production best practices

---

## 1. What is an Apache Camel Route?

A route defines how a message travels from one system to another and what happens to that message along the way. Think of a route as a pipeline:

```mermaid
graph TD
    A["SOURCE<br/>(REST API / JMS / File / Database)"] --> B["PROCESS<br/>(Validate → Transform → Enrich → Filter)"]
    B --> C["DESTINATION<br/>(JMS / REST API / Database / File)"]
```

For example, an order arrives from a REST API; Camel validates it, transforms the data, saves it into PostgreSQL, and publishes an event to ActiveMQ Artemis.

### Basic Camel Route Structure

**Java DSL:**
```java
@Component
public class OrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:start")
            .routeId("my-first-route")
            .log("Received order: ${body}")
            .to("direct:processOrder");
    }
}
```

**XML DSL:**
```xml
<route id="orderRoute">
    <from uri="direct:start"/>
    <log message="Received order: ${body}"/>
    <to uri="direct:processOrder"/>
</route>
```

### 1.1 Core Concepts and Architecture

| Concept | Description |
| :--- | :--- |
| **CamelContext** | Main runtime container managing routes, components, and lifecycles |
| **Route** | Defines message movement, routing rules, and processing steps |
| **Endpoint** | Source or destination of messages represented by a URI (`from(...)`, `to(...)`) |
| **Component** | Factory for endpoints providing connectivity to external systems (JMS, File, HTTP, SQL) |
| **Exchange** | Container carrying the message payload, headers, properties, and exception info |
| **Message** | Contains the payload (`body`), `headers`, and attachments |
| **Processor** | Custom Java logic or Spring bean that manipulates an `Exchange` |
| **EIP** | Reusable Enterprise Integration Pattern |
| **Producer** | Sends messages to an endpoint (`to(...)`) |
| **Consumer** | Receives messages from an endpoint (`from(...)`) |

#### Endpoint
An endpoint is represented by a URI:
* `from("direct:start")` — Creates a consumer endpoint (receives messages).
* `from("file:C:/input")` — Polls a file directory.
* `from("timer:myTimer?period=5000")` — Triggers periodically.
* `from("jms:queue:orders")` — Consumes from a JMS queue.
* `to("log:output")` / `to("direct:process")` — Creates a producer endpoint (sends messages).

#### Exchange
An `Exchange` holds the message body, headers, exchange properties, exception details, and Message Exchange Pattern (MEP):
```java
from("direct:start")
    .setHeader("orderId", constant(101))
    .setBody(constant("Order Created"))
    .log("Body: ${body}")
    .log("Order ID: ${header.orderId}");
```

#### Processor & Bean Invocation
```java
@Component("orderProcessor")
public class OrderProcessor implements Processor {
    @Override
    public void process(Exchange exchange) {
        String body = exchange.getMessage().getBody(String.class);
        exchange.getMessage().setBody(body.toUpperCase());
    }
}

// Calling a Processor or Spring Bean from a route:
from("direct:start")
    .process("orderProcessor")
    .bean(orderService, "processOrder")
    .to("log:output");
```

---

## 2. Direct Route (Synchronous)

The `direct:` component connects routes **synchronously** within the same `CamelContext` on the calling thread.

```mermaid
graph LR
    A[direct:start] -->|Synchronous Call| B[direct:validate]
    B -->|Synchronous Call| C[direct:save]
```

**Java DSL Example:**
```java
@Component
public class DirectOrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:submitOrder")
            .routeId("submit-order-route")
            .log("Order received: ${body}")
            .to("direct:validateOrder")
            .to("direct:saveOrder");

        from("direct:validateOrder")
            .routeId("validate-order")
            .bean(orderValidator, "validate");

        from("direct:saveOrder")
            .routeId("save-order")
            .bean(orderService, "save");
    }
}
```

**XML DSL Example:**
```xml
<routes xmlns="http://camel.apache.org/schema/spring">
    <route id="submit-order">
        <from uri="direct:submitOrder"/>
        <log message="Order received: ${body}"/>
        <to uri="direct:validateOrder"/>
        <to uri="direct:saveOrder"/>
    </route>
    <route id="validate-order">
        <from uri="direct:validateOrder"/>
        <bean ref="orderValidator" method="validate"/>
    </route>
    <route id="save-order">
        <from uri="direct:saveOrder"/>
        <bean ref="orderService" method="save"/>
    </route>
</routes>
```

* **When to use:** Modularizing large routes, reusing business logic, and synchronous internal workflows.
* **Important:** `direct:` does not create a separate thread or intermediate queue.

---

## 3. SEDA Route (Asynchronous In-Memory)

**SEDA** (Staged Event-Driven Architecture) provides **asynchronous** communication between routes within the same `CamelContext` using an in-memory blocking queue and worker threads.

**Java DSL Example:**
```java
@Component
public class SEDAOrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:acceptOrder")
            .routeId("accept-order")
            .log("Order accepted")
            .to("seda:ordersQueue?size=1000");

        from("seda:ordersQueue?concurrentConsumers=5")
            .routeId("seda-consumer")
            .log("Processing asynchronously: ${body}")
            .bean(orderService, "processAsync");
    }
}
```

**XML DSL Example:**
```xml
<routes xmlns="http://camel.apache.org/schema/spring">
    <route id="accept-order">
        <from uri="direct:acceptOrder"/>
        <log message="Order accepted"/>
        <to uri="seda:ordersQueue?size=1000"/>
    </route>
    <route id="seda-consumer">
        <from uri="seda:ordersQueue?concurrentConsumers=5"/>
        <log message="Processing asynchronously: ${body}"/>
        <bean ref="orderService" method="processAsync"/>
    </route>
</routes>
```

### Direct vs. SEDA

| Feature | Direct (`direct:`) | SEDA (`seda:`) |
| :--- | :--- | :--- |
| **Communication** | Synchronous | Asynchronous hand-off |
| **Intermediate Queue** | No | Yes (in-memory `BlockingQueue`) |
| **Threading** | Calling thread | Dedicated consumer thread pool |
| **Durable Storage** | No | No (lost on JVM restart) |
| **Cross-Application** | No (same `CamelContext`) | No (same `CamelContext`) |

---

## 4. File, Timer, REST, and Database Routes

### 4.1 Timer Route
Used for scheduled or periodic execution (use the **Quartz** component for cron-based production schedules):
```java
from("timer:healthCheck?period=10000")
    .routeId("timer-route")
    .log("Timer executed at ${date:now:yyyy-MM-dd HH:mm:ss}");
```

### 4.2 File Route
Monitors directories for incoming files and processes them safely:

**Java DSL:**
```java
from("file:work/inbox?include=.*\\.csv&move=work/processed&readLock=changed")
    .routeId("file-csv-importer")
    .log("Processing file: ${header.CamelFileName}")
    .convertBodyTo(String.class)
    .bean(csvImportService, "importRecords");
```

**XML DSL:**
```xml
<route id="file-import">
    <from uri="file:work/inbox?include=.*\.csv&amp;move=.done"/>
    <log message="Processing file: ${header.CamelFileName}"/>
    <convertBodyTo type="java.lang.String"/>
    <bean ref="importService" method="importFile"/>
</route>
```

| Option | Purpose |
| :--- | :--- |
| `noop=true` | Do not move or delete the source file (useful for testing) |
| `delete=true` | Delete the file after successful processing |
| `move=.done` | Move processed files to an archive subdirectory |
| `moveFailed=.error` | Move failed files to an error subdirectory |
| `readLock=changed` | Wait until a file finishes writing before consuming |
| `recursive=true` | Scan subdirectories |

### 4.3 REST Route (REST DSL)
Expose REST endpoints or call external HTTP services:
```java
restConfiguration()
    .component("platform-http")
    .port(8080);

rest("/api/orders")
    .post()
    .consumes("application/json")
    .produces("application/json")
    .to("direct:createOrder");

from("direct:createOrder")
    .log("Creating order: ${body}")
    .bean(orderService, "createOrder");

// Calling an external REST API:
from("direct:getProduct")
    .setHeader(Exchange.HTTP_METHOD, constant("GET"))
    .to("https://example.com/api/products/101");
```

### 4.4 Database Route
Interact with relational databases via `sql:` or delegate to transactional Spring Data JPA services:
```java
// Direct SQL component
from("direct:saveOrderSql")
    .to("sql:INSERT INTO orders(id, status) VALUES (:#id, :#status)");

// Recommended: Delegate to a @Transactional Spring @Service bean
from("direct:saveOrder")
    .bean(orderService, "saveOrder");
```

---

## 5. Asynchronous Messaging with ActiveMQ Artemis

Unlike `direct:` and `seda:`, a message broker enables durable, cross-application communication.

```mermaid
graph LR
    A[Application A<br/>Order Producer] --> B[ActiveMQ Artemis<br/>orders.in]
    B --> C[Application B<br/>Camel Consumers]
    C --> D[(PostgreSQL<br/>orders & processed_messages)]
```

**Java DSL (Producer & Consumer):**
```java
@Component
public class ArtemisRoutes extends RouteBuilder {
    @Override
    public void configure() {
        // Producer
        from("direct:publishOrder")
            .routeId("publish-order")
            .setHeader("messageId", simple("${body.id}"))
            .marshal().json()
            .to("jms:queue:orders.in");

        // Consumer
        from("jms:queue:orders.in?concurrentConsumers=5")
            .routeId("consume-orders")
            .unmarshal().json(Order.class)
            .log("Received order: ${body.id}")
            .bean(orderService, "processOrder")
            .to("jms:queue:orders.processed");
    }
}
```

### Real-World End-to-End XML IO DSL Example (File → Artemis → DB → Kafka)

```mermaid
graph LR
    FS[File System<br/>work/inbox/*.json] --> PUB[Publisher Route<br/>Camel + Spring]
    PUB -->|Valid Order| MQ[ActiveMQ Artemis<br/>orders.in]
    PUB -->|Invalid / Error| DLQ1[ActiveMQ Artemis<br/>orders.publisher.dlq]
    MQ --> CON[Consumer Route<br/>Camel + Spring]
    CON -->|Choice: APPROVED| DB[(PostgreSQL DB<br/>OrderService)]
    DB -->|Success| KAFKA[Apache Kafka<br/>telemetry.orders.events]
    CON -.->|Exception / Retries Exhausted| DLQ2[ActiveMQ Artemis<br/>orders.consumer.dlq]
```

**Publisher Route (`src/main/resources/camel/publisher-routes.xml`):**
```xml
<routes xmlns="http://camel.apache.org/schema/spring">
    <onException>
        <exception>java.lang.Exception</exception>
        <redeliveryPolicy maximumRedeliveries="3"
                          redeliveryDelay="2000"
                          useExponentialBackOff="true"
                          backOffMultiplier="2.0"/>
        <handled><constant>true</constant></handled>
        <log loggingLevel="ERROR"
             message="Publisher failed processing file ${header.CamelFileName}: ${exception.message}"/>
        <to uri="jms:queue:orders.publisher.dlq"/>
    </onException>

    <route id="file-to-artemis-publisher">
        <from uri="file:work/inbox?include=.*\.json&amp;move=.processed&amp;moveFailed=.error&amp;readLock=changed"/>
        <convertBodyTo type="java.lang.String"/>
        <choice>
            <when>
                <simple>${header.CamelFileLength} &gt; 0</simple>
                <setHeader name="sourceFile">
                    <simple>${header.CamelFileName}</simple>
                </setHeader>
                <to uri="jms:queue:orders.in?deliveryPersistent=true"/>
            </when>
            <otherwise>
                <to uri="jms:queue:orders.invalid"/>
            </otherwise>
        </choice>
    </route>
</routes>
```

**Consumer Route (`src/main/resources/camel/consumer-routes.xml`):**
```xml
<routes xmlns="http://camel.apache.org/schema/spring">
    <onException>
        <exception>com.example.order.exception.OrderValidationException</exception>
        <redeliveryPolicy maximumRedeliveries="0"/>
        <handled><constant>true</constant></handled>
        <to uri="jms:queue:orders.invalid"/>
    </onException>

    <onException>
        <exception>java.lang.Exception</exception>
        <redeliveryPolicy maximumRedeliveries="3"
                          redeliveryDelay="2000"
                          useExponentialBackOff="true"
                          backOffMultiplier="2.0"/>
        <handled><constant>true</constant></handled>
        <to uri="jms:queue:orders.consumer.dlq"/>
    </onException>

    <route id="artemis-to-db-and-kafka-consumer">
        <from uri="jms:queue:orders.in?concurrentConsumers=5"/>
        <unmarshal>
            <json unmarshalType="com.example.order.model.Order"/>
        </unmarshal>
        <choice>
            <when>
                <simple>${body.status} == 'APPROVED' &amp;&amp; ${body.totalAmount} &gt; 0</simple>
                <to uri="bean:orderService?method=saveOrder"/>
                <setHeader name="kafka.KEY">
                    <simple>${body.orderId}</simple>
                </setHeader>
                <setBody>
                    <simple>{"event":"ORDER_PERSISTED","orderId":"${body.orderId}","status":"${body.status}","sourceFile":"${header.sourceFile}","timestamp":"${date:now:yyyy-MM-dd'T'HH:mm:ss'Z'}"}</simple>
                </setBody>
                <to uri="kafka:telemetry.orders.events?brokers={{kafka.bootstrap-servers}}"/>
            </when>
            <when>
                <simple>${body.status} == 'PENDING'</simple>
                <to uri="jms:queue:orders.pending.review"/>
            </when>
            <otherwise>
                <to uri="jms:queue:orders.rejected"/>
            </otherwise>
        </choice>
    </route>
</routes>
```

---

## 6. Enterprise Integration Patterns (EIPs)

### 6.1 Content-Based Router (`choice`)
Routes messages to different branches based on payload or header conditions:
```java
from("direct:customer")
    .choice()
        .when(simple("${body.type} == 'PREMIUM'"))
            .to("jms:queue:premium")
        .when(simple("${body.type} == 'REGULAR'"))
            .to("jms:queue:regular")
        .otherwise()
            .to("jms:queue:rejected")
    .end();
```

### 6.2 Filter (`filter`)
Allows messages to continue only if a predicate evaluates to `true`:
```java
from("direct:orders")
    .filter(simple("${body.status} == 'APPROVED'"))
        .to("jms:queue:approvedOrders")
    .end();
```

### 6.3 Splitter (`split`) & Aggregator (`aggregate`)
* **Splitter** breaks one composite message into individual items:
```java
from("direct:orders")
    .split().jsonpath("$.orders[*]")
        .parallelProcessing()
        .bean(orderService, "processOrder")
    .end();
```
* **Aggregator** combines multiple related messages into a single message using a correlation key and completion condition:
```java
from("direct:items")
    .aggregate(header("orderId"), new GroupedBodyAggregationStrategy())
        .completionSize(5)
        .completionTimeout(3000)
        .log("Combined messages: ${body}");
```

### 6.4 Multicast (`multicast`) & Wire Tap (`wireTap`)
* **Multicast** sends the same message to multiple destinations (sequentially by default, or concurrently with `.parallelProcessing()`):
```java
from("direct:orderCreated")
    .multicast()
        .parallelProcessing()
        .to("jms:queue:inventory", "jms:queue:billing", "jms:queue:notification")
    .end();
```
* **Wire Tap** sends a fire-and-forget copy of the message to a secondary route without blocking the main pipeline:
```java
from("direct:orders")
    .wireTap("direct:audit")
    .bean(orderService, "processOrder");
```

### 6.5 Recipient List, Routing Slip & Dynamic Router
* **Recipient List:** Sends to a dynamically calculated list of endpoints:
```java
from("direct:start")
    .setHeader("targets", constant("direct:billing,direct:inventory"))
    .recipientList(header("targets"));
```
* **Routing Slip:** Routes a message sequentially through a list of endpoints specified in a header:
```java
from("direct:start")
    .setHeader("mySlip", constant("direct:validate,direct:enrich,direct:save"))
    .routingSlip(header("mySlip"));
```

### 6.6 Enrich, Throttler, Load Balancer, Delay & Resequencer
* **Enrich:** Calls an external resource and merges the result via an `AggregationStrategy`:
  ```java
  from("direct:order").enrich("direct:getProduct", new OrderProductAggregationStrategy());
  ```
* **Throttler:** Limits message throughput to protect downstream services:
  ```java
  from("direct:partnerApi").throttle(100).timePeriodMillis(1000).to("https://partner.example/api");
  ```
* **Load Balancer:** Distributes exchanges across endpoints (`roundRobin()`, `random()`, `failover()`, `weighted()`):
  ```java
  from("direct:products").loadBalance().roundRobin().to("direct:serviceA", "direct:serviceB").end();
  ```
* **Delay & Resequencer:**
  ```java
  from("direct:delayed").delay(5000).to("direct:next");
  from("direct:ordered").resequence(header("sequenceNumber")).batch().timeout(2000).to("direct:process");
  ```

### 6.7 Idempotent Consumer (`idempotentConsumer`)
Prevents duplicate processing when a broker redelivers a message:
```java
from("jms:queue:orders.in")
    .idempotentConsumer(header("orderId"), jdbcMessageIdRepository)
    .bean(orderService, "processOrder")
    .to("jms:queue:orders.processed");
```

---

## 7. Error Handling, Retries, and Dead Letter Queue (DLQ)

```mermaid
graph TD
    A[ActiveMQ Artemis] -->|Message| B[Camel Route]
    B -->|Persist| C[PostgreSQL]
    C -->|Transient Error| D{Retry Policy<br/>Max 3 Attempts}
    D -->|Retry Exhausted| E[orders.dlq]
```

### 7.1 `onException` & `deadLetterChannel`
```java
@Component
public class ResilientOrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        // Do not retry permanent validation errors
        onException(IllegalArgumentException.class)
            .maximumRedeliveries(0)
            .handled(true)
            .to("jms:queue:orders.invalid");

        // Retry transient errors with exponential backoff, then route to DLQ
        errorHandler(
            deadLetterChannel("jms:queue:orders.dlq")
                .maximumRedeliveries(3)
                .redeliveryDelay(2000)
                .useExponentialBackOff()
                .backOffMultiplier(2.0)
        );

        from("jms:queue:orders.in")
            .routeId("orders-consumer")
            .bean(orderService, "processOrder")
            .to("jms:queue:orders.processed");
    }
}
```

### 7.2 `doTry` / `doCatch` / `doFinally` (Route-Local Handling)
```java
from("direct:processOrder")
    .doTry()
        .bean(orderService, "process")
    .doCatch(ValidationException.class)
        .log("Validation failed: ${exception.message}")
        .to("direct:validationFailure")
    .doFinally()
        .log("Processing attempt finished")
    .end();
```

---

## 8. Advanced Architect Patterns

### 8.1 Saga Pattern (Distributed Transactions)
Coordinates multi-service workflows using compensating actions when a downstream step fails:
```java
from("direct:placeOrder")
    .saga()
        .propagation(SagaPropagation.REQUIRED)
        .completionMode(SagaCompletionMode.AUTO)
        .compensation("direct:cancelOrder")
    .to("direct:createOrder")
    .saga()
        .compensation("direct:releaseInventory")
    .to("direct:reserveInventory")
    .saga()
        .compensation("direct:refundPayment")
    .to("direct:chargePayment");
```

### 8.2 Circuit Breaker Pattern (Resilience4j)
Protects against cascading failures by transitioning between **Closed**, **Open**, and **Half-Open** states:
```java
from("direct:callPricing")
    .routeId("pricing-circuit-breaker")
    .circuitBreaker()
        .resilience4jConfiguration()
            .failureRateThreshold(50)
            .slidingWindowSize(10)
            .waitDurationInOpenState(5000)
        .end()
        .to("https://pricing-service/api/price")
    .onFallback()
        .setBody(constant("Pricing service temporarily unavailable"))
    .end();
```

### 8.3 Control Bus & Route Policies
* **Control Bus:** Dynamically manage routes at runtime (`start`, `stop`, `suspend`, `resume`, `restart`, `status`):
  ```java
  producerTemplate.sendBody("controlbus:route?routeId=sampleRoute&action=start", null);
  ```
* **Route Policy:** Hook into route lifecycle events (`onInit`, `onStart`, `onStop`, `onSuspend`, `onResume`, `onExchangeBegin`, `onExchangeDone`) to coordinate dependent routes.

### 8.4 Route Configuration & Route Templates
* **Route Configuration:** Share common error handlers across multiple routes via `.routeConfigurationId("commonConfig")`.
* **Route Templates:** Define parameterized reusable routes:
```java
routeTemplate("queueProcessor")
    .templateParameter("inputQueue")
    .templateParameter("outputQueue")
    .from("jms:queue:{{inputQueue}}")
    .to("jms:queue:{{outputQueue}}");

templatedRoute("ordersProcessor")
    .parameter("inputQueue", "orders.in")
    .parameter("outputQueue", "orders.out");
```

---

## 9. Production Architecture: Order Processing System

### 9.1 PostgreSQL Schema & Transactional Idempotency
```sql
CREATE TABLE processed_messages (
    message_id VARCHAR(120) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    order_id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(12,2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 9.2 Outbox Pattern
To guarantee atomicity between database commits and broker event publishing:
1. Insert the `Order` record and an `OutboxEvent` record in the **same PostgreSQL transaction**.
2. A background Camel route polls unsent `OutboxEvent` rows, publishes them to ActiveMQ Artemis, and marks them as sent.

### 9.3 Recommended Project Structure
```text
order-integration/
├── pom.xml (or build.gradle)
└── src/
    ├── main/
    │   ├── java/com/example/order/
    │   │   ├── OrderApplication.java
    │   │   ├── routes/
    │   │   │   ├── OrderRoute.java
    │   │   │   ├── ValidationRoute.java
    │   │   │   └── ErrorRoute.java
    │   │   ├── processor/OrderProcessor.java
    │   │   ├── service/OrderService.java
    │   │   ├── repository/OrderRepository.java
    │   │   ├── entity/Order.java
    │   │   └── config/CamelConfig.java
    │   └── resources/
    │       ├── application.yml
    │       ├── camel/order-routes.xml
    │       └── db/schema.sql
```

---

## 10. Testing & Observability

### 10.1 Unit & Integration Testing (`camel-test-spring-junit5`)
```java
@CamelSpringBootTest
@SpringBootTest
class OrderRouteTest {
    @Autowired
    ProducerTemplate producerTemplate;

    @EndpointInject("mock:result")
    MockEndpoint result;

    @Test
    void shouldProcessMessage() throws Exception {
        result.expectedMessageCount(1);
        producerTemplate.sendBody("direct:start", "Hello Camel");
        result.assertIsSatisfied();
    }
}
```
Key testing utilities: `MockEndpoint` (`mock:`), `AdviceWith` (modify routes during tests), and `NotifyBuilder`.

### 10.2 Observability & Production Checklist
* **Metrics & Tracing:** Integrate **Micrometer**, **Prometheus**, **Grafana**, and **Spring Boot Actuator** to monitor route throughput, latency, inflight exchanges, redelivery counts, and DLQ depth.
* **Production Checklist:**
  * Assign unique `routeId`s to all routes.
  * Configure explicit HTTP/JMS timeouts and bounded thread pools.
  * Ensure consumers are idempotent and back them with database unique constraints.
  * Mask sensitive fields (`logMask=true`) and enforce TLS + least-privilege credentials.
