Microservice is an architectural style that structures an application as a collection of services.

## Advantages ##

* Highly maintainable and testable - enables rapid and frequent development and deployment, easier for newcomers
* Loosely coupled - enables to work independently without being impacted by or affecting other services
* Scalability - easier to scale, services can be scaled differently based on traffic
* Independently deployable - enables a team to deploy their service without having to coordinate with others
* Organized around business capabilities
* Owned by a small team - essential for high productivity by avoiding the high communication head of large teams
* Small size, smaller code base - easier to understand, faster development and deployment
* Improved fault isolation - a failure in one service does not break the whole system.
* More flexibility in technology stack - technology can be vary by services, rewriting an existing service is easier.


## Disadvantages ##

**Distributed system**

* Inter-service communication must be implemented.
* Partial failure tolerance must be created.
* Implementing requests that span multiple services is more difficult, multiple teams needs to be coordinated.
* Testing the interactions between services is more difficult.
* Developer tools/IDEs are oriented on building monolithic applications.
* Data consistency - to ensure loose coupling, each service has its own database. Problems with queries and data creation.


## Orchestration ##

Clients usually need to interact with multiple services, different clients need different data and network performance is different too. Services might use diverse protocols, the number of service instances and their locations (host+port) changes dynamically.


* Hides how the application is partitioned into microservices
* Solves the problem of determining the locations of service instances
* Provides the optimal API and protocol for each client
* Simplifies the client by moving logic for calling multiple services
* Translates from a "standard" public web-friendly API protocol
* Can implement security and client authentication, authorization, rate-limiting, 
* Increased complexity - another part that must be developed, deployed and managed
* Increased response time due to the additional network call

**API gateway**

It is the single entry point for all clients. Some requests are simply proxied/routed to the appropriate service, other requests by fanning out to multiple services.

**Backends for Frontends**

BFF defines a separate API gateway for each kind of client.

**Service registry**

* It is a database of services, their instances and their locations.
* Instances are registered with the service registry on startup and deregistered on shutdown. 
* Invokes service's  health check API to verify that it is able to handle requests.
* Client-side service discovery: Netflix Eureka
* Server-side service discovery: AWS Elastic Load Balancer (ELB)

**Circuit Breaker**

* A service client should invoke a remote service via a proxy.
* By using it services handle the failure of the services that they invoke.
* It is challenging to choose timeout values without creating false positives or introducing excessive latency.
* CLOSED -> threshold reached -> OPEN -> no request, fast-fail, fallback -> timeout elapsed -> HALF_OPEN -> send a few request -> CLOSED/OPEN

**Rate Limiter**

* A protection on the server side.
* It is used to control the rate of requests sent or received by a network interface controller.
* It limits the request a service can handle based on a threshold.
* By refusing requests above the limit the service can stay alive.
* Is used to prevent DoS attacks. Also used for 429 (Too Many Requests) HTTP status.

**Bulkhead pattern**

* A protection on the server side.
* It is a type of application design that is tolerant of failure.
* Elements of an application are isolated into pools so that if one fails, the others will continue to function.
* It can be implemented at higher (service, pod, container), or lower (controller, thread pool) levels.


---

# **Monolithic Architecture** #

## Advantages ##

* Simple to develop - one smaller team can handle
* Simple to test - features as whole, end-to-end testing
* Simple to deploy - you simply need to deploy the WAR file
* Simple to scale - you can scale the application by running multiple copies behind a load balancer
* Faster - there are less network calls

## Disadvantages ##

**Size of the code**

* The large monolithic code base scares developers, especially for newcomers.
* It can be difficult to understand and modify so the development typically slows down and the quality of the code declines.
* Overloaded IDE - the larger the code the slower the IDE and the less productive developers are.
* Overloaded web container - the larger the application the longer it takes to start up. It impacts deployment and development too.

**Maintenance**

* Continuous deployment is difficult. In order to update one component you have to redeploy the entire application.
* Scaling the application can be difficult - with this architecture we cannot scale each component independently. 
* It prevents the teams from working independently. The teams must coordinate their development efforts and redeployments.
* Requires a long-term commitment to a technology stack.
* Single point of failure. One misbehaving component of a monolithic can bring down the entire system.

--- 

# **Decomposing** #

* Single Responsibility Principle - a service should implement a small set of strongly related functions, responsibilities.
* Common Closure Principle -  things that change together should be packaged together, to ensure that each change affect only one service.
* Service should be small enough to be developed by a "two pizza" team.
* Team that owns one or more services must be autonomous. Must be able to work with minimal collaboration with other teams.

**Decompose by business capability**: business capability is something that a business does in order to generate value. A business capability often corresponds to a business object.

**Decompose by subdomain**: Domain-Driven Design - A domain (the business) is consists of multiple subdomains, each corresponds to a different part of the business.

**Decompose by verb**: verbs (use cases) define services that are responsible for particular actions.

**Decompose by nouns** nouns or resources define a service that is responsible for all operations on entities/resources of a given type.

**Two-phase commit (2pc)**: in the prepare phase, all microservices will be asked to prepare for some data change that could be done atomically. Once all microservices are prepared, the commit phase will ask all the microservices to make the actual changes. Needs a global coordinator, it is synchronous (blocking)!


**Saga pattern**: is asynchronous and reactive, the distributed transaction is fulfilled by asynchronous local transactions on all related microservices. Difficult to debug.


---

[microservices.io](https://microservices.io/index.html)