# CosmosServicesBuilder Class

The `CosmosServicesBuilder` class provides a fluent API for registering and configuring `Denomica.Cosmos` services in dependency injection.

## When to Use

Use this builder when you want to:

- Register `ContainerAdapter` and its required dependencies
- Configure `CosmosClientOptions` centrally
- Configure JSON serialization behavior used by `ContainerAdapter`
- Use token credential authentication (`TokenCredential`) with Cosmos

## Typical Configuration Flow

``` C#
using Microsoft.Extensions.DependencyInjection;

var provider = new ServiceCollection()
	.AddCosmosServices()
	.AddDefaultTokenCredential()
	.WithContainerAdapter((opt, sp) =>
	{
		opt.ConnectionString = "https://<account>.documents.azure.com:443/";
		opt.DatabaseId = "<database-id>";
		opt.ContainerId = "<container-id>";
	})
	.Services
	.BuildServiceProvider();
```

## Methods

### WithContainerAdapter

Registers:

- `CosmosClient`
- `Container`
- `ContainerAdapter`

Signature:

``` C#
CosmosServicesBuilder WithContainerAdapter(Action<CosmosConnectionOptions, IServiceProvider> configureOptions)
```

Behavior summary:

- Reads `CosmosConnectionOptions` (`ConnectionString`, `DatabaseId`, `ContainerId`)
- Creates `CosmosClient` using either account-key auth or token credential auth
- Resolves the configured container and registers a singleton `ContainerAdapter`

Authentication behavior in this method:

- If `ConnectionString` is a URI endpoint, token credential auth is used
- If `ConnectionString` contains `AccountKey`, account-key auth is used
- If `ConnectionString` contains `AccountEndpoint` without `AccountKey`, token credential auth is used

### WithCosmosClientOptions

Configures SDK-level `CosmosClientOptions`.

``` C#
CosmosServicesBuilder WithCosmosClientOptions(Action<CosmosClientOptions, IServiceProvider> configureOptions)
```

Example:

``` C#
.WithCosmosClientOptions((options, sp) =>
{
	options.SerializerOptions = new CosmosSerializationOptions
	{
		PropertyNamingPolicy = CosmosPropertyNamingPolicy.CamelCase,
		IgnoreNullValues = false
	};
})
```

### WithJsonSerializationOptions

Configures `System.Text.Json.JsonSerializerOptions` used by `ContainerAdapter` conversions.

``` C#
CosmosServicesBuilder WithJsonSerializationOptions(Action<JsonSerializerOptions, IServiceProvider> configureOptions)
```

### AddDefaultTokenCredential

Registers `DefaultAzureCredential` as the `TokenCredential` used by token-based Cosmos authentication.

``` C#
CosmosServicesBuilder AddDefaultTokenCredential()
```

### AddTokenCredential

Registers a custom token credential implementation.

``` C#
CosmosServicesBuilder AddTokenCredential<TTokenCredential>()
	where TTokenCredential : TokenCredential
```

``` C#
CosmosServicesBuilder AddTokenCredential<TTokenCredential>(Action<IServiceProvider, TokenCredential> config)
	where TTokenCredential : TokenCredential
```

``` C#
CosmosServicesBuilder AddTokenCredential<TTokenCredential>(Func<IServiceProvider, TTokenCredential> config)
	where TTokenCredential : TokenCredential
```

## Notes

- If token-based auth is expected, ensure one of the token credential methods is called before runtime use.
- `AddCosmosServices()` (from the DI extension methods) applies default client and JSON serialization configuration.
- You can chain all builder methods and then access `.Services` to continue registration.