Here we will cover all the settings exposed by the framework, and some experimental/debug/risky configurations you can use.

## ⚙️ Server Settings

Hubcon allows extensive configuration options to change the framework behavior.

```csharp
builder.AddHubconServer(serverOptions =>
{
    // 1️⃣ Register global middlewares
    serverOptions.AddGlobalMiddleware<ExceptionHandlingMiddleware>();
    serverOptions.AddGlobalMiddleware<RequestLoggingMiddleware>();

    // 2️⃣ Register controllers
    serverOptions.AddController<ChatController>(options =>
    {
        options.AddMiddleware<ControllerLoggingMiddleware>();
        options.UseGlobalMiddlewaresFirst(true);
    });

    serverOptions.AddController<OrdersController>();

    // 3️⃣ Configure core server options
    serverOptions.ConfigureCore(config =>
    {
        // 3a. Connection limits
        config.SetMaxWebSocketMessageSize(32_768)
                .SetMaxHttpMessageSize(64_000);

        // 3b. Timeouts
        config.SetWebSocketTimeout(TimeSpan.FromSeconds(60))
                .SetHttpTimeout(TimeSpan.FromSeconds(30))
                .SetWebSocketIngestTimeout(TimeSpan.FromSeconds(45));

        // 3c. Feature toggles
        config.DisableWebSocketIngest(false)
                .DisableWebSocketSubscriptions(false)
                .DisableWebSocketMethods(false)
                .DisableWebSocketStream(false)
                .DisableWebsocketPing()
                .DisableWebSocketPong();

        // 3d. Logging & errors
        config.EnableWebsocketsLogging()
                .EnableHttpLogging()
                .EnableRequestDetailedErrors(true);

        // 3e. Rate limiting
        config.LimitWebsocketIngest(() => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 500,
            TokensPerPeriod = 500,
            ReplenishmentPeriod = TimeSpan.FromSeconds(1),
            AutoReplenishment = true,
            QueueLimit = 100,
            QueueProcessingOrder = QueueProcessingOrder.OldestFirst
        });

        config.LimitWebsocketRoundTrip(() => new TokenBucketRateLimiterOptions { TokenLimit = 1000, TokensPerPeriod = 1000 });
        config.LimitWebsocketSubscription(() => new TokenBucketRateLimiterOptions { TokenLimit = 200, TokensPerPeriod = 200 });
        config.LimitWebsocketStreaming(() => new TokenBucketRateLimiterOptions { TokenLimit = 1000, TokensPerPeriod = 1000 });

        config.ConfigureWebsocketRateLimiter(() => new TokenBucketRateLimiterOptions { TokenLimit = 500, TokensPerPeriod = 500 });
        config.ConfigureWebsocketPingRateLimiter(() => new TokenBucketRateLimiterOptions { TokenLimit = 50, TokensPerPeriod = 50 });

        // 3f. Security
        config.UseWebsocketTokenHandler((token, sp) =>
        {
            return ValidateToken(token) 
                ? new ClaimsPrincipal(new ClaimsIdentity("CustomAuth")) 
                : null;
        });
        config.AllowRemoteTokenCancellation();

        // 3g. Routing
        config.SetWebSocketPathPrefix("/ws")
                .SetHttpPathPrefix("/api")
                .UseGlobalRouteHandlerBuilder(builder => { /* custom route builder */ })
                .UseGlobalHttpConfigurations(ep => { /* global HTTP config */ });
    });
});
```

## 🗒️ Settings Cheat Sheet

