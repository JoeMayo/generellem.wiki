Add the library and register a profile:

```csharp
services.AddGenerellem(GenerellemProfile.InMemory);
// or GenerellemProfile.Sqlite, Ollama, or Azure
```

Configuration, Azure user-secret names, and the search and rerank options are in the [Configure](https://github.com/JoeMayo/generellem/blob/main/README.md#configure) section of the README.

The console demo that shows this registration is [GenerellemConsole/Program.cs](https://github.com/JoeMayo/generellem/blob/main/GenerellemConsole/Program.cs).
