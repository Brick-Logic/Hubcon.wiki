Here we will cover the basic configuration points that hubcon exposes in order to work properly for production.

### ⚡ The contract
Hubcon uses C# interfaces as contracts, which means that ANY client that has the contract can directly use ANY server implementing it. 
Hubcon utilizes it as a single source of truth at both sides.

Inherit from the `IControllerContract` interface to automatically turn it into a contract.

```csharp
public interface IMyCustomContract : IControllerContract
{
    public string MyEndpoint();
}
```

Contracts will only be used if they have at least one method. Otherwise, they will be ignored.

### ⚙️ The remote server module
```csharp
internal class TestRemoteServerModule : RemoteServerModule
{
    public override void Configure(IServerModuleConfiguration server)
    {
        server.WithBaseUrl("localhost:5000");
        server.UseInsecureConnection(); // For testing purposes only

        server.Implements<IUserContract>();
    }
}
```

The `RemoteServerModule` is a configuration class that represents a single (remote) server that allows the hubcon client to `Implement` a contract.
A `RemoteServerModule` can implement multiple interfaces, and they will all share the same configurations and transports. 
It also allows to configure `rate limits` (yes, client-side rate limits), request `interceptors`, request `hooks`,  setup `static headers` and `header providers` and even 
access the `HttpClient` and `WebSocketClientOptions` if you need.

For auth flows, the abstract class `BaseAuthenticationManager` should be implemented and registered in the `RemoteServerModule` class.

Note that a contract can only be implemented by one `RemoteServerModule`.

### 🚀 Hubcon Controllers/ContractHandlers

```csharp
internal class UserController : IUserContract
{
    public async Task<string> TestHubcon(string text)
    {
        Console.WriteLine($"Received message from client: {text}");
        Console.WriteLine($"Sending a response to the client.");
        return "Server response";
    }
}
```
Hubcon Controllers are similar to ASP.NET's traditional controllers in usage, combined with a lightweight pipeline.
The used contract methods in the client will call the corresponding endpoint in the server, through the hubcon middleware pipeline, 
applying rate limits, auth, telemetry, along with your custom middlewares.

Both Controllers and Contracts allow the following attributes:
- `[Authorize]`
- `[Anonymous]`
- `[RateLimit(...)]`
- `[UseApiKey]`
- `[UseJwt]`
- `[HttpTransport]`
- `[WebSocketTransport]`
- `[UseMiddleware<TMiddleware>]`
- OpenAPI configuration attributes

All these attributes can also be used at the endpoint level which have a higher priority, with the exception of `[Authorize]` and `[UseMiddleware<TMiddleware>]` which are accumulative.
