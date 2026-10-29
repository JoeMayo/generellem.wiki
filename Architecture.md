The current product shape is documented in the [README](https://github.com/JoeMayo/generellem/blob/main/README.md).

Register a profile with one call:

```csharp
services.AddGenerellem(GenerellemProfile.InMemory);
```

`InMemory`, `Sqlite`, `Ollama`, and `Azure` each implement the same search contract. The Azure profile uses Qdrant unless `Generellem:UseAzureSearch` is true, in which case it uses Azure AI Search.

A longer essay in the repository, [Architecture (demo only)](https://github.com/JoeMayo/generellem/blob/main/Documentation/Architecture%20(demo%20only).md), describes the original Azure-centered design. It is sample content for ingestion. It is not the current getting-started guide.
