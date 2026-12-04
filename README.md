advanced-apache-camel
"# Apapche-Camel" 
Complete Guide to Apache Camel Routes – From Beginner to Advanced
Apache Camel is an integration framework used to connect different applications, databases, messaging systems, REST APIs, and enterprise services.

Apache Camel is an open-source integration framework that implements Enterprise Integration Patterns (EIPs). A Route defines the message pipeline—how messages flow from a source endpoint, through processing and transformation steps, to a destination endpoint.
1. Core Concepts and Architecture
Every Camel route is composed of key architectural blocks managed inside the CamelContext:
	Endpoint: Connectors represented by URIs (`from(...)`, `to(...)`) acting as sources or targets.
	Exchange: The container holding the message payload, headers, properties, and exceptions during transit.
	Processor: Custom Java components or beans that manipulate or evaluate the message body.

I'll explain Apache Camel routes step by step, using:
	Apache Camel 4.x
	Spring Boot
	XML DSL and Java DSL
	ActiveMQ Artemis
	PostgreSQL
	REST APIs
	Real-world microservice examples
We'll cover both the concepts and practical implementation.

1. What is an Apache Camel Route?
A route defines how a message travels from one system to another and what happens to that message along the way.
Think of a route as a pipeline:
Apache Camel Route
 

For example:

An order arrives from a REST API. Camel validates it, transforms the data, saves it into PostgreSQL, and publishes an event to ActiveMQ Artemis.

A basic Camel route looks like this:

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


Calling it from a route:
from("direct:start")
    .process("orderProcessor")
    .to("log:output");


You can also use a Spring service bean:
from("direct:start")
    .bean(orderService, "processOrder")
    .to("log:output");

2. Direct Route (Synchronous)
The `direct:` component connects routes synchronously within the same `CamelContext` on the calling thread.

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
            .bean(orderValidator, "validate");
            
        from("direct:saveOrder")
            .bean(orderService, "save");
    }
}

3.1 Direct Route
direct: is used to connect one Camel route to another synchronously, within the same CamelContext.
 
from("direct:start")
    .log("Starting order")
    .to("direct:validate");

from("direct:validate")
    .log("Validating order")
    .to("direct:save");

from("direct:save")
    .log("Saving order");


direct:start
     |
     v
direct:validate
     |
     v
direct:save

<routes xmlns="http://camel.apache.org/schema/spring">
    <route id="startRoute">
        <from uri="direct:start"/>
        <log message="Starting order"/>
        <to uri="direct:validate"/>
    </route>

    <route id="validateRoute">
        <from uri="direct:validate"/>
        <log message="Validating order"/>
        <to uri="direct:save"/>
    </route>

    <route id="saveRoute">
        <from uri="direct:save"/>
        <log message="Saving order"/>
    </route>
</routes>
When to use:
	Breaking large routes into smaller routes.
	Reusing business logic.
	Synchronous processing.
	Calling internal Camel workflows.
Important: direct: does not create a separate thread or queue.


3. SEDA Route (Asynchronous In-Memory)
SEDA (Staged Event-Driven Architecture) provides asynchronous communication between routes using an in-memory blocking queue with optional thread pooling.

from("direct:acceptOrder")
    .to("seda:ordersQueue?size=1000&concurrentConsumers=5");

from("seda:ordersQueue?concurrentConsumers=5")
    .routeId("seda-consumer")
    .bean(orderService, "processAsync");

3.2 SEDA Route
SEDA stands for Staged Event-Driven Architecture.
It provides asynchronous communication between routes using an in-memory queue.
 
from("direct:start")
    .log("Received order")
    .to("seda:processOrder");

from("seda:processOrder")
    .log("Processing asynchronously")
    .bean(orderService, "processOrder");

Difference:
Direct	SEDA
Synchronous	Asynchronous
No intermediate queue	In-memory queue
Same calling thread	Consumer thread
Immediate processing	Queue-based processing

SEDA example with concurrency:
from("seda:orders?concurrentConsumers=5")
    .bean(orderService, "processOrder");
This allows up to five concurrent consumers.
Important: SEDA is an in-memory queue. Messages are not durable across application restarts. For reliable cross-system messaging, use JMS with a persistent broker.



4. File and Timer Routes
File and Timer Routes The File component monitors directories for incoming files, while Timer/Quartz triggers scheduled tasks. // Read CSV files, process them, and move them to an archive folder 

from("file:work/inbox?include=.*\\.csv&move=work/processed&noop=false") .routeId("file-csv-importer") 
.log("Processing file: ${header.CamelFileName}")
.convertBodyTo(String.class).bean(csvImportService, "importRecords"); // Periodic scheduled execution 

from("timer:healthCheck?period=10000")
.routeId("timer-route")
.log("Executing periodic system health check...");

3.3 Timer Route
Used for scheduled or periodic execution.
from("timer:myTimer?period=5000")
    .log("Timer executed at ${date:now:yyyy-MM-dd HH:mm:ss}");
This executes approximately every five seconds.
Another example:
from("timer:report?period=60000")
    .bean(reportService, "generateReport");
Use cases:
	Scheduled reports.
	Periodic polling.
	Background jobs.
	Health-check processing.
For production calendar-based schedules, consider the Quartz component.
3.4 File Route
Used to read and write files.
 
from("file:C:/input?noop=true")
    .log("File received: ${header.CamelFileName}")
    .to("file:C:/output");
Explanation:
	Reads files from input.
	noop=true leaves the original file unchanged.
	Logs the file name.
	Copies the file to output.
File processing with a service:
from("file:C:/orders?include=.*\\.csv")
    .bean(orderService, "processCsv")
    .to("file:C:/processed");
Useful options:

Option	Purpose
noop=true	Do not move or delete the source
delete=true	Delete after successful processing
move=processed	Move processed files
readLock=changed	Wait for a stable file
recursive=true	Read subdirectories

8. Camel XML IO DSL Camel 4.x supports modern XML IO route definition files placed under 
`src/main/resources/camel/`
 

Architectural Best Practice: Always assign unique `routeId` values to production routes for accurate Micrometer metrics, Prometheus monitoring, and trace correlation

3.5 JMS / ActiveMQ Artemis Route
5. ActiveMQ Artemis JMS Route For durable, cross-application messaging, Camel integrates seamlessly with ActiveMQ Artemis or Kafka via JMS. 
@Component public 
class JmsArtemisRoute extends RouteBuilder { 
@Override 
public void configure() { 
     errorHandler( deadLetterChannel("jms:queue:DLQ") .maximumRedeliveries(3)     .redeliveryDelay(2000) ); 

from("jms:queue:orders.in?concurrentConsumers=4") .routeId("artemis-jms-consumer").unmarshal().json(Order.class).bean(orderService, "persistOrder") .to("jms:queue:orders.processed")

  }
}

7. Advanced Enterprise Integration Patterns (EIPs) Camel provides powerful out-of-the-box constructs for content-based routing, splitting, and multicast fan-outs. // Content-Based Router (Choice / When / Otherwise) 

from("direct:incomingEvents")
.choice() 
     .when(simple("${body.type} == 'VIP'")) 
       .to("jms:queue:vipQueue") 
   .when(simple("${body.type} == 'RETAIL'"))         
      .to("jms:queue:retailQueue") 
  .otherwise() 
   .to("jms:queue:standardQueue").end(); 

// Multicast Fan-out (Parallel Processing) 
from("direct:orderPlaced").multicast().parallelProcessing()
.to("jms:queue:inventory", "jms:queue:billing", "jms:queue:notifications").end();


Enterprise integration
Used for asynchronous messaging between applications.
 
