In this page we will cover what operations are, which operations are supported and which transports hubcon supports.

## The 'Operation' Concept
In Hubcon, each method/endpoint you define is viewed as a single 'Operation'. As such, there are different operation types that will automatically be interpreted from your code, and we will talk about them.

## ⚡ Invoke Operations

Invoke operations (also known as Round-trip) are the most common way to call methods on the server and get a response back.

```csharp
public class UserController: IUserContract
{
    public async Task<string> GetUserNameAsync(int id)
    {
        await Task.Delay(100); // Simulate some work
        Console.WriteLine($"User {id} requested.");
        return "HubconUser";
    }
}
```

## ⚡ Call Operations

Call operations are one-way calls that do not expect a response from the server.

```csharp
public interface IUserContract : IControllerContract
{
    // Some method that takes multiple parameters and has no return.
    Task SendMessage(int id, string message);
}
```

## ⚡ Streaming methods

Streaming methods allow the server to push a continuous stream of data to the client.
They are supported over HTTP using SSE protocol and WebSockets.

The only requirement is that the method must return an `IAsyncEnumerable<T>`. 

After that, hubcon will do the rest.

```csharp
public interface IUserContract : IControllerContract
{
    public IAsyncEnumerable<string> GetMessages(int count);
}
```

```csharp
public class UserContractHandler(ILogger<UserContractHandler> logger) : IUserContract
{
    public async IAsyncEnumerable<string> GetMessages(int count)
    {
        for (int i = 0; i < count; i++)
        {
            yield return "hello";
        }
    }
}
```

Because servers are too powerful compared to clients, they can be rate limited using the `[RateLimit]` attribute. The framework will do the rest.

The client can use `await foreach` to consume the stream:

```csharp
var messages = client.GetMessages(10);
await foreach (var message in messages)
{
    Console.WriteLine(message); // Should print "hello" 10 times
}
```

Note that if the client disconnects, both the client and the server will automatically cancel the stream.
Streaming methods are not automatically restored on reconnection and will finish gracefully when the server endpoint finishes.

## ⚡ Ingest Methods

Ingest methods allow the client to send one or more streams of data to the server.
Just add an `IAsyncEnumerable<T>` parameter to your endpoint and Hubcon will handle the rest.

Ingest methods can be used to send large amounts of data to the server, such as logs, telemetry, or any other data that
needs to be processed in real-time.

```csharp
public interface IUserContract : IControllerContract
{
    /// No return
    Task IngestMessages(IAsyncEnumerable<string> source, CancellationToken cancellationToken = default);

    // Allows return, just like a normal method.
    Task<bool> IngestMessages(IAsyncEnumerable<string> source, CancellationToken cancellationToken = default);
}
```

Some notes:
Ingest methods can be rate limited to prevent overload, and they support cancellation tokens for resource cleaning.

Ingest methods are not automatically re-subscribed on reconnection, and they will be cancelled and cleaned from the server if the connection is lost.
In that case, ingest must be restarted from the client.

- Important: Clients can also rate limit themselves to sync with the server's rate to prevent flooding, which is important
as the anti-flooding and anti-abuse measures are very aggressive by design on a per-client basis.

This will be discussed in the later sections.

# ⚙️Key Configuration Attributes
Hubcon allows using attributes to easily configure client/server interaction.

## 🛠️ Transport Attributes
Transport attributes tell the server which transports an endpoint should be exposed to. If there's one, it will only use one. 
If there are multiple, it will be exposed in multiple transport layers.

Recommended to be used in interfaces at the contract or method level as it allows the client to adapt automatically.

### 🛠️ `[HttpTransport]`
Tells Hubcon that a contract or endpoint needs to be exposed as an HTTP endpoint (including OpenAPI).

```csharp
[HttpTransport] // All methods will use HTTP and clients will also adapt.
public interface IMyContract : IControllerContract
{
    public Task MyMethod();
}
```

or 

```csharp
public interface IMyContract : IControllerContract
{
    [HttpTransport] // Only this method will be exposed as an HTTP endpoint. Overrides contract's transports.
    public Task MyMethod();
}
```

### 🛠️ `[WebSocketTransport]`
Tells Hubcon to use the framework's WebSocket implementation. Note that WebSockets **require authorization by default**.

```csharp
[WebSocketTransport] // All methods will use WebSockets and will adapt to it.
public interface IMyContract : IControllerContract
{
  public Task MyWebSocketMethod();
    
  [HttpTransport] // This overrides WebSocketTransport. More specific attributes have more priority.
  public Task MyHttpMethod();
}
```
For WebSockets to work, choose one of the following options:

