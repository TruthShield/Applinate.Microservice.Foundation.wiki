# Applinate Architecture Overview

The aim of `Applinate` is to provide a complete microservice development platform anyone can use with many of the core building blocks already done for you.

We are still building out tools, but with `Applinate` our ultimate goal is to give you everything you need to focus 100% on your business logic and presentation so you can completely avoid microservice plumbing code which is usally the most complex and biggest part (80%+) of most code bases which means you can move really fast and beat your competitors while keeping your options open for any future technology upgrades.

Structurally, `Applinate` uses a similar approach as the popular [MediatR](https://github.com/jbogard/MediatR) package for messaging, but helps you be more productive with more of a focus on microservice development and less on plumbing. 

`Applinate` provides a more prescriptive service taxonomy, more tooling, and conventions to separate your plumbing code from your business code.  

Also, `Applinate` aims to provide you with a complete library of reusable building blocks.  You should have less to figure out, less to code, and drastically reduce your cost and time to develop new products.

`Applinate` does not lock you in to any particular technology or tools.  For example, you can use the `Applinate.Encryption` nuget package to use our encryption libraries, or plug in whatever encryption library you want just by implementing the encryption interface.

### Tools

The majority of the `Applinate` code base consists of reusable tools used by business logic, clients, and other tools.

***
***

# Applinate Library

`Applinate` is a utility library with the common infrastructure elements needed to 
run the  app.

***

## Orchestration

With an `Applinate` system, your primary entry point for all use cases is an `Orchestrator` service.  Your `Client` only calls `Orchestrator` services and this initial call into your infrastructure code (logic tier) is where `Applinate` makes the distinction between dispatched commands and RPC-style queries.  Once you are 'inside' your logic tier, all services should use RPC-style requests (but you don't have to)

`Applinate` builds on the [Command Query Responsibility Segration (CQRS)](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs) pattern.  

All service calls are made with a request which has a defined response.  The CQRS pattern is achieved by having a special type of request that is not executed immediately, but instead dispatched for later execution: a command.

Any `Orchestrator` use case that mutates state should use the command pattern and be dispatched so your system follows an temporally decoupled event-based paradigm, it can scale, and be eventually consistent.

***
### Requests

All request messages implement the IReturn&lt;T&gt; interface. This is just a decorator interface with no implementation used to designate a class as a command that the system uses.

```csharp
public interface IReturn<TResult>{}
```

And, your response message class must implement `IHaveRequestStatus`

All request messages must also indicate the type of service they are handled by
- Orchestrator
- Calculator
- Integrator

example:

```csharp
[Service(ServiceType.Orchestration)]
public sealed class MyCommand:IReturn<MyCommandResponse>
{
  // payload here
}

public sealed class MyCommandResponse:IHaveRequestStatus
{
    // payload here
}
```

Next, you must define an executor for processing each request.  They must have a `Service` attribute and implement `IExecuteCommand<TArg, TResult>`.

> Note: We recommend separating your interfaces and implementation into different assemblies to keep your code base healthy (it's better for you long-term but is not requred).  Request handler classes can live in implementation assemblys with no public classes to help you avoid quality degredation, coupling, and long-term maintenance issues. 

```csharp
[Service(ServiceType.Orchestration)]
internal sealed class MyCommandExecutor : IExecuteCommand<MyCommand, MyCommandResult>
{
    public async Task<MyCommandResult> ExecuteAsync(
        MyCommand arg,
        CancellationToken cancellationToken = default)
    {
        // logic here

        // return MyCommandResult
    }
}

```

`Applinate` automatically wires your commands with the appropriate executor.  There is nothing else you need to do except follow the `Applinate` convention.

Here's an example of how you execuet a request:

```csharp
namespace MyNamespace
{
    using Applinate;

    public static class MyClass
    {
        public async Task MyMethod()
        {
            var myCommand = new MyCommand();

            var myCommandResponse = await myCommand.ExecuteAsync();

            // logic using myCommandResponse

        }
    }
}
```
***
### Dispatched Commands
Dispatched commands are used when you need to orchestrate a use case that will mutate data so that it can be executed in a separate process (think scalability).  The immediate return value `DispatchedCommandResponse` jsut indicates if your command was successfully dispatched, but does not tell you anything about the execution (unline queries).

> note: `Applinate` `Orchestration` services are the only recipients of dispatched commands used to execute use cases that mutate state.  However, dispatched commands can also be used to implement more advanced coreography patterns for long-running operations like the [saga](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga) pattern.  However, we recommend trying to keep your system simple because the Saga pattern adds considerable complexity, maintenance overhead, and makes it harder to rationalize about your system.

Dispatched commands are defined by commands that implement `ICommand`.

> note: `ICommand` is just a special case if `IReturn<TResponse>`

```csharp
public interface ICommand:IReturn<CommandResponse>{ }
```

example

```csharp

[Service(ServiceType.Orchestration)]
public sealed record MyDispatchedCommand : ICommand
{
    // payload
}

public static class MyClass
{
    public async Task MyMethod()
    {
        var myCommand = new MyDispatchedCommand();

        var myDispatchResponse = await myCommand.ExecuteAsync();

        // post-dispatch logic 

    }
}
```

> note: `Applinate` provides service event notifications so you can monitor request execution.


***
## Request Interception

In order to help align with to the [OPC (Open Closed Principle)](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle) and [SRP (Single Responsibility Principle)](https://en.wikipedia.org/wiki/Single-responsibility_principle), there are two extensions to requests that allow interception, or decoration of their behavior.

If you follow the conventions, `Applinate` will automatically inject the behavior it up when you execute the request.  There is nothing special you have to do to enable interception because it is built into the request execution pipeline.

***
### Proxy Interception

Proxy interception is used when there are specific Command/Response pairs you want to add behavior to.  In order to do this, you only have to create a class derived from `CommandInterceptorBase` and 

> Note: the `Intercept` attribute is optional, and used if you have multiple interceptors and need to specify the order of execution.

example
```csharp
[Intercept(1)]
public class MyInterceptor : CommandInterceptorBase<MyCommand, MyCommandResult>
{
    // this constructor must be present 
    public MyInterceptor(ExecuteDelegate<MyCommand, MyCommandResult> core) : base(core)
    {
    }

    // optional pre-processing override
    protected override Task<MyCommand> PreProces(MyCommand arg)
    {
        // replace or modify the command before execution

        var newArg = Modify(arg);        
        return base.PreProcess(newArg);
    }

    // optional post-processing override
    protected override Task<MyCommandResult> PostProces(MyCommandResult response)
    {
        // replace or modify the result after execution and continue
        var newResponse = Modify(response);
        return base.PostProcess(newResponse);
    }

    // optional complete override
    protected override async Task<MyTestCommandResult> Execute(MyCommand arg, CancellationToken cancellationToken)
    {
        // pre-processing

        // execute the base (or not)
        var result = await base.Execute(arg, cancellationToken);

        // post-processing

        return result;
    }
}

```

### Interception Factory

If you want to intercept **all** commands and inject behavior across your entire system (**every** command/response pair) you can use an interception factory.  

This is a less common use case, but extremely useful for broader aspects like logging or tracing.

In order to create a interception factory, you derive a class from `CommandInterceptorFactoryBase` and override the `ExecuteAsync<TArg, TResult>()` method.  This will be automatically be wired up and get called on every command execution.

> Note: the `Intercept` attribute is optional, and used if you have multiple interceptors and need to specify the order of execution.

```csharp

[Intercept(5)]
public class MyInterceptorFactory : CommandInterceptorFactoryBase
{
    public override async Task<TResult> ExecuteAsync<TArg, TResult>(ExecuteDelegate<TArg, TResult> next, TArg arg, CancellationToken cancellationToken)
    {
        // pre-process (optional)
        var newArg = Update(arg);

        // execute (or not)
        vr result = await base.ExecuteAsync(next, newArg, cancellationToken);

        // post-process (optional)
        var newResult = Update(result);

        return newResult;
    }
}

```

***
***
## System Taxonomy

The architecture consists of three core service types for your business logic.  `Applinate` is designed to help you encapsulate change in your code base over time (aka volatility based decomposition) by separating concerns of orchestration, calculation, and integration.

***

### Service Types

The broader system taxonomy consists of five main *types* of services (components).  These are the reusable building blocks for the system.

#### Orchestration Services

- Encapsulates the volatility of use cases and workflow logic. 
- this is the entry point for all calls

#### Calculation Services
- Encapsulated the volatility of reusable domain-specific reusable logic 
- coarse reusable components in specific to the business domain

#### Integration  Services

- encapsulates the volatility of physical storage or external services

#### Tool Services 

- Encapsulated the volatility of reusable logic not specific to any particular business domain


#### Client Tool

- the client tools used to call a manager
***

### Service Type Coupling Restrictions

There is a strict heirachy of coupling enforced at run-time. Anything not listed below is not allowed and will throw an exception:

* Client Tools - May Call
  * Tool services
  * Orchestration services
* Orchestration services - May call
  * Tool services
  * Calculation services
  * Integration services
  * other Orchestrator services (but this should be avoided unless absolutely necessasry)
* Calculation services - May call
  * Tool services
  * Integration services
* Tool services - May call
  * Tool services
 
 ***
 ***
 ## IOC (without DI)

Dependency Injection (DI) is one way to achine the [Inversion of Control (IOC)](https://en.wikipedia.org/wiki/Inversion_of_control) principle.  Hoever, it's not always the best way so `Applinate` gives you the option to achieve IOC without DI.

While `Applinate` does not prevent you from using DI, in order to avoid construtor bloat, unnessasry state, facilitate service testing, and reduce complexity you can use tools through a [provider model](https://www.codemag.com/article/0711081/The-Provider-Model), which is `Applinate`'s preferred method of achieving IOC.

 ***
 ***
## Initialization

todo: add docs
 ***
 ***
## Command Context

todo: add docs

 ***
 ***
## Structural Conventions

All services have an *.Abstractions assembly to surface their publicly available contracts.

All services have an implementation assembly where all types are internal and provide the backing functionality for their abstractions.


***
***


