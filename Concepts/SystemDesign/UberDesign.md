# Design Uber

Follow the process in sequence.

## Functional Requirements
1. Users should be able to input a start location and a destination and get an estimate fare.
2. Users should be able to request a ride based on an estimate.
3. Drivers should be able to accept/deny a request and navigate to pickup/dropoff.


---- Out of scope ----
- multiple car types
- ratings for drivers/riders
- Schedule a ride in advance

## Non-functional requirements
The Non-functional requirements are like the qualities of the system. - Scalability, Availability, Integrity. (Do not rush here initially).
- Low Latency < 1 min to match or failure
- Consistency of matching. Ride to driver is 1:1
- Highly available outside the matching
- Handle high throughput, surges for peak hours or special events.(Events/Concerts/Game). 100s of thousands of requests within a given region.

---- Out of scope ----
- GDPR user privacy
- resilience and handling system failures
- Monitoring, logging, alerting, etc.
- CI/CD pipeline

## Core Entities
- Ride 
- Driver
- Rider
- Location

## API
- POST /ride/fare-estimate -> Partial<Ride>
{
	source,
	destination
}
- PATCH /ride/request -> 200
{
	rideId
}
- POST /location/update
{
	lat, long
}
- PATCH /ride/driver/accept
{
	rideId, true/false
}
- PATCH /ride/driver/update
{
	rideId, status: pickedup | droppedoff
}

## High-Level Design
- Rider (iOS/Android App)
- AWS Managed API Gateway –> Rider hits this API gateway.
	- It is responsible for Load balancing, routing, authentication, SSL Termination, Rate Limiting.
- ride-service
	- It handles fare estimation
- 3rd Party Mapping (Google Maps)
	- ride-service will make an API call to the Google Maps to get the idea about current traffic conditions and ETA(Estimated time of Arrival).
- Primary Database
	- ride-service will save the fare estimation in DB.
- Ride Matching Service
	- An asynchronous process
	- A rider will request ride to this service.
	- It will have to search the drivers in near proximity from Location DB which has stored the locations of drivers.
- Location DB
