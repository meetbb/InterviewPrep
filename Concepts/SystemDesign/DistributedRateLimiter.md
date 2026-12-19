# Design a Distributed Rate Limiter
> A rate limiter controls how many requests a client can make within a specific timeframe. It acts like a traffic controller for your API – allowing, for example, 100 requests per minute from a user, then rejecting excess requests with an HTTP 429 "Too many requests" response. Rate limiters prevent abuse, protect your servers from being overwhelmed by bursts of traffic, and ensure fair usage across all users.

## Step 0 – The approach
We are going to follow same approach for most of the System design questions in the following sequence:
- Requirements
- Core Entities
- API or Interface
- Data Flow
- High-level Design
- Deep Dives

## Step 1 – Requirements

### Functional requirements
- Identify users by id, IP, or API key.
- Limit requests based on configurable rules.
- return proper error headers and status codes

Ask the interviewer about the scale on which you are rate limiting. For example: Is this a intra-microservice, client-facing social media app?
Scale
- 100M DAU(Daily Active Users)
- 1M rps (requests per second)

### Non-functional requirements
This is where we are gonna talk about latency, scalability, and all those things. Everything you write down here, you need to define each.
- Should my system be consistent or available (CAP Theorem). In the case of social media app, we will prioritise availability over consistency.
- Low latency rate limit checks (< 10 ms)
- Scalable to 1m rps.

## 2. Core Entities
- Request
- Client (IP, userId, API key) 
- Rules (100 r/s)
