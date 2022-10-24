# Service Taxonomy

The `Applinate` architecture separates your concerns into distinct service types used to encapsulate the volatility of different aspects of your system.

Starting with a traditional separation of concerns between presentation, logic, and storage, each layer may have one or more service types to facilitate the appropriate types of logic you need in a distributed, temporally decoupled, microservice framework.

  * _**Orchestrate:**_ Complete a unit of work (aka your use case) with code and by orchestrating other service building blocks.
  * _**Calculate:**_ Encapsulate reusable domain logic (used during orchestration).
  * _**Integrate:**_ Consume external systems outside your business logic (e.g., databases and external APIs).

On top of our service conventions, the bulk of `Applinate` provides you with reusable tools that any of your services can use, such as encryption, compression, messaging (pub-sub), caching, etc.

----
### Presentation Tier

`Applinate` does not deal with the presentation concerns, so you can use any front-end technology on top of the `Applinate` architecture.

The `Applinate` way of thinking about the presentation tier is any contract that deals directly with the presentation of your application to consumers.  This includes both your API endpoints (e.g., Rest or Grpc) and your UI code because with high-quality design they provide a model of your application. 

> Note: As an architectural principle, the underlying microservice framework should focus on modeling your business because it will change at a different rate than your application(s).  And you probably don't want button changes in your presentation tier blowing through your business logic like with monolithing code bases (that's the whole point of microservices--a separation of concerns).

The way to dispatch work from your presentation tier (API or UI) into your orchestration microservice is through a `client`.  And there are two primary modes of interaction with `orchestration` services.

* _**Commands:**_ Commands are dispatched similar to events and handled asynchronously out of band.
* _**Queries:**_  Queries follow the more traditional RPC (remote procedure call) and you will get a response with the query results.

----
### Logic Tier

We separate logic into two distinct service types for facilitating microservice development: `orchestration` services and `work` services.

#### Orchestration Services

Orchestration services handle incoming requests and orchestrate all sub-services to fulfill your use cases.

> Note: The majority of your business logic will likely be in orchestration services.

`Orchestration services` are purposefully stateless for scalability.

#### Calculation Services

Calculation services encapsulate reusable blocks of domain-specific logic.  `Calculation Services` are also intended to be stateless.

----
### Storage Layer

`Applinate` extends the traditional storage layer to include integrations with any external systems to your platform.  This includes external APIs and databases.

And, the aim is to help users to follow good architectural and design principles by bundling things that change together in a single service.

#### Integration Services

The integration services encapsulate the volatility of integration with external systems.

## Coupling rules

```mermaid
flowchart TD
    subgraph presentation
      VIEW_CLIENT 
      style VIEW_CLIENT fill:#ff0,color:#000
    end
    subgraph logic
      VIEW_CLIENT --> |queries| ORCHESTRATOR
      VIEW_CLIENT -.-> |commands| ORCHESTRATOR
      ORCHESTRATOR --> |orchestrates| INTEGRATOR
      ORCHESTRATOR --> |orchestrates| CALCULATOR 
      CALCULATOR --> |can use many| INTEGRATOR 

      style ORCHESTRATOR fill:#0f0,color:#000
      style CALCULATOR fill:#0f0,color:#000
      style INTEGRATOR fill:#0f0,color:#000
    end
    subgraph external
      INTEGRATOR --> |uses one or more | DATABASE
      INTEGRATOR --> |uses one or more | API

      style DATABASE fill:#0ff,color:#000
      style API fill:#0ff,color:#000
    end
    

```