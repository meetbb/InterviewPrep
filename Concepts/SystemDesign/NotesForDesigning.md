# Notes for designing a Rate Limiter
> A rate limiter limits the number of client requests allowed to be sent over a specific period. If the API request count exceeds the threshold defined by the rate limiter, all the excess calls are blocked.

## Purpose
- To prevent resource starvation caused by Denial of Service (DoS) attack.
- Reduce cost. Limiting excess requests means fewer servers and allocating more resources to high priority APIs. Rate limiting is extremely important for companies that use paid third party APIs.
- Prevent servers from being overloaded. To reduce server load, a rate limiter is used to filter out excess requests caused by bots or users' misbehavior.	
## Step 1 - Understanding the problem and establish design scope
- Client-side rate limiter or server-side API rate limiter?
	- Server-side
- Throttle API requests based on IP, userID, or other properties?
	- Flexible
- What is the scale?
	- Handle a large number of requests
- Work in a distributed environment?
	- Yes
- Inform users?
	- Yes

## Step 2 – Propose high-level design and get buy-in
- Where to put the rate limiter?
	- Ideally the best place is to put it as a middleware, which throttles requests to your APIs.
- Assume an API allows 2 requests per second, then the 3rd request to the server will return with a HTTP status code 429. It indicates a user has sent too many requests.
- Evaluate your current technology stack.
- Identify the rate limiting algorithm that fits your business needs.

### Algorithms for rate limiting
Most popular algorithms are:
- Token bucket
- Leaking bucket
- Fixed window counter
- Sliding window log
- Sliding window counter

#### Token bucket
- Widely used.
- Both Amazon and Strip uses this algorithm.
- The algorithm takes two parameters:
	- Bucket size: the maximum number of tokens allowed in the bucket. We can take an example of our monthly salary. You can spend maximum Rs. 50,000. That amount is your bucket size.
	- Refill rate: number of tokens put into the bucket every second. From the same example, we can say if we spend entire salary by the next day, we will have to wait for a month until our entire salary is refilled again. That is our refill rate.

## Step 3 – Design deep dive

## Step 4 – Wrap up