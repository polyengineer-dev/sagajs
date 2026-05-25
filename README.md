# sagajs

patterns for implmementing sagajs. a research poc.

These are ways to implement the saga pattern in nodejs. 

# Implementation Styles

There are two primary ways to coordinate Sagas in Node.js:

### 1. Choreography (Event-Driven)

Services communicate by publishing and subscribing to events without a central coordinator.

* **How it works:** Service A finishes a task and emits an event; Service B listens for that event and starts its own task.
* **Best for:** Simple workflows with few services.
* **Tools:** Apache Kafka and [RabbitMQ](https://www.rabbitmq.com/) are commonly used as event buses.

### 2. Orchestration (Centralized)

A central "Orchestrator" service directs the flow, telling each service what to do and when.

* **How it works:** The orchestrator maintains the state of the saga and handles errors by explicitly calling compensation logic.
* **Best for:** Complex workflows with many steps or branching logic.
* **Tools:** Durable execution engines like Temporal are highly recommended for Node.js to manage state and retries automatically.

---

## Comparison Summary

| Feature | Choreography | Orchestration |
| --- | --- | --- |
| **Coordination** | Decentralized (Decoupled) | Centralized (Controlled) |
| **Complexity** | Increases with more services | Easier to manage for complex flows |
| **Visibility** | Difficult to track entire flow | Centralized state tracking |
| **Coupling** | Loose (services only know events) | Tighter (orchestrator knows services) |

---

## Node.js Libraries & Tools

* **Temporal Node.js SDK:** Provides "durable execution," making it trivial to write sagas with automatic retries and state persistence. [Temporal](http://temporal.io/)
* **Saga Engine:** A lightweight, Postgres-backed executor for Node.js workflows. See https://github.com/Grafikui/saga_engine
* **node-sagas:** A library specifically for managing distributed transactions in Node.js. See https://github.com/SlavaPanevskiy/node-sagas
* **NestJS + Kafka:** Often used for custom choreography-based implementations.  See https://docs.nestjs.com/microservices/kafka
