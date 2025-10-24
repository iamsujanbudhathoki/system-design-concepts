# High-Level Summary

This tutorial is a complete crash course on **system design**, breaking down the journey of a user's request from the individual computer components to a large-scale, distributed production system. It covers the **core pillars of system design** (scalability, reliability, maintainability), essential **networking concepts**, **API design**, and critical strategies like **caching**, **load balancing**, and **database management**.

---

## Detailed Breakdown of Core Concepts

### 1. The Foundation: How a Single Computer Works
The tutorial starts by explaining that large systems are built from individual computers, so understanding one is crucial.

**Bits & Bytes:** The basic units of data (0s and 1s).

**Storage Hierarchy (Fastest to Slowest):**
- **CPU Cache (L1, L2, L3):** Extremely fast, small memory for frequently used data.
- **RAM (Memory):** Fast, volatile memory for active programs and data. Lost on restart.
- **Disk (HDD/SSD):** Slow, non-volatile storage for the OS, apps, and files. Persists after restart.

**CPU:** The brain that executes instructions (after code is compiled to machine code).  
**Motherboard:** The backbone that connects all components.

---

### 2. Production System Architecture
This section describes what a real-world application needs beyond just code.

- **CI/CD Pipeline** (e.g., Jenkins, GitHub Actions): Automates testing and deployment.  
- **Load Balancers/Reverse Proxies** (e.g., Nginx): Distribute user traffic across multiple servers.  
- **External Storage:** Databases and file stores are separate from application servers.  
- **Microservices:** The application is split into many independent services.  
- **Logging & Monitoring:** Tracks system health and errors (e.g., PM2, Sentry).  
- **Alerting:** Sends notifications (e.g., to Slack) when issues are detected.  
- **Debugging & Hotfixes:** Identify, replicate, fix, and deploy temporary solutions for production issues.

---

### 3. Pillars of System Design
The core principles that guide good system design.

- **Scalability:** The system can grow to handle increased load.  
- **Maintainability:** The system is easy for developers to understand and modify.  
- **Efficiency:** The system makes optimal use of resources.  
- **Resilience:** The system is designed to handle failures gracefully.

**Key Elements:**
- **Moving Data:** Efficient and secure data transfer.  
- **Storing Data:** Secure and readily available data storage.  
- **Transforming Data:** Converting raw data into useful information.

---

### 4. The CAP Theorem
A fundamental trade-off in distributed systems. You can only guarantee **two of the following three** properties at the same time:

- **Consistency (C):** All nodes see the same data at the same time.  
- **Availability (A):** Every request receives a response (success or failure).  
- **Partition Tolerance (P):** The system continues to operate despite network failures.

**Example:**  
A banking system prioritizes **Consistency** and **Partition Tolerance**, potentially sacrificing some **Availability** during a network split.

---

### 5. Key Metrics
How we measure a system's performance and reliability.

- **Availability:** Measured as uptime percentage (e.g., “five 9s” or 99.999% availability).  
- **SLA (Service Level Agreement):** A formal contract with users about service levels.  
- **SLO (Service Level Objective):** Internal goals for service performance.

**Throughput:**
- **RPS (Requests Per Second):** Server throughput.  
- **QPS (Queries Per Second):** Database throughput.

**Latency:** The time taken to process a single request.

---

### 6. Networking Basics
How computers talk to each other.

- **IP Address:** A unique identifier for a device on a network (IPv4, IPv6).  
- **TCP:** Reliable, connection-oriented protocol (ensures delivery and order) — uses a *three-way handshake*.  
- **UDP:** Faster, connectionless protocol (no delivery/order guarantees). Good for video calls.  
- **DNS (Domain Name System):** Translates domain names (google.com) to IP addresses.  
- **Ports:** Identify specific services on a device (e.g., port 80 for HTTP).

---

### 7. Application Layer Protocols
Protocols that applications use to communicate.

- **HTTP/HTTPS:** Foundation of the web. Uses methods (GET, POST, PUT, DELETE) and status codes (200, 404, 500).  
- **WebSockets:** Enables persistent, two-way communication for real-time apps (chats, live feeds).  
- **gRPC:** High-performance RPC framework using HTTP/2 and Protocol Buffers.  
- **Others:** SMTP/IMAP (email), FTP (file transfer), SSH (secure remote access), MQTT (IoT).

---

### 8. API Design
How we define the interface for our services.

- **REST:** Uses standard HTTP methods, stateless, typically JSON. Simple but can over-fetch data.  
- **GraphQL:** Clients request exactly the data they need in a single query (no over/under-fetching).

**Best Practices:**
- Use clear, logical endpoints (e.g., `GET /api/products`).  
- **Idempotency:** Making the same request multiple times has the same effect (GET, PUT, DELETE).  
- **Versioning:** (e.g., `/v1/products`, `/v2/products`) to maintain backward compatibility.  
- **Rate Limiting:** Protect the API from abuse.  
- **CORS Settings:** Control which domains can access the API.

---

### 9. Caching & CDNs
Strategies to reduce latency and server load.

**Caching:** Storing copies of data in a fast-access layer.
- **Browser Cache:** Stores assets (HTML, CSS, JS) on the user's device.  
- **Server Cache (e.g., Redis):** Stores frequently accessed data in memory.  
- **Database Cache:** Caches results of frequent queries.  

**Eviction Policies:** Rules for removing data when the cache is full (e.g., **LRU** - Least Recently Used).  

**CDN (Content Delivery Network):**  
A geographically distributed network of servers that cache static content (images, videos) closer to users, reducing latency.

---

### 10. Proxy Servers & Load Balancers
Intermediaries that manage and direct traffic.

- **Forward Proxy:** Sits in front of clients. Hides client identities, controls access, caches content.  
- **Reverse Proxy:** Sits in front of servers. Hides server identities, provides security, handles load balancing.  
- **Load Balancer:** A type of reverse proxy that distributes traffic across multiple servers.

**Algorithms:**
- **Round Robin:** Sends requests to each server in turn.  
- **Least Connections:** Sends traffic to the server with the fewest connections.  
- **IP Hash:** Ensures a user connects to the same server each time.

**Additional Concepts:**
- **Health Checks:** Monitor servers to avoid failed ones.  
- **Redundancy:** Use multiple load balancers to avoid single points of failure.

---

### 11. Databases
The systems for storing and retrieving data.

#### Relational (SQL)
- **Examples:** PostgreSQL, MySQL.  
- **Structure:** Tables with rows and columns.  
- **ACID Properties:** Atomicity, Consistency, Isolation, Durability — ensures data integrity.

#### Non-Relational (NoSQL)
- **Examples:** MongoDB (document), Redis (key-value), Cassandra (wide-column).  
- **Structure:** Flexible, schema-less (documents, key-value pairs, graphs).  
- **Benefits:** High scalability, good for unstructured data.

**Scaling Databases:**
- **Vertical Scaling (Scale Up):** Add more CPU/RAM to a single server (limited).  
- **Horizontal Scaling (Scale Out):** Add more servers.  
- **Sharding:** Split data horizontally across servers.  
- **Replication:** Keep copies of data for redundancy and performance.

**Performance Techniques:**
- Use caching (e.g., Redis).  
- Index frequently queried columns.  
- Optimize queries to minimize complex operations.

---

This structured breakdown provides a **clear roadmap** of the knowledge required to tackle **system design interviews** and understand **modern software architecture**.
