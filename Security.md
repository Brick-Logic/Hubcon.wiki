Here we will cover the security aspects of Hubcon regarding authentication and authorization.

## 🛠️ Authorization Attributes

### `[Anonymous]` attribute
Overrides any authorize attribute in its scope. Tells the client to not authorize requests marked 
with it, and the server to not check for authorization. Use in contracts and its methods. 

Can be used in controllers, but it's not recommended.

```csharp
[Anonymous] // Makes all methods anonymous
public interface IMyContract : IControllerContract
{
    public Task MyMethod();
}
```
or
```csharp
public interface IMyContract : IControllerContract
{
    [Anonymous] // Makes only this method anonymous
    public Task MyMethod();
}
```

### `[Authorize]` attribute
Tells the framework that a contract or endpoint/method requires authorization. Supports ASP.NET's 
roles and policies if you register them. 

This attribute is accumulative if there are multiple (contracts + methods). **Use in controllers to hide them from the client**.

```csharp
// An example contract
public interface IMyExampleContract : IControllerContract
{
    public Task MyAuthorizedMethod();
    
    [Anonymous]
    public Task MyAnonymousMethod();
}

// An example controller
[Authorize(roles:"user")] // Assume all methods require authorization with user role, except those marked as Anonymous
public sealed class MyExampleController : IMyExampleContract
{
    [Authorize(roles:"marketing")] // Requires user + marketing roles.
    public Task MyAuthorizedMethod()
    {
    }
    
    // This method is anonymous, overriden by the contract's attribute.
    public Task MyAnonymousMethod()
    {
    }
}
```

### `[UseJwt]` attribute
Tells hubcon to use the framework's JWT authentication handler implementation in a 
controller when checking authorization. This will check if the authorization header contains a bearer token, and 
proceed to validate it using the registered validation token parameters.

```csharp
// Your program.cs...
var tokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuer = true,
    ValidateAudience = true,
    ValidateLifetime = true,
    ValidateIssuerSigningKey = true,
    ValidIssuer = "iss",
    ValidAudience = "aud",
    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(MyKey))
};

builder.AddHubconServer(serverOptions =>
{
    serverOptions.AddAuthentication();
    serverOptions.UseTokenValidationParameters(tokenValidationParameters);

    serverOptions.AutoRegisterControllers();
});


// An example controller with JWT
[UseJwt]
[Authorize(roles:"user")]
public sealed class MyExampleController : IMyExampleContract
{
    [Authorize(roles:"marketing")]
    public Task MyAuthorizedMethod()
    {
    }
}
```

### `[UseApiKey]` attribute
Tells hubcon to use the framework's API Key authentication handler implementation in a 
controller when checking authorization. This will check if the provided API Key is present in the X-API-KEY header. 
Use for development only.
```csharp
 // An example controller
[UseApiKey("MyKey")] 
[Authorize(roles:"user")]
public sealed class MyExampleController : IMyExampleContract
{
    [Authorize(roles:"marketing")]
    public Task MyAuthorizedMethod()
    {
    }
}
```

Note that you can use both `[UseJwt]` and `[UseApiKey]` attributes at the same time. Hubcon will consider both as 
separate "gates" to access the endpoint. At least one of them must provide a valid ClaimsPrincipal object to enter the endpoint.

Both will be evaluated in the same declaration order. If the first handler provides a valid ClaimsPrincipal object, the rest will not be evaluated.

## 🔐 Authentication and Authorization

### ⚙️ BaseAuthenticationManager

The `BaseAuthenticationManager` tells Hubcon how it should handle the authentication, injecting an authorization token on HTTP requests and
to authenticate the initial websocket connection. Note that it will automatically fill the Authorization header with the authorization 
information you provide, unless an `[Anonymous]` attribute is present in the contract.

This is an example AuthenticationManager, which makes use of an IAuthenticationContract, showing it can inject and use other contracts or services through dependency injection.

```csharp
public class MyAuthenticationManager(IMyAuthenticationContract authenticationContract, ILogger<MyAuthenticationManager> logger) : BaseAuthenticationManager
{
    protected async override Task<IAuthResult> AuthenticateAsync(string username, string password)
    {
        // An implementation example
        logger.LogInformation("Trying to log in...");
        var loginResponse = await authenticationContract.LoginAsync(username, password);
        return AuthResult.Success(loginResponse.AccessToken!, loginResponse.TokenType, loginResponse.RefreshToken, loginResponse.ExpirationTime);
    }

    protected override Task<IAuthResult> AuthenticateWithTokenAsync(string token, string type)
    {
        // Your implementation, should provide an AuthResult object.
    }

    protected override async Task ClearSessionAsync()
    {
        // Your implementation
    }

    protected async override Task<PersistedSession?> LoadPersistedSessionAsync()
    {
        // Your implementation, should provide a PersistedSession object, or return null.
    }

    protected async override Task<IAuthResult> RefreshSessionAsync(string refreshToken)
    {
        // Your implementation, should provide an AuthResult object.
    }

    protected async override Task SaveSessionAsync(PersistedSession session)
    {
        // Your implementation
    }
}
```

Note that 1 authentication manager can be used by multiple contracts, each of them will have **their own instance/copy**, or you can create one per `RemoteServerModule`, as you please.