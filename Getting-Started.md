This quick start is designed to take around 3 minutes to setup.

### Prerequisites
For this, we need to create 3 projects:

<img width="321" height="93" alt="projects" src="https://github.com/user-attachments/assets/018b1119-dde8-4f8e-adb0-64fd63b224fe" />

1. A client project, we are using a console app for this example.
2. A server project, we are using ASP.NET Core Web API for this example.
3. A shared project to define your contracts.

We will be using NET 8 as a target in all 3 projects for this example and top-level statements enabled for simplicity.

We will explain the important components later.

### 1. Installation
Next, we install the `Hubcon` nuget package on all projects.

```
dotnet add package Hubcon --version 2.0.0-rc1
```

Or use the Nuget package manager with the "Include prerelease" option enabled. 

You can also install `Hubcon.Client`, `Hubcon.Server` and `Hubcon.Shared` individually, that's up to you.

### 2. 📜 Define Your Contract

A contract is any C# interface that inherits from `IControllerContract`.
Put this in your shared project, which will be used by both client and server.

```csharp
using Hubcon;

[HttpTransport]
public interface IUserContract : IControllerContract
{
    Task<string> TestHubcon(string message);
}
```
### 3. 💻 Client configuration
In program.cs:
```csharp
using Hubcon;
using HubconQuickStart.Shared;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);

Console.Title = "HubconQuickStart.Client";

// We add the hubcon client services
builder.Services.AddHubconClient();

// We register the remote server module
builder.Services.AddRemoteServerModule<TestRemoteServerModule>();

// We add some testing service
builder.Services.AddSingleton<MyService>();

var app = builder.Build();

// We simulate a service being used
var myService = app.Services.GetRequiredService<MyService>();
await myService.DoSomething();

// An example service injecting both the contract and a logger through dependency injection
internal class MyService(IUserContract userContract, ILogger<MyService> logger)
{
    public async Task DoSomething()
    {
        logger.LogInformation("Sending message to the server...");
        // Use the contract through the Execute() method
        var response = await userContract.Execute(contract => contract.TestHubcon("Message from client"));
        logger.LogInformation($"Received from server: {response.Data}");
        Console.ReadKey();
    }
}

// Hubcon's configuration class. Represents a server. Multiple modules can be defined.
internal class TestRemoteServerModule : RemoteServerModule
{
    public override void Configure(IServerModuleConfiguration server)
    {
        server.WithBaseUrl("localhost:5000");
        server.UseInsecureConnection(); // For testing purposes only

        // The module implements a contract.
        // A contract can only be implemented by one module.
        server.Implements<IUserContract>();

        // Modules can implement any contract counts.
        // server.Implements<IAuthContract>();
        // server.Implements<IProductsContract>();
        // server.Implements<ICategoriesContract>();
        // ...
    }
}
```

### 4. 🌐 Server configuration
In program.cs:
```csharp
using Hubcon;
using HubconQuickStart.Shared;

var builder = WebApplication.CreateBuilder(args);

Console.Title = "HubconQuickStart.Server";

builder.Services.AddSwaggerGen();

// We add the hubcon server services
builder.AddHubconServer(x =>
{
    x.AutoRegisterControllers();
});

var app = builder.Build();

app.UseSwagger();
app.UseSwaggerUI();

// Maps hubcon operations to HTTP and OpenAPI
app.UseHubconHttpEndpoints();

await app.RunAsync("http://localhost:5000");

internal class UserController(ILogger<UserController> logger) : IUserContract
{
    public async Task<string> TestHubcon(string message)
    {
        Console.Clear();
        logger.LogInformation($"Received message from client: {message}");
        logger.LogInformation($"Sending a response to the client.");
        return "Server response";
    }
}
```

### 5. Running the projects

When running both projects together, both consoles should print:

<img width="536" height="258" alt="running" src="https://github.com/user-attachments/assets/e670f07f-1da5-4402-bce5-52466a3dde0e" />

Congratulations! You called a Hubcon endpoint from a client, using your own interface.

You can also access http://localhost:5000/swagger to check the mapped method and any methods you add.

The Quick Start solution is available in the Examples folder for you to use.

### ❓ What's happening under the hood?
This framework does not use magic or complex rules to work as most frameworks tend to do. 
Instead, it takes advantage of determinism. It takes your interface, generates all the needed static metadata at startup 
and that's used through the pipeline in both client and server.

As long as both use the same contract, both will know how to talk to each other, allowing you to use APIs fast 
by just sharing the contract and the remote server configuration. One client configuration, use in all your projects.

No more manual and repetitive integrations.

#### ⚡ Some notes
When calling a method, it's optional but **recommended** to use the `Execute` method for contracts, as it returns a `HubconResponse<T>`.
In addition, you can also return `HubconResponse<T>` in your endpoint to customize the response, and it will automatically be mapped.

```csharp
var response = await userContract.Execute(contract => contract.TestHubcon("Message from client"));
```

<img width="619" height="187" alt="response" src="https://github.com/user-attachments/assets/36136639-6bf4-43cb-85bd-72d93268d8a6" />

The `Execute` method also **catches exceptions** and maps it to the hubcon response.


To understand each component of the architecture used in this Quick Start, please visit the [Core Architecture](Core-Architecture) page.