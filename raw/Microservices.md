[[IBM backend]]

an approach to development that creates a single app composed of loosely couple independent smaller services with their own tech stacks

## Patterns
1. (SPA) Single page Application: loads an interface that never reloads, it updates dynamically using calls with REST-based Services, simplifies the frontend exp, but require more responsibility on the backend services
2. (BFF) backend for Frontend: provides a generic support compared to generic backend, it inserts layers between user experience and the resources, supports one backend type per user interface
3. Strangler: Manages refactoring stages, splits monolotih service into funcitonal domain and replaces with new microservice per domain
## Anti Patters

## Do not build microservices

The first rule of microservices is don’t start with microservices. When you determine that the monolithic application's complexity negatively affects application development and maintenance, consider refactoring that application into smaller services.

## not taking automation seriously
If you have a monolith application, you only need to deploy one piece of software. Once you move to a microservices architecture, you will have more than one application with each having different code, test, and deploy cycles.

Attempting to build microservices without either:

- proper deployment and monitoring automation, or 
    
- managed cloud services to support your now sprawling, heterogenous infrastructure
    

is asking for a lot of unnecessary trouble.

So, when you are building microservices, always use DevOps or cloud services.

## Do not build nanoservices
If you go too far with the micro in microservices, you could easily find yourself building nanoservices! The complexity of which will outweigh the overall gains of microservices architecture.

Lean toward creating larger services and create smaller services when:

- Deploying changes becomes difficult
    
- The common data model becomes overly complex
    
- Loading and scaling requirements no longer synchronize and affect application performance


## # **Don’t turn into SOA**
The two concepts; microservices and service-oriented architecture (SOA) are often confused with one another because, at their most basic level, both build reusable individual components that can be consumed by other applications.

However, microservices are fine-grained with independent data storage for each, that is, the bounded context.

A microservices project that morphs into an SOA project will likely buckle under its own weight.

## # **Don’t build a gateway for each service**
Instead of implementing end-user authentication, throttle, orchestrate, transform, route, and analytics in each service, you should use an API Gateway.

An API gateway is an API management tool that sits between a client and your collection of backend services.

This will become central to the above-mentioned non-functional concerns and will avoid re-engineering them with each service.
## SOA
a Service oriented Architecture is built with a service provide and consumer approach, services are meant to be seamless, they are built with 3 phases in mind, the interface, contract and implementations
## 12-factor app methodology
[[12 factor app methodology]]
Grouped into 3 phases, the Code deploy and operate phases