```csharp
// In your server's program.cs...
builder.AddHubconServer(serverOptions =>
{
    // Adds authentication to the middleware pipeline
    serverOptions.AddAuthentication();

    // Tells hubcon to use your validation parameters
    serverOptions.UseTokenValidationParameters(tokenValidationParameters);

    serverOptions.ConfigureCore(config =>
    {
        // Tells the WebSocketTransport to use the JwtAuthHandler to authenticate the connection.
        config.AddTransportAuth<WebSocketTransport, JwtAuthHandler>();
        
        // Or you can use anonymous WebSockets instead:
        config.AllowAnonymousWebSocketClients(); // This allows calling anonymous endpoints, but the client will not be allowed to call protected endpoints.
    });

    serverOptions.AutoRegisterControllers();
});
```


#### 🔁 WebSocket Reconnection Behaviour

The hubcon websocket client allows automatic reconnection without breaking existing streams on the client.
They will just wait for the websocket to reconnect and keep receiving messages if configured in `RemoteServerModule`.

This includes streams (they will resend the request to reestablish them), but will not recover Ingest Methods.

Note that Hubcon's focus is to always keep the client connected. If auto reconnection is disabled, the client will still
try to reconnect when a method that requires websockets is used.

All operations will always wait for the connection to be established before doing anything, it will just wait.

### 🛠️ Static and dynamic header attribute

Hubcon offers two ways to include headers to a request: Static headers, and header providers with DI support.
This also works for `[HttpTransport]` and `[WebSocketTransport]`.
```csharp
[Header("Origin", "my.origin.com")] // Static key-value header
[Header("Authorization")] // Hubcon will use the header provider corresponding to this key,    
                          // registered in the RemoteServerModule that implements this Contract.
public interface IOpenAIContract : IControllerContract {}
```

### 🛠️ SSE Streaming attributes (HTTP-only)

This transport also allows adapting to Server-Sent Events (SSE) and filtering 
only the messages you want by returning `IAsyncEnumerable<T>` and using some special attributes. 

```csharp
public interface IOpenAIContract : IControllerContract
{
    [HttpPost("/v1/responses")]
    // Tells hubcon to parse SSE messages starting with "data:"
    // Maps to the OpenAIStreamEvent object as a whole
    [ParseSseMessage("data:")]
    // Tells hubcon to parse SSE messages starting with "event:", and maps 
    // them to the "event" property only (case insensitive)
    [ParseSseMessage("event:", "event")]
    // Tells hubcon that if a [DONE] message is received, the stream should be considered as gracefully finished.
    [ParseEndSseMessage("[DONE]")]
    public IAsyncEnumerable<OpenAIStreamEvent> GetResponseStream([AsBody] OpenAIStreamRequest request);
}
```

### 🛠️ RateLimit Attribute

You can use the `[RateLimit]` attribute to tell Hubcon to limit an endpoint's usage.

This is a special attribute containing multiple configurations to rate limit endpoints, streams and ingest methods.
It will apply rate limits by IP using an internal memory cache with a 15 minute window, keeping the server clean and secure.

When using it in the contract/your interface, the client will also rate limit itself, syncing limits with the server.
Both client and server use bucket rate limiters by default.

You can apply them manually per-contract or per-endpoint, and use global and per-operation-type limiters both in the server
configuration and the RemoteServerModule in client.

The framework also allows to manually register rate limiting to the HTTP transport, which use ASP.NET's limiters.

### 🛠️ Enum Handling Attributes

To finish, we will talk about the Enums support. Enums are known to be tricky when parsing/mapping them from external 
sources, making them difficult to work with and tend to break integrations pretty easily.

Because of this, Hubcon handles them carefully using defaults and fallbacks when parsing them. 
This is an example usage for OpenAI events:

```csharp
public enum OpenAIEventType
{
    [JsonPropertyName("response.created")] ResponseCreated,
    [JsonPropertyName("response.in_progress")] ResponseInProgress,
    [JsonPropertyName("response.output_item.added")] OutputItemAdded,
    [JsonPropertyName("response.content_part.added")] ContentPartAdded,
    [JsonPropertyName("response.output_text.delta")] OutputTextDelta,
    [JsonPropertyName("response.output_text.done")] OutputTextDone,
    [JsonPropertyName("response.content_part.done")] ContentPartDone,
    [JsonPropertyName("response.output_item.done")] OutputItemDone,
    [JsonPropertyName("response.completed")] ResponseCompleted,
    [JsonDefault] Unknown
}
```

As you can see, these event types are being mapped from an event key provided by OpenAI's documentation to a typed enum.
If something fails, 'Unknown' value is used instead. Hubcon will automatically search for `ParseError`, `Unknown` 
and `Undefined` values as fallback values, so there's no need to mark them with `[JsonDefault]`, but this attribute lets you
define a custom fallback, which will be prioritized.

To finish, enum handling also supports numeric values. Use `[JsonSerializeAsNumberAttribute]` to automatically assume
a number will be received and should be mapped from.
