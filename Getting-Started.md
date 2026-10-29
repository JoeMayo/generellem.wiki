The fastest way to try Generellem is the console demo. It targets .NET 10 and runs on Linux, macOS, and Windows. You do not need Azure.

## Try it

```bash
git clone https://github.com/JoeMayo/generellem
cd generellem/GenerellemConsole
dotnet run
```

The first run ingests documents from the repository. `bin`, `obj`, and `.git` are skipped. When the banner says `Profile: InMemory`, ask:

```text
generellem> How do I contribute to Generellem?
```

The answer is an extractive quote from the repo, followed by a Sources list. InMemory and Sqlite do not call a chat model. Type `quit` to exit.

The rest of the setup — profiles, run modes, configuration, and Azure keys — is in the [README](https://github.com/JoeMayo/generellem/blob/main/README.md).

## Profiles

| Profile | Command | What you need |
|---------|---------|----------------|
| InMemory (default) | `dotnet run` | Nothing |
| Sqlite | `dotnet run -- --profile Sqlite` | Nothing. Vectors persist in SQLite. |
| Ollama | `dotnet run -- --profile Ollama` | Ollama, `llama3.2`, and `nomic-embed-text` |
| Azure | `dotnet run -- --profile Azure` | Azure OpenAI, plus Qdrant or Azure AI Search |

## Azure, when you want it

Azure is optional. From `GenerellemConsole`, set user secrets. Names must be non-blank.

```bash
dotnet user-secrets set GenerellemAzOpenAIApiKey "<key>"
dotnet user-secrets set GenerellemAzOpenAIEndpointName "<endpoint>"
dotnet user-secrets set GenerellemAzOpenAIDeploymentName "<chat-deployment>"
dotnet user-secrets set GenerellemAzOpenAIEmbeddingName "<embedding-deployment>"
dotnet user-secrets set GenerellemQdrantEndpoint "<endpoint>"
dotnet user-secrets set GenerellemQdrantApiKey "<key>"
dotnet user-secrets set GenerellemQdrantCollection "<collection>"
```

Deployment names are yours. Set `EmbeddingDimensions` to match the embedding model (1536 for `text-embedding-ada-002`). For the Qdrant service in `docker-compose.yml`, the endpoint is `http://localhost:6334`. Set `Generellem:UseAzureSearch` to `true` and provide `GenerellemAzSearchServiceEndpoint`, `GenerellemAzSearchServiceAdminApiKey`, and `GenerellemAzSearchServiceIndex` when you want Azure AI Search instead of Qdrant.

```bash
dotnet run -- --profile Azure
```

Questions about this page go in [Discussions](https://github.com/JoeMayo/generellem/discussions). Bugs go in [Issues](https://github.com/JoeMayo/generellem/issues).
