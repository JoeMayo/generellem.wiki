This article focuses on the ConsoleDemo project in the cloneable source code. Specifically, refer to the following files for the full code listings:

[Program.cs](https://github.com/generellem/generellem/blob/main/GenerellemConsole/Program.cs)

and

[GenerellemHostedService.cs](https://github.com/generellem/generellem/blob/main/GenerellemConsole/GenerellemHostedService.cs)

## Program.cs is `Main`

The application starts in _Program.cs_. Here are the primary tasks we'll cover:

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
    services.AddTransient<LlmClientFactory, LlmClientFactory>();

    services.AddTransient<IAzureSearchService, AzureSearchService>();
    services.AddTransient<IDocumentHashRepository, DocumentHashRepository>();
    services.AddTransient<IDocumentSourceFactory, DemoDocumentSourceFactory>();
    services.AddTransient<IGenerellemIngestion, Ingestion>();
    services.AddTransient<IGenerellemQuery, AzureOpenAIQuery>();
    services.AddTransient<IHttpClientFactory, HttpClientFactory>();
    services.AddTransient<ILlm, AzureOpenAILlm>();
    services.AddTransient<IRag, AzureOpenAIRag>();
}
```

The `InitializeConfiguration` method calls `ConfigureServices(builder.Services)`, passing in the `Services` property instance, which is an `IServiceCollection` parameter, named `services`. Any types you add to `services` can be injected into the Generellem code via IoC. Essentially, this gives you the ability to plug-in any types you want, whether part of Generellem or your own custom implementation. The following table explains what each of these items are.

| Type | Purpose |
|--|--|
| GenerellemContext | Entity Framework (EF) DBContext for the SQLite DB. |
| LlmClientFactory | Interface for creating LLM library instances. There isn't a guarantee that LLM libraries will have their own interfaces or even be testable and his helps abstract that and still have the ability to do unit tests. |
| IAzureSearchService | This is using Azure Cognitive Search as a Vector DB, supporting the RAG process. |
| IDocumentHashRepository | We use an object called a `DocumentHash` to determine whether a document has changed since the last time we saw it. This repository is for DB CRUD operations on the _DocumentHash_ table. |
| IDocumentSourceFactory | Generellem supports any type of `IDocumentSource`, which defines a place where we find documents. Examples are `FileSystem` for Servers and LAN file systems and `Website` for an internal Web application. |
| IGenerellemIngestion | Works with a configured set of document sources (places to get documents) and document types (e.g. Excel, PDF, Word) to pull content into the system (ingestion). |
| IGenerellemQuery | Handles getting a response back when the user asks a question (query). |
| IHttpClientFactory | We need to use `HttpClient` for communicating with Web artifacts and this lets us build unit tests without explicit `HttpClient` dependencies. |
| ILlm | This is the Large Language Model (LLM), such as Azure OpenAI. It provides the AI we use to respond to the user. |
| IRag | The Retrieval Augmented Generation (RAG) process is instrumental in getting an LLM to understand your documentation. |

You can use this code as-is and get value out of it right away. However, what this gives you is choice. Here are a few examples:

* Instead of using SQLite, you can use your own DB
* Instead of Cognitive Search, you can switch to another Vector DB
* Instead of Azure OpenAI, you can use Google Gemini or Meta Llama

In fact, one of the goals of Generellem is to be a place to expand on all of these choices. We'll be adding more plug-ins in the future and welcome contributions from you. See the [Contributing](https://github.com/generellem/generellem/blob/main/CONTRIBUTING.md) docs for more information.

Another part of the initialization process is a SQLite DB, which we'll discuss next.

### Configuring the SQLite DB

We wrote the SQLite code so that you could just run the demo without thinking about it. We also used Entity Framework (EF), which has Migrations to auto-configure schema. Here's the code:

```C#
void ConfigureDB()
{
    using GenerellemContext ctx = new();

    try
    {
        ctx.Database.OpenConnection();
        ctx.Database.Migrate();
    }
    catch (Exception)
    {
        Console.WriteLine("Migration is up-to-date.");
    }
}
```

When instantiating `GenerellemContext` we want to dispose, with the `using` statement, the instance so we don't unnecessarily hold onto a DB connection. As you might guess, the `Database` property gives you the ability to manipulate the DB. `OpenConnection` is a little bit subtle because it also creates the DB if it doesn't already exist. This happens because the default connection string `Mode` parameter is `ReadWriteCreate`. You can verify this by peeking at the code in [`GenerellemContext`](https://github.com/generellem/generellem/blob/main/Generellem/Repository/GenerellemContext.cs).

Looking at the _Generellem_ project code, you'll also see an EF Core _Migrations_ folder. The call to `Migrate` uses the code in that folder. The EF provider for SQLite throws if we call `Migrate` when the migration has already occurred, which is why we catch the exception.

That's how the app starts and the details of _Program.cs_. One of the statements you'll see at the top of _Program.cs_ is `await host.RunAsync(tokenSource.Token)`. You might wonder, "What is it running?". You might also wonder why we didn't list `GenerellemHostedService` in the table for services added in `ConfigureServices`. It's because there's a lot of interesting code in there that you'll need to know about and I dedicated an entire section to it, which you'll learn about next.

## `GenerellemHostedService` is the Driver

`GenerellemHostedService` implements `IHostedService`, which specifies `StartAsync` and `StopAsync` methods. Therefore, when the initialization code calls `host.RunAsync`, it calls `StartAsync` on `GenerellemHostedService` which is where we do two things: Ingest documents and let the user interact with the service. Here's the `StartAsync` method with some items removed to simplify this discussion:

```C#
    public async Task StartAsync(CancellationToken cancelToken)
    {
        await generellemIngestion.IngestDocumentsAsync(cancelToken);

        PrintBanner();

        await RunMainLoopAsync(cancelToken);
    }
```

As you can see, we ingest documents, print a banner to the user with an informative message, and then run a loop to interact with the user. Let's discuss document ingestion first.

### Document Ingestion

The first statement inside of `StartAsync` to `IngestDocumentsAsync` kicks off the ingestion process. This scans a document source, looking for supported documents to ingest into Generellem. These are the documents that you want Generellem to use in answering questions. Generally, you would want to perform this ingestion in a scheduled task that wakes up periodically to find new documents.

You specify which documents in a configuration file for the document source: _FileSystem.json_ for the `FileSystem` document source and _Website.json_ for the `Website` document source. Here are the examples in Generellem:

File System:

```JSON
[
  {
    "path": "..\\..\\..\\.."
  }
]
```

This is a JSON array of objects with `path` properties - one `path` property per object. This particular example assumes that you're running the app from an IDE, like Visual Studio, and you want to scan all of the files in the project. The Generellem project includes a _Documents_ folder with several supported document types. You can add as many path objects as you want to specify which files to ingest. The scan is recursive, so any directories/folders below the path are scanned.

Website:

```JSON
[
  {
    "url": "https://github.com/generellem/generellem/wiki"
  }
]
```

This is a JSON array of objects with `url` properties - one `url` property per object. This example scans the Generellem Wiki on GitHub. You specify the top-level URL and Generellem crawls the site recursively, treating each page as a separate document.

> Note: The current Website Document Source makes the assumption that the Website doesn't require login. We have an [issue](https://github.com/generellem/generellem/issues/114) to design extensibility points to address this. This will require some research and we appreciate feedback on what a good approach would be.

When the app runs, you'll see documents being ingested. You can verify this by visiting the Azure Cognitive Search resource that you configured during the [Getting Started](https://github.com/generellem/generellem/wiki/Getting-Started) process and visiting the index named `generellem-index`. Here's what it might look like for you:

![ConsoleDemoStartup](https://github.com/generellem/generellem/assets/6180567/9296c561-3404-4ac2-b346-a78f1359b3ea)

If we've already ingested a document, we don't ingest it again unless it has changed. That's what the SQLite DB `DocumentHashes` table is for - reducing the extra network overhead to optimize the ingestion process. Another task that `DocumentHashes` helps with is identifying previously ingested documents that have been deleted since the previous ingestion and deleting them from Azure Cognitive Search so that your index doesn't collect stale data.

The `StartAsync` method then calls `PrintBanner`, which you can observe in the image.

Finally, `StartAsync` calls `RunMainLoopAsync`, which we'll discuss next.

### Interacting With The User

As it's named, the `RunMainLoopAsync` method continuously loops, letting users ask a question and get an answer per iteration. Here's the code:

```C#
    async Task RunMainLoopAsync(CancellationToken cancelToken)
    {
        List<string> stopWords = ["abort", "adios", "bye", "chao", "end", "quit", "stop"];

        string? userInput;

        Queue<ChatMessage> chatHistory = new();

        do
        {
            Console.Write("generellem>");
            userInput = Console.ReadLine() ?? string.Empty;

            if (string.IsNullOrWhiteSpace(userInput) || stopWords.Contains(userInput))
                continue;

            string response = await generellemQuery.AskAsync(userInput, chatHistory, cancelToken);

            Console.WriteLine($"\n{response}\n");

            if (cancelToken.IsCancellationRequested)
                break;

        } while (!stopWords.Contains(userInput));
    }
```

The loop ends when the user enters one of the `stopWords`. 

The `chatHistory` queue is important here because Generellem uses that to create context for the current query. The assumption here is that the LLM will return more accurate results if it has the current history of questioning. It also assumes that history is related to the current question. We don't know that for sure because what if the user bounces around on topics, resulting in answers grounded in old context. To resolve that, you can add your own mechanism to clear history - maybe a "New Topic" button in your UI that clears the Queue, removing old context. There are a couple of categories of tradeoffs here: 

* Less context for potentially lower quality responses vs. more context for higher quality answers.
* Lower quality for unrelated context vs. high quality for relevant context.

>Note: Generellem currently manages this queue manually, capping it at the 5 most recent queries. We have an [issue](https://github.com/generellem/generellem/issues/70) open to refactor this. We will probably need some type of extensibility point to give you maximum flexibility in how to manage history because the strategy is likely to not be the same for different users. Your thoughts here are welcome.

Finally, we prompt the user, send the request via `AskAsync`, and print the response. Inside of `AskAsync` is where the magic happens. We're using a technique called Retrieval Augmented Generation (RAG). In a nutshell, the RAG process uses the ingested documents, builds a sophisticated prompt with context and documentation, and sends that to the Large Language Model (LLM). Besides history, the mechanics of this is something you don't need to dive into to get started. However, because of extensibility, you could write your own `IRag` plugin to manage the process too. As we go along, we'll add more plugins and continuously tweak the RAG processes to optimize Generellem quality.

That's it, just call `IngestDocumentsAsync` to ingest documents and `AskAsync` to get an LLM response.

## Summary

This article explains how to integrate Generellem into your application. Remember to follow the guidance in [Getting Started](https://github.com/generellem/generellem/wiki/Getting-Started) to set up your environment and resources.

The initialization process relies on the .NET `HostApplicationBuilder`, which we used for configuration and IoC. You have the ability to plug-in your own configuration and Generellem uses the `IConfiguration` interface to acces all configuration artifacts. Generellem also uses IoC, rather than direct type instantiation, to work with objects. This gives you the ability to replace components as you like, makes the application more maintainable, and supports the type of unit testing we're doing with mocking libraries.

After initialization, there are two major concepts to working with the library: ingesting documents and processing user input. This was a demo that included the ingestion process for every time the application runs. However, you can separate that into another background process that runs on a timer, separate from your app. All you need to do after that is collect a query from the user, call `AskAsync`, and show the response to the user. You might want to offer some mechanism for managing the history, which is a parameter for `AskAsync`, to clear out the context that Generellem constructs when communicating with the LLM.

On a final note, Generellem is still early. We're getting it out there as soon as possible so we can get feedback from people like you. Commenting on issues, participating in discussions, or just [DMing me on X](https://twitter.com/JoeMayo) is fine. We would love to hear how you use it and what you think. 