| Method                                                                               | Description                              | Default |
|--------------------------------------------------------------------------------------|------------------------------------------|---------|
| `SetMaxWebSocketMessageSize(int bytes)`                                              | Maximum WS message size                  | 16 KB   |
| `SetMaxHttpMessageSize(int bytes)`                                                   | Maximum HTTP request size                | 16 KB   |
| `SetWebSocketTimeout(TimeSpan timeout)`                                              | Closes idle WS connections after timeout | 30 s    |
| `SetHttpTimeout(TimeSpan timeout)`                                                   | HTTP request timeout                     | 15 s    |
| `SetWebSocketIngestTimeout(TimeSpan timeout)`                                        | WS ingest timeout                        | 30 s    |
| `DisableWebSocketIngest(bool disabled = true)`                                       | Enable/disable WS ingest                 | true    |
| `DisableWebSocketSubscriptions(bool disabled = true)`                                | Enable/disable WS subscriptions          | true    |
| `DisableWebSocketMethods(bool disabled = true)`                                      | Enable/disable WS RPC methods            | true    |
| `DisableWebSocketStream(bool disabled = true)`                                       | Enable/disable WS streaming              | true    |
| `DisableWebsocketPing(bool disabled = true)`                                         | Enable/disable WS ping                   | false   |
| `DisableWebSocketPong(bool disabled = true)`                                         | Enable/disable WS pong                   | false   |
| `EnableWebsocketsLogging(bool enabled = true)`                                       | WS logging                               | false   |
| `EnableHttpLogging(bool enabled = true)`                                             | HTTP logging                             | false   |
| `EnableRequestDetailedErrors(bool enabled = true)`                                   | Include detailed error info              | true    |
| `LimitWebsocketIngest(Func<TokenBucketRateLimiterOptions> factory)`                  | Rate limiter for WS ingest               | none    |
| `LimitWebsocketRoundTrip(Func<TokenBucketRateLimiterOptions> factory)`               | Rate limiter for WS RPC                  | none    |
| `LimitWebsocketSubscription(Func<TokenBucketRateLimiterOptions> factory)`            | Rate limiter for subscriptions           | none    |
| `LimitWebsocketStreaming(Func<TokenBucketRateLimiterOptions> factory)`               | Rate limiter for streaming               | none    |
| `ConfigureWebsocketRateLimiter(Func<TokenBucketRateLimiterOptions> factory)`         | Global WS limiter                        | none    |
| `ConfigureWebsocketPingRateLimiter(Func<TokenBucketRateLimiterOptions> factory)`     | Ping rate limiter                        | none    |
| `DisableAllRateLimiters()`                                                           | Remove all WS/HTTP rate limiters         | N/A     |
| `UseWebsocketTokenHandler(Func<string, IServiceProvider, ClaimsPrincipal?> handler)` | Custom WS authentication                 | none    |
| `AllowRemoteTokenCancellation()`                                                     | Allow clients to cancel tokens remotely  | false   |
| `SetWebSocketPathPrefix(string prefix)`                                              | WS route prefix                          | "/"     |
| `SetHttpPathPrefix(string prefix)`                                                   | HTTP route prefix                        | "/"     |
| `UseGlobalRouteHandlerBuilder(Action<RouteHandlerBuilder> configure)`                | Customize global WS route builder        | none    |
| `UseGlobalHttpConfigurations(Action<IEndpointConventionBuilder> configure)`          | Global HTTP config                       | none    |

## ⚙️ Client's RemoteServerModule Settings

The RemoteServerModule can be configured to change the client-side behavior of the connection on a per-contract or
per-operation basis.

