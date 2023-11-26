The current Getting Started example is a console application. Essentially, it sends a request to Azure OpenAI, asking "What is Generative AI?" and prints the response.

> Note: This project is very new - you should think of it as an alpha version (though it isn't even versioned yet). This page will evolve over time and is based on what the current available technology is.

## System Requirements

TLDR;

* Install .NET 8
* Create an Azure OpenAI account
* Set up Azure OpenAI to use your own data
* Configure the app
* Run the app

## Install .NET 8

This project is starting off on .NET 8. You can use the Visual Studio Installer if you're on VS 2022 17.9 or later. Otherwise, you can download from the [.NET SDK downloads site](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks).

> The current code runs on Windows 11. It should run on Linux and MacOS, though we haven't tested it there yet.

### Create an Azure OpenAI account

You need to request access to [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service/?ef_id=_k_a4578697e1581def1341e3cc762550a4_k_&OCID=AIDcmm5edswduu_SEM__k_a4578697e1581def1341e3cc762550a4_k_&msclkid=a4578697e1581def1341e3cc762550a4). If you don't have an Azure account, you can request a free trial.

Once you're in, you can use Microsoft's guidance to [Create and deploy an Azure OpenAI Service resource](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/create-resource?pivots=web-portal). When deploying a model, select two models to deploy: `gpt-35-turbo` and `text-embedding-ada-002`.

While going through the setup process, get a copy of the following keys/values when they're available:

* Azure OpenAI Key
* Azure OpenAI Deployment Name
* Azure OpenAI Embedding Name
* Azure OpenAI Endpoint Name

## Set up Azure OpenAI to use your own data

Microsoft's service for using your own data is in preview and has bugs. Nevertheless, the current sample requires it to be there. Follow the steps in [Azure OpenAI on your data (preview)](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/use-your-data?tabs=ai-search) to set it up. 

While going through the setup process, get a copy of the following keys/values when they're available:

* Blob connection string
* Blob container name - create the container if it doesn't exist
* Admin API key for the Search service
* Search service endpoint URL
* Search service indexer name

## Configure the app

The current sample uses the following Environment variables for configuration:


| Environment Variable | Value Source |
|--|--|
| GenerellemBlobConnectionString | Blob connection string, created during the Set up Azure OpenAI to use your own data process |
| GenerellemBlobContainer | Blob container name, created during the Set up Azure OpenAI to use your own data process |
| GenerellemSearchServiceAdminApiKey | Admin API key for the Search service, created during the Set up Azure OpenAI to use your own data process |
| GenerellemSearchServiceEndpoint | Search service endpoint URL, created during the Set up Azure OpenAI to use your own data process |
| GenerellemSearchServiceIndexer | Search service indexer name, created during the Set up Azure OpenAI to use your own data process |
| OPENAI_API_KEY | Azure OpenAI Key, created during the Azure OpenAI creation process |
| OPENAI_DEPLOYMENT_NAME | Azure OpenAI Deployment Name, created during the Azure OpenAI creation process when deploying a gpt-35-turbo model |
| OPENAI_EMBEDDING_NAME | Azure OpenAI Embedding Name, created during the Azure OpenAI creation process when deploying a text-embedding-ada-002 model |
| OPENAI_ENDPOINT_NAME | Azure OpenAI Endpoint URL, created during the Azure OpenAI creation process |

Also, open `FileSystem.json` in the `GenerellemConsole` project and ensure you have a valid file system path on your computer. 

> You'll receive an exception if the path in `FileSystem.json` doesn't exist.

You don't need to add files to this path at this time as the demo will work anyway. The eventual plan is that any files in the listed paths are what Azure OpenAI will use to answer your questions. We aren't there yet.

### Run the app 

If you're using Visual Studio, run the `GenerellemConsole` app.

If you're using VS code, open a command-line, navigate to the `GenerellemConsole` folder, and type this:

```
$ dotnet run
```

## Final Thoughts

If you run into problems with this process, go to [Discussions/Q & A](https://github.com/generellem/generellem/discussions/categories/q-a) to see if someone else has had the problem too. If not, please ask the question as others can benefit too.

If you know there's a bug with the process or a better way to explain it, open a new [Issue](https://github.com/generellem/generellem/issues) if an Issue hasn't been opened yet. You're welcome to volunteer to fix the issue too.

As always, feedback is welcome. 😊
