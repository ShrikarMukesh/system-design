---
System Design
---

## 🧩 **Phase 1 — Networking & Communication Basics**

> Understand how systems talk to each other

1. **Client-Server Architecture** – Request/response flow, 3-tier and n-tier systems
2. **IP Address** – IPv4, IPv6, private vs public, subnetting
3. **DNS** – How domain names map to IPs (A, CNAME, MX, etc.)
4. **Proxy / Reverse Proxy** – Load distribution, caching, hiding origin servers (Nginx, HAProxy)
5. **Latency** – Network delay, RTT, how caching/CDNs reduce latency
6. **HTTP/HTTPS** – Methods, headers, SSL/TLS, REST principles

📘 _Goal:_ Be able to explain how a browser communicates with your backend securely and efficiently.

---

## ⚙️ **Phase 2 — APIs and Data Transfer**

> Learn how backend services expose and consume data

7. **APIs** – Design principles, authentication, pagination, error handling
8. **REST API** – Statelessness, resources, CRUD over HTTP
9. **GraphQL** – Query language for APIs, differences from REST
10. **Databases** – RDBMS vs NoSQL, ACID, CAP

📘 _Goal:_ Understand when to use REST vs GraphQL, SQL vs NoSQL.

---

## 🧠 **Phase 3 — Data Management & Performance**

> Optimize and scale data operations

11. **SQL vs NoSQL** – Structure, flexibility, transaction models
12. **Vertical Scaling** – Scale-up (CPU, RAM, single node)
13. **Horizontal Scaling** – Scale-out (add more servers)
14. **Load Balancers** – L4 vs L7, round robin, least connections
15. **Database Indexing** – B-trees, hash indexes, covering indexes
16. **Replication** – Master-slave, read replicas, fault tolerance
17. **Sharding** – Partition data horizontally across nodes
18. **Vertical Partitioning** – Split tables by columns (hot vs cold data)
19. **Caching** – Redis, Memcached, write-through vs write-back
20. **Denormalization** – Trade-offs for read-heavy systems

📘 _Goal:_ Explain how to make your database and system faster and more available.

---

## ☁️ **Phase 4 — Distributed System Concepts**

> Core of modern scalable architecture

21. **CAP Theorem** – Consistency, Availability, Partition Tolerance
22. **Blob Storage** – AWS S3, GCP Cloud Storage, file/object storage
23. **CDN (Content Delivery Network)** – Edge caching, reducing latency
24. **WebSockets** – Real-time bidirectional communication
25. **Webhooks** – Event-driven callbacks
26. **Microservices** – Independent deployable components, communication patterns
27. **Message Queues** – Kafka, RabbitMQ, async processing
28. **Rate Limiting** – Prevent abuse, throttling, sliding window
29. **API Gateways** – Central entry point for routing, auth, rate-limiting
30. **Idempotency** – Safe retries without side effects

📘 _Goal:_ Be able to design fault-tolerant, scalable distributed systems (like Uber, Netflix, or Banking).

---

## 🧩 **Phase 1 — Networking & Communication Basics**

### **1. Client-Server Architecture**

**Definition:**
A model where the **client** (like a browser or mobile app) sends requests, and the **server** processes and returns responses.
**Example:** Browser → REST API → Database
**In projects:** You build REST APIs (servers) that clients call.

---

### **2. IP Address**

**Definition:**
A unique numerical label assigned to every device connected to a network (IPv4 or IPv6).
**Example:** `192.168.1.1` or `2001:db8::1`
**In projects:** Used for routing traffic between systems or containers.

---

### **3. DNS (Domain Name System)**

**Definition:**
A system that translates **domain names** (like `google.com`) into **IP addresses** that computers can understand.
**Example:** `google.com` → `142.250.183.78`
**In projects:** Every time you hit an API endpoint like `api.mybank.com`, DNS resolves it to the server IP.

---

### **4. Proxy / Reverse Proxy**

**Definition:**
A **Proxy** forwards client requests to other servers.
A **Reverse Proxy** sits in front of servers to handle requests from clients.
**Example:** Nginx, HAProxy
**In projects:** Used for load balancing, SSL termination, caching.

---

### **5. Latency**

**Definition:**
The **delay** between sending a request and receiving a response.
**Measured in:** milliseconds (ms)
**In projects:** You reduce latency with caching, CDNs, and database indexing.

---

### **6. HTTP / HTTPS**

**Definition:**
Protocols for transferring data over the web.

- **HTTP** – Unsecured
- **HTTPS** – Secured using **TLS/SSL encryption**
  **Example:** `GET /accounts` or `POST /transactions`
  **In projects:** You use Spring Boot controllers that expose HTTP endpoints.

---

## ⚙️ **Phase 2 — APIs and Data Transfer**

### **7. APIs (Application Programming Interfaces)**

**Definition:**
A set of rules that allows software components to communicate.
**Example:** REST API, GraphQL API
**In projects:** You create APIs that other microservices or frontends consume.

---

### **8. REST API**

**Definition:**
An API that uses **HTTP methods** (GET, POST, PUT, DELETE) to access and manipulate resources in a **stateless** way.
**Example:** `GET /customers/123` → returns customer details
**In projects:** You use Spring Boot REST controllers for CRUD operations.