```csharp
// Program.cs or Module Setup
builder.ConfigureRemoteServerModule(module =>
{
    module
        // Register a contract with optional configuration
        .Implements<IMyContract>(contract =>
        {
            contract
                // Set the methods transport to websocket as default for this contract
                .UseWebsocketMethods(true)

                // Configure operations from this contract
                .ConfigureOperations(op =>
                {
                    // Points to a specific method
                    op.Configure(x => x.MyOperation())

                        // Add a custom hook to the operation with DI support
                        .AddHook(HookType.OnSend, async ctx =>
                        {
                            // Custom hook logic before sending
                            Console.WriteLine("Before sending request...");
                        })

                        // Validation hook with DI support to ensure payload is not null
                        .AddValidationHook(async ctx =>
                        {
                            // Validate request
                            if (ctx.Request.Arguments.Values.First() != null)
                                throw new Exception("Argument can't be null");
                        })

                        // Limit calls per second
                        .LimitPerSecond(100)

                        // Override transport for this operation
                        .UseTransport(TransportType.Websockets) 
                            
                        // Allow remote cancellation for this operation, overrides
                        .AllowRemoteCancellation(); 
                })

                // Add hooks to contract level
                .AddHook(HookType.AfterReceive, async ctx =>
                {
                    Console.WriteLine("After receiving response");
                })
                .AllowRemoteCancellation();
        })

        // Set the server URL
        .WithBaseUrl("https://api.myserver.com")

        // Set HTTP/WebSocket prefixes or endpoints
        .WithHttpPrefix("/api/v1")
        .WithWebsocketEndpoint("/ws/v1")

        // Configure clients
        .ConfigureHttpClient((client, sp) =>
        {
            client.Timeout = TimeSpan.FromSeconds(30);
        })
        .ConfigureWebsocketClient((options, sp) =>
        {
            options.KeepAliveInterval = TimeSpan.FromSeconds(10);
        })

        // Authentication manager
        .UseAuthenticationManager<MyAuthManager>()

        // WebSocket settings
        .SetWebsocketPingInterval(TimeSpan.FromSeconds(5))
        .RequirePongResponse(true)
        .EnableWebsocketAutoReconnect(true)
            
        // Re-initiate streamings on reconnect instead of failing
        .ResubcribeStreamingOnReconnect()

        // Rate limits (applied per-client)
        .GlobalLimit(500)                          // Global limit per second
        .LimitIngest(200)                           // Messages sent to server
        .LimitStreaming(100)                        // Data streaming
        .LimitWebsocketRoundTrip(150)              // WS request-response
        .LimitWebsocketFireAndForget(200)          // WS fire-and-forget

        // Optionally disable all rate limiters
        //.DisableAllLimiters();
});
```

## Server Settings Cheat Sheet

### Server Configuration

| Method                                                                       | Description                      | Default                         |
|------------------------------------------------------------------------------|----------------------------------|---------------------------------|
| `Implements<T>(Action<IContractConfigurator<T>>?)`                           | Register a contract interface    | none                            |
| `UseAuthenticationManager<T>()`                                              | Set auth manager for this module | none                            |
| `WithBaseUrl(string url)`                                                    | Base server URL                  | none                            |
| `UseInsecureConnection()`                                                    | Use HTTP/WS instead of HTTPS/WSS | false                           |
| `WithHttpPrefix(string prefix)`                                              | HTTP route prefix                | `""`                            |
| `WithWebsocketEndpoint(string endpoint)`                                     | WebSocket endpoint               | `"/ws"`                         |
| `ConfigureHttpClient(Action<HttpClient, IServiceProvider>)`                  | Customize HTTP client            | timeout: 15s                    |
| `ConfigureWebsocketClient(Action<ClientWebSocketOptions, IServiceProvider>)` | Customize WS client              | timeout: 30s, ping interval: 5s |
| `SetWebsocketPingInterval(TimeSpan)`                                         | Interval for WS ping             | 5 s                             |
| `RequirePongResponse(bool)`                                                  | Require pong for WS ping         | true                            |
| `EnableWebsocketAutoReconnect(bool)`                                         | Auto reconnect WS                | true                            |
| `ResubscribeOnReconnect(bool)`                                               | Auto reconnect subscriptions     | true                            |
| `ResubcribeStreamingOnReconnect(bool)`                                       | Auto reconnect streams           | true                            |
| `ResubscribeIngestOnReconnect(bool)`                                         | Auto reconnect ingest            | true                            |
| `ScaleMessageProcessors(int)`                                                | Number of message processors     | 1                               |
| `DisableAllLimiters()`                                                       | Disable all rate limiters        | false                           |
| `GlobalLimit(int)`                                                           | Global rate limit (msg/sec)      | none (default unlimited)        |

### Rate Limiters (TokenBucketRateLimiterOptions)

