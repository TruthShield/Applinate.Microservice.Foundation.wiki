# Applinate Architecture Overview

The aim of `Applinate` is to provide a complete microservice development platform anyone can use with many of the core building blocks already done for you.

Structurally, `Applinate` uses a similar approach as the popular [MediatR](https://github.com/jbogard/MediatR) package for messaging, but helps you be more productive with more of a focus on microservice development and less on plumbing.  

`Applinate` provides a more prescriptive service taxonomy, more tooling, and conventions to separate your plumbing code from your business code.  

Also, `Applinate` aims to provide you with a complete library of reusable building blocks.  You should have less to figure out, less to code, and drastically reduce your cost and time to develop new products.

And without locking you in to any particular technology.  For example, you can use the `Applinate.Encryption` nuget package to use our encryption libraries, or plug in whatever encryption library you want just by implementing the encryption interface.

### Tools

The majority of the `Applinate` code base is reusable tools for every service type.

# Applinate.Core

this is a utility library with the common infrastructure elements needed to 
run the  app.

* [CQRS](#CQRS)
  * [Commands](#CQRS-commands)

***
***

<a name="CQRS"></a>
## CQRS

The system is designed from the [Command Query Responsibility Segration (CQRS)](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs) pattern.  

All service calls are made with a command which has a defined response.  A query is also a command, so everything revolves around the command concept.

The CQRS pattern is met by having a special type of command that is not executed immediately, but instead dispatched for later execution.  Any `Orchestrator` command that mutates data should be dispatched.

<a name="CQRS-commands"></a>
***
### Commands

All commands implement the IReturn&lt;T&gt; interface. This is just a decorator interface with no implementation used to designate a class as a command that the system uses.

```csharp
public interface IReturn<TResult>{}
```

all commands must also indicate what type of service they belong to
- Orchestrator
- Calculator
- Integrator

example:

```csharp
[CommandContext(CommandType.Orchestrator)]
public sealed class MyCommand:IReturn<MyCommandResponse>
{
  // payload here
}

public sealed class MyCommandResponse
{
    // payload here
}
```
There must be a command executor defined for processing each command.  Handlers are internal classes in the implementation assembly with a `CommandContext` attribute that implement `IExecuteCommand<TArg, TResult>`.

```csharp
[CommandContext(CommandType.Orchestrator)]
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

The system automatically wires the commands with the executor.  There is nothing else needed except following the convention above.

Commands can be executed with the following code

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
Dispatched commands are used to dispatch a request to mutate data so that it can be executed later.  The immediate return value `DispatchedCommandResponse` is just an indication if the command was successfully dispatched.

> note: In the system taxonomy `Orchestrator` services are generally the only recipients of dispatched commands and they are used to execute primary business use cases.  However, dispatched commands can also be used to imlement mor advanced coreography patterns like the [saga](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga) pattern.

Dispatched commands are defined by commands that implement `IDispatchedCommand`.

> note: `IDispatchedCommand` is just a special case if `IReturn<TResponse>`

```csharp
public interface IDispatchedCommand:IReturn<DispatchedCommandResponse>{ }
```

example

```csharp

[CommandContext(CommandType.Orchestrator)]
public sealed record MyDispatchedCommand : IDispatchedCommand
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

> note: dispatched commands will generally return other messages with server as event notifications


***
## Command Interception

In order to help align with to the [OPC (Open Closed Principle)](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle) and [SRP (Single Responsibility Principle)](https://en.wikipedia.org/wiki/Single-responsibility_principle), there are two extensions to command that allow interception, or decoration of their behavior.

If you follow the conventions, the system will automatically inject the behavior it up when you execute the command.  There is nothing special you have to do to enable interception because it is built into command execution.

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

If you want to intercept **all** commands and inject behavior across the entire system (**every** command/response pair) you can use an interception factory.  

This is a less common use case, but extremely useful for broader aspects like logging.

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

The architecture consists of four service types with the intent of
encapsulating volatility (change).

***

### Service Types

The system taxonomy consists of five main *types* of services (components).  These are the reusable building blocks for the system.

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

There is a strict heirachy of coupling enforced at run-time. Anything not listed below is not allowed so only the following are valid:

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

 Dependency injection (DI) is not the only, (or best way) to achine the [Inversion of Control (IOC)](https://en.wikipedia.org/wiki/Inversion_of_control) principle.

 In order to avoid construtor bloat, unnessasry state, and reduce complexity most core capabilites are exposed using the [provider model](https://www.codemag.com/article/0711081/The-Provider-Model), which is the `Applinage` preferred method of achieving IOC in this system.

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


