# Adding Generellem to Your App

This article focuses on the ConsoleDemo project in the cloneable source code. Specifically, refer to the following files for the full code listings:

[Program.cs](https://github.com/generellem/generellem/blob/main/GenerellemConsole/Program.cs)

and

[GenerellemHostedService.cs](https://github.com/generellem/generellem/blob/main/GenerellemConsole/GenerellemHostedService.cs)

## Program.cs is `Main`

The applications starts in _Program.cs_. Here are the primary tasks we'll cover:

* Initializing the configuration
* Setting up the Inversion of Control (IoC) container
* Configuring the SQLite DB

> Follow the directions in [Getting Started](https://github.com/generellem/generellem/wiki/Getting-Started) to understand how to run _ConsoleDemo_.

### Initializing the configuration

When we talk about configuration, we mean where you get configuration information like connection strings, service keys, and any changeable piece of data that you don't want compiled into the code. For _ConsoleDemo_, we need _appSettings.json_, environment variables, and user secrets. Here's the `InitializeConfiguration` method, explaining the approach:

```C#
IHost InitializeConfiguration(string[] args)
{
    HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);

    builder.Configuration.Sources.Clear();

    IHostEnvironment env = builder.Environment;

    builder.Configuration
        .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
        .AddJsonFile($"appsettings.{env.EnvironmentName}.json", true, true)
        .AddEnvironmentVariables();

    ConfigureServices(builder.Services);

#if DEBUG
    builder.Configuration.AddUserSecrets<Program>();
#endif

    return builder.Build();
}

```

We're using the [.NET Generic Host](https://learn.microsoft.com/en-us/dotnet/core/extensions/generic-host?tabs=appbuilder), `HostApplicationBuilder`, which supports configuration, IoC, and app lifetime, to name a few capabilities. The `Configuration` property lets us add any type of configuration we want. In this example, we're using environment specific _appSettings_ as well as the ability to read configuration from the machine environment. What's important here is that this gives you the ability to add the configuration that you want and it works natively with Generellem via `IConfiguration`. For example, the code uses [.NET User Secrets](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/secure-net-microservices-web-applications/developer-app-secrets-storage), via `AddUserSecrets<Program>()`, for Azure service keys and passwords to keep them out of the development environment. In your Release deployments, you can use another configuration provider for these secrets.

In addition to the `Configuration` property, we use the `Services` property of `HostApplicationBuilder`, discussed next.

### Setting up the IoC Container

The `HostApplicationBuilder.Services` property exposes functionality to support IoC, the ability to specify dependencies to the code, rather than having the code explicitly instantiate types. The benefit of this is that the code is loosely coupled, easier to maintain, and makes testing via mocking simpler. The loosely coupled concept is a particularly important feature because it enables Generellem's [Plug-In Architecture](https://github.com/generellem/generellem/wiki/Architecture). I'll expand on that briefly, after we see the code:

```C#
void ConfigureServices(IServiceCollection services)
{
    services.AddHostedService<GenerellemHostedService>();

    services.AddTransient<GenerellemContext>();
    services.AddTransient<GenerellemOrchestratorBase, AzureOpenAIOrchestrator>();
    services.AddTransient<LlmClientFactory, LlmClientFactory>();

    services.AddTransient<IAzureSearchService, AzureSearchService>();
    services.AddTransient<IDocumentHashRepository, DocumentHashRepository>();
    services.AddTransient<IDocumentSourceFactory, DemoDocumentSourceFactory>();
    services.AddTransient<IHttpClientFactory, HttpClientFactory>();
    services.AddTransient<ILlm, AzureOpenAILlm>();
    services.AddTransient<IRag, AzureOpenAIRag>();
}
```

The `InitializeConfiguration` method calls `ConfigureServices(builder.Services)`, passing in the `Services` property instance, which is an `IServiceCollection` parameter, named `services`. Any types you add to `services` can be injected into the Generellem code via IoC. Essentially, this gives you the ability to plug-in any types you want, whether part of Generellem or your own custom implementation. The following table explains what each of these items are.

| Type | Purpose |
|--|--|
| GenerellemContext | Entity Framework (EF) DBContext for the SQLite DB. |
| GenerellemOrchestratorBase | Business logic for managing interactions between Retrieval Augmented Generation (RAG) and Large Language Model (LLM). It also has logic for DocumentSource ingestions (Note: we have a task to refactor this and separate these two concerns. |
| LlmClientFactory | Interface for creating LLM library instances. There isn't a guarantee that LLM libraries will have their own interfaces or even be testable and his helps abstract that and let use still have the ability to do unit tests. |
| IAzureSearchService | This is using Azure Cognitive Search as a Vector DB, supporting the RAG process |
| IDocumentHashRepository | We use an object called a `DocumentHash` to determine whether a document has changed since the last time we saw it. This repository is for DB CRUD operations on the _DocumentHash_ table. |
| IDocumentSourceFactory | Generellem supports any type of `IDocumentSource`, which defines a place where we find documents. Examples are `FileSystem` for Servers and LAN file systems and `Website` for an internal Web application. |
| IHttpClientFactory | We need to use `HttpClient` for communicating with Web artifacts and this lets us build unit tests without explicit `HttpClient` dependencies. |
| ILlm | This is the Large Language Model (LLM), such as Azure OpenAI. It provides the AI we use to respond to the user. |
| IRag | The Retrieval Augmented Generation (RAG) process is instrumental in getting an LLM to understand your documentation. |

You can use this code as-is and get value out of it right away. However, what this gives you is choice. Here are a few examples:

* Instead of using SQLite, you can use your own DB
* Instead of Cognitive Search, you can switch to another Vector DB
* Instead of Azure OpenAI, you can use Google Bart or Meta Llama

In fact, one of the goals of Generellem is to be a place to expand on all of these choices. We'll be adding more plug-ins in the future and welcome contributions from you. See the [Contributing](https://github.com/generellem/generellem/blob/main/CONTRIBUTING.md) docs for more information.

Another part of the initialization process is a SQLite DB, which we'll discuss next.

### Configuring the SQLite DB

We wrote the SQLite code so that you could just run the demo without thinking about it. We also used Entity Framework (EF), which has Migrations to auto-configure schema. Here's the code:

```C#
void ConfigureDB()
{
    using GenerellemContext ctx = new();

    ctx.Database.OpenConnection();
    ctx.Database.Migrate();
}
```

When instantiating `GenerellemContext` we want to dispose, with the `using` statement, the instance so we don't unnecessarily hold onto a DB connection. As you might guess, the `Database` property gives you the ability to manipulate the DB. `OpenConnection` is a little bit subtle because it also creates the DB if it doesn't already exist. This happens because the default connection string `Mode` parameter is `ReadWriteCreate`. You can verify this by peeking at the code in [`GenerellemContext`](https://github.com/generellem/generellem/blob/main/Generellem/Repository/GenerellemContext.cs).

Looking at the _Generellem_ project code, you'll also see an EF Core _Migrations_ folder. The call to `Migrate` uses the code in that folder.

That's how the app starts and the details of _Program.cs_. One of the statements you'll see at the top of _Program.cs_ is `await host.RunAsync(tokenSource.Token)`. You might wonder, "What is it running?". You might also wonder why we didn't list `GenerellemHostedService` in the table for services added in `ConfigureServices`. It's because there's a lot of interesting code in there that you'll need to know about and I dedicated an entire section to it, which you'll learn about next.

## `GenerellemHostedService` is the Driver

Coming soon...