| Method                                | TokenLimit | TokensPerPeriod | ReplenishmentPeriod | QueueLimit | Notes               |
|---------------------------------------|------------|-----------------|---------------------|------------|---------------------|
| `WebsocketReaderRateLimiter`          | 500        | 500             | 1 s                 | 1          | WS read operations  |
| `WebsocketPingRateLimiter`            | 5          | 5               | 5 s                 | 1          | WS ping messages    |
| `WebsocketRoundTripMethodRateLimiter` | 50         | 50              | 1 s                 | 1          | WS request-response |
| `WebsocketFireAndForgetMethodLimiter` | 100        | 100             | 1 s                 | 1          | WS fire-and-forget  |
| `WebsocketIngestRateLimiter`          | 200        | 200             | 1 s                 | 1          | WS ingest messages  |
| `WebsocketStreamingRateLimiter`       | 100        | 100             | 1 s                 | 1          | WS streaming        |

### Other Defaults

| Property                         | Default |
|----------------------------------|---------|
| `MaxWebSocketMessageSize`        | 64 KB   |
| `MaxHttpMessageSize`             | 128 KB  |
| `WebSocketIngestIsAllowed`       | true    |
| `WebSocketStreamIsAllowed`       | true    |
| `WebSocketMethodsIsAllowed`      | true    |
| `WebsocketRequiresPing`          | true    |
| `WebSocketPongEnabled`           | true    |
| `MessageRetryIsEnabled`          | false   |
| `DetailedErrorsEnabled`          | false   |
| `WebsocketRequiresAuthorization` | false   |
| `WebsocketLoggingEnabled`        | false   |
| `HttpLoggingEnabled`             | false   |
| `RemoteCancellationIsAllowed`    | false   |
| `IngestTimeout`                  | 30 s    |

## 📑 Supported OpenApi/Swagger Attributes

Hubcon supports standard ASP.NET Core attributes to document and describe HTTP operations. 
These attributes are automatically interpreted when generating the API and the OpenAPI/Swagger specification.

```csharp
[EndpointName("CreateUser")]
[EndpointSummary("Create a new user")]
[EndpointDescription("Endpoint to create a new user in the system")]
[ProducesResponseType(400)]
[ProducesResponseType(500)]
[ProducesResponseType<IOperationResponse<string>>(200)]
[Consumes("application/json")]
public Task<IOperationResponse<string>> CreateUser(CreateUserRequest request)
{
    // your implementation
}
```
✔️ Currently supported attributes:

- EndpointName → human-friendly endpoint name.
- EndpointSummary → short operation summary.
- EndpointDescription → longer operation description.
- ProducesResponseType → supported status codes and response types.
- Consumes → expected request format (default: application/json).

Note that hubcon already groups endpoints by Contract, and automatically documents most of these, but
it still allows you to customize the API documentation using these attributes.


## 🧪 Experimental configuration settings

### ⚙️ Hubcon Client Cache

Hubcon has an internal cache to allow internal clients (the hubcon communication layer) 
to be singleton. You can disable it by setting the `HUBCON_CLIENT_CACHE_ENABLED` environment variable to false.

```csharp
Environment.SetEnvironmentVariable("HUBCON_CLIENT_CACHE_ENABLED", "false");
```

What does this do? It registers the contracts as Transient and disables the internal cache, 
allowing multiple clients for a single contract. This is not recommended, and it's used for
testing purposes. But, if for some reason, you need transient contracts on the client, 
you can do it using this variable.

### ⚙️ Hashed operation names on requests

Hubcon uses the contract name and the operation name to route the requests. Because the operation names can be
very long strings, it uses hashed operation names to reduce the payload size, without compromising the routing aspect.

If, for some reason, you need to see the full operation name, you can use the `HUBCON_OPNAME_DEBUG_ENABLED` environment variable.

```csharp
Environment.SetEnvironmentVariable("HUBCON_OPNAME_DEBUG_ENABLED", "true");
```

This shows the full operation name in the request for you to see, including the parameter types.