---

### **9. GraphQL**

**Definition:**
A query language for APIs that lets clients **request exactly the data they need**.
**Example:** Instead of multiple REST calls, one GraphQL query fetches everything.
**In projects:** Reduces network calls in large-scale UIs.

---

### **10. Databases**

**Definition:**
Organized collections of data that can be queried.

- **SQL** (MySQL, PostgreSQL) – Structured data
- **NoSQL** (MongoDB, Cassandra) – Flexible schema
  **In projects:** You use both based on data model complexity.

---

## 🧠 **Phase 3 — Data Management & Performance**

### **11. SQL vs NoSQL**

**Definition:**

- **SQL:** Structured, relational, supports transactions (ACID).
- **NoSQL:** Flexible schema, better for unstructured or large-scale data.
  **Example:** Banking system → SQL; IoT/Logs → NoSQL

---

### **12. Vertical Scaling**

**Definition:**
Adding more resources (CPU, RAM) to a single server to improve performance.
**Limitation:** One machine’s physical limits.
**Example:** Upgrading a DB server from 8GB → 64GB RAM.

---

### **13. Horizontal Scaling**

**Definition:**
Adding more servers to handle load.
**Example:** Multiple app servers behind a load balancer.
**In projects:** Kubernetes replicas, Kafka brokers, or microservices.

---

### **14. Load Balancers**

**Definition:**
Distribute network traffic evenly across multiple servers.
**Example:** Nginx, AWS ELB, HAProxy
**Algorithms:** Round Robin, Least Connections
**In projects:** Prevents one instance from being overloaded.

---

### **15. Database Indexing**

**Definition:**
A data structure (like a B-Tree) that improves the speed of data retrieval.
**Trade-off:** Faster reads, slower writes.
**In projects:** You create indexes on frequently queried columns (e.g., `account_number`).

---

### **16. Replication**

**Definition:**
Copying data from one database server (primary) to others (replicas).
**Example:** MySQL master-slave setup.
**Purpose:** High availability, read scalability, disaster recovery.

---

### **17. Sharding**

**Definition:**
Splitting large databases into smaller chunks (shards) distributed across servers.
**Example:** Users A–M on shard1, N–Z on shard2.
**In projects:** Useful for scaling massive user data.

---

### **18. Vertical Partitioning**

**Definition:**
Splitting a table by **columns** into smaller, focused tables.
**Example:** Moving rarely used “audit” columns to a separate table.
**In projects:** Reduces I/O and improves performance.

---

### **19. Caching**

**Definition:**
Storing frequently accessed data in memory for faster retrieval.
**Example:** Redis, Memcached
**In projects:** You cache responses or queries to reduce DB load.

---

### **20. Denormalization**

**Definition:**
Adding redundant data to improve read performance (opposite of normalization).
**Trade-off:** Data inconsistency risk.
**In projects:** Common in analytics and read-heavy systems.

---

## ☁️ **Phase 4 — Distributed Systems Concepts**

### **21. CAP Theorem**

**Definition:**
In distributed systems, you can only have **two out of three**:

- **C**onsistency
- **A**vailability
- **P**artition tolerance
  **Example:**
- MongoDB → AP
- Cassandra → AP
- Zookeeper → CP

---

### **22. Blob Storage**

**Definition:**
Stores large binary data (images, videos, files) as **objects** instead of rows.
**Example:** AWS S3, Azure Blob Storage
**In projects:** Used for file uploads and backups.

---

### **23. CDN (Content Delivery Network)**

**Definition:**
A geographically distributed network that caches content closer to users.
**Example:** Cloudflare, Akamai
**In projects:** Reduces latency for static files like images or JS.

---

### **24. WebSockets**

**Definition:**
A protocol for **real-time**, **bi-directional** communication between client and server.
**Example:** Chat apps, stock tickers
**In projects:** Spring WebSocket or Socket.IO.

---

### **25. Webhooks**

**Definition:**
A server-to-server callback that sends real-time updates.
**Example:** Payment success notification from Razorpay/Stripe.
**In projects:** Used for event-driven integrations.

---

### **26. Microservices**

**Definition:**
An architecture style that structures an app as a **collection of independent services**.
**Example:** Auth Service, Payment Service, Notification Service
**In projects:** Each service runs independently with its own DB and scaling policy.

---

### **27. Message Queues**

**Definition:**
Middleware for asynchronous communication between services.
**Example:** Kafka, RabbitMQ
**In projects:** Used for event-driven or non-blocking architectures.

---

### **28. Rate Limiting**

**Definition:**
Controlling how many requests a client can make in a given time.
**Example:** 100 API calls per minute.
**In projects:** Protects APIs from abuse.

---

### **29. API Gateways**

**Definition:**
A single entry point for all APIs that handles **routing**, **authentication**, and **rate limiting**.
**Example:** Kong, Nginx, Spring Cloud Gateway
**In projects:** Central management for all microservices.

---

### **30. Idempotency**

**Definition:**
An operation that can be repeated multiple times **without changing the result**.
**Example:** Re-sending a payment confirmation doesn’t double-charge.
**In projects:** Implemented with unique request IDs and safe APIs.

---
