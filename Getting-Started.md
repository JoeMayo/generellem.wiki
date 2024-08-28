This document explains the fastest way to try out Generellem. It's a Console application that automatically ingests sample documents and then lets you ask questions about those documents. You can visit the [Documentation](https://github.com/JoeAtGenerellem/generellem/tree/main/Documentation) folder to see what Generellem knows about and ask questions based on the contents of those documents.

## System Requirements

TLDR;

* Install .NET 8
* Create an Azure account
* Set up Azure OpenAI to use your own data
* Configure the app
* Run the app

## Install .NET 8

This project is starting off on .NET 8. You can use the Visual Studio Installer if you're on VS 2022 17.9 or later. Otherwise, you can download from the [.NET SDK downloads site](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks).

> The current code runs on Windows 11, MacOS, and Linux.

## Create an Azure Account

If you don't have an Azure account, you can create a free account. However, after signing up for Azure, you need to switch your account to at least a Pay-As-You-Go subscription in order to create an Azure OpenAI Service and AI Search Service.

> Note: We have plans to build plug-ins to local resources so that Azure will be optional in the future.

### Create and deploy an Azure OpenAI Service

You need to request access to [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service/?ef_id=_k_a4578697e1581def1341e3cc762550a4_k_&OCID=AIDcmm5edswduu_SEM__k_a4578697e1581def1341e3cc762550a4_k_&msclkid=a4578697e1581def1341e3cc762550a4).

> Currently, you need to use a business email account to request access to Azure OpenAI. It can take up to 1 business day or longer to gain access.

Once you have access, use Microsoft's guidance to [Create and deploy an Azure OpenAI Service resource](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/create-resource?pivots=web-portal). In the Azure OpenAI Studio, deploy these two models:
* `gpt-35-turbo`
* `text-embedding-ada-002`

Gather the following keys/values during this step:

* Azure OpenAI Key: Find this in the Azure Portal, on your Azure OpenAI Service resource's **Keys and Endpoints** page.
* Azure OpenAI Endpoint Name: Find this in the Azure Portal, on your Azure OpenAI Service resource's **Keys and Endpoints** page.
* Azure OpenAI Deployment Name: Find this in the Azure OpenAI Studio. It's what you entered in as the Deployment Name for your `gpt-35-turbo` model.
* Azure OpenAI Embedding Name: Find this in the Azure OpenAI Studio. It's what you entered in as the Deployment Name for your `text-embedding-ada-002` model.

### Create an Azure AI Search Service

In your Azure Portal, create an AI Search Service resource. You can use the Free pricing tier.

Gather the following keys/values:

* Admin API key for the Search service: Find this on the **Keys** page of the AI Search Service.
* Search service endpoint URL: Find this in the **Url** field on the  **Overview** page AI Search Service. 

## Configure the app

The current sample uses the following Environment variables for configuration:

| Environment Variable | Value Source |
|--|--|
| GenerellemAzSearchServiceAdminApiKey | Admin API key for the Search service, created during the Set up Azure OpenAI to use your own data process. |
| GenerellemAzSearchServiceEndpoint | Search service endpoint URL, created during the Set up Azure OpenAI to use your own data process. |
| GenerellemAzSearchServiceIndex | Search service index name, you should pick a name you want to use and Generellem will create that index for you, with that name. |
| GenerellemAzOpenAIApiKey | Azure OpenAI Key, created during the Azure OpenAI creation process. |
| GenerellemAzOpenAIDeploymentName | Azure OpenAI Deployment Name, created during the Azure OpenAI creation process when deploying a `gpt-35-turbo` model. |
| GenerellemAzOpenAIEmbeddingName | Azure OpenAI Embedding Name, created during the Azure OpenAI creation process when deploying a text-embedding-ada-002 model. |
| GenerellemAzOpenAIEndpointName | Azure OpenAI Endpoint URL, created during the Azure OpenAI creation process. |

> You can use the Control Panel in Windows to add these Environment variables.

In the `GenerellemConsole` project, open `FileSystem.json` and add a valid file system path on your computer. You don't need to add files to the path at this time as the demo will work anyway.

Similarly, open `Website.json` and add a valid URL for a website page that you would like to ingest. For this demo, you don't need to add anything as it will scan the Generellem Wiki main page by default.

> You'll receive an exception if the paths in `FileSystem.json` or `Website.json` don't exist.

Generellem will ingest these folders/websites and you'll be able to query any of their content.

### Run the app 

If you're using Visual Studio, run the `GenerellemConsole` app.

If you're using VS code, open a command line, navigate to the `GenerellemConsole` folder, and type this:

```
$ dotnet run
```

## Final Thoughts

If you run into problems with this process, go to [Discussions/Q & A](https://github.com/generellem/generellem/discussions/categories/q-a) to see if someone else has had the problem too. If not, please ask the question as others can benefit too.

If you know there's a bug with the process or a better way to explain it, open a new [Issue](https://github.com/generellem/generellem/issues) if an Issue hasn't been opened yet. You're welcome to volunteer to fix the issue too.

Follow [Joe Mayo](https://twitter.com/JoeMayo) on X
