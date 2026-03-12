# System Design: From Beginner to Advanced
### Learn by Understanding, Not Memorizing

> **The Feynman Principle:** *"If you can't explain it simply, you don't understand it well enough."*
>
> This guide follows Richard Feynman's learning technique:
> 1. **Learn** the concept
> 2. **Explain** it like you're teaching a 12-year-old
> 3. **Find** the gaps in your understanding
> 4. **Simplify** until it clicks

---

## Table of Contents

### Beginner
1. [What is System Design?](#1-what-is-system-design)
2. [The Client-Server Model](#2-the-client-server-model)
3. [How the Internet Works](#3-how-the-internet-works)
4. [APIs — The Language of the Web](#4-apis--the-language-of-the-web)
5. [Databases — Where Data Lives](#5-databases--where-data-lives)
6. [Caching — The Speed Trick](#6-caching--the-speed-trick)

### Intermediate
7. [Scalability — Handling Growth](#7-scalability--handling-growth)
8. [Load Balancing — Sharing the Work](#8-load-balancing--sharing-the-work)
9. [Database Scaling — When One DB Isn't Enough](#9-database-scaling--when-one-db-isnt-enough)
10. [Message Queues — Async Communication](#10-message-queues--async-communication)
11. [Microservices vs Monolith](#11-microservices-vs-monolith)
12. [CDN — Bringing Data Closer to Users](#12-cdn--bringing-data-closer-to-users)

### Advanced
13. [CAP Theorem — The Impossible Triangle](#13-cap-theorem--the-impossible-triangle)
14. [Consistency Patterns](#14-consistency-patterns)
15. [Distributed Systems — Thinking at Scale](#15-distributed-systems--thinking-at-scale)
16. [Rate Limiting — Protecting Your System](#16-rate-limiting--protecting-your-system)
17. [Service Discovery — How Services Find Each Other](#17-service-discovery--how-services-find-each-other)
18. [Event-Driven Architecture](#18-event-driven-architecture)
19. [System Design Interview Framework](#19-system-design-interview-framework)
20. [Designing Real Systems — Case Studies](#20-designing-real-systems--case-studies)

---

# BEGINNER

---

## 1. What is System Design?

### The Feynman Explanation

Imagine you're building a lemonade stand. On day one, it's just you — one cup, one customer at a time. Easy.

Now imagine 10,000 people show up. Suddenly you need:
- Multiple workers (servers)
- A way to take orders without chaos (load balancer)
- Pre-squeezed lemon juice stored in a fridge (cache)
- A system to track who paid (database)

**System design is the art of planning how your software handles 10,000 (or 10 million) people at once.**

### The Analogy

> Building a system = Building a city.
>
> A city needs roads (networks), buildings (servers), warehouses (databases), traffic signals (load balancers), and a postal service (message queues).
> You design it once so it can handle millions of people without falling apart.

### Key Mental Model

```
Users → Your System → Data
         ↑
   (This "system" is what we design)
```

---

## 2. The Client-Server Model

### The Feynman Explanation

Think of a **restaurant**:
- You (the **client**) sit at a table and place an order
- The waiter takes your order to the **kitchen** (the **server**)
- The kitchen prepares the food and sends it back

The client **asks** for things. The server **responds** with things. That's it.

### Visual Diagram

```
  YOUR PHONE/BROWSER           THE INTERNET             SERVER
  ┌────────────────┐          ┌──────────┐         ┌──────────────┐
  │                │  Request │          │ Request │              │
  │   CLIENT       │─────────▶│  Router  │────────▶│   SERVER     │
  │                │          │          │         │              │
  │  (You asking)  │◀─────────│          │◀────────│  (Gives you  │
  │                │ Response │          │ Response│   the data)  │
  └────────────────┘          └──────────┘         └──────────────┘
```

### What Actually Happens When You Type google.com

```
Step 1: You type "google.com"
         ↓
Step 2: Your browser asks DNS: "What's the IP for google.com?"
         ↓
Step 3: DNS replies: "It's 142.250.80.46"
         ↓
Step 4: Browser connects to 142.250.80.46
         ↓
Step 5: Google's server sends back the webpage
         ↓
Step 6: Your browser renders it. Done!
```

### Key Terms
| Term | Simple Meaning | Analogy |
|------|---------------|---------|
| Client | The one who asks | You placing an order |
| Server | The one who responds | The kitchen |
| Request | What you ask for | Your food order |
| Response | What you get back | Your food arriving |
| IP Address | A unique address for a server | A postal address |
| DNS | Phone book for the internet | Turning "Google" into an address |

---

## 3. How the Internet Works

### The Feynman Explanation

Imagine sending a **letter** to a friend across the country. You don't hand it directly — you give it to a postal service. They route it through multiple post offices until it reaches your friend.

The internet works **exactly the same way** — your message is broken into tiny pieces called **packets**, sent through multiple routers, and reassembled at the destination.

### The Packet Journey

```
Your Message: "Hello, Google!"

Broken into Packets:
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Packet 1 │  │ Packet 2 │  │ Packet 3 │
│ "Hel"    │  │ "lo, "   │  │ "Google!"│
└──────────┘  └──────────┘  └──────────┘

Each packet travels its own route:
Packet 1: You → Router A → Router C → Google
Packet 2: You → Router B → Router D → Google
Packet 3: You → Router A → Router D → Google

Google reassembles: "Hello, Google!"
```

### HTTP vs HTTPS

```
HTTP  (No lock) = Sending a postcard — anyone can read it
                  ┌─────────────┐
                  │ "My password│  ← visible to anyone
                  │ is 1234"    │
                  └─────────────┘

HTTPS (With lock) = Sending a sealed envelope in a safe
                  ┌─────────────┐
                  │ *encrypted* │  ← looks like gibberish to attackers
                  │ "x#$k!9@2"  │
                  └─────────────┘
```

> **Rule of thumb:** If you see a lock icon in your browser, you're using HTTPS. Always use HTTPS for sensitive data.

### DNS — The Internet's Phone Book

```
HUMAN READABLE          DNS LOOKUP          MACHINE READABLE
  "google.com"    ─────────────────────▶    "142.250.80.46"
  "twitter.com"   ─────────────────────▶    "104.244.42.65"
  "github.com"    ─────────────────────▶    "140.82.121.3"

Without DNS, you'd need to memorize numbers for every website you visit!
```

---

## 4. APIs — The Language of the Web

### The Feynman Explanation

An **API** (Application Programming Interface) is like a **restaurant menu**.

The menu tells you:
- What you can order (available endpoints)
- How to order it (request format)
- What you'll get back (response format)

You don't need to know how the kitchen works. You just follow the menu.

### REST API — The Most Common Type

```
REST uses HTTP methods like verbs:

GET    = "Give me something"   → GET /users/123     (get user with id 123)
POST   = "Create something"    → POST /users         (create a new user)
PUT    = "Update something"    → PUT /users/123      (update user 123)
DELETE = "Remove something"    → DELETE /users/123   (delete user 123)
```

### A Real API Request & Response

```
REQUEST (You asking):
───────────────────────────────────────
GET https://api.weather.com/v1/current?city=London
Headers:
  Authorization: Bearer your-api-key
  Content-Type: application/json

RESPONSE (Server answering):
───────────────────────────────────────
Status: 200 OK
Body:
{
  "city": "London",
  "temperature": 15,
  "unit": "celsius",
  "condition": "Cloudy",
  "humidity": 72
}
```

### REST vs GraphQL

```
REST — Like ordering from a fixed menu:
  GET /user/123
  Returns EVERYTHING about the user whether you want it or not:
  { id, name, email, age, address, bio, preferences, history... }

GraphQL — Like customizing your order:
  Query: { user(id: 123) { name email } }
  Returns ONLY what you asked for:
  { name: "Alice", email: "alice@example.com" }
```

> **When to use what:**
> - REST: Simple CRUD operations, public APIs, industry standard
> - GraphQL: Mobile apps (save bandwidth), complex data relationships, multiple clients needing different data shapes

---

## 5. Databases — Where Data Lives

### The Feynman Explanation

A database is like a **filing cabinet system**. You can put information in, take it out, update it, and search through it — quickly and reliably.

The big question in system design: **which filing cabinet system do you use?**

### SQL vs NoSQL — The Core Split

```
SQL (Relational) — Like a spreadsheet:

  USERS TABLE                    ORDERS TABLE
  ┌────┬───────┬──────────────┐  ┌────────┬─────────┬────────┐
  │ id │ name  │ email        │  │ ord_id │ user_id │ total  │
  ├────┼───────┼──────────────┤  ├────────┼─────────┼────────┤
  │ 1  │ Alice │ alice@em.com │  │ 101    │ 1       │ $25.00 │
  │ 2  │ Bob   │ bob@em.com   │  │ 102    │ 2       │ $10.00 │
  └────┴───────┴──────────────┘  └────────┴─────────┴────────┘

  Rows relate to each other. Clean, structured, no duplicates.

─────────────────────────────────────────────────────────────

NoSQL (Non-Relational) — Like a drawer of sticky notes:

  Document 1:                    Document 2:
  ┌──────────────────────────┐   ┌──────────────────────────┐
  │ {                        │   │ {                        │
  │   id: 1,                 │   │   id: 2,                 │
  │   name: "Alice",         │   │   name: "Bob",           │
  │   email: "alice@em.com", │   │   orders: [              │
  │   orders: [              │   │     {id: 102, total: 10} │
  │     {id: 101, total: 25} │   │   ]                      │
  │   ]                      │   │ }                        │
  │ }                        │   └──────────────────────────┘
  └──────────────────────────┘

  Everything about a user is in one document. Flexible, fast reads.
```

### When to Use Which

| Situation | Use SQL | Use NoSQL |
|-----------|---------|-----------|
| Data has clear relationships | ✅ | |
| You need complex queries/joins | ✅ | |
| Data consistency is critical (banking) | ✅ | |
| Structure changes frequently | | ✅ |
| Massive scale, millions of writes/sec | | ✅ |
| Unstructured or semi-structured data | | ✅ |
| Simple key-value lookups | | ✅ |

### Popular Databases & Their Use Cases

```
PostgreSQL / MySQL ──── Relational SQL. For most web apps. Banks. E-commerce.
MongoDB ─────────────── Document NoSQL. Flexible schemas. Startups. Content.
Redis ───────────────── Key-Value. Ultra-fast. Used as a cache. Sessions.
Cassandra ───────────── Wide-column. Massive writes. IoT. Time-series.
Elasticsearch ───────── Search engine. Full-text search. Log analysis.
Neo4j ───────────────── Graph DB. Social networks. Fraud detection.
```

---

## 6. Caching — The Speed Trick

### The Feynman Explanation

Imagine you're a teacher. Every time a student asks "What's the capital of France?", you go to the library, find the book, look it up, and come back.

OR... you could just **remember** the answer after the first lookup. That's a cache.

**Caching = remembering answers so you don't have to look them up again.**

### Without vs With Cache

```
WITHOUT CACHE (Slow):
─────────────────────
User ──▶ App Server ──▶ Database ──▶ App Server ──▶ User
         (100ms)       (200ms)        (100ms)
         Total: ~400ms every single time

WITH CACHE (Fast):
──────────────────
First request:
User ──▶ App Server ──▶ Cache MISS ──▶ Database ──▶ Cache STORE ──▶ User
                         (empty)        (200ms)        (fast)

Subsequent requests:
User ──▶ App Server ──▶ Cache HIT ──▶ User
                         (1ms!)
         Total: ~5ms — 80x faster!
```

### Where to Cache

```
                      ┌─────────────────────────────────────────────┐
                      │              CACHING LAYERS                  │
                      │                                              │
  Browser Cache ─────▶│  Your browser saves CSS, images locally      │ ← Fastest
                      │                                              │
  CDN Cache ──────────▶│  Files stored near your users geographically │
                      │                                              │
  App Cache ──────────▶│  Redis/Memcached: your app stores results    │
                      │                                              │
  DB Cache ───────────▶│  Query results cached inside the database    │ ← Slowest of caches
                      └─────────────────────────────────────────────┘
```

### Cache Eviction Policies (When to Forget)

```
LRU (Least Recently Used) — Forget what hasn't been used in the longest time
  → Like cleaning your desk: throw away papers you haven't touched in months

LFU (Least Frequently Used) — Forget what's used the least
  → Like your phone: auto-delete apps you've only opened once

TTL (Time To Live) — Forget after a fixed time
  → Like a hotel key card that expires after checkout date
```

> **Cache Invalidation** is one of the hardest problems in CS. When does the cached answer become wrong? Strategies:
> - TTL: expire after N seconds
> - Write-through: update cache whenever you update DB
> - Cache-aside: app checks cache, falls back to DB, then stores in cache

---

# INTERMEDIATE

---

## 7. Scalability — Handling Growth

### The Feynman Explanation

You opened a juice shop. 5 customers — no problem. 500 customers — chaos. What do you do?

**Option A:** Buy a bigger, faster juicer (make your one machine more powerful)
**Option B:** Buy more juicers and hire more people (add more machines)

In system design, these are called **vertical** and **horizontal** scaling.

### Vertical vs Horizontal Scaling

```
VERTICAL SCALING (Scale Up)
────────────────────────────
Before:              After:
┌──────────┐        ┌──────────────────┐
│  Server  │   ──▶  │  BIGGER Server   │
│  2 CPUs  │        │  32 CPUs         │
│  8 GB RAM│        │  256 GB RAM      │
└──────────┘        └──────────────────┘

Pros: Simple. No code changes needed.
Cons: Expensive. Has limits. Single point of failure.

─────────────────────────────────────────────────

HORIZONTAL SCALING (Scale Out)
────────────────────────────────
Before:              After:
                    ┌──────────┐
                    │ Server 1 │
                    └──────────┘
┌──────────┐        ┌──────────┐
│  Server  │   ──▶  │ Server 2 │
└──────────┘        └──────────┘
                    ┌──────────┐
                    │ Server 3 │
                    └──────────┘

Pros: No hard limit. Resilient (one fails, others take over).
Cons: More complex. Need a load balancer.
```

### The Scaling Journey of a Startup

```
Stage 1 — One Server Does Everything
─────────────────────────────────────
[User] ──▶ [Single Server: Web + App + DB]
Users: < 1,000 → Works fine

Stage 2 — Separate the Database
─────────────────────────────────
[User] ──▶ [Web/App Server] ──▶ [DB Server]
Users: ~10,000 → DB gets its own machine

Stage 3 — Add a Cache
──────────────────────
[User] ──▶ [Web/App Server] ──▶ [Cache] ──▶ [DB Server]
Users: ~100,000 → Reduce DB load with Redis

Stage 4 — Add Load Balancer + Multiple App Servers
───────────────────────────────────────────────────
            ┌──▶ [App Server 1] ──▶ [Cache]
[User] ──▶ [LB]──▶ [App Server 2] ──▶       ──▶ [DB Master]
            └──▶ [App Server 3] ──▶ [Cache]
Users: ~1,000,000 → Scale horizontally

Stage 5 — Database Replication + CDN
──────────────────────────────────────
[CDN] ──▶ [User] ──▶ [LB] ──▶ [App Servers]
                                    ↓
                           [DB Master] ──▶ [DB Replica 1]
                                      ──▶ [DB Replica 2]
Users: 10,000,000+ → Read from replicas, write to master
```

---

## 8. Load Balancing — Sharing the Work

### The Feynman Explanation

Imagine a supermarket with 10 cashier lanes. A **load balancer** is the person at the entrance who directs you to a lane so no single cashier has a 50-person queue while others are idle.

### Load Balancer in Action

```
                        ┌─────────────────────────┐
                        │                         │
                        │      LOAD BALANCER      │
  Incoming              │  "Which server is least │
  Requests  ──────────▶ │    busy right now?"     │
                        │                         │
                        └────────┬────────────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
              ┌──────────┐ ┌──────────┐ ┌──────────┐
              │ Server 1 │ │ Server 2 │ │ Server 3 │
              │ 🟢 low   │ │ 🟡 med   │ │ 🔴 high  │
              │ load     │ │ load     │ │ load     │
              └──────────┘ └──────────┘ └──────────┘

Next request goes to Server 1 (least busy)!
```

### Load Balancing Algorithms

```
Round Robin — Take turns:
  Request 1 ──▶ Server 1
  Request 2 ──▶ Server 2
  Request 3 ──▶ Server 3
  Request 4 ──▶ Server 1  (back to the start)

  Like dealing cards — everyone gets one in turn.

Least Connections — Send to whoever is least busy:
  Server 1: 100 connections
  Server 2: 20 connections   ◀── next request goes here
  Server 3: 80 connections

IP Hash — Same user always goes to same server:
  User 192.168.1.1 ──▶ always Server 2
  User 10.0.0.5    ──▶ always Server 1

  Like being assigned to a specific bank teller by your account number.
  Useful for maintaining session state without a shared store.

Weighted Round Robin — Powerful servers get more requests:
  Server 1 (32 CPUs): gets 60% of requests
  Server 2 (16 CPUs): gets 30% of requests
  Server 3 (8 CPUs):  gets 10% of requests
```

### Layer 4 vs Layer 7 Load Balancing

```
Layer 4 (Transport) — Routes based on IP and TCP port
──────────────────────────────────────────────────────
It doesn't care what's in the message. It only looks at the envelope.
Fast but dumb.

  [Request to port 443] ──▶ routes to a server ✓

Layer 7 (Application) — Routes based on content of request
──────────────────────────────────────────────────────────
It opens the envelope and reads the letter. Slower but smart.

  GET /images/* ──▶ routes to Image Server
  GET /api/*    ──▶ routes to API Server
  GET /video/*  ──▶ routes to Video Server
```

---

## 9. Database Scaling — When One DB Isn't Enough

### The Feynman Explanation

Your database is like a single librarian. At first, they handle all requests. But when 10,000 people need books simultaneously, one librarian can't cope.

Solutions:
1. **Replication** — Hire more librarians with identical copies of the library (for reading)
2. **Sharding** — Split the library into sections (each librarian owns certain shelves)

### Replication — Copies for Read Speed

```
                    ┌──────────────────┐
  Writes ─────────▶ │   PRIMARY DB     │
                    │  (Master)        │
                    │  Source of Truth │
                    └────────┬─────────┘
                             │ Replicates continuously
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ Replica 1│  │ Replica 2│  │ Replica 3│
        │(Read)    │  │(Read)    │  │(Read)    │
        └──────────┘  └──────────┘  └──────────┘
              ▲              ▲              ▲
              └──────────────┴──────────────┘
                          Reads

Rule: Write to Master, Read from Replicas
Benefit: Can handle 3x the read traffic
Risk: Slight delay (replication lag) between master and replicas
```

### Sharding — Splitting Data Across Databases

```
WITHOUT SHARDING:
One DB has all 100M users:
┌─────────────────────────┐
│ Users 1 to 100,000,000  │ ← Huge, slow, single point of failure
└─────────────────────────┘

WITH SHARDING (by User ID):
Split into 4 shards:
┌──────────────────┐  ┌──────────────────┐
│  Shard 1         │  │  Shard 2         │
│  Users 0-25M     │  │  Users 25M-50M   │
└──────────────────┘  └──────────────────┘
┌──────────────────┐  ┌──────────────────┐
│  Shard 3         │  │  Shard 4         │
│  Users 50M-75M   │  │  Users 75M-100M  │
└──────────────────┘  └──────────────────┘

User #60,000,000 → goes to Shard 3
Each shard is smaller, faster, independent
```

### Sharding Strategies

```
Range-based:  UserID 0-999999 → Shard 1,  1000000-1999999 → Shard 2
              Pro: Simple. Con: Hot spots (new users all go to Shard 2)

Hash-based:   shard = hash(userID) % num_shards
              Pro: Even distribution. Con: Hard to add new shards

Geo-based:    US users → US Shard, EU users → EU Shard
              Pro: Low latency, compliance. Con: Uneven load

Directory-based: A lookup service maps each key to a shard
              Pro: Most flexible. Con: Lookup service is a bottleneck
```

---

## 10. Message Queues — Async Communication

### The Feynman Explanation

Think of sending an **email** vs making a **phone call**.

- Phone call = Synchronous. You call, they must pick up NOW, you talk in real time.
- Email = Asynchronous. You send it, they read it when they're ready. You don't have to wait.

A **message queue** is like a massive email inbox between services. Services drop messages in and pick them up when ready.

### Sync vs Async

```
SYNCHRONOUS (Phone Call):
─────────────────────────
User ──▶ Order Service ──▶ Payment Service ──▶ Email Service ──▶ User
         (waits...)        (waits...)          (done!)
Total time: 3 seconds. User is blocked.

ASYNCHRONOUS (Message Queue):
──────────────────────────────
User ──▶ Order Service ──▶ "Order #123 confirmed" → User
                  │
                  └──▶ Queue: [payment_task, email_task, inventory_task]
                               ↓                ↓               ↓
                         Payment Svc       Email Svc      Inventory Svc
                         (processes        (processes      (processes
                          whenever)         whenever)       whenever)

User gets instant response. Heavy work happens in background.
```

### Message Queue Architecture

```
                    ┌─────────────────────────────────────┐
                    │         MESSAGE BROKER              │
                    │                                     │
  Producer          │  ┌────────────────────────────┐    │   Consumer
  ┌────────┐ Push   │  │ Queue: order.payments       │    │   ┌─────────────┐
  │ Order  │───────▶│  │ [msg1, msg2, msg3, ...]     │────│──▶│ Payment Svc │
  │ Service│        │  └────────────────────────────┘    │   └─────────────┘
  └────────┘        │                                     │
                    │  ┌────────────────────────────┐    │   ┌─────────────┐
                    │  │ Queue: order.notifications  │────│──▶│ Email Svc   │
                    │  │ [msg1, msg2, msg3, ...]     │    │   └─────────────┘
                    │  └────────────────────────────┘    │
                    └─────────────────────────────────────┘

Popular Tools: RabbitMQ, Apache Kafka, AWS SQS, Google Pub/Sub
```

### When to Use Message Queues

| Use Case | Why Queue Helps |
|----------|-----------------|
| Sending emails after signup | Don't make user wait for email to send |
| Processing payments | Retry on failure without losing the request |
| Video encoding | Heavy processing can happen in background |
| Microservice communication | Services don't need to know about each other |
| Traffic spikes | Queue absorbs bursts, workers process steadily |

---

## 11. Microservices vs Monolith

### The Feynman Explanation

**Monolith** = A Swiss Army knife. One tool, does everything. Easy to carry. But if the knife blade breaks, you lose everything.

**Microservices** = A full toolbox. Each tool is separate and specialized. More to manage, but one broken tool doesn't break the others.

### Visual Comparison

```
MONOLITH:
──────────
┌──────────────────────────────────────────┐
│              ONE BIG APP                 │
│                                          │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  User    │  │  Order   │  │Payment │ │
│  │  Module  │  │  Module  │  │Module  │ │
│  └──────────┘  └──────────┘  └────────┘ │
│       ↕              ↕           ↕       │
│  ┌───────────────────────────────────┐  │
│  │           Shared Database         │  │
│  └───────────────────────────────────┘  │
└──────────────────────────────────────────┘

One codebase. One deployment. One database.
Deploy everything together. Simple to develop locally.
Problem: Scale everything together. One bug can crash it all.

─────────────────────────────────────────────────────────

MICROSERVICES:
──────────────
┌────────────┐    ┌────────────┐    ┌────────────┐
│  User      │    │  Order     │    │  Payment   │
│  Service   │    │  Service   │    │  Service   │
│  ┌──────┐  │    │  ┌──────┐  │    │  ┌──────┐  │
│  │ DB   │  │    │  │ DB   │  │    │  │ DB   │  │
│  └──────┘  │    │  └──────┘  │    │  └──────┘  │
└─────┬──────┘    └─────┬──────┘    └─────┬──────┘
      │                 │                 │
      └─────────────────┼─────────────────┘
                        │
                   ┌────▼────┐
                   │   API   │
                   │ Gateway │
                   └────┬────┘
                        │
                     [Users]

Each service: separate deployment, separate database, separate team.
Scale only what needs scaling. One failure is isolated.
Problem: Network calls between services. Complex to manage.
```

### Decision Guide

```
Start with Monolith when:
  ✓ New project / startup
  ✓ Small team (< 10 engineers)
  ✓ Domain is not well understood yet
  ✓ Speed of development > everything else

Move to Microservices when:
  ✓ Team is large (50+ engineers)
  ✓ Different parts need different scaling
  ✓ Different teams own different features
  ✓ You need independent deployment cycles
  ✗ Don't do it just because it's "trendy"
```

---

## 12. CDN — Bringing Data Closer to Users

### The Feynman Explanation

Imagine a pizza chain. Their headquarters is in New York, but they have a customer in London. Shipping pizza from New York every time would be slow and expensive.

So they open a branch in London — the pizza is made locally but follows the same recipe.

A **CDN (Content Delivery Network)** does this for websites: it caches your content in servers around the world so users get it from the nearest location.

### CDN in Action

```
WITHOUT CDN:
─────────────
User in Tokyo ──────────────────────▶ Server in New York
                  (300ms round trip!)

WITH CDN:
──────────
User in Tokyo ──▶ CDN Node in Tokyo ──▶ instant!
                  (5ms round trip)

                  CDN Node already has cached copy from:
                  CDN Node in Tokyo ←── Original Server in New York
                  (one-time sync)

Global CDN Network:
     ●───────────────●───────────────●
     │  Seattle      │  New York     │  London
     │               │               │
     ●───────────────●───────────────●
     │  São Paulo    │  Frankfurt    │  Singapore
     │               │               │
     ●───────────────●───────────────●
       Cape Town       Mumbai         Tokyo

Users always connect to the nearest dot (●)
```

### What to Cache on a CDN

```
GOOD for CDN (static, rarely changes):
  ✓ Images (product photos, icons)
  ✓ Videos
  ✓ CSS and JavaScript files
  ✓ HTML pages (if not personalized)
  ✓ Fonts
  ✓ Downloads (PDFs, software installers)

BAD for CDN (dynamic, user-specific):
  ✗ Your account page
  ✗ Shopping cart contents
  ✗ Real-time data (stock prices, live scores)
  ✗ API responses with personal data
```

---

# ADVANCED

---

## 13. CAP Theorem — The Impossible Triangle

### The Feynman Explanation

Imagine a bank with two branches — one in New York, one in London. You deposit $100 in New York. A second later, you try to withdraw $100 in London.

What happens if the communication line between the two branches is cut (network partition)?

- **Option A:** London refuses the withdrawal until it can verify with New York (sacrifice **Availability** to keep **Consistency**)
- **Option B:** London allows the withdrawal even without checking New York (sacrifice **Consistency** to keep **Availability**)

You can't have both when the network fails. That's CAP Theorem.

### The Triangle

```
               CONSISTENCY
               (Every read sees
               the latest write)
                    ◆
                   / \
                  /   \
                 /     \
                /  Pick \
               /    2!   \
              /___________\
AVAILABILITY  ◆             ◆  PARTITION
(System always  (Works despite  TOLERANCE
responds)         network       (Network can
                  failures)      fail)

Real distributed systems MUST have Partition Tolerance
(networks DO fail). So you really choose between C and A.
```

### CA vs CP vs AP Systems

```
CP Systems (Consistent + Partition Tolerant):
  → Will reject requests rather than return stale data
  → Examples: HBase, Zookeeper, MongoDB (by default)
  → Use when: Banking, financial transactions, inventory

  User: "What's my balance?"
  System: "I don't know right now, the network is split. Try again."

AP Systems (Available + Partition Tolerant):
  → Will respond with possibly stale data
  → Examples: Cassandra, CouchDB, DynamoDB
  → Use when: Social media feeds, DNS, shopping carts

  User: "What's my balance?"
  System: "It was $100 last I knew. [might be stale]"

CA Systems (Consistent + Available):
  → Not possible in distributed systems (network always can fail)
  → Only exists in single-node databases (MySQL, PostgreSQL on one machine)
```

---

## 14. Consistency Patterns

### The Feynman Explanation

When you update data in a distributed system, how quickly does everyone see the update?

Think of posting on Instagram. Does every user on every server see your photo at the exact same millisecond? Or is it okay if some users see it a second later?

### Strong vs Eventual Consistency

```
STRONG CONSISTENCY:
───────────────────
Time ──────────────────────────────────────────────▶

You:    Write "Hello"
                 │
                 ▼
Server A: ──────[Hello]──────────────────────────────
Server B: ──────[Hello]──────────────────────────────
Server C: ──────[Hello]──────────────────────────────

Everyone sees the update at exactly the same time.
Like updating a shared Google Doc — everyone sees changes live.
Cost: Slower (must coordinate between all servers before confirming)

─────────────────────────────────────────────────────────────────

EVENTUAL CONSISTENCY:
─────────────────────
Time ──────────────────────────────────────────────▶

You:    Write "Hello"
                 │
                 ▼
Server A: ──────[Hello]──────────────────────────────  (immediate)
Server B: ──────────────[Hello]──────────────────────  (after 200ms)
Server C: ──────────────────────[Hello]──────────────  (after 500ms)

Eventually everyone has the same data, but there's a brief window of inconsistency.
Like a WhatsApp message — it delivers to all devices, but maybe not at the same ms.
Benefit: Much faster writes. No coordination overhead.
```

### Consistency Levels in Practice (Cassandra Example)

```
Write Consistency Levels:
─────────────────────────
ONE   → Write confirmed by just 1 node. Fast, but risky.
QUORUM → Write confirmed by majority (N/2 + 1). Balanced.
ALL   → Write confirmed by ALL nodes. Safest, slowest.

Read Consistency Levels:
────────────────────────
ONE   → Read from 1 node. Fast, might be stale.
QUORUM → Read from majority, pick latest. Balanced.
ALL   → Read from all, pick latest. Safest, slowest.

The Magic Formula:
If (W + R > N) then → STRONG CONSISTENCY
Where W = write nodes, R = read nodes, N = total replicas

Example with N=3:
W=2, R=2: 2+2=4 > 3 → Strong Consistency ✓
W=1, R=1: 1+1=2 < 3 → Eventual Consistency
```

---

## 15. Distributed Systems — Thinking at Scale

### The Feynman Explanation

A distributed system is a bunch of computers working together that appears to users as a single system. Like a team of 100 people building a house — they need to coordinate, communicate, and handle situations where one person gets sick (fails).

### The 8 Fallacies of Distributed Systems

These are common mistakes beginners make when designing distributed systems:

```
Fallacy 1: "The network is reliable"
  Reality: Networks fail, packets get lost, connections drop.
  Design for failure: retries, timeouts, circuit breakers.

Fallacy 2: "Latency is zero"
  Reality: A call across the internet takes 50-300ms.
  Design for it: batch operations, async calls, caching.

Fallacy 3: "Bandwidth is infinite"
  Reality: Bandwidth is limited and costs money.
  Design for it: compress data, paginate responses.

Fallacy 4: "The network is secure"
  Reality: Assume it's compromised. Use TLS everywhere.

Fallacy 5: "Topology doesn't change"
  Reality: Servers come and go, IPs change.
  Use service discovery, not hardcoded IPs.

Fallacy 6: "There is one administrator"
  Reality: Multiple teams, multiple systems, different policies.

Fallacy 7: "Transport cost is zero"
  Reality: Serialization/deserialization takes CPU time.

Fallacy 8: "The network is homogeneous"
  Reality: Different services have different hardware/OS.
```

### Distributed Consensus — How to Agree

```
Problem: You have 5 servers. How do they agree on a value?

Scenario: Is user #123 currently logged in?
  Server 1: "Yes"
  Server 2: "Yes"
  Server 3: "No" ← network partition, got stale data
  Server 4: "Yes"
  Server 5: "Yes"

RAFT / PAXOS Consensus:
  1. One server is elected LEADER
  2. All writes go through the leader
  3. Leader replicates to followers
  4. Once majority (quorum) confirms → commit

  ┌─────────────┐    replicate    ┌─────────────┐
  │   LEADER    │───────────────▶│  Follower 1 │ ✓
  │  Server 1   │───────────────▶│  Follower 2 │ ✓
  └─────────────┘───────────────▶│  Follower 3 │ ✓
                                 └─────────────┘
  3 of 3 confirmed → commit! (quorum = 2 of 3 needed)
```

### Failure Detection — How Nodes Know Who's Dead

```
HEARTBEAT MECHANISM:
Every N seconds, each node sends "I'm alive!" ping to others.

Server 1: ♥ ♥ ♥ ♥ ♥ ♥ ♥ ♥ ♥  ← healthy, regular heartbeats
Server 2: ♥ ♥ ♥ ♥ _ _ _ _ _  ← missed 4 heartbeats
                         ↑
                    System marks Server 2 as DOWN
                    Traffic rerouted away from Server 2

GOSSIP PROTOCOL:
Each node randomly talks to a few others, sharing what it knows.
Like rumors spreading in an office — eventually everyone knows.

Node A tells Node B: "Server 7 is down!"
Node B tells Node D: "Server 7 is down!"
Node D tells Node C: "Server 7 is down!"
...everyone knows within seconds without a central coordinator.
```

---

## 16. Rate Limiting — Protecting Your System

### The Feynman Explanation

Imagine a nightclub bouncer. They let in 100 people per hour maximum. No matter how many are in line, the rate is controlled. This prevents the club from being dangerously overcrowded.

Rate limiting does the same: it limits how many requests a client can make in a time window.

### Why Rate Limit?

```
Without Rate Limiting:
──────────────────────
Attacker: ───▶ 1,000,000 requests per second
                    ↓
         Your server collapses 💥 (DoS attack)

Normal User: Gets no service (server is overwhelmed)

With Rate Limiting:
───────────────────
Attacker: sends 1,000,000 req/s
Rate Limiter: "You've exceeded 1000 req/min. Blocked for 60s."
                    ↓
         Server protected ✓

Normal User: Gets fast, reliable service ✓
```

### Rate Limiting Algorithms

```
1. TOKEN BUCKET:
   ────────────
   Imagine a bucket filled with tokens at a steady rate.
   Each request costs 1 token.
   When empty, requests are rejected.

   Bucket capacity: 100 tokens
   Refill rate: 10 tokens/second

   Time 0s:   [████████████████████] 100 tokens
   Time 5s:   50 requests come in
              [██████████          ] 50 tokens left
   Time 10s:  10 tokens added/second × 5 = 50 added
              [████████████████████] 100 tokens (full again)

   Pros: Allows short bursts. Smooth overall rate.

2. LEAKY BUCKET:
   ─────────────
   Requests go into a bucket with a hole at the bottom.
   Water (requests) drips out at a steady rate.

   ┌────────────┐  ← Requests poured in (bursty)
   │ ~~~~~~~~~~│
   │ ~~~~~~~~~~│
   │ ~~~~~~~~~~│
   └─────┬──────┘
         │ Steady drip out → processed at constant rate

   Pros: Smooths bursty traffic. Predictable output rate.
   Cons: Can't handle legitimate bursts quickly.

3. SLIDING WINDOW:
   ────────────────
   Count requests in the last N seconds, rolling forward.

   Limit: 100 requests per minute

   12:00:00 ─── 12:00:01 ─── 12:00:59 ─── 12:01:00
        │                         │
        └─── window ──────────────┘ ← counts requests in this 60s window

   At 12:00:45: 99 requests made in last 60s → 1 more allowed
   At 12:00:46: 100 requests made → next request rejected
   At 12:00:01: Oldest request drops out of window → 1 more allowed
```

### Where to Rate Limit

```
  [User] ──▶ [API Gateway/Rate Limiter] ──▶ [Services]

  Rate limiting at the Edge:

  Per User: "User X can make 1000 req/hour"
  Per IP: "IP 1.2.3.4 can make 100 req/minute"
  Per Endpoint: "POST /login limited to 5 req/minute" (prevent brute force)
  Per API Key: "Free tier: 100/day, Pro tier: 10,000/day"
```

---

## 17. Service Discovery — How Services Find Each Other

### The Feynman Explanation

In microservices, services need to talk to each other. But with hundreds of services and servers that come and go (especially in cloud/Kubernetes), you can't hardcode IP addresses.

Service discovery is like a **city phone directory** — services register themselves and look up others by name, not by address.

### The Problem

```
Without Service Discovery (hardcoded):
──────────────────────────────────────
Order Service: "I'll call Payment Service at 192.168.1.10"

What if Payment Service moves to 192.168.1.11?
What if we add a second Payment Service at 192.168.1.12?
What if 192.168.1.10 crashes?

→ Everything breaks. Manual updates needed. 😰
```

### Client-Side vs Server-Side Discovery

```
CLIENT-SIDE DISCOVERY:
──────────────────────
  1. Order Service asks Service Registry: "Where is Payment Service?"
  2. Registry returns: [192.168.1.10, 192.168.1.11, 192.168.1.12]
  3. Order Service picks one (load balance itself)
  4. Order Service calls directly

  ┌───────────┐  1. Where's Payment?  ┌──────────────────┐
  │  Order    │───────────────────────▶│ Service Registry │
  │  Service  │◀───────────────────────│ (Consul/Eureka)  │
  └─────┬─────┘  2. [IP1, IP2, IP3]   └──────────────────┘
        │                                      ▲
        │ 3. Pick IP2, call directly     Services register
        ▼                                themselves on startup
  ┌───────────┐
  │  Payment  │
  │  Service  │
  └───────────┘

SERVER-SIDE DISCOVERY:
──────────────────────
  1. Order Service calls Load Balancer: "I need Payment Service"
  2. Load Balancer asks Registry, picks a server, routes request
  3. Order Service doesn't need to know IPs at all

  ┌───────────┐  1. I need Payment!   ┌──────────────────┐
  │  Order    │───────────────────────▶│  Load Balancer   │
  │  Service  │                        │  (queries        │
  └───────────┘                        │   registry)      │
                                       └────────┬─────────┘
                                                │ routes to
                                       ┌────────▼─────────┐
                                       │  Payment Service  │
                                       └──────────────────┘
```

---

## 18. Event-Driven Architecture

### The Feynman Explanation

Two ways your friends can tell you about a party:

1. **Polling** — You call them every 5 minutes: "Is there a party yet?" (annoying, wasteful)
2. **Events** — They text you when the party is happening. You only act when something happens. (efficient!)

Event-driven architecture uses the second approach. Services communicate by broadcasting events rather than calling each other directly.

### Event-Driven vs Request-Driven

```
REQUEST-DRIVEN (tight coupling):
─────────────────────────────────
Order Placed
    │
    ├──▶ calls Payment Service ──▶ waits for response
    │         (must be up)
    ├──▶ calls Email Service ──▶ waits for response
    │         (must be up)
    └──▶ calls Inventory Service ──▶ waits for response
              (must be up)

All services must be available simultaneously.
Order Service knows about all other services.
Add new service? Change Order Service. 😫

─────────────────────────────────────────────────────────

EVENT-DRIVEN (loose coupling):
────────────────────────────────
Order Placed
    │
    └──▶ Publishes "OrderPlaced" event to Event Bus

                        ┌─────────────────────────────┐
                        │         EVENT BUS            │
                        │   (Kafka / RabbitMQ / SNS)   │
                        └────┬──────────┬──────────────┘
                             │          │         │
                             ▼          ▼         ▼
                       Payment Svc  Email Svc  Inventory Svc
                       (subscribes) (subscribes) (subscribes)

Each service independently reacts to the event.
Order Service doesn't know or care who's listening.
Add new service? Just subscribe to the event. 🎉
```

### Event Sourcing — The Audit Log Superpower

```
Traditional DB:
  User balance = $100
  (how did it get there? we don't know)

Event Sourcing:
  Event Log:
  ┌──────────────────────────────────────────────┐
  │ 2024-01-01: AccountOpened        balance: $0  │
  │ 2024-01-05: Deposited $200       balance: $200│
  │ 2024-01-10: Withdrew $50         balance: $150│
  │ 2024-01-15: Deposited $100       balance: $250│
  │ 2024-01-20: Withdrew $150        balance: $100│
  └──────────────────────────────────────────────┘

  Current state = replay all events

  Benefits:
  ✓ Complete audit trail
  ✓ Reconstruct state at any point in time
  ✓ Debug by replaying events
  ✓ Generate new "views" by replaying history differently

  Used by: Banks, trading systems, booking systems
```

---

## 19. System Design Interview Framework

### The Feynman Explanation

A system design interview isn't a quiz — it's a **conversation**. Like an architect meeting with a client. You ask questions, understand requirements, propose a plan, discuss trade-offs.

### The RESHADED Framework

```
R — Requirements (5 minutes)
E — Estimation (3 minutes)
S — Storage & Data Model (5 minutes)
H — High-Level Design (10 minutes)
A — API Design (5 minutes)
D — Deep Dive (15 minutes)
E — Edge Cases & Trade-offs (5 minutes)
D — Discussion Wrap-up (2 minutes)
```

### Step-by-Step Walkthrough

```
STEP 1: REQUIREMENTS CLARIFICATION
────────────────────────────────────
Ask before designing ANYTHING.

Functional Requirements (what it does):
  "Should users be able to follow other users?"
  "Is this read-heavy or write-heavy?"
  "Do we need real-time updates?"

Non-Functional Requirements (how it performs):
  "How many daily active users?"
  "What's the acceptable latency?"
  "What's the availability requirement? 99.9%? 99.999%?"

STEP 2: ESTIMATION (Back of Envelope)
──────────────────────────────────────
Quick math to understand scale:

Example: Design Twitter
  Daily Active Users: 100 million
  Tweets per user per day: 2
  → Writes: 100M × 2 = 200M tweets/day
  → Writes/second: 200M / 86,400 ≈ 2,300 writes/sec

  Average tweet size: 300 bytes
  → Storage/day: 200M × 300 bytes = 60 GB/day
  → Storage/year: 60 GB × 365 ≈ 22 TB/year

  Read-to-Write ratio: 100:1 (people read more than tweet)
  → Reads/sec: 2,300 × 100 = 230,000 reads/sec

  Conclusion: This is a READ-HEAVY system. Optimize for reads.

STEP 3: HIGH-LEVEL DESIGN
───────────────────────────
Draw the basic architecture:

  [Client] ──▶ [CDN] ──▶ [Load Balancer] ──▶ [App Servers]
                                                   │
                                          ┌────────┴────────┐
                                          ▼                 ▼
                                      [Cache]          [Database]
                                      (Redis)         (Primary DB)
                                                           │
                                                     [Replicas]

STEP 4: DEEP DIVE
──────────────────
Pick the most interesting/challenging components:
  - "Let me dive into the tweet fanout problem..."
  - "The database schema would look like..."
  - "For the timeline generation, we have two approaches..."

STEP 5: TRADE-OFFS
───────────────────
Always discuss what you chose and why:
  "I chose eventual consistency here because..."
  "The trade-off is we might show stale data for a few seconds..."
  "Alternatively, we could use strong consistency if..."
```

### Common Numbers to Remember

```
LATENCY CHEAT SHEET:
────────────────────
L1 Cache:          0.5 ns
L2 Cache:          7   ns
RAM read:          100 ns
SSD read:          150 μs  (150,000 ns)
HDD read:          10  ms  (10,000,000 ns)
Network (same DC): 0.5 ms
Network (US-EU):   150 ms

THROUGHPUT CHEAT SHEET:
────────────────────────
SSD read:   500 MB/s
Network:    1  Gb/s (125 MB/s)
HDD read:   100 MB/s

STORAGE SIZES:
──────────────
1 KB = 10^3 bytes  (~one paragraph of text)
1 MB = 10^6 bytes  (~one photo)
1 GB = 10^9 bytes  (~one movie)
1 TB = 10^12 bytes (~1000 movies)
1 PB = 10^15 bytes (~1 billion photos)
```

---

## 20. Designing Real Systems — Case Studies

### Case Study 1: Design a URL Shortener (like bit.ly)

```
REQUIREMENTS:
  - Given a long URL, return a short URL (e.g., bit.ly/abc123)
  - Short URL redirects to original long URL
  - 100M URLs shortened per day
  - 1B redirects per day (10:1 read/write ratio)
  - URLs never expire (let's say)

ESTIMATION:
  - Writes: 100M / 86,400 ≈ 1,160 writes/sec
  - Reads: 1B / 86,400 ≈ 11,600 reads/sec
  - Storage per URL: ~500 bytes
  - 100M × 500 bytes/day = 50 GB/day

DESIGN:
                     ┌──────────────────────────────────────┐
  [User]             │         URL SHORTENER SYSTEM          │
    │                │                                      │
    │ POST /shorten  │  ┌─────────────┐  ┌──────────────┐  │
    │ {url: "long"}  ├─▶│             │  │ ID Generator  │  │
    │                │  │  API Server │  │ (Base62 encode│  │
    │ ◀─────────────-┤  │             │  │  6 chars)     │  │
    │  {short: "abc"}│  └──────┬──────┘  └──────┬───────┘  │
    │                │         │                 │          │
    │ GET /abc       │         ▼                 ▼          │
    │ ───────────────┼▶  ┌──────────┐    ┌──────────────┐  │
    │ ◀─────────────-┤   │  Cache   │    │   Database   │  │
    │  302 redirect  │   │  (Redis) │    │  short→long  │  │
    │  to long URL   │   └──────────┘    │  mapping     │  │
                     │                  └──────────────┘  │
                     └──────────────────────────────────────┘

KEY DESIGN DECISIONS:
1. ID Generation: hash(long_url) or auto-increment + Base62 encode
   Base62 = [a-z, A-Z, 0-9] = 62 chars
   6 chars = 62^6 = 56 billion unique URLs ✓

2. Redirect: Use HTTP 301 (permanent) or 302 (temporary)?
   301: Browser caches → fewer requests to our servers (cheaper)
   302: Every request hits our servers → better analytics

3. Database choice: Any key-value store works (Redis, DynamoDB)
   Key = short code, Value = long URL

4. Cache: Popular URLs will be hit millions of times
   Cache them in Redis with TTL
```

### Case Study 2: Design a Chat System (like WhatsApp)

```
REQUIREMENTS:
  - 1:1 and group messaging
  - Online/offline status
  - Message delivery receipts (sent ✓, delivered ✓✓, read ✓✓ blue)
  - 50M daily active users
  - History stored indefinitely

UNIQUE CHALLENGE: Real-time delivery

DESIGN:
  Traditional HTTP: Client asks "Any new messages?" every second
  → 50M requests/second just to check. Not scalable! ❌

  WebSocket: Persistent two-way connection
  → Server pushes messages to client instantly ✓

                     ┌─────────────────────────────┐
  Alice's Phone      │      CHAT SYSTEM             │
       │ WebSocket   │                              │
       │ (persistent)│ ┌─────────────┐             │
       │─────────────┼▶│ Chat Server │             │
       │             │ │    #1       │             │
       │             │ └──────┬──────┘             │
       │             │        │                    │
       │             │        ▼                    │
       │             │ ┌─────────────┐             │
       │             │ │  Message    │             │
       │             │ │  Queue      │ ◀─ Bob's    │
       │             │ └──────┬──────┘   message   │
       │             │        │                    │
       │             │        ▼                    │
       │             │ ┌─────────────┐  ┌────────┐ │
       ◀─────────────┼─│ Chat Server │  │ Bob's  │ │
     Message!        │ │    #2       │─▶│ Phone  │ │
                     │ └─────────────┘  └────────┘ │
                     └─────────────────────────────┘

HANDLING OFFLINE USERS:
  Bob is offline when Alice sends message.
  Message stored in DB + queued.
  When Bob comes online → Server pushes all pending messages.

STORAGE SCHEMA:
  Messages:
  ┌────────┬──────────┬──────────┬───────────────┬────────────────┐
  │ msg_id │ chat_id  │ sender   │   content     │  timestamp     │
  ├────────┼──────────┼──────────┼───────────────┼────────────────┤
  │ uuid   │ uuid     │ user_id  │ encrypted text│ unix timestamp │
  └────────┴──────────┴──────────┴───────────────┴────────────────┘

  Index on (chat_id, timestamp) for fast message history retrieval.
```

### Case Study 3: Design a Notification System

```
REQUIREMENTS:
  - Push notifications (mobile)
  - Email notifications
  - SMS notifications
  - Support 10M notifications per day
  - Pluggable: easy to add new notification types

DESIGN — Event-Driven Architecture:

                     ┌────────────────────────────────────────────────┐
                     │           NOTIFICATION SYSTEM                   │
                     │                                                  │
  [Any Service]      │  ┌─────────────┐   ┌──────────────────────┐   │
       │             │  │ Notification │   │                      │   │
       │ "Send notif"│  │   API        │──▶│  Message Queue       │   │
       └────────────▶│  └─────────────┘   │  (Kafka)             │   │
                     │                    └──┬───────────┬────────┘   │
                     │                       │           │            │
                     │            ┌──────────▼──┐  ┌────▼─────────┐  │
                     │            │ Email Worker │  │ Push Worker  │  │
                     │            │             │  │              │  │
                     │            └──────┬───────┘  └──────┬───────┘  │
                     │                   │                  │          │
                     │            ┌──────▼──┐      ┌───────▼──────┐  │
                     │            │ SendGrid │      │  APNs (iOS)  │  │
                     │            │ (email)  │      │  FCM (Android│  │
                     │            └──────────┘      └──────────────┘  │
                     │                                                  │
                     │  ┌─────────────────────────────────────────┐   │
                     │  │   User Preferences Store                  │   │
                     │  │   "User #123: No email between 10pm-8am" │   │
                     │  └─────────────────────────────────────────┘   │
                     └────────────────────────────────────────────────┘

RETRY LOGIC:
  Push fails (phone offline) → retry after 1min → 5min → 30min
  After 24 hours with no delivery → drop notification
  All retries logged for analytics
```

---

## Putting It All Together — The Big Picture

```
A Production-Ready Web Application:

                            ┌────────────────────────────┐
  Users                     │     YOUR SYSTEM             │
  Worldwide ──▶ [CDN] ──▶  │                            │
                            │  ┌──────────────────────┐  │
                            │  │   API GATEWAY         │  │
                            │  │ (Auth, Rate Limiting, │  │
                            │  │  Routing, SSL term)   │  │
                            │  └─────────┬─────────────┘  │
                            │            │                 │
                            │  ┌─────────▼─────────────┐  │
                            │  │   LOAD BALANCER        │  │
                            │  └──┬──────┬──────┬───────┘  │
                            │     │      │      │          │
                            │  ┌──▼─┐ ┌──▼─┐ ┌──▼─┐       │
                            │  │Srv1│ │Srv2│ │Srv3│       │
                            │  └──┬─┘ └──┬─┘ └──┬─┘       │
                            │     └───┬──┘       │          │
                            │         │           │          │
                            │  ┌──────▼─┐  ┌─────▼──────┐  │
                            │  │ CACHE  │  │  MESSAGE   │  │
                            │  │(Redis) │  │   QUEUE    │  │
                            │  └──────┬─┘  └─────┬──────┘  │
                            │         │           │          │
                            │  ┌──────▼───────────▼──────┐  │
                            │  │       DATABASE           │  │
                            │  │  Master ──▶ Replica 1   │  │
                            │  │         ──▶ Replica 2   │  │
                            │  └─────────────────────────┘  │
                            │                               │
                            │  ┌─────────────────────────┐  │
                            │  │   MONITORING & LOGGING  │  │
                            │  │ Metrics │ Alerts │ Logs  │  │
                            │  └─────────────────────────┘  │
                            └────────────────────────────────┘
```

---

## Quick Reference Cheat Sheet

### "Which Technology Should I Use?" Decision Tree

```
Need to store data?
├── Structured, relational data → PostgreSQL / MySQL
├── Documents, flexible schema → MongoDB
├── Key-value, fast access → Redis / DynamoDB
├── Full-text search → Elasticsearch
├── Time-series data → InfluxDB / TimescaleDB
└── Graph relationships → Neo4j

Need to handle traffic?
├── Too many requests on one server → Load Balancer
├── Static assets (images, JS, CSS) → CDN
├── Repeated expensive queries → Cache (Redis)
└── Heavy background processing → Message Queue

Need to communicate between services?
├── Simple request-response → REST API
├── Multiple clients, different data needs → GraphQL
├── High-performance internal calls → gRPC
├── Async, fire-and-forget → Message Queue (Kafka/RabbitMQ)
└── Real-time bidirectional → WebSocket

Need reliability?
├── One server can fail → Horizontal Scaling + Load Balancer
├── Database can fail → Replication (Master + Replicas)
├── Entire data center can fail → Multi-region deployment
└── Service can be overwhelmed → Rate Limiting + Circuit Breaker
```

### System Design Trade-offs Summary

| Concept | Trade-off |
|---------|-----------|
| SQL vs NoSQL | Consistency vs Flexibility/Scale |
| Monolith vs Microservices | Simplicity vs Independence |
| Strong vs Eventual Consistency | Correctness vs Performance |
| Cache | Speed vs Stale data risk |
| Sharding | Scale vs Query complexity |
| Sync vs Async | Simplicity vs Resilience |
| CDN | Speed vs Cache invalidation complexity |
| Message Queue | Decoupling vs Complexity |

---

## Learning Path

### Beginner (Month 1-2)
- [ ] Understand Client-Server model
- [ ] Learn HTTP/HTTPS and DNS
- [ ] Understand REST APIs
- [ ] Learn SQL basics (PostgreSQL)
- [ ] Understand basic caching concepts
- [ ] **Project:** Build a simple CRUD web app

### Intermediate (Month 3-4)
- [ ] Learn horizontal vs vertical scaling
- [ ] Understand load balancing
- [ ] Learn database replication and sharding
- [ ] Understand message queues (try RabbitMQ)
- [ ] Learn Redis for caching
- [ ] Understand microservices concepts
- [ ] **Project:** Add Redis caching and a background job queue to your app

### Advanced (Month 5-6)
- [ ] Deeply understand CAP theorem
- [ ] Learn consistency patterns
- [ ] Study distributed systems papers (Google Bigtable, Dynamo, Spanner)
- [ ] Learn Kafka for event streaming
- [ ] Practice system design interviews
- [ ] **Project:** Design and build a system with multiple microservices

### Resources to Go Deeper
- **Books:** "Designing Data-Intensive Applications" by Martin Kleppmann (THE book)
- **Book:** "System Design Interview" by Alex Xu
- **Course:** ByteByteGo (this repo!)
- **Practice:** Excalidraw for drawing diagrams in interviews

---

*This guide is part of the [System Design 101](https://github.com/ByteByteGoHq/system-design-101) repository.*

*Remember: The best system design comes from understanding the **why** behind each decision, not memorizing patterns. When in doubt, apply Feynman's technique: explain it simply, find the gaps, and simplify further.*
