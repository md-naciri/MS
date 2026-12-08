# Orders microservices

Two business services and the Spring Cloud infrastructure around them.

## Services

- Config server: central configuration
- Discovery: Eureka service registry
- Gateway: Spring Cloud Gateway, single entry point
- Product service: product catalog
- Order service: orders

## Stack

Java, Spring Boot, Spring Cloud Config, Eureka, Spring Cloud Gateway.

## Run it

Start the services in this order: config server, discovery, the business services, then the gateway.
