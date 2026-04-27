Here we will cover Hubcon's custom middlewares.

## 🛠️ Custom Middlewares

Hubcon has its own execution pipeline with custom middlewares.
You can add global middlewares, per-controller middlewares and per-endpoint middlewares.

Let's define some basic middleware:

```csharp
public class LocalLoggingMiddleware(ILogger<LocalLoggingMiddleware> logger) : ILoggingMiddleware
{
    public async Task Execute(IOperationRequest request, IOperationContext context, PipelineDelegate next)
    {
        try
        {
            logger.LogInformation($"[Local] Operation {request.OperationName} started.");
            await next();
        }
        finally
        {
            logger.LogInformation($"[Local] Operation {request.OperationName} finished.");
        }
    }
}

public class GlobalLoggingMiddleware(ILogger<GlobalLoggingMiddleware> logger) : ILoggingMiddleware
{
    public async Task Execute(IOperationRequest request, IOperationContext context, PipelineDelegate next)
    {
        try
        {
            logger.LogInformation($"[Global] Operation {request.OperationName} started.");
            await next();
        }
        finally
        {
            logger.LogInformation($"[Global] Operation {request.OperationName} finished.");
        }
    }
}
```

Then we register their usage:

```csharp
// On server-side program.cs...
builder.AddHubconServer(serverOptions =>
{
    // This will execute for ALL controllers.
    serverOptions.AddGlobalMiddleware<GlobalLoggingMiddleware>();

    serverOptions.AddController<UserController>(configure =>
    {
        // This will execute for this controller only.
        configure.AddMiddleware<LocalLoggingMiddleware>();

        // By default, local middlewares have priority, but you can use:
        x.UseGlobalMiddlewaresFirst();
    });
    
    serverOptions.AutoRegisterControllers();
});
```

Or you can declare them directly on the controller:

```csharp
[UseMiddleware<GlobalLoggingMiddleware>] // Generic attribute
public class UserController(ILogger<UserController> logger) : IUserContract
{
    [UseMiddleware(typeof(LocalLoggingMiddleware))] // Typeof attribute, if you need
    public Task<int> GetTemperatureFromServer(CancellationToken cancellationToken)
    {
        return Task.FromResult(Random.Shared.Next(-10, 50));
    }
}
```

NOTE: There's a hard middleware order by type, which goes like this:

- IExceptionMiddleware (one local, one global)
- ITelemetryMiddleware (multiple)
- ILoggingMiddleware (multiple)
- IAuthenticationMiddleware (multiple)
- IPreRequestMiddleware (multiple)
- IAuthorizationMiddleware (multiple)
- GlobalRoutingMiddleware (internal middleware, cannot be changed)
- IPostRequestMiddleware (multiple)
- IResponseMiddleware (multiple)

You can use the corresponding interfaces when implementing your middlewares and they will be assigned to the corresponding positions.

This option:

```csharp
x.UseGlobalMiddlewaresFirst();
```

Will set global middlewares as priority in their own group.

Using that option, the global AuthorizationMiddleware will have priority over the local one, but will
still respect the type order.

## 🔌 The OperationContext

The operation context received in the framework's middlewares contains all the needed metadata about the running operation (including httpcontext) to work with it as you wish.

This includes operation names, endpoint names, methodinfo objects, parsers, invokers, types, service providers, and much more data at your disposal.

Use it as you wish.