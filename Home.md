# Applinate Architecture Overview

The aim of `Applinate` is to provide a complete microservice development platform anyone can use with many of the core building blocks already done for you.

Structurally, `Applinate` uses a similar approach as the popular [MediatR](https://github.com/jbogard/MediatR) package for messaging, but helps you be more productive with more of a focus on microservice development and less on plumbing.  

`Applinate` provides a more prescriptive service taxonomy, more tooling, and conventions to separate your plumbing code from your business code.  

Also, `Applinate` aims to provide you with a complete library of reusable building blocks.  You should have less to figure out, less to code, and drastically reduce your cost and time to develop new products.

And without locking you in to any particular technology.  For example, you can use the `Applinate.Encryption` nuget package to use our encryption libraries, or plug in whatever encryption library you want just by implementing the encryption interface.



### Tools

The majority of the `Applinate` code base is reusable tools for every service type.

#### Encryption

```csharp
public class X{}
```