[ Example#1
1. Publisher Route (XML DSL)
This route reads files from an input directory and sends them to the ActiveMQ Artemis JMS queue (orders.in).

<routes xmlns="http://camel.apache.org/schema/spring">
    <route id="file-publisher-route">
        <!-- Read from File System directory -->
        <from uri="file:C:/input/orders?noop=true&include=.*\.csv"/>
        <log message="Publishing file to broker: ${header.CamelFileName}"/>
        <!-- Convert file body to String or Bytes if necessary -->
        <convertBodyTo type="java.lang.String"/>
        <!-- Send to ActiveMQ Artemis JMS Queue -->
        <to uri="jms:queue:orders.in"/>
    </route>
</routes>

2. Consumer Route (XML DSL)
This route consumes messages concurrently from the ActiveMQ Artemis queue (orders.in) and hands them over to an order processing service bean.
<routes xmlns="http://camel.apache.org/schema/spring">
    <route id="jms-consumer-route">
       <!-- Consume asynchronously from ActiveMQ Artemis with concurrent consumers -->
        <from uri="jms:queue:orders.in?concurrentConsumers=5"/>
        <log message="Received order message from Artemis: ${body}"/>
        <!-- Invoke Spring Service bean to process the order -->
        <to uri="bean:orderService?method=processOrder"/>
        <log message="Order processing completed successfully"/>
    </route>
</routes>

Placement in Spring Boot
In a modern Spring Boot application (Camel 4.x), place these XML route files under the src/main/resources/camel/ directory, and Camel will automatically discover and load them. 

[Example#2

Below is the complete Apache Camel 4.x XML IO DSL (src/main/resources/camel/integration-routes.xml) implementation covering both the Publisher and Consumer routes, extended with:
	Conditional Routing (<choice>) based on file/payload attributes.
	Exception Handling (<onException>) with exponential backoff retries and Dead Letter Queue (DLQ) routing.
	Database Persistence via Spring Bean / JPA (orderService).
	Telemetry Event Publishing to Apache Kafka upon successful database persistence.

	End-to-End Architecture Flow
graph LR
    FS[File System<br/>work/inbox/*.json] --> PUB[Publisher Route<br/>Camel + Spring]
    PUB -->|Valid Order| MQ[ActiveMQ Artemis<br/>orders.in]
    PUB -->|Invalid / Error| DLQ1[ActiveMQ Artemis<br/>orders.dlq]
    MQ --> CON[Consumer Route<br/>Camel + Spring]
    CON -->|Choice: Priority/Standard| DB[(PostgreSQL DB<br/>OrderService)]
    DB -->|Success| KAFKA[Apache Kafka<br/>telemetry.orders.events]
    CON -.->|Exception / Retries Exhausted| DLQ2[ActiveMQ Artemis<br/>orders.dlq]

2. Publisher Route (File System → ActiveMQ Artemis)
Reads JSON files from the local directory, checks a condition (e.g., non-empty file size / valid file type), handles exceptions, and publishes messages to ActiveMQ Artemis.
<!-- src/main/resources/camel/publisher-routes.xml -->
<routes xmlns="http://camel.apache.org/schema/spring">

    <!-- Global Exception Handling for Publisher -->
    <onException>
        <exception>java.lang.Exception</exception>
        <redeliveryPolicy maximumRedeliveries="3"
                          redeliveryDelay="2000"
                          useExponentialBackOff="true"
                          backOffMultiplier="2.0"/>
        <handled>
            <constant>true</constant>
        </handled>
        <log loggingLevel="ERROR"
             message="Publisher failed processing file ${header.CamelFileName}: ${exception.message}"/>
        <to uri="jms:queue:orders.publisher.dlq"/>
    </onException>

    <!-- Publisher Route: File System -> Condition -> ActiveMQ Artemis -->
    <route id="file-to-artemis-publisher">
        <from uri="file:work/inbox?include=.*\.json&move=.processed&moveFailed=.error&readLock=changed"/>
        <log message="Picked up file: ${header.CamelFileName} (Size: ${header.CamelFileLength} bytes)"/>

        <convertBodyTo type="java.lang.String"/>

        <!-- Condition: Only publish non-empty payloads -->
        <choice>
            <when>
                <simple>${header.CamelFileLength} > 0</simple>
                <setHeader name="sourceFile">
                    <simple>${header.CamelFileName}</simple>
                </setHeader>
                <to uri="jms:queue:orders.in?deliveryPersistent=true"/>
                <log message="Successfully published ${header.CamelFileName} to ActiveMQ Artemis"/>
            </when>
            <otherwise>
                <log loggingLevel="WARN" message="Empty file skipped: ${header.CamelFileName}"/>
                <to uri="jms:queue:orders.invalid"/>
            </otherwise>
        </choice>
    </route>

</routes>

3. Consumer Route (ActiveMQ Artemis → Condition → DB → Telemetry Kafka)
Consumes messages from ActiveMQ Artemis, evaluates business conditions (<choice>), saves valid records into the database via a Spring @Service bean, and publishes a JSON telemetry payload to Kafka.
XML

<!-- src/main/resources/camel/consumer-routes.xml -->
<routes xmlns="http://camel.apache.org/schema/spring">

    <!-- Specific Exception Handling: Validation Errors (No Retry) -->
    <onException>
        <exception>com.example.order.exception.OrderValidationException</exception>
        <redeliveryPolicy maximumRedeliveries="0"/>
        <handled>
            <constant>true</constant>
        </handled>
        <log loggingLevel="WARN" message="Validation failed for message ${header.JMSMessageID}: ${exception.message}"/>
        <to uri="jms:queue:orders.invalid"/>
    </onException>

    <!-- General Exception Handling: DB / Broker Transient Errors (Retry + DLQ) -->
    <onException>
        <exception>java.lang.Exception</exception>
        <redeliveryPolicy maximumRedeliveries="3"
                          redeliveryDelay="2000"
                          useExponentialBackOff="true"
                          backOffMultiplier="2.0"/>
        <handled>
            <constant>true</constant>
        </handled>
        <log loggingLevel="ERROR"
             message="Consumer error processing message ${header.JMSMessageID}: ${exception.message}"/>
        <to uri="jms:queue:orders.consumer.dlq"/>
    </onException>

    <!-- Consumer Route: ActiveMQ Artemis -> Condition -> Save DB -> Publish Telemetry Kafka -->
    <route id="artemis-to-db-and-kafka-consumer">
        <from uri="jms:queue:orders.in?concurrentConsumers=5"/>
        <log message="Consumed message from Artemis: ${body}"/>

        <!-- Unmarshal JSON payload into Order POJO -->
        <unmarshal>
            <json unmarshalType="com.example.order.model.Order"/>
        </unmarshal>

        <!-- Conditional Routing based on Order Status / Amount -->
        <choice>
            <when>
                <simple>${body.status} == 'APPROVED' && ${body.totalAmount} > 0</simple>

                <!-- 1. Save Consumer Data in Database -->
                <to uri="bean:orderService?method=saveOrder"/>
                <log message="Saved Order ID ${body.orderId} to Database"/>

                <!-- 2. Prepare Telemetry Payload -->
                <setHeader name="kafka.KEY">
                    <simple>${body.orderId}</simple>
                </setHeader>
                <setBody>
                    <simple>{"event":"ORDER_PERSISTED","orderId":"${body.orderId}","status":"${body.status}","sourceFile":"${header.sourceFile}","timestamp":"${date:now:yyyy-MM-dd'T'HH:mm:ss'Z'}"}</simple>
                </setBody>

                <!-- 3. Publish Successful Response to Telemetry Kafka -->
                <to uri="kafka:telemetry.orders.events?brokers={{kafka.bootstrap-servers}}"/>
                <log message="Published telemetry event to Kafka for Order: ${body}"/>
            </when>

            <when>
                <simple>${body.status} == 'PENDING'</simple>
                <log message="Order ${body.orderId} is PENDING; routing to review queue"/>
                <to uri="jms:queue:orders.pending.review"/>
            </when>

            <otherwise>
                <log loggingLevel="WARN" message="Rejected order ${body.orderId} with status ${body.status}"/>
                <to uri="jms:queue:orders.rejected"/>
            </otherwise>
        </choice>
    </route>

</routes>

4. Supporting Spring Boot Configuration (application.yml)
To run both ActiveMQ Artemis, PostgreSQL, and Kafka together in Spring Boot:

spring:
  artemis:
    mode: native
    broker-url: tcp://localhost:61616
    user: admin
    password: secret
  datasource:
    url: jdbc:postgresql://localhost:5432/orders_db
    username: postgres
    password: password

kafka:
  bootstrap-servers: localhost:9092

camel:
  springboot:
    routes-include-pattern: classpath:camel/*.xml

Key Highlights of This Setup
	XML Escaping (&, >): In XML DSL, query parameters (&) and comparison operators (>) inside <simple> expressions must be escaped as & and >.
	Idempotent & Safe File Polling: move=.processed and moveFailed=.error ensure files from the local directory are never re-read infinitely.
	Kafka Partition Key (kafka.KEY): Setting kafka.KEY to ${body.orderId} guarantees ordering per order ID across Kafka partitions.


]]
from("jms:queue:orders.in")
    .log("Received JMS order")
    .bean(orderService, "processOrder")
    .to("jms:queue:orders.processed");

graph TD
    A[Application A] --> B[ActiveMQ Artemis]
    B --> C[orders.in]
    C --> D[Apache Camel]
    D --> E[Order Service]
    E --> F[orders.processed]

Another example: publish a message.
from("direct:publishOrder")
    .setBody(simple("Order ${header.orderId} created"))
    .to("jms:queue:orders.in");
For Artemis, configure a JMS ConnectionFactory and Camel JMS component through Spring Boot.
Important concepts:
	Persistent messages
	Message acknowledgement
	Transactions
	Redelivery
	Dead Letter Address / Queue
	Competing consumers
JMS is generally preferable to SEDA when you need durable messaging between applications.
3.6 REST Route
Camel can expose REST APIs and consume external REST APIs.
Example using REST DSL:
restConfiguration()
    .component("platform-http")
    .port(8080);

rest("/orders")
    .post()
    .consumes("application/json")
    .produces("application/json")
    .to("direct:createOrder");

from("direct:createOrder")
    .log("Creating order: ${body}")
    .bean(orderService, "createOrder");
Your REST endpoint:
POST http://localhost:8080/orders
XML REST DSL can also be used.
Calling another REST service:
from("direct:getProduct")
    .setHeader(Exchange.HTTP_METHOD, constant("GET"))
    .to("https://example.com/api/products/101");
In production, configure timeouts, authentication, response handling and circuit breakers.
3.7 Database Route
Camel JDBC and SQL components allow interaction with relational databases.
Example using SQL:
from("direct:saveOrder")
    .to("sql:INSERT INTO orders(id, status) " +
        "VALUES (:#id, :#status)");
Example using a Spring service:
from("direct:saveOrder")
    .bean(orderService, "saveOrder");
The service can use Spring Data JPA:
@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void saveOrder(Order order) {
        repository.save(order);
    }
}
Architectural recommendation: Put complex database business logic in Spring services and repositories rather than embedding it in lengthy Camel routes.
4. Enterprise Integration Patterns (EIP)
This is the most important part of Apache Camel.
EIP provides reusable patterns for solving common integration problems.
Apache Camel implements many of these patterns as DSL methods. 
Apache Camel+1
4.1 Choice – Content-Based Router
Used when routing depends on message content.
Example:
	Premium customer → Premium queue.
	Regular customer → Regular queue.
	Other customer → Rejected queue.
 
from("direct:customer")
    .choice()
        .when(simple("${body.type} == 'PREMIUM'"))
            .to("jms:queue:premium")
        .when(simple("${body.type} == 'REGULAR'"))
            .to("jms:queue:regular")
        .otherwise()
            .to("jms:queue:rejected")
    .end();
XML:
<route id="customerRoute">
    <from uri="direct:customer"/>

    <choice>
        <when>
            <simple>${body.type} == 'PREMIUM'</simple>
            <to uri="jms:queue:premium"/>
        </when>

        <when>
            <simple>${body.type} == 'REGULAR'</simple>
            <to uri="jms:queue:regular"/>
        </when>

        <otherwise>
            <to uri="jms:queue:rejected"/>
        </otherwise>
    </choice>
</route>
4.2 Filter – Message Filtering
Only messages matching a condition continue.
from("direct:orders")
    .filter(simple("${body.status} == 'APPROVED'"))
        .to("jms:queue:approvedOrders")
    .end();
Difference:
	Choice selects one branch.
	Filter allows or stops processing based on a condition.
4.3 Split – Splitter Pattern
Used when one message contains multiple records.
Example:
{
  "orders": [
    {"id": 101},
    {"id": 102},
    {"id": 103}
  ]
}
Camel splits this into three individual messages.
from("direct:orders")
    .split().jsonpath("$.orders[*]")
        .log("Processing order: ${body}")
        .bean(orderService, "processOrder")
    .end();
Flow:
One incoming message
Orders 101, 102, 103
Order 101
Order 102
Order 103
Three independent processing messages
4.4 Aggregate – Aggregator Pattern
The opposite of Split.
It combines multiple messages into one message.
Example: Three order items arrive separately, and Camel combines them into a single order batch.
from("direct:items")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionSize(3)
        .log("Combined messages: ${body}");
This waits for three messages and groups their bodies.
Other completion conditions:
.completionSize(10)
.completionTimeout(5000)
.completionInterval(10000)
Use cases:
	Batch processing.
	Consolidating financial transactions.
	Combining multiple API responses.
	Bulk database inserts.
4.5 Multicast – Send to Multiple Destinations
One message goes to multiple destinations.
from("direct:orderCreated")
    .multicast()
        .to(
            "jms:queue:inventory",
            "jms:queue:billing",
            "jms:queue:notification"
        )
    .end();
 
Use cases:
	Send order events to inventory.
	Notify billing.
	Trigger email notifications.
Note: By default, multicast sends to recipients sequentially. You can use .parallelProcessing() for concurrent processing.
4.6 Recipient List – Dynamic Routing
Unlike multicast, destinations are determined dynamically.
from("direct:start")
    .setHeader("targets",
        constant("direct:billing,direct:inventory"))
    .recipientList(header("targets"));
Use cases:
	Dynamic destinations.
	Tenant-specific routing.
	Country-specific integrations.
	Runtime selection of downstream systems.
4.7 Wire Tap – Fire-and-Forget Copy
Used when you want to send a copy of a message to another route without interrupting the main flow.
from("direct:orders")
    .wireTap("direct:audit")
    .bean(orderService, "processOrder")
    .to("jms:queue:orders.processed");

from("direct:audit")
    .log("Audit message: ${body}");
Use cases:
	Audit logging.
	Analytics.
	Monitoring.
	Notification processing.
4.8 Enrich – Add Additional Information
Suppose an order contains a product ID, but you also need product details.
Camel calls another service and enriches the original message.
from("direct:order")
    .enrich("direct:getProduct",
        new OrderProductAggregationStrategy())
    .log("Enriched order: ${body}");
The aggregation strategy determines how the original order and product response are combined.
Use cases:
	Add customer information.
	Retrieve product details.
	Enrich orders with inventory data.
4.9 Throttle – Control Request Rate
Used to prevent overwhelming a downstream service.
from("direct:requests")
    .throttle(100)
    .timePeriodMillis(1000)
    .to("http://external-api.example.com");
This limits processing to approximately 100 messages per second per configured throttle scope.
Use cases:
	External API rate limits.
	Prevent database overload.
	Protect downstream microservices.
4.10 Load Balancer – Distribute Messages
Used to distribute messages among multiple endpoints.
from("direct:products")
    .loadBalance()
        .roundRobin()
        .to(
            "direct:serviceA",
            "direct:serviceB",
            "direct:serviceC"
        )
    .end();
Common strategies:
Strategy	Purpose
Round Robin	Distributes sequentially
Random	Selects random destination
Failover	Tries another destination after failure
Weighted	Distributes according to configured weights
Topic	Sends to all destinations
4.11 Idempotent Consumer – Avoid Duplicate Processing
Critical for production
Suppose ActiveMQ delivers the same order twice.
You do not want to create two database records.
Use the Idempotent Consumer pattern:
from("jms:queue:orders.in")
    .idempotentConsumer(
        header("orderId"),
        myIdempotentRepository
    )
    .bean(orderService, "processOrder")
    .to("jms:queue:orders.processed");
The repository stores previously processed message IDs.
Possible repositories:
	Memory
	JDBC
	Redis-based custom repository
	Database-backed repository
For production systems, use durable idempotency storage.
Remember: Idempotency must also be designed around transaction boundaries. Recording a message as processed before the business transaction is safely committed can cause lost processing.
4.12 Delay – Delayed Processing
from("direct:orders")
    .delay(5000)
    .log("Processing after 5 seconds");
Useful for:
	Delayed notifications.
	Rate control.
	Waiting between operations.
4.13 Sort – Sort Messages
from("direct:orders")
    .split(body())
        .sort(body())
        .log("Sorted: ${body}")
    .end();
Useful when ordering messages or records according to business rules.
4.14 Resequence – Reorder Messages
Suppose messages arrive in this order:
Order 103
Order 101
Order 102
Resequencing can reorder messages based on a sequence expression.
from("direct:orders")
    .resequence(header("sequenceNumber"))
        .batch()
        .timeout(2000)
    .to("direct:process");
Useful for:
	Financial transactions.
	Ordered event processing.
	Sequence-dependent workflows.

5. Important Camel processors and transformation operations
These operations are frequently used inside routes.
Operation	Purpose
setBody()	Set message body
setHeader()	Set message header
setProperty()	Set exchange property
removeHeader()	Remove header
removeProperty()	Remove exchange property
transform()	Transform message
convertBodyTo()	Convert body type
marshal()	Convert object to a format
unmarshal()	Convert format to object
process()	Execute custom processor
bean()	Invoke Spring bean
validate()	Validate message
log()	Log information

Example: Set Body and Headers
from("direct:start")
    .setHeader("source", constant("CAMEL"))
    .setHeader("status", constant("NEW"))
    .setBody(simple("Order received: ${header.orderId}"))
    .log("${body}");
Example: Transform
from("direct:start")
    .transform(simple("${bodyAs(String)} - PROCESSED"))
    .to("log:output");
Example: Marshal and Unmarshal JSON
from("direct:json")
    .marshal().json()
    .log("JSON: ${body}")
    .unmarshal().json()
    .to("direct:process");
Example: Validate
from("direct:validate")
    .validate(header("orderId").isNotNull())
    .bean(orderService, "processOrder");
6. Exception Handling and Retry Routes
This is one of the most important subjects for production integration applications.

graph TD
    A[ActiveMQ] -->|Message| B[Camel Route]
    B -->|Persist| C[PostgreSQL]
    C -->|Error| 

Database temporarily unavailable
What should happen?
	Retry database operation.
	If retry fails, send the message to DLQ.
	Log the error.
	Prevent message loss.
6.1 onException
Java DSL:
onException(Exception.class)
    .maximumRedeliveries(3)
    .redeliveryDelay(2000)
    .useExponentialBackOff()
    .backOffMultiplier(2)
    .handled(true)
    .to("jms:queue:orders.dlq");

from("jms:queue:orders.in")
    .bean(orderService, "processOrder")
    .to("jms:queue:orders.processed");
The retry delays are approximately:
Attempt 1: Initial processing
Retry 1:   2 seconds
Retry 2:   4 seconds
Retry 3:   8 seconds
Failure:   DLQ
The exact retry behavior depends on the exception policy and configuration.
6.2 Dead Letter Channel
Another way:
errorHandler(
    deadLetterChannel("jms:queue:orders.dlq")
        .maximumRedeliveries(3)
        .redeliveryDelay(2000)
);

from("jms:queue:orders.in")
    .bean(orderService, "processOrder")
    .to("jms:queue:orders.processed");
6.3 doTry / doCatch / doFinally
Similar to Java try/catch/finally.
from("direct:start")
    .doTry()
        .bean(orderService, "processOrder")
    .doCatch(Exception.class)
        .log("Order processing failed: ${exception.message}")
        .to("direct:error")
    .doFinally()
        .log("Order processing completed")
    .end();
Important distinction:
	onException and error handlers are generally preferable for route-wide retry and DLQ policies.
	doTry/doCatch provides local exception handling.
	Camel's doTry has its own error-handling behavior and does not use the regular route error handler in the same way.
See the official Camel error handling documentation.
7. Advanced routing patterns for Java Architects
These are especially useful when designing production microservices.
7.1 Pipeline Pattern
A pipeline processes a message through multiple sequential steps.
from("direct:orderPipeline")
    .process(validationProcessor)
    .process(transformationProcessor)
    .process(enrichmentProcessor)
    .process(persistenceProcessor)
    .log("Order completed");

graph TD
    A[Input] -->| | B[Validation]
    B -->| | C[Transformation]
    C -->| | D[Enrichment]
    D -->| | E[Persistence]
    E -->| | F[Output]

Use when multiple processing stages must execute in sequence.
7.2 Dynamic Router
The destination is determined dynamically, often using a routing slip or a custom routing decision.
from("direct:start")
    .routingSlip(header("routingSlip"));
For example, a header might contain:
direct:validate,direct:enrich,direct:save
This allows routing decisions to be supplied at runtime.
7.3 Routing Slip
A routing slip is a predefined or dynamically generated sequence of endpoints.
from("direct:start")
    .setHeader("mySlip",
        constant("direct:validate,direct:save"))
    .routingSlip(header("mySlip"));
Difference:
	Recipient List sends to a collection of destinations.
	Routing Slip processes destinations in sequence.

7.4 Saga Pattern
Distributed transactions
Suppose an order requires:
	Create order.
	Reserve inventory.
	Process payment.
	Confirm order.
What if payment fails after inventory has been reserved?
A distributed transaction generally cannot use one database transaction across all these independent services.
Saga solves this through compensating actions.
 



Create Order
     |
     v
Reserve Inventory
     |
     v
Process Payment
     |
     +---- Success ---> Confirm Order
     |
     +---- Failure ---> Release Inventory
                         |
                         v
                      Cancel Order

Camel provides Saga support:
from("direct:createOrder")
    .saga()
        .to("direct:reserveInventory")
        .to("direct:processPayment")
        .to("direct:confirmOrder");
For a complete production implementation, configure saga service, compensation actions and persistence.
7.5 Circuit Breaker Pattern
Used when a downstream service is unavailable.
Instead of repeatedly calling a failing service, the circuit breaker temporarily stops requests.
 
Three states:
State	Behavior
Closed	Requests flow normally
Open	Calls are rejected or sent to fallback
Half-open	Test requests determine recovery

Example:
from("direct:callPayment")
    .circuitBreaker()
        .resilience4jConfiguration()
            .failureRateThreshold(50)
            .slidingWindowSize(10)
        .end()
        .to("https://payment-service/api/pay")
    .onFallback()
        .log("Payment service unavailable")
        .to("direct:paymentFallback")
    .end();
This requires the appropriate Camel Resilience4j integration dependency and configuration.
Use cases:
	Payment services.
	External APIs.
	Microservice-to-microservice communication.
7.6 Parallel Processing
Sometimes independent tasks should execute concurrently.
from("direct:order")
    .multicast()
        .parallelProcessing()
        .to(
            "direct:inventory",
            "direct:notification",
            "direct:analytics"
        )
    .end();
This reduces waiting time when the operations do not depend on each other.
7.7 Wire Tap versus Multicast
Feature	Wire Tap	Multicast
Main purpose	Side processing	Multiple destinations
Main flow	Continues independently	Waits for recipients by default
Typical use	Audit, analytics	Inventory, billing, notification
Message	Copy	Sends to each recipient

7.8 Split and Aggregate Together
A common enterprise requirement is processing large batches.
from("direct:batch")
    .split(body())
        .parallelProcessing()
        .bean(orderService, "processOrder")
    .end()
    .log("Batch processing completed");
If you also need to collect the individual results, use an Aggregator or the appropriate aggregation strategy.
8. Route Configuration and Route Templates
These features help organize large Camel applications.
8.1 Route ID
Every important route should have a meaningful ID.
from("jms:queue:orders.in")
    .routeId("order-consumer-route")
    .log("Received order");
Why?
	Monitoring.
	Troubleshooting.
	Route management.
	Operational visibility.
8.2 Route Groups
Group related routes using route configuration or application-level organization.
from("direct:order")
    .routeId("order-route")
    .group("orders")
    .to("direct:process");
Note: For reusable cross-route configuration, Camel's routeConfiguration() is the more important feature.
8.3 Route Configuration
Apply common exception handling to multiple routes.
routeConfiguration()
    .routeConfigurationId("commonConfig")
    .onException(Exception.class)
        .maximumRedeliveries(3)
        .redeliveryDelay(1000)
        .to("jms:queue:common.dlq");
Apply it:
from("jms:queue:orders.in")
    .routeId("orders-route")
    .routeConfigurationId("commonConfig")
    .bean(orderService, "processOrder");

from("jms:queue:payments.in")
    .routeId("payments-route")
    .routeConfigurationId("commonConfig")
    .bean(paymentService, "processPayment");
This avoids duplicating error-handling configuration.
8.4 Route Template
A route template lets you create reusable routes with parameters.
routeTemplate("queueProcessor")
    .templateParameter("inputQueue")
    .templateParameter("outputQueue")
    .from("jms:queue:{{inputQueue}}")
    .to("jms:queue:{{outputQueue}}");
Instantiate it:
templatedRoute("ordersProcessor")
    .parameter("inputQueue", "orders.in")
    .parameter("outputQueue", "orders.out");

templatedRoute("paymentsProcessor")
    .parameter("inputQueue", "payments.in")
    .parameter("outputQueue", "payments.out");
This is useful when many queues follow the same integration logic.

9. Java DSL versus XML DSL
Apache Camel supports multiple DSLs, including Java, XML, YAML and REST DSL. 
Apache Camel+1
You should understand both Java and XML DSL.

Feature	Java DSL	XML DSL
Syntax	Java code	XML
Type safety	Better compile-time support	XML validation/parsing
IDE support	Excellent	Good
Dynamic logic	Easy	More verbose
Spring beans	Native integration	Bean references
Complex processing	Easier	Can become lengthy
Configuration-driven routes	Less convenient	Useful

Important: XML DSL in Camel 4.x
There are two XML approaches that you should not confuse.
A. Classic Spring XML
Uses:
<beans>
    <camelContext>
        <route>
            ...
        </route>
    </camelContext>
</beans>
Requires Spring XML integration.
B. Camel XML IO DSL
Uses a Camel route file:
<routes xmlns="http://camel.apache.org/schema/spring">

    <route id="myCoolRoute">
        <from uri="direct:start"/>
        <log message="Hello Camel"/>
        <to uri="mock:result"/>
    </route>

</routes>
This is not a Spring <beans> file.
For Spring Boot, XML IO routes can be placed under:
src/main/resources/camel/
Camel Spring Boot can discover these routes automatically, subject to its route inclusion configuration. The XML IO DSL is the recommended modern XML route approach in the Camel 4.14 documentation. 
Red Hat Documentation+1
10. Complete real-world example: Order Processing System
Now let's combine the concepts into a practical enterprise integration application.
Java Architect-level example
Business requirement
An application receives orders through ActiveMQ Artemis.
The Camel application must:
	Receive orders from orders.in.
	Validate order data.
	Check duplicate messages.
	Save the order in PostgreSQL.
	Publish successful orders to orders.processed.
	Retry failures.
	Send failed messages to orders.dlq.

Architecture
 

graph TD
    A[ActiveMQ Artemis] --> B[orders.in]
    B --> C[Camel Route]
    C --> D[Idempotency Check]
    D --> E[Order Validation]
    E --> F[Order Service]
    F --> G[PostgreSQL]
    G --> H[orders.processed]

    %% Failure / Retry Branch
    C -.->|Failure / Retry Exhausted| I[orders.dlq]
    F -.->|Failure / Retry Exhausted| I

10.1 Main Java route
@Component
public class OrderRoute extends RouteBuilder {

    @Override
    public void configure() {

        errorHandler(
            deadLetterChannel("jms:queue:orders.dlq")
                .maximumRedeliveries(3)
                .redeliveryDelay(2000)
        );

        from("jms:queue:orders.in")
            .routeId("order-consumer")

            .log("Received order: ${body}")

            .validate(
                header("orderId").isNotNull()
            )

            .idempotentConsumer(
                header("orderId"),
                idempotentRepository
            )

            .bean(orderService, "saveOrder")

            .to("jms:queue:orders.processed")

            .log("Order processed successfully");
    }
}

The idempotentRepository and orderService must be registered Spring beans. The JMS component must also be configured against Artemis.
This is a structural example; production transaction and duplicate-record handling need to be designed together.
10.2 XML equivalent
<routes xmlns="http://camel.apache.org/schema/spring">

    <route id="order-consumer">

        <from uri="jms:queue:orders.in"/>

        <log message="Received order: ${body}"/>

        <validate>
            <simple>${header.orderId} != null</simple>
        </validate>

        <to uri="bean:orderService?method=saveOrder"/>

        <to uri="jms:queue:orders.processed"/>

        <log message="Order processed successfully"/>

    </route>

</routes>
This XML shows the main processing flow. Configure retry/DLQ behavior and durable idempotency separately in the complete application configuration.
10.3 Recommended project structure

Plaintext
order-integration/
├── build.gradle (or pom.xml)
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/
    │   │       └── example/
    │   │           └── order/
    │   │               ├── OrderApplication.java
    │   │               ├── routes/
    │   │               │   ├── OrderRoute.java
    │   │               │   ├── ValidationRoute.java
    │   │               │   └── ErrorRoute.java
    │   │               ├── processor/
    │   │               │   └── OrderProcessor.java
    │   │               ├── service/
    │   │               │   └── OrderService.java
    │   │               ├── repository/
    │   │               │   └── OrderRepository.java
    │   │               ├── entity/
    │   │               │   └── Order.java
    │   │               └── config/
    │   │                   └── CamelConfig.java
    │   └── resources/
    │       ├── application.yml
    │       ├── camel/
    │       │   └── order-routes.xml
    │       └── db/
    │           └── schema.sq

Key Component Guidelines
	OrderApplication.java: The main Spring Boot bootstrap class annotated with @SpringBootApplication.
	routes/OrderRoute.java: Extends RouteBuilder to define your Apache Camel integration pipelines (Java DSL). 
	resources/camel/order-routes.xml: Houses your XML IO DSL route configurations loaded automatically by Camel Spring Boot. 
	entity/Order.java & repository/OrderRepository.java: Defines your Spring Data JPA entities and database repositories connected to PostgreSQL.
	resources/db/schema.sql: Contains database initialization scripts (e.g., orders and processed_messages tables). 



11. Important production concepts
These topics distinguish a developer who can write Camel routes from an architect who can design reliable integration systems.
Topic	Why it matters
Transactions	Prevent inconsistent database and messaging operations
Idempotency	Prevent duplicate business processing
Retry policies	Recover from temporary failures
Dead Letter Queue	Isolate permanently failed messages
Concurrency	Improve throughput
Backpressure	Prevent overload
Circuit Breaker	Protect against failing downstream systems
Observability	Monitor route performance
Graceful shutdown	Avoid processing interruptions
Message ordering	Preserve business sequence
Security	Protect broker connections and REST endpoints
Outbox Pattern	Reliably publish database changes as events

11.1 Transactional route
Example:
from("jms:queue:orders.in?transacted=true")
    .routeId("transactional-order-route")
    .transacted()
    .bean(orderService, "saveOrder")
    .to("jms:queue:orders.processed");
A proper transactional implementation requires a correctly configured transaction manager and compatible transactional JMS/database resources.
For database-plus-broker consistency, do not assume that @Transactional alone makes both systems atomic. Consider XA where justified or the transactional Outbox pattern.
11.2 Concurrency
from("jms:queue:orders.in?concurrentConsumers=5")
    .bean(orderService, "processOrder");
Five concurrent JMS consumers can process messages.
For production, consider:
	Database connection pool capacity.
	Broker consumer limits.
	Downstream service capacity.
	Message ordering.
	Thread pool sizing.
11.3 Observability
Integrate Camel with:
	Micrometer
	Prometheus
	Grafana
	Spring Boot Actuator
Monitor:
	Route throughput.
	Processing time.
	Failed exchanges.
	Redelivery counts.
	Queue depth.
	Consumer lag.
This is particularly important when operating Camel-based microservices.
12. Camel Route Testing
Testing routes is essential before deploying to production.
Camel provides camel-test-spring-junit5 for Spring Boot testing.
Example:

@SpringBootTest
@CamelSpringBootTest
class OrderRouteTest {

    @Autowired
    ProducerTemplate producerTemplate;

    @EndpointInject("mock:result")
    MockEndpoint mockEndpoint;

    @Test
    void testOrderRoute() {

        mockEndpoint.expectedMessageCount(1);

        producerTemplate.sendBody(
            "direct:start",
            "Order-101"
        );

        mockEndpoint.assertIsSatisfied();
    }
}
Useful testing components:
Component	Purpose
mock:	Verify messages
direct:	Invoke routes during testing
stub:	Replace endpoints
AdviceWith	Modify routes for testing
NotifyBuilder	Wait for route conditions

13. Quick reference: Apache Camel route patterns
Here is a consolidated reference for your interview preparation.
Pattern	Camel DSL	Purpose
Direct	direct:	Synchronous route communication
SEDA	seda:	Asynchronous in-memory communication
Timer	timer:	Scheduled execution
File	file:	File processing
JMS	jms:	Messaging
REST	rest()	REST endpoints
Choice	choice()	Conditional routing
Filter	filter()	Conditional filtering
Split	split()	Break messages
Aggregate	aggregate()	Combine messages
Multicast	multicast()	Multiple destinations
Recipient List	recipientList()	Dynamic destinations
Wire Tap	wireTap()	Copy messages
Enrich	enrich()	Add external information
Throttle	throttle()	Limit message rate
Load Balancer	loadBalance()	Distribute messages
Idempotent	idempotentConsumer()	Prevent duplicates
Delay	delay()	Delay processing
Resequence	resequence()	Reorder messages
Routing Slip	routingSlip()	Sequential dynamic routing
Circuit Breaker	circuitBreaker()	Failure protection
Saga	saga()	Distributed workflow
Pipeline	pipeline()	Sequential processing
These are representative route sources and EIPs, not an exhaustive list of Camel's hundreds of components and integration capabilities.

14. My recommended learning roadmap
For Java Architect interviews, I recommend learning Camel in this order.
Apache Camel – 30-day roadmap
	Days 1–5: Fundamentals
	CamelContext
	RouteBuilder
	Endpoints
	Exchange
	Processor
	Java DSL and XML DSL
	Days 6–10: Routing patterns
	Direct and SEDA
	Choice and Filter
	Split and Aggregate
	Multicast and Recipient List
	Wire Tap and Enrich
	Days 11–15: Enterprise integration
	ActiveMQ Artemis
	REST integration
	PostgreSQL
	File processing
	JSON/XML transformation
	Days 16–20: Reliability
	Exception handling
	Retry and DLQ
	Idempotency
	Transactions
	Outbox pattern
	Days 21–25: Advanced architecture
	Circuit Breaker
	Saga
	Load Balancing
	Concurrency
	Performance tuning
	Days 26–30: Practical project
Build a complete Spring Boot + Camel + Artemis + PostgreSQL integration application.

https://camel.apache.org/manual/spring-xml-extensions.html?utm_source=chatgpt.com
https://camel.apache.org/camel-spring-boot/4.22.x/spring-boot.html

1.1 Why use Apache Camel?
Consider an enterprise application with these systems:
	Spring Boot Order Service
	Product Microservice
	Payment Microservice
	PostgreSQL database
	ActiveMQ Artemis
	External REST APIs
	File-based legacy applications
Without Camel, you may need to write separate integration code for each connection.
Camel provides a common routing engine for these integrations.
 
1.2 Important Apache Camel concepts
Concept	Description
CamelContext	Main runtime container
Route	Defines message movement and processing
Endpoint	Source or destination of messages
Component	Provides connectivity to systems
Exchange	Carries message data through a route
Message	Contains body and headers
Processor	Custom Java processing logic
EIP	Reusable integration design pattern
Producer	Sends messages to an endpoint
Consumer	Receives messages from an endpoint
1.3 Basic Camel route structure
from("direct:start")
    .routeId("my-first-route")
    .log("Received message: ${body}")
    .to("direct:process");
Explanation:
	from() defines the starting endpoint.
	routeId() assigns a unique route name.
	log() logs the message.
	to() sends the message to another endpoint.
1.4 How Camel routes work
Basic Camel route flow
Source Endpoint
from("direct:start")
Processing
Processor / Bean / Transformation
Destination Endpoint
to("direct:process")
2. Direct Route
The Direct component provides synchronous communication between routes within the same CamelContext.
Use case: One route calls another route to perform validation or business processing.
2.1 Direct route architecture
Direct Route – Synchronous communication
Route A
direct:start
Route B
direct:validate
Synchronous call — caller waits
Validation and business logic
2.2 Java DSL example
@Component
public class OrderRoutes extends RouteBuilder {

    @Override
    public void configure() {

        from("direct:submitOrder")
            .routeId("submit-order")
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
2.3 XML DSL example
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
2.4 When should you use Direct?
	Reuse business logic.
	Divide large routes into smaller routes.
	Perform synchronous validation.
	Implement internal route orchestration.
Important: Direct is not a message broker and does not provide an asynchronous queue.
3. SEDA Route
SEDA stands for Staged Event-Driven Architecture.
It provides asynchronous communication between routes using an in-memory queue.
The producer sends a message to the SEDA queue. Another route consumes and processes it.
3.1 SEDA architecture
SEDA – Asynchronous route communication
Producer Route
direct:acceptOrder
SEDA Queue
seda:orders
In-memory message queue
Consumer Route
concurrentConsumers = 5
3.2 Java DSL example
@Component
public class SEDAOrderRoute extends RouteBuilder {

    @Override
    public void configure() {

        from("direct:acceptOrder")
            .routeId("accept-order")
            .log("Order accepted")
            .to("seda:orders?size=1000");

        from("seda:orders?concurrentConsumers=5")
            .routeId("process-orders")
            .log("Processing order: ${body}")
            .bean(orderService, "process");
    }
}
3.3 XML DSL example
<routes xmlns="http://camel.apache.org/schema/spring">

    <route id="accept-order">
        <from uri="direct:acceptOrder"/>
        <log message="Order accepted"/>
        <to uri="seda:orders?size=1000"/>
    </route>

    <route id="process-orders">
        <from uri="seda:orders?concurrentConsumers=5"/>
        <log message="Processing order: ${body}"/>
        <bean ref="orderService" method="process"/>
    </route>

</routes>
3.4 Direct vs SEDA
Feature	Direct	SEDA
Communication	Synchronous	Asynchronous hand-off
Queue	No	Yes
Threading	Calling thread	Consumer threads
Same CamelContext	Yes	Yes
Durable storage	No	No
Cross-application communication	No	No
Important: SEDA uses an in-memory queue. If an application stops unexpectedly, queued messages can be lost. For durable cross-application messaging, use ActiveMQ Artemis or Kafka.
4. File Route
The File component reads files from a directory and processes them through Camel routes.
Example: A banking application receives daily transaction CSV files.
4.1 File route architecture
File Route – Processing flow
Input Folder
inbox/*.csv
Camel Processor
Validate and transform
Archive Folder
inbox/.done
4.2 Java DSL example
from("file:work/inbox?include=.*\\.csv&move=.done")
    .routeId("file-import")
    .log("Processing file: ${header.CamelFileName}")
    .convertBodyTo(String.class)
    .bean(importService, "importFile");
4.3 XML DSL example
<route id="file-import">

    <from uri="file:work/inbox?include=.*\.csv&amp;move=.done"/>

    <log message="Processing file: ${header.CamelFileName}"/>

    <convertBodyTo type="java.lang.String"/>

    <bean ref="importService" method="importFile"/>

</route>
4.4 Common file options
Option	Purpose
include	Include matching filenames
exclude	Exclude matching filenames
move	Move processed files
delete=true	Delete files after processing
recursive=true	Read subdirectories
readLock	Avoid reading a file while it is still being written
Next chapters will cover:
	Asynchronous messaging between applications using ActiveMQ Artemis.
	Content-Based Router.
	Multicast — send to multiple destinations.
	Saga and compensating actions.
	Circuit Breaker pattern.
	Splitter, Aggregator, Wire Tap and other EIPs.
	Error handling, retries and Dead Letter Queue.
	Complete Spring Boot + Camel + Artemis + PostgreSQL architecture.
I can continue with Chapter 5: Asynchronous Messaging Between Applications using ActiveMQ Artemis, including a complete Java and XML implementation.
Apache Camel Routes – Complete Practical Guide
Continuing from Chapters 1–4, here are all the remaining chapters, with architecture flows, Java DSL, XML DSL, practical examples and production considerations.
Chapter 5. Asynchronous Messaging Between Applications using ActiveMQ Artemis
Unlike direct: and seda:, a message broker allows independently deployed applications to communicate.
For example:
	Application A receives an order.
	Camel publishes the order to ActiveMQ Artemis.
	Artemis stores the message in a queue.
	Application B consumes and processes the order.
	Application B saves the order in PostgreSQL.
5.1 Architecture
Application-to-application messaging
Application A – Order Producer
Spring Boot REST API + Camel
ActiveMQ Artemis
orders.in
Durable broker queue, if configured
Application B – Order Consumer
Camel consumers, concurrent processing
PostgreSQL
orders and processed_messages tables
5.2 Producer route – Java DSL
@Component
public class OrderProducerRoute extends RouteBuilder {

    @Override
    public void configure() {

        from("direct:publishOrder")
            .routeId("publish-order")
            .setHeader("messageId", simple("${body.id}"))
            .marshal().json()
            .to("jms:queue:orders.in");
    }
}
5.3 Consumer route – Java DSL
@Component
public class OrderConsumerRoute extends RouteBuilder {

    @Override
    public void configure() {

        from("jms:queue:orders.in?concurrentConsumers=5")
            .routeId("consume-orders")
            .unmarshal().json(Order.class)
            .log("Received order: ${body.id}")
            .bean(orderService, "processOrder");
    }
}
5.4 XML DSL example
<routes xmlns="http://camel.apache.org/schema/spring">

    <route id="publish-order">
        <from uri="direct:publishOrder"/>
        <marshal>
            <json/>
        </marshal>
        <to uri="jms:queue:orders.in"/>
    </route>

    <route id="consume-orders">
        <from uri="jms:queue:orders.in?concurrentConsumers=5"/>
        <unmarshal>
            <json unmarshalType="com.example.Order"/>
        </unmarshal>
        <bean ref="orderService" method="processOrder"/>
    </route>

</routes>
5.5 Why use a message broker?
Feature	SEDA	ActiveMQ Artemis
Queue location	Application memory	External broker
Cross-application	No	Yes
Durable messaging	No	Supported
Application restart survival	Not guaranteed	Supported with suitable persistence/configuration
Consumer scaling	Within application	Across application instances
Message acknowledgement	In-memory queue behavior	Broker acknowledgement
Production tip: Use durable queues, persistent messages, acknowledgements, bounded concurrency and a dead-letter strategy when message loss is unacceptable. Make consumers idempotent because redelivery can happen.
Chapter 6. Content-Based Router
A Content-Based Router decides where to send a message based on its contents.
For example, an order application can route:
	Retail orders to the Retail Service.
	Wholesale orders to the Wholesale Service.
	Unknown order types to an error-handling route.
6.1 Flow diagram
Content-Based Router
Incoming Order
Choice – Check order.type
RETAIL
Retail Service
WHOLESALE
Wholesale Service
OTHER
Error Route
6.2 Java DSL
from("jms:queue:orders.in")
    .routeId("order-router")
    .choice()
        .when(simple("${body.type} == 'RETAIL'"))
            .to("direct:retailOrder")

        .when(simple("${body.type} == 'WHOLESALE'"))
            .to("direct:wholesaleOrder")

        .otherwise()
            .to("direct:unknownOrder")
    .end();
6.3 XML DSL
<route id="order-router">

    <from uri="jms:queue:orders.in"/>

    <choice>

        <when>
            <simple>${body.type} == 'RETAIL'</simple>
            <to uri="direct:retailOrder"/>
        </when>

        <when>
            <simple>${body.type} == 'WHOLESALE'</simple>
            <to uri="direct:wholesaleOrder"/>
        </when>

        <otherwise>
            <to uri="direct:unknownOrder"/>
        </otherwise>

    </choice>

</route>
6.4 Practical use cases
	Route payments by payment type.
	Route customer requests by customer category.
	Route insurance claims by claim type.
	Route messages by country or region.
	Route events based on message headers.
Interview point: Content-Based Router selects a destination using message data. Recipient List selects destinations from a list that may be dynamically calculated.
Chapter 7. Multicast – Send to Multiple Destinations
Multicast sends the same message to multiple destinations.
Suppose an order is created. Three independent activities must happen:
	Reserve inventory.
	Authorize payment.
	Send confirmation notification.
Multicast is useful for this fan-out pattern.
7.1 Multicast architecture
Multicast – Fan-out flow
Order Created Event
Multicast
Inventory
Reserve stock
Payment
Authorize
Notification
Send confirmation
7.2 Java DSL – sequential multicast
from("direct:orderCreated")
    .routeId("order-created")
    .multicast()
        .to(
            "direct:reserveInventory",
            "direct:authorizePayment",
            "direct:sendConfirmation"
        )
    .end();
The recipients are processed sequentially by default.
7.3 Java DSL – parallel multicast
from("direct:orderCreated")
    .multicast()
        .parallelProcessing()
        .to(
            "direct:reserveInventory",
            "direct:authorizePayment",
            "direct:sendConfirmation"
        )
    .end();
The recipients can be processed concurrently.
7.4 XML DSL
<route id="order-created">

    <from uri="direct:orderCreated"/>

    <multicast parallelProcessing="true">

        <to uri="direct:reserveInventory"/>

        <to uri="direct:authorizePayment"/>

        <to uri="direct:sendConfirmation"/>

    </multicast>

</route>
7.5 Sequential vs parallel multicast
Feature	Sequential	Parallel
Execution	One after another	Concurrent
Total latency	Can be higher	Often lower
Thread usage	Lower	Higher
Suitable for	Dependent operations	Independent operations
Error handling	Must be configured	Must be configured
Important: Multicast does not automatically provide distributed transaction rollback. If payment succeeds but inventory fails, the payment is not automatically reversed. This is where Saga becomes useful.
Chapter 8. Saga Pattern – Compensating Actions
A Saga manages a business transaction that spans multiple independent services.
A traditional database transaction can roll back database changes. But a distributed workflow may involve multiple services and databases, so a single ACID transaction is usually impractical.
Saga solves this through compensating actions.
8.1 Real-world order example
Forward actions:
	Create order.
	Reserve inventory.
	Charge payment.
	Confirm order.
Suppose payment fails after inventory has been reserved.
Compensating actions:
	Release inventory.
	Cancel the order.
8.2 Saga flow diagram
Saga – Forward and compensation flows
Forward actions
1. Create Order
2. Reserve Inventory
3. Charge Payment
4. Confirm Order
If payment or a later step fails
Compensate: Release Inventory
Compensate: Cancel Order
8.3 Java DSL – illustrative Saga structure
The exact DSL depends on the configured Saga service and Camel release. The following shows the conceptual structure:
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
Compensation routes:
from("direct:releaseInventory")
    .routeId("release-inventory")
    .bean(inventoryService, "release");

from("direct:refundPayment")
    .routeId("refund-payment")
    .bean(paymentService, "refund");

from("direct:cancelOrder")
    .routeId("cancel-order")
    .bean(orderService, "cancel");
8.4 Saga design considerations
	Every forward operation should have a planned compensation.
	Compensations should be idempotent.
	Compensation can fail and may need retry or manual intervention.
	Persist workflow state for long-running processes.
	Use business identifiers to correlate actions.
	Expose workflow status for support and monitoring.
Interview point: Saga is not a database rollback. Compensation is a new business operation that semantically reverses an earlier action.
Chapter 9. Circuit Breaker Pattern
The Circuit Breaker protects an application from repeatedly calling a failing or slow external service.
Imagine a Spring Boot application calling a Payment Microservice. If the payment service becomes unavailable, repeated calls can exhaust application threads and connections.
The Circuit Breaker controls this behavior.
9.1 Three Circuit Breaker states
Closed
Requests pass normally
Open
Calls blocked or diverted
Half-Open
Trial requests test recovery
State transitions depend on failure and recovery thresholds
9.2 State explanation
State	Behavior
Closed	Requests are allowed; failures are monitored
Open	Calls are rejected or sent to fallback
Half-Open	Limited test calls check whether service recovered
9.3 Java DSL example
An illustrative Camel route using the Resilience4j integration:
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
        .setBody(constant(
            "Pricing service temporarily unavailable"
        ))
    .end();
9.4 Architecture flow
Circuit Breaker architecture
Spring Boot Application
Circuit Breaker
Service Available
Call pricing API
Service Unavailable
Fallback response
Production tip: Configure connection and response timeouts too. A circuit breaker does not replace timeouts or bulkheads.
Chapter 10. Other Important Enterprise Integration Patterns (EIPs)
Apache Camel provides many reusable patterns for implementing integration workflows.
10.1 Splitter
Splitter divides one message into multiple smaller messages.
Example: An order contains five products. Each product must be processed separately.
Splitter flow
Order containing 5 products
Splitter
Product 1
Product 2
Product 3
Product 4
Product 5
Java DSL:
from("direct:bulkOrders")
    .split().jsonpath("$.items[*]")
        .to("direct:processOneProduct")
    .end();
XML DSL:
<route id="split-orders">
    <from uri="direct:bulkOrders"/>
    <split>
        <jsonpath>$.items[*]</jsonpath>
        <to uri="direct:processOneProduct"/>
    </split>
</route>
10.2 Aggregator
Aggregator combines multiple related messages into a single message.
Example: Five product-processing responses are collected to create one order summary.

Aggregator flow
Response 1
Response 2
Response 3
Response 4
Response 5
Aggregator
Correlation key: orderId
Combined Order Summary
Java DSL:
from("direct:lineResult")
    .aggregate(header("orderId"), aggregationStrategy)
        .completionSize(5)
        .completionTimeout(3000)
        .to("direct:orderSummary");
The aggregationStrategy is a custom implementation that combines the incoming exchanges. Completion conditions must account for missing or late messages.
10.3 Filter
Filter allows a message to continue only when a condition is satisfied.
from("direct:orders")
    .filter(simple("${body.total} > 0"))
        .to("direct:validOrder")
    .end();
Use cases:
	Ignore invalid messages.
	Process orders above a minimum amount.
	Allow only eligible customers.

10.4 Wire Tap
Wire Tap sends a copy of the message to another route, usually for auditing or monitoring.
Wire Tap flow
Incoming Order
Wire Tap
Main Route
Process order
Audit Route
Store audit record
from("direct:order")
    .wireTap("direct:auditOrder")
    .to("direct:processOrder");

from("direct:auditOrder")
    .bean(auditService, "record");

10.5 Throttler
Throttler limits the number of messages processed during a time period.
from("direct:partnerApi")
    .throttle(20)
    .timePeriodMillis(1000)
    .to("https://partner.example/api");
This example limits the route to 20 messages per second under the configured throttler behavior.

10.6 Idempotent Consumer
An Idempotent Consumer prevents duplicate business processing using a unique message key.
For example, a broker may redeliver a message after a temporary failure. The consumer should not create the same order twice.
from("jms:queue:orders.in")
    .idempotentConsumer(
        header("messageId"),
        jdbcMessageIdRepository
    )
    .bean(orderService, "process");
Use a durable repository, such as a database-backed idempotent repository, when duplicate prevention must survive application restarts.

10.7 Other patterns at a glance
Pattern	Purpose
Recipient List	Sends to a calculated list of destinations
Routing Slip	Routes through a sequence of endpoints
Dynamic Router	Determines the next destination dynamically
Enrich	Adds data from another resource
Load Balancer	Distributes messages across destinations
Resequencer	Reorders messages
Delay	Delays message processing
Bulkhead	Isolates resources to limit failure impact
Pipeline	Chains processing steps
Saga	Coordinates distributed business operations
Chapter 11. Error Handling, Retries and Dead Letter Queue
Error handling is essential in enterprise integration because external services, databases and brokers can fail.
Typical failures include:
	Network timeout.
	Database connection failure.
	Invalid JSON.
	Business validation error.
	Payment service unavailable.
	Message processing exception.
11.1 Error-handling architecture
Retry and Dead Letter Queue flow

Incoming Message
Process Message
Success
Continue processing
Failure
Redelivery attempt
Retry limit reached?
Dead Letter Queue – orders.dlq
11.2 Java DSL – Dead Letter Channel
@Override
public void configure() {

    errorHandler(
        deadLetterChannel("jms:queue:orders.dlq")
            .maximumRedeliveries(3)
            .redeliveryDelay(2000)
            .useExponentialBackOff()
            .backOffMultiplier(2)
    );

    from("jms:queue:orders.in")
        .routeId("orders-consumer")
        .bean(orderService, "processOrder");
}
This defines a maximum of three redelivery attempts and an exponential delay. Verify the exact retry counting and broker redelivery interaction for your configured component.
11.3 Exception-specific handling
onException(IllegalArgumentException.class)
    .maximumRedeliveries(0)
    .handled(true)
    .to("jms:queue:orders.invalid");
This routes invalid messages to a separate queue rather than retrying them.
11.4 doTry, doCatch and doFinally
from("direct:processOrder")
    .doTry()
        .bean(orderService, "process")
    .doCatch(ValidationException.class)
        .to("direct:validationFailure")
    .doFinally()
        .log("Processing attempt finished")
    .end();

Use doTry/doCatch for route-local exception handling. Global onException and error handlers are often better for consistent application-wide policies.
11.5 Retry best practices
	Retry transient errors, not permanent validation errors.
	Use bounded retry attempts.
	Use exponential backoff for repeated failures.
	Consider jitter to avoid synchronized retry bursts.
	Send exhausted messages to a DLQ.
	Store exception details and correlation IDs for diagnosis.
	Provide a controlled DLQ replay process.
	Ensure side-effecting operations are idempotent.
Chapter 12. Complete Order-Processing Architecture
This chapter combines the patterns into one practical architecture using:
	Spring Boot
	Apache Camel
	ActiveMQ Artemis
	PostgreSQL
	Five concurrent consumers
	Idempotency
	Retry and DLQ
12.1 End-to-end architecture
Order processing – enterprise architecture
REST API / Application A
Accept order and publish event
ActiveMQ Artemis
orders.in
Camel Consumer Group
5 concurrent consumers
Idempotency Check
processed_messages
Transactional Order Persistence
PostgreSQL – orders table
Success
orders.processed
Failure
orders.dlq

12.2 Processing sequence
	REST API accepts an order.
	Application publishes a message to Artemis orders.in.
	Camel consumers receive messages concurrently.
	Camel validates the message.
	The application checks whether the message was already processed.
	A new message is persisted to PostgreSQL.
	The processed-message marker is stored in the same database transaction.
	Successful processing is acknowledged according to the JMS transaction/acknowledgement configuration.
	Failed messages are retried.
	Messages that exhaust the retry policy are sent to the DLQ.
12.3 PostgreSQL table design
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
The unique primary key on processed_messages.message_id protects against concurrent duplicate processing.
12.4 Java DSL – consumer route
@Component
public class OrderConsumerRoute extends RouteBuilder {

    @Override
    public void configure() {

        errorHandler(
            deadLetterChannel("jms:queue:orders.dlq")
                .maximumRedeliveries(3)
                .redeliveryDelay(2000)
        );

        from("jms:queue:orders.in?concurrentConsumers=5")
            .routeId("orders-consumer")
            .unmarshal().json(Order.class)
            .process(idempotencyProcessor)
            .choice()
                .when(header("duplicate").isEqualTo(true))
                    .log("Duplicate order skipped: ${header.messageId}")

                .otherwise()
                    .bean(orderService, "saveOrderTransactionally")
                    .to("jms:queue:orders.processed")
            .end();
    }
}
idempotencyProcessor and saveOrderTransactionally are application-specific components that you implement. The message identifier must be preserved from the incoming message and used consistently.

12.5 Transactional service example
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final ProcessedMessageRepository processedRepository;

    public OrderService(
        OrderRepository orderRepository,
        ProcessedMessageRepository processedRepository
    ) {
        this.orderRepository = orderRepository;
        this.processedRepository = processedRepository;
    }

    @Transactional
    public void saveOrderTransactionally(Order order) {
        if (processedRepository.existsById(order.getMessageId())) {
            return;
        }

        orderRepository.save(order);
        processedRepository.save(
            new ProcessedMessage(order.getMessageId())
        );
    }
}
For high-concurrency consumers, use a database uniqueness constraint and handle duplicate-key conflicts safely. A simple existsById() followed by an insert alone is vulnerable to a race between concurrent transactions.
Important transaction distinction
A PostgreSQL transaction does not automatically make the Artemis acknowledgement atomic with the database commit. Consider:
	A transacted JMS session with appropriate transaction configuration.
	An inbox pattern for safely repeatable message consumption.
	An outbox pattern for reliably publishing database-generated events.
	XA only when its added operational complexity is justified.

12.6 Outbox pattern
The Outbox pattern addresses a common failure:
	A database transaction commits an order.
	Publishing its event to a broker fails.
	The database contains the order, but downstream services never receive the event.
Solution: Save the order and an outbox record in the same database transaction. A separate publisher reads unsent outbox records and publishes them to the broker. Mark them as published after successful delivery, using idempotent publishing and consumer logic.
Outbox architecture
Order Service
Single PostgreSQL Transaction
Insert order + insert outbox event
Outbox Publisher
ActiveMQ Artemis
Downstream Applications

Chapter 13. Java DSL vs XML DSL
Camel supports both Java DSL and XML DSL.
Feature	Java DSL	XML DSL
Configuration	Java classes	XML configuration
IDE support	Strong Java tooling	XML tooling
Complex logic	Often easier	Can become verbose
Dependency injection	Spring Boot / CDI	Spring beans and registry
Custom processors	Natural Java integration	Usually reference a Java bean
Refactoring	Java refactoring tools	XML-aware refactoring
Best suited for	Java-centric development	Declarative route configuration

13.1 Java DSL
from("direct:start")
    .routeId("cool")
    .log("Received: ${body}")
    .to("mock:result");

13.2 XML DSL
<routes xmlns="http://camel.apache.org/schema/spring">

    <route id="cool">
        <from uri="direct:start"/>
        <log message="Received: ${body}"/>
        <to uri="mock:result"/>
    </route>

</routes>
For Spring Boot, make sure the appropriate XML DSL support and compatible dependencies are present. The exact artifact names and configuration depend on your Camel 4.x release.

Chapter 14. Testing Camel Routes
Camel provides testing utilities, including MockEndpoint, to test route behavior without calling real external systems.

14.1 Example test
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

        producerTemplate.sendBody(
            "direct:start",
            "Hello Camel"
        );
        result.assertIsSatisfied();
    }
}
This is an illustrative Spring Boot test. Configure the route under test to send to mock:result and include the compatible Camel testing dependencies.

14.2 What should be tested?
Test	Expected result
Valid order	Order processed
Invalid order	Validation error route
Duplicate message	No duplicate business write
Database unavailable	Retry according to policy
Retry limit exceeded	Message reaches DLQ
Artemis restart	Messages handled according to durability and recovery configuration
Slow external API	Timeout and Circuit Breaker behavior
Multiple consumers	No duplicate or inconsistent processing
Chapter 15. Monitoring and Production Best Practices
A production Camel application should be observable, secure and resilient.

15.1 Monitoring architecture
Camel observability architecture
Spring Boot + Apache Camel
Micrometer Metrics
Prometheus
Grafana Dashboards and Alerts
Monitor:
	Route status and inflight exchanges.
	Route processing latency.
	Queue depth and consumer count.
	Artemis broker health.
	Database connection pool usage.
	Retry counts and DLQ depth.
	CPU, heap and garbage collection.
	HTTP errors and downstream service latency.
15.2 Production checklist
	Use meaningful route IDs.
	Configure explicit connection and response timeouts.
	Use bounded thread pools and queues.
	Use durable broker queues when message loss is unacceptable.
	Make consumers idempotent.
	Configure retries and DLQs.
	Avoid logging passwords, tokens and sensitive payloads.
	Use TLS and least-privilege credentials.
	Monitor message backlog and processing latency.
	Test graceful shutdown and recovery.
	Load-test with realistic payload sizes and traffic bursts.
Chapter 16. Quick Reference and Interview Questions

16.1 Pattern selection
Requirement	Recommended pattern
Synchronous route call	Direct
Asynchronous in-memory hand-off	SEDA
File processing	File
Communication across applications	JMS / Artemis / Kafka
Route by message content	Content-Based Router
Send to multiple destinations	Multicast
Divide a message into parts	Splitter
Combine related messages	Aggregator
Avoid duplicate processing	Idempotent Consumer
Multi-service transaction workflow	Saga
Protect an unhealthy dependency	Circuit Breaker
Limit message processing rate	Throttler
Audit a copy of a message	Wire Tap
Retry failed processing	Error Handler
Route exhausted messages	Dead Letter Channel

16.2 Important interview questions
Q1. What is the difference between Direct and SEDA?
Direct is synchronous and uses an in-process route hand-off. SEDA uses an asynchronous in-memory queue.

Q2. Why is SEDA not suitable for durable messaging?
Its queue is held in application memory. A process crash can lose queued exchanges that have not been processed.

Q3. How do applications communicate using Apache Camel?
They can communicate through external components such as JMS/Artemis, Kafka, HTTP, file transfer or other supported transports.

Q4. What is Content-Based Router?
It routes messages based on message content, headers or expressions, commonly using choice().

Q5. What is Multicast?
It sends the same exchange to multiple destinations, sequentially by default or concurrently with parallel processing.

Q6. Why is Multicast not a distributed transaction?
Each recipient can perform an independent side effect. If one fails, the others are not automatically rolled back.

Q7. What is Saga?
Saga coordinates a distributed workflow using forward actions and compensating actions.

Q8. What is Circuit Breaker?
It prevents repeated calls to an unhealthy dependency by moving through Closed, Open and Half-Open states.

Q9. How do you prevent duplicate processing?
Use a stable message ID, durable idempotency storage, database uniqueness constraints and transactional inbox processing.

Q10. What is a Dead Letter Queue?
It stores messages that cannot be successfully processed after the configured error-handling and retry policy.

Q11. What is the Outbox pattern?
It stores business data and an event record in one database transaction, then publishes the event asynchronously.

Q12. How do you monitor Camel applications?
Use route metrics, Micrometer, Prometheus, Grafana, logs and distributed tracing.

16.3 Recommended learning sequence
Four-week Apache Camel learning plan
	Week 1 – Fundamentals
Direct, SEDA, File, Timer, REST, Exchange, headers and properties.
	Week 2 – Enterprise Integration Patterns
Content-Based Router, Multicast, Splitter, Aggregator, Filter and Wire Tap.
	Week 3 – Advanced integration
Artemis, Saga, Circuit Breaker, retries, DLQ, idempotency and transactions.
	Week 4 – Production architecture
Build an end-to-end Spring Boot + Camel + Artemis + PostgreSQL application with monitoring and testing.





 

 
 
 
