# Service Taxonomy

The `Applinate` architecture separates your concerns into distinct service types used to encapsulate the volatility of different aspects of your system.

Starting with a traditional separation of concerns between presentation, logic, and storage, each layer may have one or more service types to facilitate the appropriate types of logic you need in a distributed, temporally decoupled, microservice framework.

  * Orchestrate: Complete a unit of work (aka your use case) with code and by orchestrating other service building blocks.
  * Calculate: Encapsulate reusable domain logic (used during orchestration).
  * Integrate: Bridge external systems outside your business logic (such as databases and external APIs).

On top of our service conventions, the bulk of `Applinate` provides you with reusable tools that any of your services can use, such as encryption, compression, messaging (pub-sub), caching, etc.

----
### Presentation Tier

`Applinate` does not deal with the presentation concerns, so you can use any front-end technology on top of the `Applinate` architecture.

The way to dispatch work from your presentation tier (API or UI) into your orchestration microservice is through a `client`.  And there are two primary modes of interaction with `orchestration` services.

* Commands: Commands are dispatched similar to events and handled asynchronously out of band.
* Queries:  Queries follow the more traditional RPC (remote procedure call) and you will get a response with the query results.

----
### Logic Tier

We separate logic into two distinct service types for facilitating microservice development: `orchestration` services and `work` services.

#### Orchestration Services

Orchestration services handle incoming requests and orchestrate all sub-services to fulfill your use cases.

> Note: The majority of your business logic will likely be in orchestration services.

`Orchestration services` are purposefully stateless for scalability.

#### Work Services

Work services encapsulate reusable blocks of domain-specific logic.  `Work Services` are also intended to be stateless.

----
### Storage Layer

`Applinate` extends the traditional storage layer to include integrations with any external systems to your platform.  This includes external APIs and databases.

And, the aim is to help users to follow good architectural and design principles by bundling things that change together in a single service.

#### Integration Services

The integration services encapsulate the volatility of integration with external systems.