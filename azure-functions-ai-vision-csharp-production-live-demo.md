# Azure AI Vision Live Demo — C# / .NET 10 Only Production Guide

> Live demo guide  
> Language: **C# / .NET 10**  
> Hosting: **Azure Functions Flex Consumption**  
> Trigger: **Event Grid-based Blob Trigger**  
> Services: Azure Blob Storage + Azure Event Grid + Azure Functions + Azure AI Vision

---

## Purpose

This file is for the **live Azure demo only**.

It does **not** include any local emulator workflow or additional language implementations.

It includes only the production/live-demo flow:

```text
Upload image to Azure Blob Storage
→ BlobCreated event
→ Azure Event Grid
→ Azure Function
→ Azure AI Vision
→ Application Insights logs
```

---

## Table of Contents

- [1. Install Required Tools](#1-install-required-tools)
- [2. Login to Azure](#2-login-to-azure)
- [3. Set Demo Variables](#3-set-demo-variables)
- [4. Create or Reuse Azure AI Vision](#4-create-or-reuse-azure-ai-vision)
- [5. Create Azure Storage](#5-create-azure-storage)
- [6. Create the C# .NET 10 Function Project](#6-create-the-c-net-10-function-project)
- [7. Replace Project Files](#7-replace-project-files)
- [8. Create the Function App on Flex Consumption](#8-create-the-function-app-on-flex-consumption)
- [9. Deploy the Function](#9-deploy-the-function)
- [10. Configure Event Grid](#10-configure-event-grid)
- [11. Run the Live Demo](#11-run-the-live-demo)
- [12. View Logs, Caption, and Tags](#12-view-logs-caption-and-tags)
- [13. Troubleshooting](#13-troubleshooting)
- [14. Clean Up](#14-clean-up)

---

# 1. Install Required Tools

Install these before the live demo.

| Tool | Purpose | Link |
|---|---|---|
| Visual Studio Code | Code editor | https://code.visualstudio.com/download |
| .NET 10 SDK | Build the Azure Function | https://dotnet.microsoft.com/en-us/download/dotnet/10.0 |
| Azure CLI | Create and manage Azure resources | https://learn.microsoft.com/en-us/cli/azure/install-azure-cli |
| Azure Functions Core Tools v4 | Create and deploy Azure Functions | https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local |
| Node.js LTS | Needed to install Core Tools through npm if not already installed | https://nodejs.org/ |

## Windows 11 Quick Install

Open PowerShell:

```powershell
winget install --exact --id Microsoft.VisualStudioCode
winget install --exact --id Microsoft.DotNet.SDK.10
winget install --exact --id Microsoft.AzureCLI
winget install --exact --id OpenJS.NodeJS.LTS
```

Close and reopen PowerShell.

Install Azure Functions Core Tools:

```powershell
npm install -g azure-functions-core-tools@4 --unsafe-perm true
```

Verify:

```powershell
code --version
dotnet --version
az --version
func --version
node --version
npm --version
```

---

# 2. Login to Azure

```powershell
az login
```

If browser login does not work:

```powershell
az login --use-device-code
```

Check the active subscription:

```powershell
az account show --output table
```

If needed, select the correct subscription:

```powershell
az account list --output table
az account set --subscription "<subscription-id-or-name>"
```

---

# 3. Set Demo Variables

Use a single suffix for all live-demo resources.

```powershell
$rg = "rg-workshop"
$location = "westeurope"
$suffix = Get-Random

$storage = "stworkshop$suffix"
$func = "func-workshop-$suffix"
$vision = "cv-workshop-$suffix"
$visionRg = $rg
```

Create the resource group:

```powershell
az group create `
  --name $rg `
  --location $location
```

---

# 4. Create or Reuse Azure AI Vision

The Function needs:

```text
VISION_ENDPOINT
VISION_KEY
```

## 4.1 Check Existing Computer Vision Resources

Azure allows only one free `F0` Computer Vision resource per subscription.

```powershell
az cognitiveservices account list `
  --query "[?kind=='ComputerVision'].{Name:name, ResourceGroup:resourceGroup, Location:location, Sku:sku.name, Endpoint:properties.endpoint}" `
  --output table
```

If an existing resource appears, reuse it:

```powershell
$vision = "<existing-vision-resource-name>"
$visionRg = "<existing-resource-group-name>"
```

Then get endpoint and key:

```powershell
$visionEndpoint = az cognitiveservices account show `
  --name $vision `
  --resource-group $visionRg `
  --query properties.endpoint `
  --output tsv

$visionKey = az cognitiveservices account keys list `
  --name $vision `
  --resource-group $visionRg `
  --query key1 `
  --output tsv

$visionEndpoint
```

The endpoint must look like:

```text
https://<resource-name>.cognitiveservices.azure.com/
```

## 4.2 Create New Free F0 Vision Resource

Only run this if no existing Computer Vision resource is available.

```powershell
az cognitiveservices account create `
  --name $vision `
  --resource-group $visionRg `
  --kind ComputerVision `
  --sku F0 `
  --location $location `
  --yes
```

Get endpoint and key:

```powershell
$visionEndpoint = az cognitiveservices account show `
  --name $vision `
  --resource-group $visionRg `
  --query properties.endpoint `
  --output tsv

$visionKey = az cognitiveservices account keys list `
  --name $vision `
  --resource-group $visionRg `
  --query key1 `
  --output tsv

$visionEndpoint
```

## 4.3 If F0 Creation Fails

If you see:

```text
CanNotCreateMultipleFreeAccounts
```

check soft-deleted resources:

```powershell
az cognitiveservices account list-deleted --output table
```

If needed, purge only if you are sure the deleted resource is not needed:

```powershell
az cognitiveservices account purge `
  --name "<deleted-resource-name>" `
  --resource-group "<deleted-resource-group-name>" `
  --location "<deleted-resource-location>"
```

Alternative:

```text
Use S1 instead of F0, but S1 can incur charges.
```

---

# 5. Create Azure Storage

Create the Storage Account used by:

```text
Azure Functions runtime
Blob uploads
Event Grid topic
```

```powershell
az storage account create `
  --name $storage `
  --resource-group $rg `
  --location $location `
  --sku Standard_LRS `
  --kind StorageV2
```

Get the connection string:

```powershell
$conn = az storage account show-connection-string `
  --name $storage `
  --resource-group $rg `
  --query connectionString `
  --output tsv
```

Create the `images` container:

```powershell
az storage container create `
  --name images `
  --connection-string $conn
```

---

# 6. Create the C# .NET 10 Function Project

Use a clean folder:

```powershell
mkdir C:\dev -Force
cd C:\dev

func init ImageAnalyzerLiveDemo --worker-runtime dotnet-isolated --target-framework net10.0
cd ImageAnalyzerLiveDemo

func new --name ImageAnalyzerFunction --template "Blob trigger"
```

From now on, run project commands from:

```text
C:\dev\ImageAnalyzerLiveDemo
```

---

# 7. Replace Project Files

This section puts the project into a known-good live-demo state.

---

## 7.1 Replace `ImageAnalyzerLiveDemo.csproj`

```powershell
@'
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <AzureFunctionsVersion>v4</AzureFunctionsVersion>
    <OutputType>Exe</OutputType>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Azure.AI.Vision.ImageAnalysis" Version="1.0.0" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="2.52.0" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs" Version="6.8.0" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker.Sdk" Version="2.0.5" OutputItemType="Analyzer" PrivateAssets="all" />
  </ItemGroup>

</Project>
'@ | Set-Content -Path .\ImageAnalyzerLiveDemo.csproj -Encoding utf8
```

---

## 7.2 Replace `Program.cs`

```powershell
@'
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);

builder.Build().Run();
'@ | Set-Content -Path .\Program.cs -Encoding utf8
```

They require additional packages and are not needed for this Blob Trigger demo.

---

## 7.3 Replace `ImageAnalyzerFunction.cs`

Use a **single-quoted PowerShell here-string**: `@' ... '@`.

```powershell
@'
using Azure;
using Azure.AI.Vision.ImageAnalysis;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs;
using Microsoft.Extensions.Logging;

namespace ImageAnalyzerLiveDemo;

public class ImageAnalyzerFunction
{
    private readonly ILogger<ImageAnalyzerFunction> _logger;
    private readonly ImageAnalysisClient _visionClient;

    public ImageAnalyzerFunction(ILogger<ImageAnalyzerFunction> logger)
    {
        _logger = logger;

        var endpoint = Environment.GetEnvironmentVariable("VISION_ENDPOINT")?.Trim();
        var key = Environment.GetEnvironmentVariable("VISION_KEY")?.Trim();

        if (string.IsNullOrWhiteSpace(endpoint))
        {
            throw new InvalidOperationException(
                "VISION_ENDPOINT is missing. Expected: https://<resource-name>.cognitiveservices.azure.com/");
        }

        if (!Uri.TryCreate(endpoint, UriKind.Absolute, out var endpointUri) ||
            endpointUri.Scheme != Uri.UriSchemeHttps)
        {
            throw new InvalidOperationException(
                $"VISION_ENDPOINT is not a valid HTTPS URL. Current value: '{endpoint}'.");
        }

        if (string.IsNullOrWhiteSpace(key))
        {
            throw new InvalidOperationException("VISION_KEY is missing.");
        }

        _visionClient = new ImageAnalysisClient(
            endpointUri,
            new AzureKeyCredential(key));
    }

    [Function("ImageAnalyzerFunction")]
    public async Task Run(
        [BlobTrigger(
            "images/{name}",
            Source = BlobTriggerSource.EventGrid,
            Connection = "AzureWebJobsStorage")]
        Stream imageStream,
        string name)
    {
        _logger.LogInformation("Function triggered.");
        _logger.LogInformation("Processing image: {Name}", name);

        var result = await _visionClient.AnalyzeAsync(
            BinaryData.FromStream(imageStream),
            VisualFeatures.Caption | VisualFeatures.Tags);

        if (result.Value.Caption is not null)
        {
            _logger.LogInformation(
                "Caption: {Caption} ({Confidence:P0})",
                result.Value.Caption.Text,
                result.Value.Caption.Confidence);
        }

        var tags = result.Value.Tags?.Values?.OrderByDescending(t => t.Confidence).ToList();

        _logger.LogInformation("Tags count: {Count}", tags?.Count ?? 0);

        if (tags is not null)
        {
            foreach (var tag in tags)
            {
                _logger.LogInformation(
                    "Tag: {Tag} ({Confidence:P0})",
                    tag.Name,
                    tag.Confidence);
            }
        }

        _logger.LogInformation("Image processing completed.");
    }
}
'@ | Set-Content -Path .\ImageAnalyzerFunction.cs -Encoding utf8
```

Check that quotes were not corrupted:

```powershell
Select-String -Path .\ImageAnalyzerFunction.cs -Pattern '""'
```

This should return nothing.

---

## 7.4 Replace `host.json`

```powershell
@'
{
  "version": "2.0",
  "logging": {
    "logLevel": {
      "default": "Information",
      "Function": "Information",
      "Function.ImageAnalyzerFunction": "Information"
    }
  }
}
'@ | Set-Content -Path .\host.json -Encoding utf8
```

---

## 7.5 Build

```powershell
Get-Process dotnet,func,MSBuild,VBCSCompiler -ErrorAction SilentlyContinue |
  Stop-Process -Force

dotnet restore .\ImageAnalyzerLiveDemo.csproj --force-evaluate

dotnet build .\ImageAnalyzerLiveDemo.csproj `
  /nr:false `
  -p:UseSharedCompilation=false
```

---

# 8. Create the Function App on Flex Consumption

```powershell
az functionapp create `
  --resource-group $rg `
  --name $func `
  --storage-account $storage `
  --flexconsumption-location $location `
  --runtime dotnet-isolated `
  --runtime-version 10.0
```

Set required app settings:

```powershell
az functionapp config appsettings set `
  --name $func `
  --resource-group $rg `
  --settings `
    AzureWebJobsStorage="$conn" `
    VISION_ENDPOINT="$visionEndpoint" `
    VISION_KEY="$visionKey"
```

Verify that `VISION_ENDPOINT` and `VISION_KEY` are not empty:

```powershell
az functionapp config appsettings list `
  --name $func `
  --resource-group $rg `
  --query "[?name=='AzureWebJobsStorage' || name=='VISION_ENDPOINT' || name=='VISION_KEY'].[name,value]" `
  --output table
```

---

# 9. Deploy the Function

From the project folder:

```powershell
cd C:\dev\ImageAnalyzerLiveDemo

func azure functionapp publish $func
```

Verify that Azure sees the Function:

```powershell
az functionapp function list `
  --name $func `
  --resource-group $rg `
  --output table
```

Expected:

```text
ImageAnalyzerFunction
```

Restart the Function App:

```powershell
az functionapp restart `
  --name $func `
  --resource-group $rg
```

---

# 10. Configure Event Grid

Flex Consumption Blob Triggers require Event Grid.

---

## 10.1 Register Event Grid Provider

```powershell
az provider register --namespace Microsoft.EventGrid
```

Check status:

```powershell
az provider show `
  --namespace Microsoft.EventGrid `
  --query registrationState `
  --output tsv
```

Wait until it returns:

```text
Registered
```

---

## 10.2 Get the `blobs_extension` Key

```powershell
$keys = az functionapp keys list `
  --name $func `
  --resource-group $rg `
  | ConvertFrom-Json

$blobExtensionKey = $keys.systemKeys.blobs_extension

$blobExtensionKey
```

If empty, get it from the Azure Portal:

```text
Function App → App keys → System keys → blobs_extension
```

---

## 10.3 Build the Event Grid Webhook Endpoint

```powershell
$hostName = az functionapp show `
  --name $func `
  --resource-group $rg `
  --query defaultHostName `
  --output tsv

$encodedKey = [System.Uri]::EscapeDataString($blobExtensionKey)

$endpoint = "https://$hostName/runtime/webhooks/blobs?functionName=Host.Functions.ImageAnalyzerFunction&code=$encodedKey"

$endpoint
```

Correct shape:

```text
https://<function-app>.azurewebsites.net/runtime/webhooks/blobs?functionName=Host.Functions.ImageAnalyzerFunction&code=<key>
```

Wrong:

```text
https:///runtime/webhooks/blobs?functionName=...
```

Wrong:

```text
https://<function-app>.azurewebsites.net/runtime/webhooks/blobs
```

---

## 10.4 Create the Event Subscription

Recommended for the live demo: use the Azure Portal.

Go to:

```text
Storage Account → Events → + Event Subscription
```

Use:

| Setting | Value |
|---|---|
| Name | `images-created-sub` |
| Event Schema | `Event Grid Schema` |
| Event Types | `Blob Created` |
| Topic | `$resourceName-topic` |
| Endpoint Type | `Web Hook` |
| Endpoint | Paste the full `$endpoint` value |
| Subject filtering | Enabled |
| Subject begins with | `/blobServices/default/containers/images/blobs/` |

The endpoint field must include:

```text
?functionName=Host.Functions.ImageAnalyzerFunction&code=<key>
```

CLI alternative:

```powershell
$storageId = az storage account show `
  --name $storage `
  --resource-group $rg `
  --query id `
  --output tsv

az eventgrid event-subscription create `
  --name images-created-sub `
  --source-resource-id $storageId `
  --endpoint-type webhook `
  --endpoint "$endpoint" `
  --included-event-types Microsoft.Storage.BlobCreated `
  --subject-begins-with "/blobServices/default/containers/images/blobs/"
```

---

# 11. Run the Live Demo

Place a test image in the project folder:

```text
C:\dev\ImageAnalyzerLiveDemo\my-photo.jpg
```

Upload a new image to Azure Blob Storage:

```powershell
$blobName = "azure-test-$((Get-Date).ToString('yyyyMMdd-HHmmss')).jpg"

az storage blob upload `
  --container-name images `
  --name $blobName `
  --file ".\my-photo.jpg" `
  --connection-string $conn
```

Expected flow:

```text
Blob upload
→ BlobCreated event
→ Event Grid
→ Azure Function
→ Azure AI Vision
→ Application Insights logs
```

---

# 12. View Logs, Caption, and Tags

Open:

```text
Function App → Monitoring → Logs
```

Query all recent traces:

```kusto
traces
| where timestamp > ago(30m)
| order by timestamp desc
```

Query only workshop logs:

```kusto
traces
| where timestamp > ago(30m)
| where message contains "Function triggered"
   or message contains "Processing image"
   or message contains "Caption"
   or message contains "Tags count"
   or message contains "Tag:"
   or message contains "Image processing completed"
| order by timestamp desc
```

Expected successful output:

```text
Function triggered.
Processing image: azure-test-...
Caption: ...
Tags count: ...
Tag: ...
Image processing completed.
Executed 'Functions.ImageAnalyzerFunction' (Succeeded, ...)
```

Check exceptions:

```kusto
exceptions
| where timestamp > ago(30m)
| order by timestamp desc
```

---

# 13. Troubleshooting

## Function deployed but does not run

Check that the Function exists:

```powershell
az functionapp function list `
  --name $func `
  --resource-group $rg `
  --output table
```

Expected:

```text
ImageAnalyzerFunction
```

Check that the Event Grid subscription exists:

```powershell
$storageId = az storage account show `
  --name $storage `
  --resource-group $rg `
  --query id `
  --output tsv

az eventgrid event-subscription list `
  --source-resource-id $storageId `
  --output table
```

---

## Event Grid validation fails

Check the endpoint.

Correct:

```text
https://<function-app>.azurewebsites.net/runtime/webhooks/blobs?functionName=Host.Functions.ImageAnalyzerFunction&code=<key>
```

Wrong:

```text
https:///runtime/webhooks/blobs?functionName=...
```

Wrong:

```text
https://<function-app>.azurewebsites.net/runtime/webhooks/blobs
```

Check:

```text
The Function App is deployed.
The Function App was restarted.
Microsoft.EventGrid is registered.
The endpoint includes the hostname.
The endpoint includes functionName.
The endpoint includes code.
The key is blobs_extension.
```

---

## Function fails immediately

Check app settings:

```powershell
az functionapp config appsettings list `
  --name $func `
  --resource-group $rg `
  --query "[?name=='VISION_ENDPOINT' || name=='VISION_KEY' || name=='AzureWebJobsStorage'].[name,value]" `
  --output table
```

`VISION_ENDPOINT` and `VISION_KEY` must not be empty.

If they are empty:

```powershell
az functionapp config appsettings set `
  --name $func `
  --resource-group $rg `
  --settings `
    VISION_ENDPOINT="$visionEndpoint" `
    VISION_KEY="$visionKey"

az functionapp restart `
  --name $func `
  --resource-group $rg
```

---

## Function succeeds but tags are not visible

Run:

```kusto
traces
| where timestamp > ago(30m)
| where message contains "Tags count"
   or message contains "Tag:"
   or message contains "Caption"
| order by timestamp desc
```

---

## Build shows many C# syntax errors

Check for corrupted quotes:

```powershell
Select-String -Path .\ImageAnalyzerFunction.cs -Pattern '""'
```

If it returns results, replace the file again using section 7.3.

---

# 14. Clean Up

After the live demo:

```powershell
az group delete `
  --name $rg `
  --yes `
  --no-wait
```
